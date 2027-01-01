# A masked return in the self-compilation of Sounio

This repository contains the v0.2.1 evidence package for the preprint by Demetrios C. Agourakis. On one frozen self-input, changing the return value of `compile_expr` first changes the trace at event 3. All 6,982 paired returns agree on the five observed buffers. The two builds emit byte-identical 97,576-byte ELF files. These observations apply to this execution. They do not establish equivalence on arbitrary inputs.

Version 0.2.1 updates the citation metadata. The archive retains its original v0.2 filename and SHA-256 digest. The [original dataset](https://doi.org/10.5281/zenodo.25806934) contains the same experiment.

## Replay

Use Linux x86-64 with Bash, GNU coreutils, tar, gzip, Python 3, a C compiler, g++ with C++20 support, and GNU binutils. The tracer requires permission to trace child processes with ptrace. The replay executes archived native binaries.

From the repository root or a directory containing both release assets, run

```bash
set -eu
sha256sum -c evidence.sha256
work=$(mktemp -d)
tar -xzf sounio-trace-evidence-v0.2.tar.gz -C "$work"
bash "$work/check-replay.sh"
```

The final PASS line covers seed regeneration of the first-generation ELF, the build receipt, 29 direct call sites, the reference, the modified run, archived trace rows and the original baseline. The construction of the stage0 seed remains a trust assumption.

## Inspect the evidence

Inside the extracted directory, compare `evidence/alternate.events` and `evidence/return-one.events` against `evidence/ref-events.txt`. The per-call comparisons are in `evidence/calls.tsv` and `evidence/baseline-calls.tsv`. See `provenance/README.md` for the seed history and `masked-return-replay.tgz` for the frozen inputs and tracing code.

## Citation

Agourakis, D. C. (2027). *Evidence for A masked return in the self-compilation of Sounio* (Version 0.2.1) [Data set]. Zenodo. [10.5281/zenodo.25858037](https://doi.org/10.5281/zenodo.25858037)

For the analysis, cite the [companion preprint](https://github.com/Sounio-lang/masked-return-preprint) separately. Its v0.2.1 DOI is [10.5281/zenodo.25845077](https://doi.org/10.5281/zenodo.25845077).

[CITATION.cff](CITATION.cff) describes the dataset. The concept DOI for all dataset versions is [10.5281/zenodo.25806933](https://doi.org/10.5281/zenodo.25806933).
