# CAF Quick Start

This page is a short "I have a CAF file, now what?" guide. It focuses on opening a CAF, finding the useful trees, and making a few first plots.

For the layout of CAF entries, reconstructed interactions, and ND-LAr/TMS matches, read [How CAFs Are Organized](How-CAFs-Are-Organized) first.

## Start with the flat CAF when possible

ND_CAFMaker can write two CAF files:

```text
something.CAF.root       structured CAF, stores a caf::StandardRecord object
something.CAF.flat.root  flat CAF, stores flattened ROOT branches
```

For first inspection, the flat CAF is usually easier. Branches such as `rec.nd.tms.nixn` or `rec.nd.trkmatch.extrap..length` can be drawn directly with ROOT. The structured CAF is closer to the C++ data model, but it needs the right dictionaries and is less convenient for quick `TTree::Draw`/`TBrowser` checks.

If both files exist, start with `*.CAF.flat.root`.

## Open the file

From a ROOT prompt:

```cpp
TFile f("my_file.CAF.flat.root");
f.ls();
```

You should usually see trees like:

```text
cafTree     main CAF contents
globalTree  global/syst metadata
mvaTree     geometric efficiency throw results
meta        POT/run/subrun metadata
genieEvt    GENIE record, if stored
```

The main analysis tree is usually `cafTree`:

```cpp
TTree* t = (TTree*)f.Get("cafTree");
std::cout << t->GetEntries() << std::endl;
```

Remember that each entry is one spill/readout window, not one neutrino interaction.

## Print branches

To list all branches:

```cpp
t->Print();
```

To search for branches containing a string:

```cpp
for (auto* obj : *t->GetListOfBranches()) {
  TString name = obj->GetName();
  if (name.Contains("trkmatch")) std::cout << name << "\n";
}
```

Useful branch patterns in a flat CAF include:

```text
rec.mc.nu..length                         number of true interactions stored in this entry

rec.nd.lar.dlp..length                    number of DLP/SPINE-style ND-LAr reco interactions
rec.nd.lar.dlp.ntracks                    tracks per DLP/SPINE-style ND-LAr reco interaction
rec.nd.lar.dlp.nshowers                   showers per DLP/SPINE-style ND-LAr reco interaction

rec.nd.lar.pandora..length                number of Pandora ND-LAr reco interactions
rec.nd.lar.pandora.ntracks                tracks per Pandora ND-LAr reco interaction
rec.nd.lar.pandora.nshowers               showers per Pandora ND-LAr reco interaction

rec.nd.tms.ixn..length                    number of TMS reco interactions/time slices
rec.nd.tms.ixn.ntracks                    tracks per TMS reco interaction/time slice

rec.nd.trkmatch.extrap..length            number of extrapolation-based track matches
rec.nd.trkmatch.extrap.transdispl         transverse displacement for matched tracks
rec.nd.trkmatch.extrap.cosangdispl        cosine of angular displacement for matched tracks
rec.nd.trkmatch.extrap.larid.ixn          matched ND-LAr interaction index
rec.nd.trkmatch.extrap.larid.idx          matched ND-LAr track index
rec.nd.trkmatch.extrap.tmsid.ixn          matched TMS interaction/time-slice index
rec.nd.trkmatch.extrap.tmsid.idx          matched TMS track index
```

In flat CAF branch names, `..length` is the flattened length branch for a vector. For example, `rec.nd.trkmatch.extrap..length` is the number of entries in `rec.nd.trkmatch.extrap` for that spill.

## Count what is in each spill

A few quick checks:

```cpp
t->Draw("rec.mc.nu..length");
t->Draw("rec.nd.lar.dlp..length");
t->Draw("rec.nd.tms.ixn..length");
t->Draw("rec.nd.trkmatch.extrap..length");
```

These show, per CAF entry/spill:

```text
true interactions
ND-LAr reconstructed interactions
TMS reconstructed interactions/time slices
matched tracks
```

To count entries with at least one object:

```cpp
t->GetEntries("rec.nd.lar.dlp..length > 0");
t->GetEntries("rec.nd.tms.ixn..length > 0");
t->GetEntries("rec.nd.trkmatch.extrap..length > 0");
```

## Make a first plot

For track multiplicities:

```cpp
t->Draw("rec.nd.lar.dlp.ntracks", "rec.nd.lar.dlp..length > 0");
t->Draw("rec.nd.tms.ixn.ntracks", "rec.nd.tms.ixn..length > 0");
```

For ND-LAr/TMS matching:

```cpp
t->Draw("rec.nd.trkmatch.extrap.transdispl",
        "rec.nd.trkmatch.extrap..length > 0");

t->Draw("rec.nd.trkmatch.extrap.transdispl:rec.nd.trkmatch.extrap.cosangdispl",
        "rec.nd.trkmatch.extrap..length > 0",
        "colz");
```

These are good first plots because they check whether the detector-specific objects and the cross-detector matches are populated at all.

## A tiny ROOT macro

Save this as `caf_quick_check.C`:

```cpp
void caf_quick_check(const char* filename)
{
  TFile f(filename);
  TTree* t = (TTree*)f.Get("cafTree");
  if (!t) {
    std::cerr << "Could not find cafTree\n";
    return;
  }

  std::cout << "CAF entries/spills: " << t->GetEntries() << "\n";
  std::cout << "Entries with ND-LAr DLP reco interactions: "
            << t->GetEntries("rec.nd.lar.dlp..length > 0") << "\n";
  std::cout << "Entries with TMS reco interactions: "
            << t->GetEntries("rec.nd.tms.ixn..length > 0") << "\n";
  std::cout << "Entries with ND-LAr/TMS track matches: "
            << t->GetEntries("rec.nd.trkmatch.extrap..length > 0") << "\n";

  TCanvas c("c", "Track matches per spill", 900, 700);
  t->Draw("rec.nd.trkmatch.extrap..length");
  c.SaveAs("trkmatch_per_spill.png");
}
```

Run it with:

```bash
root -l -b -q 'caf_quick_check.C("my_file.CAF.flat.root")'
```

This should print a few basic counts and write `trkmatch_per_spill.png`.

## When to use the structured CAF

Use the structured `*.CAF.root` file when you want to write C++ code against the actual `caf::StandardRecord` object:

```text
rec.meta
rec.beam
rec.mc
rec.common
rec.nd
rec.fd
```

The full C++ data model is documented in the [`caf::StandardRecord` Doxygen page](https://dune.github.io/duneanaobj/classcaf_1_1StandardRecord.html). For quick browsing and simple plotting, the flat CAF is usually less friction.

## Common quick-start mistakes

- Treating `t->GetEntries()` as a number of neutrino interactions. It is the number of CAF entries/spills.
- Comparing `rec.nd.lar.dlp[i]` directly with `rec.nd.tms.ixn[i]`. These are different reconstructed interaction collections.
- Looking for ND-LAr/TMS associations inside the detector-specific interaction indices. Use `rec.nd.trkmatch.extrap`.
- Forgetting that the flat CAF uses generated helper branches such as `..length` for vector sizes.
