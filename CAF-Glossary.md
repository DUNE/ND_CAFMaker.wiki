# CAF Glossary

Short definitions for terms that come up in ND_CAFMaker and CAF analysis. This is intentionally practical rather than exhaustive.

For a structural overview, see [How CAFs Are Organized](How-CAFs-Are-Organized). For file-stage context, see [CAF Production Inputs and Outputs](CAF-Production-Inputs-and-Outputs).

## `..length`

In a flat CAF branch name, `..length` is the generated branch that stores the size of a vector for each CAF entry.

Examples:

```text
rec.nd.lar.dlp..length
rec.nd.tms.ixn..length
rec.nd.trkmatch.extrap..length
```

These are often the easiest branches to plot first because they count objects per CAF entry/spill.

## `ancestor_id`

A `caf::TrueParticleID` stored on an `SRTrueParticle`. It points to the primary true particle from which this true particle descends, when that relationship is relevant and available.

Do not confuse this with the GEANT4 parent track ID. `ancestor_id` is a CAF reference: it identifies a particle by truth-interaction index, particle collection type, and particle index.

## CAF

Common Analysis Format. In ND_CAFMaker, the CAF is the ROOT output intended for analysis. The main tree is usually `cafTree`.

ND_CAFMaker can write:

```text
*.CAF.root       structured CAF
*.CAF.flat.root  flat CAF
```

## CAF entry

One entry in `cafTree`. For modern ND CAFs, this is one `caf::StandardRecord` corresponding to a spill/readout window or grouped reconstruction trigger, not one neutrino interaction.

## `caf::StandardRecord`

The top-level C++ object stored in the structured CAF. Its major branches include:

```text
rec.meta
rec.beam
rec.mc
rec.common
rec.nd
rec.fd
```

The full C++ reference is the [`caf::StandardRecord` Doxygen page](https://dune.github.io/duneanaobj/classcaf_1_1StandardRecord.html).

## DLP / SPINE

The DLP/SPINE-style ND-LAr machine-learning reconstruction path. In the CAF, this output usually appears under:

```text
rec.nd.lar.dlp
rec.nd.lar.ndlp
rec.common.ixn.dlp
```

## edep-sim / EDEPSIM

Detector simulation output. It contains GEANT4-level detector truth such as trajectories, particles, vertices, and energy deposits. In spill-built production it may appear in files or paths named `EDEPSIM_SPILLS`.

ND_CAFMaker uses edep-sim information for truth matching and for filling truth details not available from GENIE alone.

## `genieEvt`

An output tree in the CAF file when GENIE records are stored. It contains copies of the GENIE records used by the CAF.

Analysis usually starts from `cafTree`; `genieEvt` is useful when you need generator-level details not already exposed through `rec.mc`.

## `genieIdx`

A field on `SRTrueInteraction` giving the index of the corresponding interaction in the GENIE tree. For ND files, also check the true interaction `id` to understand which run/category the interaction came from.

## GEANT4 track ID / `G4ID`

`G4ID` is the GEANT4 track ID stored on `SRTrueParticle`. It identifies a simulated particle within the detector-simulation truth record.

It is not the same thing as a CAF vector index. To navigate CAF truth collections, use `TrueParticleID` fields such as `ixn`, `type`, and `part`.

## GENIE / GHEP

GENIE is the neutrino event generator. GHEP files store GENIE event records.

GENIE records are interaction-centered. They are not organized around detector spills, reconstructed interactions, or CAF entries.

## interaction

A heavily overloaded word. Always check the context:

```text
true interaction      generator/simulation-level interaction in rec.mc.nu
ND-LAr interaction    reconstructed ND-LAr cluster/group in rec.nd.lar.*
TMS interaction       TMS reconstructed time-slice group in rec.nd.tms.ixn
CAF entry             spill/readout-window StandardRecord, not one interaction
```

When in doubt, avoid saying "interaction" alone. Say "true interaction", "ND-LAr reco interaction", or "TMS time-slice interaction".

## `ixn`

Usually short for "interaction", but it often means "index into an interaction collection."

Examples:

```text
rec.nd.tms.ixn[i]                 i-th TMS reconstructed interaction/time slice
rec.nd.trkmatch.extrap[k].tmsid.ixn
                                  TMS interaction index for a matched track
TrueParticleID.ixn                true interaction index inside rec.mc.nu
```

The meaning is local to the object. An ND-LAr `ixn`, a TMS `ixn`, and a truth `ixn` are different namespaces.

## `idx`

Usually an index into a collection inside an interaction.

Examples:

```text
larid.idx   track index inside the matched ND-LAr reconstructed interaction
tmsid.idx   track index inside the matched TMS reconstructed interaction
```

Use it together with the corresponding `ixn`; `idx` by itself is not globally meaningful.

## ND-LAr reconstructed interaction

A reconstructed interaction/group from an ND-LAr reconstruction stack. For DLP/SPINE-style output:

```text
rec.nd.lar.dlp[i]
```

For Pandora:

```text
rec.nd.lar.pandora[i]
```

These are reconstruction groupings, not guaranteed one-to-one with true interactions or TMS time slices.

## `nixn`, `ntracks`, `nshowers`, etc.

Count fields stored alongside vectors. For example:

```text
rec.nd.tms.nixn                 number of TMS reconstructed interactions
rec.nd.tms.ixn[i].ntracks       number of tracks in one TMS reconstructed interaction
rec.nd.lar.dlp[i].nshowers      number of showers in one ND-LAr DLP/SPINE-style interaction
```

In flat CAFs, vector sizes may also appear through generated `..length` branches. When both exist, they should usually describe the same collection size, but `..length` is generated by the flattening machinery while `nixn`, `ntracks`, etc. are fields in the CAF data model.

## Pandora

An ND-LAr reconstruction pathway. In the CAF, Pandora ND-LAr output appears separately from DLP/SPINE-style output:

```text
rec.nd.lar.pandora
rec.nd.lar.npandora
rec.common.ixn.pandora
```

## primary particle

In CAF truth, primary particles are stored in:

```text
rec.mc.nu[i].prim
```

These are primary final-state particles associated with a true interaction. The final-state lepton is conventionally first in the vector.

## pre-FSI particle / `prefsi`

Particles before final-state interactions, stored under:

```text
rec.mc.nu[i].prefsi
```

These are truth-level particles before intranuclear final-state interactions modify the outgoing particle content.

## reco interaction

A reconstruction-defined grouping of reconstructed objects. It is detector- and algorithm-specific.

Examples:

```text
rec.nd.lar.dlp[i]       ND-LAr DLP/SPINE-style reconstructed interaction
rec.nd.lar.pandora[i]   ND-LAr Pandora reconstructed interaction
rec.nd.tms.ixn[i]       TMS reconstructed time-slice interaction
```

Reco interactions are not the same as true interactions.

## `rec.mc`

The truth branch of the `StandardRecord`. The main truth interaction collection is:

```text
rec.mc.nu
rec.mc.nnu
```

Truth particles live inside each `SRTrueInteraction`, mainly in `prim`, `prefsi`, and `sec`.

## `rec.nd`

The Near Detector reconstruction branch of the `StandardRecord`. Detector-specific reco output and cross-detector associations live here:

```text
rec.nd.lar
rec.nd.tms
rec.nd.sand
rec.nd.gar
rec.nd.minerva
rec.nd.trkmatch
rec.nd.shwmatch
```

## secondary particle

In CAF truth, selected secondary particles are stored in:

```text
rec.mc.nu[i].sec
```

Not every possible GEANT4 secondary is necessarily stored. The CAF keeps secondaries that are needed by reco branches and truth navigation.

## spill

A beam spill/readout window. In modern ND CAFs, a CAF entry is organized around spill/readout timing rather than one true neutrino interaction.

One spill can contain multiple true interactions and multiple reconstructed detector objects.

## structured CAF

The CAF file that stores a `caf::StandardRecord` object directly in `cafTree`, usually named like:

```text
example-CAF.root
```

Use this when writing C++ analysis code against the `StandardRecord` data model.

## flat CAF

The flattened CAF file, usually named like:

```text
example-CAF.flat.root
```

It exposes many `StandardRecord` fields as regular ROOT branches. This is usually easier for quick `TTree::Draw`, `TBrowser`, and simple plotting.

## TMS reconstructed interaction

A TMS reconstructed interaction is a TMS time-slice grouping stored under:

```text
rec.nd.tms.ixn[i]
```

It contains TMS tracks:

```text
rec.nd.tms.ixn[i].tracks
```

TMS interaction indices are not expected to match ND-LAr interaction indices.

## track match

A cross-detector association between tracks. ND-LAr/TMS track matches are stored under:

```text
rec.nd.trkmatch.extrap
```

Each match stores IDs pointing back to the detector-specific tracks:

```text
larid.reco
larid.ixn
larid.idx
tmsid.ixn
tmsid.idx
```

This is the explicit connection between ND-LAr and TMS reconstructed tracks.

## trigger

A reconstruction input's notion of a readout/event candidate, with an event ID, trigger type, and trigger time. ND_CAFMaker asks detector branch fillers for trigger lists and groups compatible triggers into CAF entries.

Trigger grouping is part of why CAF entries are not GENIE events.

## true interaction

A generator/simulation-level interaction stored in:

```text
rec.mc.nu[i]
```

The object type is `caf::SRTrueInteraction`. It contains generator-level information, true vertex information, and true particle collections such as `prim`, `prefsi`, and `sec`.

## `Truth_Info`

A TMS reco input tree used for reco-to-truth matching information. In current TMS CAF filling, it helps connect reconstructed TMS tracks to truth particles.

Do not confuse it with CAF `rec.mc`; `Truth_Info` is an upstream TMS input tree, while `rec.mc` is the CAF truth branch.

## `TrueParticleID`

A CAF reference to a true particle. It contains:

```text
ixn    index of the true interaction inside rec.mc.nu
type   which particle collection to use: primary, pre-FSI primary, or secondary
part   index inside that particle collection
```

It is used in fields such as reconstructed track truth links, `ancestor_id`, `parentID`, and `daughtersID`.

`TrueParticleID` is a CAF navigation reference. It is not a GEANT4 track ID.

## `Truth_Spill`

A TMS reco input tree containing spill-level truth particle and vertex information. In current TMS CAF filling, it is used as an authoritative TMS-side table for truth particles and vertices in the spill.

This is an upstream TMS tree, not the same thing as the final CAF truth branch `rec.mc`.

## truth overlap

A fractional overlap between a reconstructed object and associated true particles, when available. For example, tracks may have:

```text
track.truth
track.truthOverlap
```

The `truth` vector stores `TrueParticleID` references; `truthOverlap` stores corresponding overlap fractions.
