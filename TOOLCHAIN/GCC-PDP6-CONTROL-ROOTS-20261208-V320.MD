# GCC PDP-6 control-flow coverage v320

Continue original v300 dynamic coverage on frozen v301.
Exercise 26 roots: 145/146/375/377-385/388/389/392-396/
398-403/409. Four base/PDP-6 native71/raw72 profiles,
186 recognized and constrained printer cases per profile.
All 744 regular cases produce their expected instruction count
in the supplied final long-layout branch context. Supply the
layout-selected length in a temporary insn_lengths table and
restore it after printing; this qualifies the printer, not
branch shortening. Default length is a conservative maximum.
Cover signed comparisons, finite SF and canonical DF zero
comparisons, test/mask operations, increment/decrement
branches and moves, direct/indirect calls including the sibling
flag, and POPJ. Test independent branch outcomes, unchanged
non-clobbered ACs and memory, return value and SP restoration.
372 positive and 52 intended negative guest groups pass both
models: 848 successful runs, 6664 positive vector/model checks.

Code390 TLZN has two independently isolated printer defects.
Across both ABIs and base/PDP-6 profiles, use three nonzero
left-half masks and both final lengths. All twelve long cells
reproduce the pdp10_print_operand ICE: JRST %2 prints a raw
CODE_LABEL rather than a label operand modifier. All twelve
short cells emit the full signed 36-bit left-half mask, not
the required right-justified 18-bit immediate. DAS assembles
each, but the verified DOBJ word has Y=0 instead of the
requested mask. No guest result is claimed for these short
encoding checks. Natural reachability remains open.
The isolated report binds all sources/logs/objects.

Correct test construction: invoke real RTL constructors
rather than inaccessible macros, allocate scratch AC after
reload, represent the constant indirect call with a nested MEM,
and use the correct final length instead of the maximum.
The intermediate zero-compare failures disappear with the
valid final length; do not classify them as target defects.
The isolated short mask check accounts for signed literal
printing. Remove 7276 superseded temporary files. Two manual
tests registered. No target repair, installation or commit.
Manifest PDP6-GCC-CONTROL-ROOTS-20261208-V320.json.
SHA256 f62a151c1d860255bfd2c7b823bf002ac95fad33a45c0bc4a5896b267d170f3b.
