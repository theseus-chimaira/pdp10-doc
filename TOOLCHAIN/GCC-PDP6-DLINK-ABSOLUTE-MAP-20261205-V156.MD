# GCC PDP-6 G3c3c1: absolute address import maps (v156)

## Correctness

Host DLINK -A remains an address-only import map, limited to 18-bit
values. The previous fscanf loop could silently stop on malformed
input and accept the valid prefix of a map. Numeric prefix conversion
also accepted trailing garbage and signed tokens.

The repaired parser consumes complete whitespace-delimited symbol
and unsigned octal address tokens, accepts names of 1 through 63
printable ASCII nonspace characters, and accumulates the address
with an explicit 18-bit limit. Invalid, missing, overlong or
non-ASCII tokens and input errors reject the entire link. Leading
zeroes, whitespace separators (including line breaks), an empty map,
and a final token without a newline remain valid. Duplicate symbols
remain rejected by the existing definition resolver. No 36-bit
absolute-map extension is introduced; DOBJ3 remains the full-width
constant transport. The host defined-symbol map may still contain
wide constants and is not universally an address-only import map.

## Qualification

- 240 valid-map configurations across RH18, LH18, paired halves
  and WORD36, five address values, three bases and four whitespace
  layouts. All original valid images and symbol maps agree.
- 20 exact MRES package cases, all PASS.
- 17 malformed controls, including oversized values and names,
  incomplete records, embedded NUL, non-ASCII, signed and invalid
  octal tokens, duplicate definitions. 12 old incorrect acceptances
  reproduced; all candidate cases reject without image or map.
- Empty and multiple maps, maximum name length and EOF controls PASS.
- Replayed v155 fold, v154 WORD36, v149 LH18, DOBJ1/2/3, DAS WORD36,
  standalone fold contract, v1141 local identity, relocated driver
  and integration suites PASS. Existing XIP v218 contract PASS.
- Both architecture archive suites: 80 positive cells and 40 negative
  links PASS. 1398 previous linked images, 72 GCC objects, and all
  20 archive hashes unchanged. Two byte-identical source-bound rebases.
- Native DLINK executable rebuilt byte-identically to v155; no
  native changes. DAS size optimization remains deferred.

## Scope

G3c3c1 closed in the bounded absolute-map scope. Optional output
modes (PURE, XIP, real-time, compressible mutable) and UUO relaxation
still require complete producer/consumer review. The existing XIP
contract is replayed, not a complete cross-product qualification.
G4-G7 open. No production installation or commit.
source_complete=false, deployment_ready=false.

Evidence: HOME/tmp/gcc-task-g3-absmap-v156.dJs0pscj.
Ledger: PDP6-GCC-DLINK-ABSOLUTE-MAP-REBASE-20261205-V156.json.
SHA256: 0f17219939340f3e6a4de4f687c7c3629cb21099d81fc48ed82c870cf930d7ca.
