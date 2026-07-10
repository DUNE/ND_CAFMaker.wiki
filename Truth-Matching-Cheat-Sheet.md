# Truth Matching Cheat Sheet

This page is a practical guide to truth information in ND CAFs: where truth lives, how reconstructed objects point back to it, and what to check when a match looks confusing.

For term definitions, see [CAF Glossary](CAF-Glossary). For the full C++ data model, see the [`caf::StandardRecord` Doxygen page](https://dune.github.io/duneanaobj/classcaf_1_1StandardRecord.html).

## The short version

```text
Truth interactions live in:
  rec.mc.nu

Reco interaction -> true interaction links usually store:
  indices into rec.mc.nu

Reco track/shower/particle -> true particle links usually store:
  caf::TrueParticleID

TrueParticleID is:
  ixn   index into rec.mc.nu
  type  prim / prefsi / sec
  part  index inside that particle vector
```

The two most important cautions are:

- A true interaction ID is not the same thing as the true interaction's vector index in `rec.mc.nu`.
- A GEANT4 track ID (`G4ID`) is not the same thing as a CAF `TrueParticleID`.

## Where truth lives

Truth interactions are stored under:

```text
rec.mc.nu
rec.mc.nnu
```

Each `rec.mc.nu[i]` is a `caf::SRTrueInteraction`. It contains interaction-level truth such as:

```text
id
genieIdx
pdg
iscc
mode
E
vtx
time
```

and true particle collections:

```text
rec.mc.nu[i].prim     primary final-state particles
rec.mc.nu[i].prefsi   pre-FSI primary particles
rec.mc.nu[i].sec      selected secondary particles
```

The true particle object is `caf::SRTrueParticle`. Useful fields include:

```text
pdg
G4ID
interaction_id
ancestor_id
parent
daughters
parentID
daughtersID
p
start_pos
end_pos
```

## Reco interactions point to true interactions

Common reconstructed interactions, such as those under `rec.common.ixn.dlp` or `rec.common.ixn.pandora`, can store truth links at the interaction level:

```text
interaction.truth
interaction.truthOverlap
```

Here `interaction.truth` contains indices into:

```text
rec.mc.nu
```

So if a reconstructed interaction has:

```text
interaction.truth[0] == 3
```

then the corresponding true interaction is:

```text
rec.mc.nu[3]
```

and the corresponding overlap is usually:

```text
interaction.truthOverlap[0]
```

## Reco particles, tracks, and showers point to true particles

Reconstructed particles, tracks, and showers commonly use:

```text
truth
truthOverlap
```

Examples:

```text
track.truth
track.truthOverlap

shower.truth
shower.truthOverlap

recoParticle.truth
recoParticle.truthOverlap
```

For these objects, `truth` is a vector of `caf::TrueParticleID`, not a vector of GEANT4 track IDs.

A `TrueParticleID` has:

```text
ixn    index of the true interaction in rec.mc.nu
type   which true-particle collection to use
part   index inside that collection
```

The `type` selects one of:

```text
kPrimary            rec.mc.nu[ixn].prim[part]
kPrimaryBeforeFSI   rec.mc.nu[ixn].prefsi[part]
kSecondary          rec.mc.nu[ixn].sec[part]
```

The matching overlap for `truth[j]` is stored in:

```text
truthOverlap[j]
```

## C++ navigation pattern

For structured CAF analysis, the usual pattern is to treat `TrueParticleID` as a pointer-like reference into `rec.mc`.

Conceptually:

```cpp
const auto& trk = rec.nd.lar.dlp[ilar].tracks[itrk];

for (size_t imatch = 0; imatch < trk.truth.size(); ++imatch) {
  const caf::TrueParticleID& id = trk.truth[imatch];
  const float overlap = imatch < trk.truthOverlap.size()
                        ? trk.truthOverlap[imatch]
                        : std::numeric_limits<float>::quiet_NaN();

  if (id.ixn < 0 || id.part < 0) continue;

  const caf::SRTrueParticle* p = caf::FindParticle(rec.mc, id);
  if (!p) continue;

  std::cout << "PDG " << p->pdg
            << " G4ID " << p->G4ID
            << " overlap " << overlap << "\n";
}
```

You will need:

```cpp
#include "duneanaobj/StandardRecord/Navigate.h"
```

`caf::FindParticle` returns `nullptr` for unset IDs. For defensive debugging code, also check that `id.ixn` and `id.part` are in range before dereferencing, especially if you are investigating a suspicious CAF.

If you are not using `caf::FindParticle`, the manual navigation is:

```cpp
if (id.type == caf::TrueParticleID::kPrimary)
  p = &rec.mc.nu[id.ixn].prim[id.part];
else if (id.type == caf::TrueParticleID::kPrimaryBeforeFSI)
  p = &rec.mc.nu[id.ixn].prefsi[id.part];
else if (id.type == caf::TrueParticleID::kSecondary)
  p = &rec.mc.nu[id.ixn].sec[id.part];
```

## Flat CAF inspection pattern

In a flat CAF, truth links appear as flattened branches. For example, track-match truth information may look like:

```text
rec.nd.trkmatch.extrap.trk.truth.ixn
rec.nd.trkmatch.extrap.trk.truth.type
rec.nd.trkmatch.extrap.trk.truth.part
rec.nd.trkmatch.extrap.trk.truthOverlap
```

Detector-specific track branches have similar patterns when truth links are stored.

Useful first checks:

```cpp
t->Draw("rec.mc.nu..length");
t->Draw("rec.nd.trkmatch.extrap.trk.truth..length",
        "rec.nd.trkmatch.extrap..length > 0");
t->Draw("rec.nd.trkmatch.extrap.trk.truthOverlap",
        "rec.nd.trkmatch.extrap.trk.truth..totarraysize > 0");
```

Flat CAF nested vector branches can be awkward. For quick counts, `..length` branches are useful; for careful per-object truth navigation, structured CAF code is often clearer.

## Interaction ID vs vector index

There are two different ideas that are easy to mix up:

```text
rec.mc.nu[i]        vector index i in this CAF entry
rec.mc.nu[i].id     true interaction ID from upstream truth
```

`TrueParticleID.ixn` is the vector index into `rec.mc.nu`, not necessarily the same as `rec.mc.nu[ixn].id`.

That means:

```text
TrueParticleID.ixn = 0
```

means "look at `rec.mc.nu[0]`." It does not mean "look for the true interaction whose ID is 0."

## GEANT4 track ID vs CAF truth reference

`SRTrueParticle::G4ID` is the GEANT4 track ID of a true particle. This is useful for debugging against detector-simulation or reconstruction-native truth.

But reco objects in the CAF usually store CAF references:

```text
caf::TrueParticleID
```

not raw `G4ID`s. To compare with upstream truth, navigate from the reco object to the `SRTrueParticle`, then inspect:

```text
SRTrueParticle::G4ID
SRTrueParticle::parent
SRTrueParticle::daughters
```

## Primary, pre-FSI, and secondary particles

The `type` field in `TrueParticleID` chooses the true-particle collection:

```text
kPrimary
  rec.mc.nu[ixn].prim
  Primary final-state particles. The final-state lepton is conventionally first.

kPrimaryBeforeFSI
  rec.mc.nu[ixn].prefsi
  Primary particles before final-state interactions.

kSecondary
  rec.mc.nu[ixn].sec
  Selected secondary particles, usually stored because reco truth links need them.
```

Not every GEANT4 secondary is necessarily present in the CAF. If a secondary is missing, check whether that particle was needed by the reco truth links and whether the relevant branch filler materialized it.

## `ancestor_id`, `parent`, and `parentID`

For a true particle:

```text
ancestor_id   CAF TrueParticleID of the primary ancestor
parent        GEANT4 track ID of the parent particle
parentID      CAF TrueParticleID of the parent particle, when available
daughters     GEANT4 track IDs of daughter particles
daughtersID   CAF TrueParticleID references to daughter particles, when available
```

Use `ancestor_id` when you want to associate a secondary back to the primary particle it descended from. Use `parent`/`daughters` when comparing with GEANT4 truth IDs. Use `parentID`/`daughtersID` when navigating inside CAF truth collections.

## TMS-specific notes

TMS reco input contains separate truth-related trees:

```text
Truth_Info
Truth_Spill
```

In current CAF filling:

- `Truth_Info` is used to map a reconstructed TMS track to a truth-particle entry.
- `Truth_Spill` provides the spill-level truth particle and vertex table.
- `Truth_Spill` is used to resolve the true interaction and particle information that becomes CAF `rec.mc` and TMS track truth links.

In the CAF, TMS tracks live under:

```text
rec.nd.tms.ixn[i].tracks[j]
```

Their truth links use the same `track.truth` / `track.truthOverlap` pattern, when available.

## ND-LAr-specific notes

For DLP/SPINE-style ND-LAr input, CAFMaker receives match IDs and match overlaps from the ML reco output. It uses those to fill truth links on:

```text
rec.common.ixn.dlp
rec.common.ixn.dlp.part.dlp
rec.nd.lar.dlp[i].tracks
rec.nd.lar.dlp[i].showers
```

For Pandora, CAFMaker fills truth links from Pandora/LArRecoND truth information when available, including links on reconstructed tracks, showers, reco particles, and interactions.

The exact meaning of the overlap value depends on the upstream reconstruction package's truth-matching definition, so check subsystem/reco-specific documentation before treating overlaps as a universal physics quantity.

## Quick debugging checklist

When a truth match looks wrong:

1. Confirm you are looking at the right CAF entry/spill.
2. Check `rec.mc.nu..length` or `rec.mc.nnu`: is the true interaction present?
3. For reco interaction truth, check whether the link is an index into `rec.mc.nu`.
4. For reco track/shower truth, check `truth.ixn`, `truth.type`, and `truth.part` together.
5. Navigate to the `SRTrueParticle`, then inspect `pdg`, `G4ID`, `interaction_id`, `ancestor_id`, `parent`, and `start_pos`.
6. If comparing to upstream TMS truth, check whether you need `Truth_Info` or `Truth_Spill`.
7. If comparing to GENIE, remember that GENIE does not contain every GEANT4 secondary.
8. If using a flat CAF, beware nested vector branch confusion; structured CAF navigation may be clearer.

## Common mistakes

- Treating `TrueParticleID.ixn` as a true interaction ID. It is an index into `rec.mc.nu`.
- Treating `G4ID` as a CAF vector index. It is a GEANT4 track ID.
- Assuming every secondary particle is stored in `rec.mc.nu[i].sec`.
- Assuming an ND-LAr interaction truth link and a track truth link use the same reference type.
- Assuming `truthOverlap` has the exact same definition for every reconstruction pathway.
- Comparing truth links across detector systems without first checking whether they refer to the same `rec.mc.nu` entry and same true particle.
