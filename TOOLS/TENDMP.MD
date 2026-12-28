# tendmp

The daimos-tools host build installs the upstream DECtape utility tendmp.
It is separately GPL-licensed; provenance is recorded in its source directory.

    tendmp -t 400176.tu56
    tendmp -x 400176.tu56

Extract into an empty directory. Default output is the five-byte AA word
format accepted by SIMH `load -c -s`. The museum tape 400176.tu56 is available
at ftp://ftp.sdf.org/pub/icm/dectapes/pdp10/400176.tu56.

Regression: in daimos-testkit run `make test-tendmp TENDMP_TAPE=/path/to/400176.tu56`.
The test checks the directory and byte-exact DBKAC.SAV extraction.
