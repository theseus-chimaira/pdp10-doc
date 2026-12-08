# GCC PDP-6 unsigned range sequence requests and prices v312

Bind all 196 v301 direct range printer groups (ten MD codes
20..29, both integer ABIs) to their original guest sources by
regenerating the exact v301 oracle from the printer sequences.
Reassemble each sequence separately and independently resolve its
DOBJ words and literal pools. Check every instruction encoding
against the emitted mnemonic, register, literal or branch target.

All 2180 original boundary vectors pass. A read-only pulse
observer verifies the complete ordered request and IT0 interval
stream, final PC and all 16 ACs; the probe verifies unchanged
code, literal pool and source memory. 15454 ordered requests and
6160 intervals agree with the independent direct-instruction
timing equations, including carry and bank occupancy. Two private
noninterleaved 16K core modules, fast ACs, initially idle banks;
the source memory address 040000 is in the second module.
Stop at the first IT0 outside the sequence, before its fetch.
The modeled sequence totals range from 9145 to 27471 ticks
(161 distinct totals). No hardware-calibrated latency claim.

Repeat exactly reproduces the complete result stream. Five
negative controls reject omitted, duplicate, reordered, changed
interval and changed register records. No new target errors.
The first audit used a wrong indirect/index bit mask; the next
successful run exposed a C macro redefinition warning, corrected
before final validation. Removed four obsolete entries, 403 files.
Two manual tests registered; 36 existing ownership issues remain.

Manifest PDP6-GCC-RANGE-SEQUENCE-20261208-V312.json.
SHA256 fb842f5a89d4b9429d7a0db05e0cecad658e4d6ff9cfd8532db8b63f7c5946ec.
This closes the bounded direct range sequence request/price join,
not arbitrary indexed/indirect, producer, allocation, branch
placement or bank-state contexts. Next resume the incomplete
original v300 coverage queue with the repaired compiler.
Full G4 caller rebuild remains open (historical headers absent
from private prefix). No compiler change, installation, commit
or KA10 work. source_complete=false, deployment_ready=false.
