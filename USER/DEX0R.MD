# Canonical DXR executable image

Status: current native format, 2026-12-12. DAIMOS accepts a single three-word DXR header. The earlier two-word and tagged third-word headers are not supported.

## Word stream

All quantities are native 36-bit words unless explicitly stated otherwise.

```text
WORD 0: SIXBIT("DXR"),,ENTRY_OFFSET
WORD 1: IMAGE_WORDS,,FLAGS|BSS_WORDS
WORD 2: TEXT_WORDS,,STACK_WORDS
WORD 3 onward: image payload
THEN: ADDR18 relocation bitmap
```

The magic is the left half of word 0 (0447062 octal). Entry is an offset in the image. TEXT is the length of the initial executable prefix, not a separate stored segment. STACK is the runtime reservation, excluding startup vectors and strings. Word 1 right-half masks are:

```text
BSS_MASK     = 077777
COMPRESSED   = 0100000
PURE         = 0200000
RT_REQUIRED  = 0400000
```

The bitmap contains ceil(IMAGE_WORDS/36) words. Its most significant bit names the first image word, and bits proceed in image order. Unused trailing bits are zero. Only right-half address relocation is supported. There is no version tag, section table, symbol table, relocation-count word or dynamic linker.

For plain DXR the payload contains exactly IMAGE_WORDS words. For compressed DXR the explicit COMPRESSED flag selects D6LZ36, with decoded length IMAGE_WORDS. Payload length is derived from file length minus the fixed three-word header and bitmap. Compression preserves both halves of word 2 and the other flags; the decoder uses produced output as history, not a separate dictionary allocation.

## Admission and allocation

Resident loader limits (octal except where stated):

```text
1 <= IMAGE_WORDS <= 0300000
0 <= BSS_WORDS <= 077777
0 <= TEXT_WORDS <= IMAGE_WORDS
1 <= STACK_WORDS <= 02000 (1024 decimal)
USER_ORIGIN = 020
APR allocation granularity = 02000 words
```

RUN and EXEC validate the startup records before allocation. Let A be the actual startup metadata, pointers, terminator (if any), and counted strings; S is STACK_WORDS. The combined reservation is R = 2*ceil((A+S)/2). VM allocation rounds USER_ORIGIN + IMAGE_WORDS + BSS_WORDS + R up to an APR boundary. The startup area begins at the initial VM end minus R; AC17 initially names its last occupied startup word. The immutable initial BRK floor and R/2 share the left half of the existing BRK word, and the right half holds the current exact BRK. No extra persistent process word is allocated. BRK growth does not move startup data or the stack boundary.

Host DLINK defaults to 1024 runtime words, accepts an explicit decimal `--stack-words N`, and optionally derives a conservative bound from the final linked instructions with `--stack-auto` at base 020. See TOOLCHAIN/P10STACK-POLICY-20261212-V2.MD. Native DLINK accepts `-S WORDS` (decimal) and defaults to 1024; it does not contain the host analyser. Both write the same DXR format.

## PURE and RT_REQUIRED

PURE is a one-bit executable backing contract, independent of compression and real-time admission. `dlink --pure` checks for definite TEXT writes. On swap, clean complete 0200-word sectors covered by the PURE text prefix can be reconstructed from the pinned executable; writable suffix state is restored from backstore. Non-PURE images use ordinary whole-image swap. Compression uses the same canonical TEXT metadata.

RT_REQUIRED is privileged. RUN/EXEC reserves the system-wide real-time owner slot before making an image runnable; failed loads release newly reserved ownership. A committed EXEC without the flag releases the prior ownership. `dlink --rt-required` sets this flag in the executable, independent of filesystem metadata.

The restricted raw MEMFS XIP profile is a distinct certified execution mechanism, not an earlier DXR format. It permits no stack or startup arguments and is not eligible for automatic DXR sizing.

## Startup ABI

```text
AC1 = ARGC
AC2 = ARGV pointer, or zero when absent
AC3 = ENVP pointer, or zero when absent
PC  = USER_ORIGIN + ENTRY_OFFSET
AC17 = pushdown pointer after actual startup data
```

The startup region contains a metadata word ARGC,,ENVC, followed by the ARGC argument pointers and ENVC environment pointers, an environment null terminator when ENVC is nonzero, and the counted SIXBIT records. Each record contains the character count followed by ceil(count/6) packed words. ARGC is authoritative; argv is not null-terminated. Current limits are 24 arguments (including argv[0]), 16 environment records, and 102 characters per path/argument/environment record. The runtime stack is additional to these records. The next PUSH uses the following word.

The authoritative implementation is system/kernel/proc/exec.h, exec_load.s, proc_run.s, exec_lowmem_pdp6.s, vm_pdp6.s and syscall.h. The canonical format applies to INIT, LOGIN, DSH and ordinary native DXR executables. DXRINFO inspects the three header words; full image validation is a separate operation.
