# ND_CAFMaker Wiki

Documentation for getting started with DUNE ND Common Analysis Format (CAF) files produced by ND_CAFMaker.

## Start here

1. [CAF Quick Start](CAF-Quick-Start): open a CAF, inspect branches, count entries, and make first plots.
2. [`caf::StandardRecord` Doxygen](https://dune.github.io/duneanaobj/classcaf_1_1StandardRecord.html): authoritative C++ reference for the CAF object model.
3. [How CAFs Are Organized](How-CAFs-Are-Organized): one CAF entry per spill, detector-specific reconstructed interactions, and ND-LAr/TMS track matching.

## Reference pages

- [CAF Glossary](CAF-Glossary): short definitions for common CAF, truth, reconstruction, and indexing terms.
- [CAF Production Inputs and Outputs](CAF-Production-Inputs-and-Outputs): what GENIE, edep-sim, detector reco, CAFMaker, and CAF files contain.
- [Truth Matching Cheat Sheet](Truth-Matching-Cheat-Sheet): how reco objects point to CAF truth interactions and particles.

## Common questions

- If you have a CAF file and want to make a first plot, start with [CAF Quick Start](CAF-Quick-Start).
- If you are confused about why one CAF entry is not one neutrino interaction, read [How CAFs Are Organized](How-CAFs-Are-Organized).
- If you are trying to understand an index, ID, or abbreviation, check [CAF Glossary](CAF-Glossary).
- If a reco-to-truth link looks confusing, use [Truth Matching Cheat Sheet](Truth-Matching-Cheat-Sheet).
