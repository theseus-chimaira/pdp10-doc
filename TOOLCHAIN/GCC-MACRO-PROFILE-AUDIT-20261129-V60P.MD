# Generic PDP-10 macro profile admission

Testkit `1408afe7`; installed GCC v60o unchanged.

The fixture pdp10_no_pdp6_macro.c requires __PDP10_PDP10__ and
forbids __PDP10_166__. Both conditions describe -march=pdp10, not
native CPU selection. Eight native PDP-6/KA10 GCC cells had been
incorrectly registered as pending, while KI10/KS10 native cells
were already no_test. Correct the remaining native GCC admissions
and extend the host registration assertion to all four native CPUs.
Retain all 12 applicable GCC generic-PDP-10 cells and all existing
KCC registrations. These are eight inapplicable historical cells,
not eight compiler repairs or new PASS results.

Actual generic GCC replay: 12/12 PASS. The host declarative-oracle
audit initially failed because KCC v62a and v62j added seven required
helper symbols without updating the total. Counted the explicit
source assertions (16 forms, 4 original helper symbols, 4 v62a,
3 v62j and 2 macro assertions) and updated the exact expected total.
Host audit PASS: 465 directives, 29 arguments, runner mutations.
Evidence: $HOME/tmp/gcc-smallest-first-v60g.0NFRhx4h,
macro-profile-v60p and macro-audit-v60p.log. Historical results retained.
