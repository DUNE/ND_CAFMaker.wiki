# CAF Production Inputs and Outputs

This page maps the files that commonly appear before and after ND_CAFMaker. It is meant to answer:

- What does each stage produce?
- Which files does ND_CAFMaker read?
- Which output should I inspect for a given question?
- Why do the IDs and interaction groupings not always line up one-to-one?

For the structure inside the final CAF, see [How CAFs Are Organized](How-CAFs-Are-Organized). For first ROOT commands, see [CAF Quick Start](CAF-Quick-Start).

## Why the CAF combines these

A central reason the CAF exists is to bring these disparate inputs together into something easier to analyze.
The ND currently runs several independent reconstruction chains: SPINE/DLP and Pandora both reconstruct ND-LAr; then ND-LAr/2x2 is matched to TMS/MINERvA, reconstructed independently; and SAND has its own reconstruction as well.
Each has its own format and conventions.
The CAF gathers these, together with generator and detector-simulation truth, into one consistent record per readout and cross-links them — for example, matching ND-LAr and TMS tracks — so you can start from a single documented object instead of stitching the upstream formats together by hand.
The degree of parallelism is expected to lessen as production moves to the Phlex framework, but the consolidation role remains.

## One-line summary

```text
GENIE GHEP
  generator-level neutrino interactions

edep-sim / spill-built EDEPSIM
  detector-simulation truth, particles, trajectories, energy deposits, spill/readout timing

detector reconstruction outputs
  ND-LAr, TMS, SAND, MINERvA, Pandora, etc. reconstructed objects

ND_CAFMaker
  combines truth + detector reco + cross-detector matching into CAF StandardRecord entries

CAF / flat CAF
  analysis-facing ROOT output
```

The most common confusion is that these files are not all organized around the same object. GENIE is interaction-centered, spill-built detector simulation and CAFs are spill/readout-window-centered, and each reconstruction package may define its own reconstructed interaction grouping.

## Example CAFMaker FHiCL inputs

A typical ND_CAFMaker FHiCL points to files like:

```text
GHEPFiles:        GENIE truth files
EdepsimFile:      edep-sim / spill-built detector simulation truth file
NDLArRecoFile:    ND-LAr ML reco output, often HDF5
TMSRecoFile:      TMS reconstruction output ROOT file
SANDRecoFile:     SAND reconstruction output ROOT file, if used
MINERVARecoFile:  MINERvA reconstruction output ROOT file, if used
PandoraLArRecoNDFile:
                  Pandora LArRecoND output ROOT file, if used
OutputFile:       structured CAF output ROOT filename
MakeFlatCAF:      whether to also write a flat CAF, true by default
```

The repository's `cfg/ndcafmakerjob.fcl` is a useful concrete example for MicroProd-style inputs.

## How CAFMaker decides what one CAF entry is

ND_CAFMaker does not simply loop over GENIE events. For modern ND reco inputs, it asks each configured detector reconstruction filler for a list of triggers. Then it groups triggers from different detector inputs when their trigger type and time are compatible.

The relevant configuration includes:

```text
TriggerType          select a detector-specific trigger type, or all triggers with -1
LoadBeamOnly         restrict to beam-like triggers when supported
TriggerMatchDeltaT   maximum time difference, in ns, for grouping triggers
FirstEvt             first grouped CAF entry to process
NumEvts              number of grouped CAF entries to process
```

Each grouped trigger becomes one CAF `StandardRecord` entry. Detector-specific branch fillers fill their own parts of that record, and matching fillers run afterward to connect detector-specific objects.

So the CAF entry grouping is driven by reconstruction triggers/spill timing, not by GENIE interaction number. This is why one CAF entry can contain multiple truth interactions and multiple detector-specific reconstructed interactions.

## GENIE GHEP files

GENIE files contain generator-level neutrino interaction records. In ND_CAFMaker they are supplied through:

```text
GHEPFiles
```

In the CAF, GENIE information contributes to:

```text
rec.mc.nu
genieEvt, if GENIE storage is enabled
```

Important points:

- GENIE records describe true neutrino interactions, not reconstructed detector objects.
- A CAF entry can contain multiple true interactions contributing to the same spill/readout window.
- ND_CAFMaker indexes GENIE events by run and event number so it can find the generator record corresponding to a truth interaction.
- The `genieEvt` tree, when written, stores copies of the GENIE records used by the CAF.

Use GENIE/GHEP when you need generator-level quantities that are not fully represented in the CAF, or when debugging the generator-level origin of `rec.mc.nu` entries.

## edep-sim and spill-built EDEPSIM files

The edep-sim input is supplied through:

```text
EdepsimFile
```

In modern production this may be a spill-built file, commonly visible in paths containing names like:

```text
run-spill-build
EDEPSIM_SPILLS
```

This file provides detector-simulation truth: true particles, trajectories, vertices, deposited energy, and the timing/grouping needed to build spill/readout-window records.

ND_CAFMaker uses this input for truth matching and for filling truth details in `rec.mc`. It also uses it to connect truth IDs from reconstruction outputs back to `caf::SRTrueInteraction` and `caf::SRTrueParticle` objects.

Important points:

- The edep-sim/spill-built file is closer to detector truth than GENIE is.
- It knows about GEANT4-level particles that GENIE alone does not describe.
- It is often needed to make truth links in the CAF robust.
- Some time information changes during spill building, so GENIE interaction time and spill/readout timing should not be treated as the same thing.

Use edep-sim/spill-built files when you need lower-level detector-simulation truth, energy deposits, trajectories, or to debug truth matching before CAFMaker has summarized it.

## ND-LAr ML reco files

ND-LAr ML reconstruction output is supplied through:

```text
NDLArRecoFile
```

In current examples this is often an HDF5 file from a SPINE/DLP-style reconstruction chain, with production paths containing names like:

```text
run-mlreco
MLRECO_SPINE
```

ND_CAFMaker reads reconstructed ND-LAr interactions, particles, tracks, showers, flashes, and pass-through truth-match information from this file.

In the CAF, this mainly fills:

```text
rec.nd.lar.dlp
rec.nd.lar.ndlp
rec.common.ixn.dlp
rec.nd.lar.flashes
```

Important points:

- ND-LAr reconstructed interactions are reconstruction clusters/groups, not necessarily true neutrino interactions.
- The ND-LAr interaction index is local to the ND-LAr reco collection.
- Tracks and showers live inside those reconstructed interactions.
- Truth links point from reconstructed objects back toward `rec.mc` when matching information is available.

Use the ND-LAr reco file when you need the reconstruction package's native output or need to debug what CAFMaker copied into `rec.nd.lar`.

## Pandora LArRecoND files

Pandora LArRecoND output is supplied through:

```text
PandoraLArRecoNDFile
```

When configured, ND_CAFMaker fills Pandora-specific ND-LAr reconstructed information, including:

```text
rec.nd.lar.pandora
rec.nd.lar.npandora
rec.common.ixn.pandora
```

Important points:

- Pandora and DLP/SPINE-style ND-LAr outputs are separate reconstruction pathways.
- Their reconstructed interaction indices are not interchangeable.
- Analyses should be explicit about which ND-LAr reco stack they are using.

Use the Pandora input when studying Pandora reconstruction specifically or comparing it with the DLP/SPINE-style output.

## TMS reco files

TMS reconstruction output is supplied through:

```text
TMSRecoFile
```

In current examples this is a ROOT file from TMS reconstruction, with production paths containing names like:

```text
run-tms-reco
TMSRECO
```

ND_CAFMaker reads several TMS trees, including:

```text
Reco_Tree       reconstructed TMS tracks/time-slice entries
Line_Candidates line candidate information
Truth_Info      reco-to-truth matching information
Truth_Spill     spill-level truth particle and vertex information
```

In the CAF, this mainly fills:

```text
rec.nd.tms.ixn
rec.nd.tms.nixn
rec.nd.tms.ixn[i].tracks
```

Important points:

- TMS reconstructed interactions are organized around TMS time slices.
- `rec.nd.tms.ixn[i]` is not expected to match `rec.nd.lar.dlp[i]` or `rec.nd.lar.pandora[i]`.
- TMS truth information may need both `Truth_Info` and `Truth_Spill`: one connects reco tracks to truth particles, while the other provides the spill-level truth particle/vertex table.

Use the TMS reco file when you need native TMS quantities or need to debug how TMS tracks and truth links entered the CAF.

## Cross-detector matching

Some matching is done inside ND_CAFMaker after the detector-specific reco branches are filled.

For example, when an ND-LAr input and a TMS input are both present, ND_CAFMaker can run ND-LAr/TMS matching and fill:

```text
rec.nd.trkmatch.extrap
rec.nd.trkmatch.nextrap
```

Those match records contain IDs pointing back to detector-specific objects:

```text
rec.nd.trkmatch.extrap[k].larid
rec.nd.trkmatch.extrap[k].tmsid
```

This is the explicit bridge between ND-LAr tracks and TMS tracks. Before this stage, the detector-specific reconstructed interaction indices live in different namespaces.

## CAFMaker output files

The main configured output is:

```text
OutputFile
```

This is the structured CAF. It contains ROOT trees such as:

```text
cafTree
globalTree
mvaTree
meta
genieEvt, if GENIE records are stored
```

`cafTree` stores `caf::StandardRecord` entries. Each entry is one CAF spill/readout-window record.

If `MakeFlatCAF` is true, ND_CAFMaker also writes a flat CAF with a filename derived from the structured output:

```text
example-CAF.root
example-CAF.flat.root
```

The flat CAF contains flattened branches for easier ROOT inspection, such as:

```text
rec.nd.lar.dlp..length
rec.nd.tms.ixn..length
rec.nd.trkmatch.extrap..length
```

Use the structured CAF when you are writing code against `caf::StandardRecord`. Use the flat CAF for fast browsing, simple `TTree::Draw` plots, and quick validation.

## Which file should I look at?

```text
Question                                      Start here
--------                                      ----------
What is in the final analysis record?         CAF / flat CAF
How many CAF entries/spills are there?        cafTree
How many true interactions are in a spill?    rec.mc.nu
How many ND-LAr reco interactions?            rec.nd.lar.dlp or rec.nd.lar.pandora
How many TMS time-slice interactions?         rec.nd.tms.ixn
Which LAr and TMS tracks were matched?        rec.nd.trkmatch.extrap
Why is a truth particle missing/wrong?        CAF truth links, then TMS Truth_Spill / edep-sim
What did GENIE generate?                      GHEP / genieEvt
What did detector simulation produce?         edep-sim / EDEPSIM_SPILLS
What did a reco package originally output?    Native detector reco file
```

## Common ID and grouping pitfalls

- A GENIE interaction, an edep-sim event, an ND-LAr reconstructed interaction, a TMS time slice, and a CAF entry are not the same object.
- A CAF entry is one spill/readout-window `StandardRecord`, not one generator interaction.
- ND-LAr reconstructed interaction indices and TMS reconstructed interaction indices are separate local indices.
- Cross-detector associations live in `rec.nd.trkmatch`, not in shared interaction indices.
- Truth links often use a mixture of interaction IDs, GEANT4 track IDs, and CAF vector indices. Check the relevant object type before assuming what an integer means.
