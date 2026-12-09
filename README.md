# IGOR

Individuals Grouped Over Ratios: a [GeoDMS](https://github.com/ObjectVision/GeoDMS) configuration that projects population per age group and sex. The model is in `cfg`.

## Versions

A version of IGOR is a tag on `main` with the year and the month, such as `v2026.12`. A version is made when a run on `main` gives plausible results, not at a fixed moment. A fix of an error in a version gets a sequence number, such as `v2026.12.1`, and goes on a short branch from that tag. Other branches and intermediate states get no number of their own: `git describe --tags --match "v[0-9]*.[0-9]*"` names every commit after the last version in its history, such as `v2026.12-37-gabc1234` for the 37th commit after it. The metadata file that GeoDMS writes beside every export gives this name too.
