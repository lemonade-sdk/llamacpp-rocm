# Release qualification

Verification of the archives this repository publishes. Driven from
`.github/workflows/build-llamacpp-rocm.yml` (every build) and
`.github/workflows/test-llamacpp-rocm.yml` (re-testing a published release), but every script here can be run by hand against a downloaded release asset.

Check ids are numbered in the order the checks run.

## Why this exists

A broken ROCm build does not look broken. When ROCm cannot use the GPU, llama.cpp logs a line, finds zero GPUs and carries on using the CPU: the server starts, answers every request and returns correct answers, just far more slowly. A gfx target the compiler quietly left out, or a library left out of the box, behaves the same way on the user's machine and nowhere else.

## What these archives promise

There is one archive per GPU family per OS (20 by default), and every archive carries its own ROCm. So the question that matters is not "will the user's ROCm have what this needs?" but "is everything this needs inside the box?". T0.4 and T1.6 check that nothing comes from outside it.

## Tiers

| Tier | Runs on | Blocks the release? |
|---|---|---|
| Tier 0 — static checks | hosted runners, one job per archive, on the archive's own OS | yes |
| Tier 1 — GPU inference | the Strix Halo (gfx1151) machines, Windows and Linux | yes |

Both run on every trigger, pull requests included. The one exception is that Tier 1 is skipped for a pull request from a fork, which must not reach the self-hosted machines.

The release is all or nothing. If any archive fails to build or fails a gating check (Tier 0/1 qualification test), nothing is published, and the nightly-failure alert opens an issue instead.

Two runs never race for one release tag: `create-release` runs for one run at a time, and a run that finds its tag already taken fails instead of reporting a release it never made.

A manual run only publishes a release when it builds every gfx family in `families.py` on both Windows and Linux. A manual run of fewer families still builds and runs every check, but creates no release.

gfx1151 is always built, even by a manual run that leaves it out, so every release has been run on real hardware.

### Tier 0 — `tier0_static.py`, `check_final.py`

Runs against the zip the build job created, which is the exact file that gets published.

| ID | Check | Gating |
|---|---|---|
| T0.1 | the tools, ggml/llama libraries, run-time-loaded ROCm pieces, kernel folder and LICENSE are present | yes |
| T0.2 | `ggml-hip` exists and is big enough to hold GPU code for every target in the family | yes |
| T0.3 | `ggml-hip` really contains code for every gfx target of the family | yes |
| T0.4 | every library any binary needs is in the archive or part of the base OS; no ROCm library from outside | yes |
| T0.5 | the archive needs no newer glibc than Ubuntu 22.04 provides | yes |
| T0.6 | every Linux binary looks for libraries only in its own folder (`$ORIGIN`) | yes |
| T0.7 | `llama-server` still accepts the flags Lemonade and Tier 1 use | yes |
| T0.8 | built from the llama.cpp commit and ROCm nightly this run pinned, and the binary reports that commit | yes |
| T0.9 | rocBLAS has precompiled kernels for every gfx target of the family | yes |
| T0.10 | the published archive is byte-for-byte the tested one; Linux programs keep their executable bit (warning only) | yes |

T0.10 runs inside the release job, which is the only place it can be answered.

An archive that cannot be extracted still gets a report: T0.1 fails with the reason and T0.2–T0.9 are recorded as skipped.

### Tier 1 — `tier1_gpu.py`

Unzips the gfx1151 archive into an empty folder, starts `llama-server` from it with nothing else on the library search path, loads a small model and talks to it over HTTP.

| ID | Check | Gating |
|---|---|---|
| T1.1 | the server starts and reports itself healthy | yes |
| T1.2 | the GPU actually did the work | yes |
| T1.3 | the reply is non-empty, valid text of a sensible length, with a proper stop reason | yes |
| T1.4 | the same question asked twice with randomness off gives the same answer | no |
| T1.5 | the model reasoned, answered and stopped cleanly | no |
| T1.6 | every ROCm library inside the running server was loaded from the archive | yes |
| T1.7 | the ROCm device the server found is the gfx target the runner is meant to validate | yes |

The test model is pinned to one revision of `unsloth/Qwen3-0.6B-GGUF` (`Qwen3-0.6B-Q4_0.gguf`) and checked against its size and SHA-256. Each machine downloads it once into its tool cache (`--model-cache`) and re-hashes the cached copy on every run. If anything already listens on the server's port, T1.1 fails rather than test another process.

**T1.2 does not trust the obvious line.** `offloaded 29/29 layers to GPU` is printed from what `-ngl` asked for and appears unchanged on a machine with no GPU. T1.2 instead requires both `using device ROCm0 (...)` and a **non-zero** `ROCm0 model buffer size` — llama.cpp's memory-fit dry run, which allocates nothing,
reports a `0.00 MiB` buffer when logging is verbose enough (`-lv 5` or higher). The server runs with `-lv 4` because without it none of these lines are printed.

**T1.7 reads the device line.** ggml logs `Device 0: AMD Radeon(TM) 8060S Graphics, gfx1151 (0x1151), ...` for every ROCm device it finds, but only when `-lv 4` comes before `-ngl` on the command line, so the server is started that way. A record says the archive was validated on hardware (`hardware_validated`) only when T1.7 passed.

**T1.6 catches what static checks cannot.** It reads the running server's loaded-library list (`/proc/<pid>/maps` on Linux, the process module list on Windows). If a bundled library were missing or broken and the machine had its
own ROCm, the server would quietly use that one and every other check would pass; on a user's clean machine it would then fail.

T1.4 and T1.5 describe how one model behaves on one day rather than whether the build is correct, so they are recorded but never block a release.

The machine's kernel, GPU driver version and any system ROCm are recorded with the results, so a later "it broke on my machine" can be compared with the last configuration that passed.

Only gfx1151 has test hardware. Every other archive's record says `hardware_validated: []` rather than implying it was run.

The workflows' tear-down step stops only the `llama-server` processes started from the job's own temp folder, never another job's on a shared machine.

## The build changes the checks depend on

- **One commit, one ROCm per run** (`resolve_build_inputs.py`). The llama.cpp
  commit and ROCm nightly are resolved once in `prepare-matrix` and every leg
  builds exactly those. If the newest nightly is missing for some family, the
  newest version every family has is used.
  Such a fallback is reported in three places:
  - A notice on the run,
  - The `rocm_newest_nightly` and `rocm_held_back_by` fields of the feed, and
  - For scheduled and manual runs, the open `rocm-fallback` issue (opened if there is none, assigned to @danielholanda and @sreeram-11; the `rocm-fallback-alert` job).
  The release notes have always named a single commit, and Lemonade reads that line to decide which model architectures it supports.
- **The tested zip is the published zip** (`package.py`). The build job creates
  the final archive and records its SHA-256; nothing re-packs it later. This
  also keeps the Linux executable bit, which the artifact upload used to drop.
- **One family list** (`families.py`). Build and checks read the same family ->
  gfx target mapping.

## Records attached to each release

- `qualification-llama-<tag>-<os>-rocm-<family>-x64.json` per archive: the gfx
  targets requested, found in the binary and validated on hardware; the exact
  ROCm nightly and llama.cpp commit (and the commit the binary reports); the full
  file list with sizes; the runner environment for Tier 1; and every check's
  status, gating flag, error and details.
- `qualification-summary.json`: the release decision.
- `checksums.txt`: SHA-256 of every archive.

The release notes (`release_notes.py`) open with a download table: one row per
family with its gfx targets (`families.py`) and a link to each OS's archive.
The build details follow, with the "Llama.cpp Commit Hash" and "Llama.cpp
Commit (full)" lines in the format Lemonade and `fetch_release_asset.py` read.

## Published feed

Every run that would create a release (the nightly, and manual runs with
`create_release` that build every family) is also published, pass or fail, to
the `qualification-data` branch by `publish_qualification.py`, so a dashboard
can follow the history of every run without reading each release. When a build
or check fails, no release job runs, so the `publish-qualification` job builds
the records itself with `aggregate.py` (without `--tag`). An archive whose build
failed gets a placeholder row. The layout and every field are described in
[FEED.md](FEED.md).

## Running by hand

Everything works against a downloaded release asset; nothing is installed.

```bash
# Static checks (add --run-binaries on the archive's own OS to include T0.7)
python3 .github/qualify-rocm/tier0_static.py \
    --archive llama-b1356-ubuntu-rocm-gfx1151-x64.zip \
    --os ubuntu --gfx-target gfx1151 --output tier0.json

# GPU checks on a machine with a gfx1151 GPU (downloads the pinned test model once)
python3 .github/qualify-rocm/tier1_gpu.py \
    --archive llama-b1356-windows-rocm-gfx1151-x64.zip --output tier1.json
```

## Out of scope

- **Performance.** Tracked downstream in Lemonade (`benchmark-regression.yml`) against these same archives.
- **Answer quality.** T1.3 covers "the output is well-formed", which catches a backend producing garbage. Judging whether an answer is *good* needs a different kind of test.
