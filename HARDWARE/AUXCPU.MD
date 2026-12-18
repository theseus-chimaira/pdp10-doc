# AUXCPU - External Auxiliary Processors

Status: design specification, not implemented or qualified. The existing
emulator facilities described below are source observations, not an accepted
DAIMOS device ABI. This is an optional post-0.9 subsystem; it does not change
current release requirements.

## 1. Purpose and design principles

DAIMOS may delegate expensive or host-dependent operations to independent
auxiliary processors. The PDP-6/PDP-10 remains responsible for the operating
system, process scheduling, memory ownership and access control. Auxiliary
processors execute requests asynchronously and report completion.

The first intended service is cryptography. DAIMOS shall not implement native
cryptographic algorithms, including a software fallback. Use maintained host
libraries and services instead. Neither the emulator nor the privileged guest
transport shall contain cryptographic or other service-specific algorithms.
The ordinary system must boot and operate without any auxiliary processor.
Unavailable services report an error rather than silently weakening security.

Historical plausibility is required, not exact reproduction of an existing
DEC device. Shared core memory, interprocessor interrupts, autonomous memory
transfers and external front-end processors are period-appropriate building
blocks. The MIT AI Lab PDP-6/KA10 coupling, MEMTIE/Type 164 shared memory,
and Type 167 autonomous transfers are architectural precedents. No invented
DEC type number or claim of exact historical register compatibility is needed.

## 2. Multiple independent processors

Prefer several independently attachable AUXCPU instances over a mandatory
central dispatcher. Each instance has its own connection, device address,
interrupt status and assignment, request ownership, DMA permissions, reset
and failure state. Services may execute concurrently on one host or different
trusted hosts. One processor may offer multiple services, and multiple
processors may offer the same service; device identity and service identity
are separate.

```text
                  DAIMOS applications
                          |
                 Service libraries (user)
                          |
                 Existing KCORE dispatch
                          |
                  Optional AUXCPU MRES
                          |
             Machine-specific transport backend
                          |
          +---------------+---------------+
          |               |               |
      AUXCPU 0        AUXCPU 1        AUXCPU 2       ...
          |               |               |
       CRYPTO            NET            CODEC
       Host A           Host B           Host A
```

The diagram is illustrative: service assignments are discovered or configured,
not wired into device numbers. A single shared driver implementation shall
manage all configured instances. Do not duplicate its code or reserve guest
state for every potential device. Allocate only the installed instance state
and active request resources. A system with no selected backend should have
no AUXCPU-specific resident allocation. Multiple instances do not require
one priority interrupt channel each; share channels using the existing
interrupt dispatch where feasible, retaining independent completion state.
The actual device count is bounded by the hardware address space, interrupt
handling, memory bandwidth and configured guest resources.

## 3. Machine-specific transport selection

| CPU | Preferred transport | Current source basis / limitation |
| --- | --- | --- |
| PDP-6 | Multi-instance AUXCPU | Rename and generalize SIMS `pdp6_slave.c`; reuse AAP NETMEM for a compatible implementation |
| KA10 | Multi-instance AUXCPU | Existing SIMS `ka10_auxcpu.c` and PDP-6 SLAVE are related but have different memory semantics; share the new AUXCPU implementation |
| KI10 | Multi-instance AUXCPU | Use the common PDP-6/KA10 transport; no SLAVE or AUXCPU device found in the inspected installed KI10 build |
| KL10 | DTE20 | SIMS `kl10_fe.c` provides a console front end; general external service transport not established |
| KS10 | KMC11/DUP11 via UNIBUS | SIMS `ks10_kmc.c`, `ks10_dup.c`, `ks10_uba.c` and `pdp11_ddcmp.h`; DMA and external TCP/UDP paths exist |

Prefer autonomous transfer and interrupt completion over programmed word I/O.
For KS10, KMC11 handles DDCMP and UNIBUS DMA, with DUP11 providing the line
transport. A host DDCMP peer may be sufficient without emulator changes or a
full DECnet stack; this has not been tested. A dedicated UNIBUS DMA controller
is an alternative only if the existing path proves insufficient. No throughput
ranking is established. Reuse existing transport implementations and evaluate
actual RAM, guest CPU time and transfer cost before adding alternatives.

AUXCPU is the target device name for PDP-6, KA10 and KI10. SLAVE is the
legacy PDP-6 implementation name only. DL10 remains a historical reference,
not a separate required implementation for KA10/KI10. Share source and the
guest device contract on these three CPUs where hardware semantics permit.

All backends present the same logical request/completion contract to DAIMOS.
Shared memory addresses are transport-local, not part of the portable service
protocol. In particular a packet-oriented KS10 backend must not assume that a
host can dereference PDP memory directly. AAP and SIMS shall expose the same
PDP-6 guest register and completion semantics, so DAIMOS needs only one PDP-6
backend. Host-side adapters may differ where necessary.

## 4. Existing PDP-6 implementation

The inspected SIMS `PDP10/pdp6_slave.c` (checkout `bbfa0e9`) describes a
secondary processor sharing memory and interprocessor interrupts with a
master. Its companion `ka10_auxcpu.c` was introduced by Lars Brinkhoff in
commit `98095ab` (2018-08-13, "KA10: Auxiliary PDP-6"); SIMS commit
`bfc60de` (2020-03-03) enabled PDP-6 slave CPU support. The relationship
is consistent with restoring the historical MIT coupling. Exact historical
register semantics are not established. See also
[ITS issue 278](https://github.com/PDP-10/its/issues/278).

The current SLAVE device is disabled by default, registered in the PDP-6
build/device table, and has one UNIT, one TMXR line and device code 020
(octal). `SET SLAVE ENABLED` and `ATTACH SLAVE 10006` are the intended
SIMS configuration commands; an end-to-end connection is not yet qualified.
The host connects to the configured receive port. The packet opcode values
below are decimal; addresses/data are encoded least-significant octet first.

| Opcode | Meaning |
| --- | --- |
| 1 DATO | External write of one physical memory word |
| 2 DATI | External read of one physical memory word |
| 3 ACK | Acknowledge, with word data for a read |
| 4 ERR | Error |
| 5 TIMEOUT | Defined opcode, not a complete timeout mechanism |
| 6 IRQ | External interrupt to the PDP-6 |

| Guest instruction (octal device 020) | Existing behavior |
| --- | --- |
| CONO | Low three bits set PIA; bit mask 010 clears pending interrupt |
| CONI | Pending interrupt (010) and PIA |
| DATAI | Returns zero |
| DATAO | Debug output only |

The reverse interrupt branch (CONO mask 020) is disabled with `#if 0`.
SLAVE processes individual memory operations directly against `M[]` and
checks against `MEMSIZE`, but has no request-specific address authorization.
The current packet parser does not enforce exact operation-specific lengths
or mask all incoming data to 36 bits. Neither block transfers nor a complete
request/reset/disconnect lifecycle exist. This is not a production security
boundary. `PDP6-SIMH.MD` already records the deferred reverse interrupt and
command completion work.

AAP (`pdp6` checkout `5efbfda`) has `emu/netmem.c`, registered via
`emu/cmd.c`, with TCP single-word reads/writes through `getmemref()` on the
memory bus. It masks addresses to 18 bits and data to 36 bits and handles
busy memory. It lacks guest-visible request registers, block transfers,
interrupt delivery and per-request memory authorization. Its host connection
role also differs: it dials the configured endpoint rather than listening.
NETMEM is a host-integration facility, not a complete MEMTIE/Type 164 model.
Neither emulator needs a new exact Type 164 reproduction for this design.

### KA10 and KI10 source and installed-device status

The current installed SIMS binaries under `PDP10_PREFIX/bin` were checked
with `SHOW DEVICES`. PDP-6 lists `SLAVE` (disabled), KA10 lists `AUXCPU`
(disabled), and KI10 lists neither. These are installed-binary observations,
not statements about all possible builds. In the inspected SIMS checkout,
`NUM_DEVS_SLAVE` is defined as `PDP6`, `NUM_DEVS_AUXCPU` as `ITS` within
the KA10 configuration, and the CMake lists include `pdp6_slave.c` only
for PDP-6 and `ka10_auxcpu.c` for KA10.

The existing KA10 AUXCPU implements the other side of the historical
shared-memory coupling, including an externally backed memory region and
a synchronous transaction path. It is not identical to the PDP-6 SLAVE
controller, despite sharing the network opcodes and device code 020.
The common AUXCPU target is therefore a source-reuse and unification design,
not a claim that the current devices already have identical semantics.

## 5. Common PDP-6 / KA10 / KI10 target device contract

Rename the PDP-6 SLAVE device to AUXCPU, complete it, and generalize it
for PDP-6, KA10 and KI10 rather than creating a separate crypto device or
a mandatory DL10 backend. Preserve device 020 and compatible semantics for
the original instance where possible. The existing KA10 AUXCPU also uses
device code 020; two competing definitions must not be registered together.
Resolve the legacy MIT master/secondary behavior and compatibility of old
configurations before replacing or combining the existing KA10 backend.
Share the packet codec, instance state and lifecycle logic; isolate only
CPU-specific physical-address and interrupt differences. The target name
for new configurations is AUXCPU, with independently attachable instances.
The exact simulator command syntax is not frozen. Additional addresses must be assigned only after a
complete device-map conflict audit. Do not assume contiguous free codes or
freeze an instance limit yet. Each enabled instance has independent state
and host endpoint, while implementation code is shared.

Proposed register functions (new bit assignments are not yet an ABI):

| Operation | Target function |
| --- | --- |
| DATAO | Supply a physical request descriptor address |
| CONO | Start / notify peer, acknowledge interrupt, set PIA, reset or abort |
| CONI | Report connected/ready, busy, completion/error and PIA |
| DATAI | Completion or error information if needed |

Keep the original external word protocol where useful. Add bounded block
reads/writes to amortize TCP framing, acknowledgments and polling. Preserve
36-bit data exactly; check address widths, arithmetic overflow, complete
packet lengths, transfer limits and ownership before accessing memory.
No host library call, network wait or reverse interrupt acknowledgment may
block the emulator CPU execution indefinitely. Use asynchronous completion,
not a synchronous transaction inside guest instruction execution. Do not
copy the legacy KA10 AUXCPU unbounded transaction-wait pattern.

## 6. DAIMOS modularity and RAM budget

Follow [DAIMOD-LAYOUT](../KERNEL/DAIMOD-LAYOUT.MD), the current KCORE
contract, [WORD-IO](../KERNEL/WORD-IO.MD) and
[MEMORY-MANAGEMENT](../KERNEL/MEMORY-MANAGEMENT.MD).

| Component | Responsibility |
| --- | --- |
| KINIT / MINIT | Boot selection, detect/configure instances, install selected optional module and allocate necessary resources |
| MRES | Shared privileged request transport, device interrupts, transfer ownership and completion |
| KCORE | Existing mandatory dispatch, MM/pinning, scheduling and event mechanisms |
| Userspace library | Portable request and service-specific operations, packing/unpacking |
| External processor | Host libraries, service state and actual computation |
| Policy | Authorization for device/service/key access and resource use where supported |

Use existing device, file/word I/O and event interfaces if their contracts
support the required semantics; no new crypto syscalls. Zero additional fixed
KCORE words and zero resident AUXCPU words when unselected are design goals,
not measured results. A generic mandatory-dispatch change would require
separate justification. Runtime module loading/unloading is not a prerequisite;
use the existing boot-selected MINIT/MRES model. No permanent per-process
buffers or new PCB fields without a demonstrated need. Start with one active
request per device and reuse existing synchronization. Independent devices
may operate concurrently. Do not add a generic RPC scheduler or mandatory
host dispatcher.

Before introducing new access-control/verification infrastructure, establish
whether existing Policy already suffices for service authorization, quotas
and device admission. Reuse it if possible. Policy cannot replace the
privileged transport's physical-memory and lifetime safety requirements.

## 7. Common request and service protocol

Separate the machine-specific transport descriptor from the portable service
request. A small operation header, service identifier, request identifier,
input/output lengths and completion status are sufficient. Service parameters
and data belong in the payload. Physical source and destination addresses
are supplied only within the privileged transport. Do not expose physical
DMA addresses to ordinary application code or accept unvalidated addresses
from the peer.

For shared-memory PDP-6 transport, a six-word descriptor is a candidate
only (LH/RH are 18-bit halves):

| Word | LH | RH |
| --- | --- | --- |
| 0 | Service | Operation |
| 1 | Source word address | Source length |
| 2 | Destination word address | Destination capacity |
| 3 | Flags | Request identifier |
| 4 | Status | Result length |
| 5 | Parameters | Parameters |

The descriptor layout is not frozen. Extended-address machines may require
a different transport descriptor. Specify length units and a canonical
payload encoding before implementation: opaque native 36-bit words and
8-bit octet streams are distinct types, with exact partial-word length and
padding rules. Do not truncate arbitrary binary or sixbit/word data.
For cryptographic files, define the exact byte serialization to encrypt or
sign; a host must not infer the meaning of padding. Host conversion should
avoid unnecessary guest copies.

Use a minimal discovery/capability query and request/completion mechanism.
OPEN/CLOSE/CANCEL are candidates where needed for persistent service state
or cancellation; do not require session machinery for stateless calls.
Operation and service numbers remain to be assigned. Request identity must
prevent a stale completion from being mistaken for a later request. A peer
can signal completion only after publishing output and final status; the
transport checks the active request before waking its owner.

## 8. Trust, ownership and failure handling

The emulator host, the external transport and processors that see plaintext
are within the relevant trust boundary. Host-side encryption does not defend
against a compromised emulator host or another privileged component with
unrestricted guest memory access. Restrict host endpoints to trusted local
or otherwise protected connections; never expose raw legacy SLAVE memory access
on an untrusted network. Binding, authentication and isolation requirements
must be explicit for remote processors. The raw existing device is trusted
operator/debug infrastructure, not an untrusted production service endpoint.

The target transport grants only the authorized physical memory regions for
one live request (descriptor/input read access, bounded output write access).
Enforce grants in the emulator/controller, independently for each instance.
Keep guest extents pinned while accessible. Validate ownership, bounds and
access direction, including the descriptor itself; use authoritative MM records.
Disallow overlapping writable grants unless explicitly synchronized. A
bounded per-instance staging window is an alternative if safe direct transfer
cannot be provided by a backend; compare live RAM and copying costs first.

On completion, abort, timeout, reset, owner exit or disconnect, revoke the
peer's access and establish that no writes remain possible before unpinning,
reusing or publishing the destination. Never free an extent merely because
a timeout expired. Ignore stale/duplicate completions, and use the existing
scheduler/event lifetime rules. Faults in one instance must not reset or
corrupt another. Failed or unauthenticated decryption must not expose an
accepted plaintext result. Keys should remain on the host as opaque references
where possible, with host authorization bound to a trusted caller/session;
a caller-provided identity alone is not authorization. Clear sensitive
transient buffers as appropriate to the selected ownership contract.

## 9. External services

No service is mandatory for normal boot or kernel execution. The initial
scope is CRYPTO; other rows are possible applications of the same interface,
not an implementation backlog or release commitment.

| Service | Potential function / host implementation |
| --- | --- |
| CRYPTO | Authenticated encryption, hashing/MAC, signatures, key handling, CSPRNG; OpenSSL EVP/libcrypto, GnuPG/GPGME, host credential/KDF facilities |
| NET | TCP/IP, DNS, socket-like operations and TLS; minimize native network stack requirements |
| CODEC | General-purpose compression/decompression, e.g. Zstandard, LZ4, LZMA, DEFLATE |
| GRAPH | Type 340 vector/display-list generation, geometry, clipping, bitmap conversion |
| MATH | Batched high-precision and scientific arithmetic, GMP/MPFR, BLAS/LAPACK, FFTW |
| STORAGE | Optional bulk integrity, archive and backup operations; not a replacement for existing storage ownership |
| PRINT / MEDIA | Document conversion, printing, image/audio processing |
| AI | Optional host inference service, subject to resource and trust policy |

Keep native D6 boot/EXEC decompression and ordinary filesystem/swap paths
independent of CODEC. Do not make network or crypto services mandatory for
normal local boot/login. Host-side disk encryption, encrypted backups and
SSH/TLS front ends can protect external boundaries without using AUXCPU at
all. Choose the simplest mechanism for the actual protection goal. Prefer
maintained library APIs (EVP, GPGME) over implementing primitives or invoking
shell commands on untrusted input. GnuPG is for OpenPGP, not a generic TLS
or raw AEAD substitute. Cryptographic operations and formats must remain
compatible with host-supported standards and must fail closed.

## 10. Implementation and qualification boundaries

First complete and rename the generic SIMS SLAVE transport to AUXCPU, with
a safe request lifecycle, block access and at least two independent instances.
Share this implementation across PDP-6, KA10 and KI10, accounting for the
existing KA10 AUXCPU behavior. Implement the compatible AAP backend using
NETMEM code. Then integrate the optional DAIMOS transport and the first
external CRYPTO service. KL10/KS10 backends and additional service types are
separate work. This ordering is a design recommendation, not a commitment to change
current DAIMOS release priorities.

DAIMOS tests belong in daimos-testkit. Qualification should demonstrate:

- Unselected/absent AUXCPU: unchanged normal boot and mandatory 32K kernel
  profile; measure fixed KCORE, selected MRES and actual live RAM separately.
- Two independent instances: simultaneous requests, completion on a shared
  PI channel, separate reset/disconnect, no cross-instance memory access.
- Correct 36-bit data, exact binary length, bounds, malformed packets,
  overflow, unavailable peer, delayed/duplicate completion and owner exit.
- No indefinite blocking of CPU execution or guest busy-waiting; no DMA into
  reclaimed or relocated memory after cancellation/reset.
- Host/guest known-answer and round-trip crypto tests, corrupted ciphertext
  rejection, unauthorized service/key rejection and no native fallback.
- Source-matched measurements of throughput, guest instruction/CPU cost,
  interrupt latency and RAM under normal and contended loads.

No throughput, resident size or security qualification is claimed yet.
Open decisions are the complete guest device map, final register and wire
contracts, grant representation, cancellation fencing, Policy integration,
and the precise existing dispatch entry points. The existing source and
historical references are starting points, not proof of those decisions.
