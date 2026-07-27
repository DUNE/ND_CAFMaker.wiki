# Going Upstream from a CAF

A CAF is a *summary* of a detector readout, not a complete record of everything the simulation and reconstruction produced. 
Many analyses never need anything else.
But some questions cannot be answered from a CAF alone, because the information they need was deliberately left out to keep CAFs small and fast to iterate on.
This page helps you recognize those cases and know which upstream file to open instead.

For what a CAF *is* and why the format exists, see the [`duneanaobj` README background section](https://github.com/DUNE/duneanaobj#background).
For a stage-by-stage description of the files named below, see [CAF Production Inputs and Outputs](CAF-Production-Inputs-and-Outputs).

## What a CAF deliberately leaves out

A `caf::StandardRecord` stores higher-level reconstructed objects (tracks, showers, reconstructed interactions) and a summary of truth information.
By design it does not store:

```text
raw or simulated detector signals   charge, hits, waveforms, low-level timing
most GEANT4 secondaries             only particles needed by reco truth links are kept
reconstruction internals            native reco objects/quantities not copied into the CAF
```

If your study needs one of these, the CAF is the wrong file to start from.

## Studies that require going upstream

The starting points below are illustrative. Confirm the specific examples against your subgroup's workflow before relying on them.

| If you want to… | It is not in the CAF because… | Start from |
|---|---|---|
| study detector response — charge, hits, waveforms, noise, dead channels | the CAF stores reconstructed objects, not raw or simulated signals | detector simulation / native reco output |
| trace arbitrary GEANT4 secondaries, full trajectories, or energy deposits | the CAF materializes only the secondaries its reco truth links require | edep-sim output |
| re-run or retune reconstruction, or read native reco quantities not copied into the CAF | the CAF is downstream of reco and does not preserve reco inputs | native reco files (ND-LAr HDF5, TMS ROOT, Pandora LArRecoND) |
| inspect how a spill/readout window was assembled, or low-level timing within it | the spill is built upstream in simulation; the CAF keeps only summary timing (per-detector readout-start times, beam-spill info), not the internal time structure | spill-built edep-sim output (`EDEPSIM_SPILLS`) |

## Common pitfalls

- Assuming a missing quantity is a CAF bug when it was never meant to be stored. Check this page first.
- Reaching for the CAF for detector-response or calibration studies. Those live at the sim/reco level.
- Expecting every true particle to be in `rec.mc`. Only secondaries needed by reco truth links are kept; see [Truth Matching Cheat Sheet](Truth-Matching-Cheat-Sheet).
- Reaching into the raw GENIE record for truth. `rec.mc` is the summary intended for analysis; the full GENIE record is kept in the `genieEvt` tree for use by `nusystematics` when computing syst weights, but reading it requires the GENIE libraries and the index-matching is easy to get wrong. It is not worth the complexity unless you have a specific need — if you think you do, reach out to the maintainers.
