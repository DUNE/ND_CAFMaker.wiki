# How CAFs Are Organized

This page gives a first map of the ND Common Analysis Format (CAF): what one entry means, where detector reconstruction lives, and how to think about interactions and track matches.

For the full C++ data model, see the [`caf::StandardRecord` Doxygen page](https://dune.github.io/duneanaobj/classcaf_1_1StandardRecord.html). The Doxygen pages are the best reference for exact class members; this page is meant to explain the layout in analysis terms.

## One CAF entry is one spill/readout window

The most important convention is:

> One entry in `cafTree` is one `caf::StandardRecord`, corresponding to one spill/readout window, not one neutrino interaction.

That means an event loop over a CAF is usually a loop over spills:

```cpp
for (Long64_t ientry = 0; ientry < cafTree->GetEntries(); ++ientry) {
  cafTree->GetEntry(ientry);
  // rec is the StandardRecord for this spill/readout window
}
```

Inside that one `StandardRecord`, there can be zero, one, or many reconstructed interactions. There can also be multiple detector-specific reconstructed objects that do not line up one-to-one across detector systems.

At the top level, the `StandardRecord` is organized roughly as:

```text
rec
  meta      detector and run metadata
  beam      beam/spill information
  mc        truth information contributing to this record
  common    reconstructed information meant to be common across detectors
  nd        reconstructed information for the Near Detector complex
  fd        reconstructed information for Far Detector-style records
```

Most ND analyses start in `rec.nd` and use `rec.mc` when truth information is needed.

## Truth interactions are not reco interactions

Truth information lives under:

```text
rec.mc.nu
rec.mc.nnu
```

`rec.mc.nu` is a vector of true interactions contributing to the spill/readout window. These are generator/simulation-level objects, not the same thing as reconstructed ND-LAr or TMS interactions.

Reconstructed detector objects live under `rec.nd`. They are grouped according to the detector and reconstruction algorithm that produced them.

## ND-LAr reconstructed interactions

ND-LAr reconstruction lives under:

```text
rec.nd.lar
```

The current structure includes separate containers for reconstruction pathways:

```text
rec.nd.lar.dlp       reconstructed ND-LAr interactions from the DLP/SPINE-style ML reco path
rec.nd.lar.ndlp      number of DLP/SPINE-style reconstructed interactions

rec.nd.lar.pandora   reconstructed ND-LAr interactions from Pandora
rec.nd.lar.npandora  number of Pandora reconstructed interactions
```

Each ND-LAr reconstructed interaction contains reconstructed objects such as:

```text
rec.nd.lar.dlp[i].tracks
rec.nd.lar.dlp[i].ntracks
rec.nd.lar.dlp[i].showers
rec.nd.lar.dlp[i].nshowers
```

The ND-LAr interaction index `i` is an index in that reconstruction output's interaction container. In the DLP/SPINE-style path, interactions come from ML interaction clustering. In other words, an ND-LAr "interaction" is a reconstructed cluster/grouping in the LAr system, not necessarily a unique true neutrino interaction and not necessarily something that has a matching TMS interaction with the same index.

## TMS reconstructed interactions

TMS reconstruction lives under:

```text
rec.nd.tms
```

The main structure is:

```text
rec.nd.tms.ixn       TMS reconstructed interactions
rec.nd.tms.nixn      number of TMS reconstructed interactions
```

Each TMS reconstructed interaction contains tracks:

```text
rec.nd.tms.ixn[i].tracks
rec.nd.tms.ixn[i].ntracks
```

For TMS, the reconstructed interaction grouping is based on TMS time slices. So a TMS interaction index `i` means "the `i`th TMS time-slice interaction in this spill/readout window." It is not the same namespace as an ND-LAr interaction index.

This is the source of a common mistake:

```text
rec.nd.lar.dlp[0]    is not automatically the same physics object as    rec.nd.tms.ixn[0]
```

They are produced by different reconstruction systems and grouped by different criteria.

## Track matching is the bridge between detectors

Cross-detector track associations live under:

```text
rec.nd.trkmatch
```

The current extrapolation-based track matches are stored in:

```text
rec.nd.trkmatch.extrap
rec.nd.trkmatch.nextrap
```

Each matched-track object stores identifiers pointing back to the detector-specific objects. For an ND-LAr/TMS match, the important pieces are:

```text
rec.nd.trkmatch.extrap[k].larid
rec.nd.trkmatch.extrap[k].tmsid
rec.nd.trkmatch.extrap[k].trk
```

The IDs contain the indices needed to retrieve the original reconstructed tracks:

```text
larid.reco   which ND-LAr reco stack was used
larid.ixn    ND-LAr reconstructed interaction index
larid.idx    track index inside that ND-LAr interaction

tmsid.ixn    TMS reconstructed interaction/time-slice index
tmsid.idx    track index inside that TMS interaction
```

The matched object may also include match-quality information such as transverse displacement, angular displacement, and a match score:

```text
rec.nd.trkmatch.extrap[k].transdispl
rec.nd.trkmatch.extrap[k].cosangdispl
rec.nd.trkmatch.extrap[k].matchScore
```

So the safe mental model is:

```text
CAF entry / StandardRecord
  one spill/readout window

  rec.nd.lar.dlp[i]
    one ND-LAr ML-reco interaction cluster

  rec.nd.tms.ixn[j]
    one TMS time-slice interaction

  rec.nd.trkmatch.extrap[k]
    one reconstructed cross-detector track association
    with IDs pointing back to a specific LAr track and TMS track
```

The match record is where an ND-LAr track and a TMS track become explicitly connected. Before that, the detector-specific reconstructed interaction indices should be treated as separate coordinate systems.

## Practical analysis pattern

A typical analysis pattern is:

1. Loop over CAF entries/spills.
2. Loop over the detector-specific reconstructed interactions you care about, such as `rec.nd.lar.dlp` or `rec.nd.tms.ixn`.
3. Loop over tracks/showers inside those interactions.
4. Use `rec.nd.trkmatch.extrap` when you need matched ND-LAr/TMS tracks.
5. Use `rec.mc.nu` and the truth links on reconstructed objects when you need truth information.

For example, conceptually:

```text
for each spill:
  inspect ND-LAr reco interactions:
    rec.nd.lar.dlp[ilar].tracks[itrk]

  inspect TMS reco interactions:
    rec.nd.tms.ixn[itms].tracks[jtrk]

  inspect matched tracks:
    match = rec.nd.trkmatch.extrap[imatch]
    LAr source: match.larid.reco, match.larid.ixn, match.larid.idx
    TMS source: match.tmsid.ixn, match.tmsid.idx
    combined/matched track summary: match.trk
```

## Structured CAFs and flat CAFs

CAFMaker can write structured CAF objects and flat CAF branches. The structured object follows the `caf::StandardRecord` C++ model. The flat CAF exposes many of the same fields as flatter ROOT branches.

When browsing a structured CAF with ROOT tools, be aware that deeply nested vector fields can be awkward or misleading in `TTree::Scan`/`TBrowser` because of ROOT limitations with nested variable-size collections. If a field appears hard to inspect in the structured tree, try the flat CAF output or use C++/Python code that reads the `StandardRecord` object directly.

## Common pitfalls

- Do not assume one CAF entry is one neutrino interaction. One entry is one spill/readout window.
- Do not assume `rec.nd.lar.*[i]` and `rec.nd.tms.ixn[i]` refer to the same reconstructed interaction.
- Do not compare ND-LAr and TMS interaction indices directly. Use `rec.nd.trkmatch.extrap` for explicit cross-detector track associations.
- Do not assume every ND-LAr track has a TMS match, or every TMS track has an ND-LAr match.
- Do not assume truth interactions and reconstructed interactions are the same objects. Truth lives under `rec.mc`; reco lives mainly under `rec.nd`.
