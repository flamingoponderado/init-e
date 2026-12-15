# Benchmark step counts (zkevm-benchmark suite)

Empirical RISC-V step counts for the heaviest public Amsterdam benchmark
workloads, measured by running this repository's guest under Spike over the
`tests-zkevm-benchmark` fixture releases of `ethereum/execution-specs`.

The counts are evidence about the magnitude of the challenge score. A claimed
finite score `K` bounds the target evaluator's clock steps for every covered
input whose declared gas limit is at most 200,000,000
([docs/CHALLENGE.md](CHALLENGE.md)), so `K` must at least cover the steps the
heaviest workloads in that family actually need. The
`tests-zkevm-benchmark` releases are the public representative of that family
(blocks whose `gasUsed` reaches 200M), and the step counts measured on them
below are the empirical lower bound on possible scores. This document records
which suite version was measured, why, the exact reproduction recipe using
only this repository (and its submodule) plus public tools, and the measured
counts.

Measured with the guest of this checkout on 2026-12-15 (artifact identities
under [Measured artifacts](#measured-artifacts)). Aligning the guest with the
newer Amsterdam specification (state-trie node embedding and related changes)
is separate future work; until then the measurements below bound what the
*current* guest needs on these workloads.

## Why measured steps bound the score

* A block cannot use more gas than it declares: every input with declared gas
  at most 200M executes a block of at most 200M gas. The benchmark suite's
  labels (block `gasUsed` of 30M–200M) are the public representative of
  exactly that heaviest family, so their measured step counts indicate the
  magnitude any finite `K` must reach to cover the heaviest in-scope blocks.
* The measured counts are Spike-retired RISC-V instructions (`minstret`
  delta, reported by `tools/spike/spike_run` as `halted cleanly steps=N`) of
  the reference guest running the same machine code the certified target
  evaluates, bootstrap included. The challenge instead counts target clock
  steps: each ordinary, foreign-call and cache transition consumes one step
  and the final halt one step, while accelerator internals are specified by
  the oracle rather than charged. The two counts agree up to small
  per-transition offsets that are not proved here, so treat every number
  below as empirical magnitude evidence — a soft lower bound on `K` — not a
  formal bound.
* For context, the recorded full run of the pinned `tests-zkevm@v21.0.1`
  corpus (33,614 records) peaked at 12,288,467,569 steps
  ([EEST-SPIKE.md](EEST-SPIKE.md)). The measured `0200M`-label workloads
  below reach 1,615,297,889,115 steps — about 131× the corpus maximum —
  which is why a separate suite is needed to size `K` for 200M-gas blocks.

## Suite selection

The `tests-zkevm-benchmark` release line in `ethereum/execution-specs`:

| Tag | Published | Labels (`gasUsed`) | Invocations | Declared payload gas |
| --- | --- | --- | --- | --- |
| `tests-zkevm-benchmark@v0.8.2` | 2026-08-18 | 10M, 30M, 60M (one tarball) | 7,390 | 1T (all) |
| `tests-zkevm-benchmark@v21.0.5` | 2026-10-03 | 30M, 60M, 100M, 150M, 200M (one tarball each) | 12,612 | 1T (all) |
| `tests-zkevm-benchmark@v21.0.7` | 2026-11-12 | 30M, 60M, 100M, 150M, 200M (one tarball each) | 12,662 | 1T (all) |

Provenance of the assets used here (sizes from the public release metadata;
SHA-256 computed after download; build metadata from each tarball's
`fixtures/.meta/fixtures.ini`, all built by `fill` on branch
`projects/zkevm-releases` with `--gas-benchmark-values` per label):

| Release | Asset | Size (bytes) | SHA-256 | Build commit |
| --- | --- | ---: | --- | --- |
| v0.8.2 | `fixtures_zkevm-benchmark.tar.gz` | 518,692,757 | `c62fbb5ffa60eb1681f8dd900bcb98d6aea316548bd03d9027a178f0d11d94b4` | `117dd1cf` (= tag) |
| v21.0.5 | `fixtures_zkevm-benchmark_0030M.tar.gz` | 156,261,772 | `157527b8ca656f051af541767c9a57a56d867f90dd4f2435d02a9eb592476bef` | `ad678168` (= tag) |
| v21.0.5 | `fixtures_zkevm-benchmark_0060M.tar.gz` | 288,366,836 | `64451a7a279ba8ad4e4cb4dec0b566a9436ec38a93c040df63fe87036d5a8b81` | `ad678168` |
| v21.0.5 | `fixtures_zkevm-benchmark_0100M.tar.gz` | 464,046,908 | `1801946b80984e58e8cb336733b32f44ad54111fd22f63f9c2c41ccc957f95f0` | `ad678168` |
| v21.0.5 | `fixtures_zkevm-benchmark_0150M.tar.gz` | 684,304,505 | `3948ec2cfc3501d1485a3533f1d269d91e2f96699f36a2eeed12a8c7ea7ce8c0` | `ad678168` |
| v21.0.5 | `fixtures_zkevm-benchmark_0200M.tar.gz` | 903,476,057 | `95d9d8f85afe692f62ecba597b67b9d6b1c6ae91b78b5f9663dfbbde3767aea7` | `ad678168` |

The v21.0.7 tarballs (159,581,716 / 291,284,484 / 466,537,389 / 686,180,910 /
904,694,520 bytes, built at `ffa57298`) were inspected for the compatibility
findings below but not measured; the v21.0.5 invocations per label are 2,514 /
2,518 / 2,524 / 2,528 / 2,528.

**Measured suite: `tests-zkevm-benchmark@v21.0.5`** — the newest release
whose oracle this guest reproduces on the sampled workloads (370/392 at the
0200M label; see [Results](#results)):

* `v21.0.7` is the newest release, but its fixtures were built from
  `tests-zkevm@v21.0.7`, whose Amsterdam rules have moved past the
  `tests-zkevm@v21.0.1`-era specification this guest implements (this repo
  pins that corpus in `eest-fixture-tag.txt`). The guest agrees with the
  v21.0.1 era: a uniform random control of 60 v21.0.1 cases (seed 20261215)
  reproduced every expected output (`PASS(full)` 60/60). Against the
  smallest v21.0.7 cases the guest halts with the same success flag and tail
  but a different state root (3/3 mismatch), so the v21.0.7 oracle cannot
  validate runs of this guest.
* The concrete spec divergence is the state-trie embedding change: between
  `tests-zkevm@v21.0.1`/`@v21.0.5` and `tests-zkevm@v21.0.7`,
  `src/ethereum/forks/amsterdam/incremental_mpt.py` gains an `EmbeddedNode`
  ("a node whose encoding is shorter than a hash is stored inside its parent
  instead of being referenced by hash") plus lazy witness decoding — 0
  occurrences of `EmbeddedNode` at the first two tags, 11 at the third — and
  30 files under `src/ethereum/forks/amsterdam` change (also `vm/gas.py`,
  the BLS12-381 precompiles, `witness_state.py`). Embedding changes state
  roots even for trivial blocks. Reproduce the diff with public tools:

  ```sh
  git clone --filter=blob:none https://github.com/ethereum/execution-specs
  cd execution-specs
  git diff tests-zkevm@v21.0.1 tests-zkevm@v21.0.7 -- src/ethereum/forks/amsterdam
  ```

* `v0.8.2` is the first benchmark release (labels 10M/30M/60M) but predates
  the current input schema: the converter's fixed-offset gas helper reads an
  unrelated field from its blobs (the same value, 15,322,670,899,384,025,088,
  for all 7,390 invocations) while the challenge's relative-offset reader
  still recovers the declared limit (1T for all). [TESTING.md](TESTING.md)
  already marks the v0.8.x benchmark release as unsupported by the current
  tooling. It is superseded by `v21.0.5`, which also adds the 100M–200M
  labels needed to size 200M-gas blocks.

The v21.0.5 pilot confirmed compatibility with this guest: 12/12 uniform
random 30M-label cases reproduced their expected outputs; the measured-label
pass rate is under [Results](#results).

## Declared gas and scope

Every fixture of every release declares the execution payload's gas limit as
**1,000,000,000,000 (1T)**, regardless of label; the label tracks the block
header's `gasUsed` (e.g. a v0.8.2 10M-label fixture declares header
`gasLimit` 1T with `gasUsed` 9,647,587). Verified with the challenge reader
(`Guest.GasLimit.declaredGasLimit`,
[Guest/GasLimit.lean](../Guest/GasLimit.lean)) over **all** invocations:
v0.8.2 7,390/7,390; v21.0.5 12,612/12,612; v21.0.7 12,662/12,662.

Consequences:

* Under the challenge's declared-gas condition — and the measurement rule of
  this document (fixtures declaring more than 200M gas are ignored for bound
  purposes) — **no benchmark fixture is formally in scope**. The measurements
  are workload-scale evidence, not formal score bounds.
* The evidence still sizes `K`, because `gasUsed ≤ declaredGasLimit`: every
  in-scope input (declared ≤ 200M) executes at most a 200M-gas block, the
  family the labels sample. The observed maxima below are the empirical
  lower bounds on what a finite `K` must cover for those workloads.

The reader is a total function (two relative offsets, zeros beyond the end);
this 20-line mirror of it double-checks the converter's manifest column
(the converter's fixed offsets assume the standard v21.x layout and misread
the v0.8.x blobs, as noted above):

```python
# declared_gas_limit.py — mirror of Guest.GasLimit.declaredGasLimit
import struct, sys

def declared_gas_limit(blob: bytes) -> int:
    def byte(i): return blob[i] if i < len(blob) else 0
    def le32(i): return byte(i) | byte(i+1) << 8 | byte(i+2) << 16 | byte(i+3) << 24
    def le64(i): return le32(i) | le32(i+4) << 32
    request_start = 2 + le32(2)
    payload_start = request_start + le32(request_start)
    return le64(payload_start + 412)

for path in sys.argv[1:]:
    packed = open(path, "rb").read()
    n = struct.unpack("<Q", packed[:8])[0]
    print(path, declared_gas_limit(packed[8:8+n]))
```

## Measured artifacts

| Item | Value |
| --- | --- |
| Repository state | branch `docs/zkevm-benchmark-step-counts`, based on `254b0d159` (upstream/main) plus the two tool changes listed below |
| Guest ELF | `guest/build/guest.elf`, SHA-256 `ed60494ff1264573f151431856c068ce29dd7d216652ec8cb37aa2bb7b3a625e` (equals `BASELINE.json`'s `elf_sha256`), built by `tools/build_guest.sh` from `guest/src/main.pnk` |
| Compiler | Flapjack `034bb5a1ed0b757082768d5406206bd2f8e31b7c` (`riscv-im`, pinned by `lake-manifest.json`) |
| Spike | submodule `riscv-isa-sim` at `55b4658dbf574ba0b714083ec436ce2cb5be1998`, built with `tools/spike/build.sh` |
| Machine | macOS (darwin 24.6.0), arm64, 18 logical CPUs, 128 GiB RAM |
| Toolchain | Lean 4.33.1 (elan), `riscv64-elf-binutils` and `gcc` (cpp-16) from Homebrew |

This branch carries two tool changes the recipe needs:

1. `tools/spike/spike_run.cc`: `SPIKE_STEP_CAP` overrides the 20-billion
   instruction safety cap (default unchanged). Heavy benchmark cases need far
   more than the default; capped runs are reported as unfinished, never as
   failures.
2. `guest/build.sh`: builds on case-insensitive filesystems (distinct
   intermediate stems) and forces the non-Apple branch of the assembly
   frame's preprocessor header (`-U__APPLE__`), matching the symbols in
   `guest/runtime/start.S`. On Linux both changes are no-ops; the resulting
   ELF hash above is the baseline's recorded hash.

## Method

Per label `L`, from the repository root, with the artifacts built per
[docs/TESTING.md](TESTING.md) "Quick start" (macOS: `CPP` must be a GCC
preprocessor, e.g. Homebrew's `cpp-16`, and `RISCV_AS`/`RISCV_LD` the
`riscv64-elf-*` binutils; on Linux the defaults work). The measurement below
uses `L=0200M`, the heaviest label — the magnitudes that size `K`; the recipe
runs per label for the others as well:

```sh
# 1. Fetch the public release asset (gh CLI, or curl the release URL).
gh release download 'tests-zkevm-benchmark@v21.0.5' --repo ethereum/execution-specs \
  --pattern "fixtures_zkevm-benchmark_$L.tar.gz" --dir work/eest-benchmark-v21.0.5

# 2. Extract and convert every invocation of the label.
mkdir -p work/eest-benchmark-v21.0.5/$L
tar -xzf work/eest-benchmark-v21.0.5/fixtures_zkevm-benchmark_$L.tar.gz \
  -C work/eest-benchmark-v21.0.5/$L
python3 tools/eest-stateless-to-input.py \
  --fixtures-dir work/eest-benchmark-v21.0.5/$L/fixtures \
  --out-dir work/eest-benchmark-v21.0.5/$L/inputs

# 3a. Uniform random sample of 400 invocations (converter-native sampling,
#     seed fixed; the converter's span check guards against front-loaded draws).
python3 tools/eest-stateless-to-input.py \
  --fixtures-dir work/eest-benchmark-v21.0.5/$L/fixtures \
  --out-dir work/eest-benchmark-v21.0.5/$L/sample400 \
  --random --seed 20261215 --limit 400

# 4. Run under Spike with a 2-trillion-instruction cap (>> the observed
#    maxima; the 20B default would censor heavy cases).
SPIKE_STEP_CAP=2000000000000 python3 tools/eest-run.py guest/build/guest.elf \
  work/eest-benchmark-v21.0.5/$L/sample400/manifest.tsv \
  --jobs 16 --quiet-passes \
  --json work/eest-benchmark-v21.0.5/$L/sample400-results.json \
  --out-dir work/eest-benchmark-v21.0.5/$L/sample400-run
```

The recorded measurement used only the sample manifest, and its run was
stopped deliberately after 392 of the 400 cases halted cleanly (the purpose
here is informative magnitude, not suite-wide coverage). To probe the upper
end further, rerun the label's largest inputs — the manifest's `input_len`
column (5) is the proxy:

```sh
sort -t$'\t' -k5 -nr work/eest-benchmark-v21.0.5/$L/inputs/manifest.tsv \
  | head -25 | cut -f1 > work/eest-benchmark-v21.0.5/$L/heavy-labels.txt
# then the same eest-run.py invocation with --labels heavy-labels.txt
```

Aggregate a run directory: per-case logs carry the steps (`halted cleanly
steps=N`) and the outputs classify against the manifest's expected hex exactly
as `tools/eest-run.py` does. This works for complete runs and for runs stopped
early alike (`--json` is only written by a run that reaches the end):

```sh
python3 - work/eest-benchmark-v21.0.5/0200M/sample400-run \
         work/eest-benchmark-v21.0.5/0200M/sample400/manifest.tsv <<'PY'
import re, sys, statistics
from pathlib import Path
run, manifest = Path(sys.argv[1]), Path(sys.argv[2])
exp = {}
for line in manifest.open():
    if line.strip():
        c = line.split('\t'); exp[c[0]] = c[2]
steps_re = re.compile(r'halted cleanly steps=(\d+)')
rows = []
for log in run.glob('*.log'):
    m = steps_re.search(log.read_text(errors='replace'))
    if not m: continue                      # capped or errored: unfinished
    e = exp[log.stem]
    out = run / (log.stem + '.output')
    a = out.read_bytes()[:len(e)//2].hex() if out.exists() else ''
    ok = e == a or (len(e) == 86 and e[82:86] != '0000'
                    and e[:64] == a[:64] and e[64:66] == a[64:66]
                    and e[66:86] == a[66:86])
    rows.append((int(m.group(1)), ok))
rows.sort()
s = [x for x, ok in rows if ok]
print(f'completed={len(rows)} pass={len(s)} fail={len(rows) - len(s)}')
if s:
    print(f'pass steps: min={s[0]:,} median={int(statistics.median(s)):,} max={s[-1]:,}')
PY
```

## Results

Measured 2026-12-15 with the artifacts above: the `0200M` label of
`tests-zkevm-benchmark@v21.0.5` (2,528 invocations), its uniform random
sample of 400 (seed 20261215), 16 Spike workers,
`SPIKE_STEP_CAP=2000000000000`. The run was stopped deliberately after
**392** cases halted cleanly; the 8 still-running cases were not measured.
Of the 392: **370 `PASS(full)`** reproduce the fixture's expected output
exactly; 22 do not (families: `transaction_types` 15, `stack` 2, `system` 2,
`storage` 2, `blake2f` 1). The guest implements the v21.0.1-era rules pinned
by `eest-fixture-tag.txt`, and the v21.0.5 oracle differs from them on part of
the transaction-type cases; the reported fixtures are unaffected (both match
exactly).

### Reported fixtures

The two heaviest completed 200M-gas-block workloads, both `PASS(full)` with
header `gasUsed` = 200,000,000:

| Fixture (under `fixtures/blockchain_tests/for_amsterdam_at_0200M/`) | Case | Input bytes | RISC-V steps |
| --- | --- | ---: | ---: |
| `compute/precompile/bls12_381/bls12_pairing.json` | `test_bls12_pairing[num_pairs_24]` | 183,040 | **1,615,297,889,115** |
| `compute/precompile/bls12_381/bls12_g1_msm.json` | `test_bls12_g1_msm[k_1]` | 74,245 | **1,325,792,751,232** |

Their converter manifest labels (rerun either fixture exactly with
`--labels`):

```sh
cat > work/reported-labels.txt <<'EOF'
00226_test_bls12_pairing_fork_Amsterdam-blockchain_test-num_pairs_24-benchmark-gas-value_200M__b0
00234_test_bls12_g1_msm_fork_Amsterdam-blockchain_test-k_1-benchmark-gas-value_200M__b0
EOF
SPIKE_STEP_CAP=2000000000000 python3 tools/eest-run.py guest/build/guest.elf \
  work/eest-benchmark-v21.0.5/0200M/sample400/manifest.tsv \
  --labels work/reported-labels.txt --jobs 2 \
  --json work/reported-results.json --out-dir work/reported-run
```

The seeded sampling and the conversion are deterministic for a fixed Python
version, and Spike runs are deterministic for a fixed ELF and input, so a
fresh checkout following the Method recipe reproduces the same manifest and
the same step counts (`spike_run` prints `halted cleanly steps=N` per case).

### Magnitude

The 370 passing cases split into the label's trivial cases (e.g.
`test_blockhash` genesis/first blocks, `gasUsed` = 0: ~3.9–4.3 × 10⁶ steps)
and the genuine 200M-gas blocks, whose step counts scale with the workload
family:

| Workload family (`0200M` label, `gasUsed` ≈ 2 × 10⁸) | Observed steps |
| --- | ---: |
| opcode-centric (e.g. `iszero`) | ~2.4 × 10¹⁰ |
| chain structure (`parallel_execution_serial_chain`) | ~4.2 × 10¹⁰ |
| `modexp` (32-byte exponent) | ~1.4 × 10¹¹ |
| BLS12-381 G1 MSM | ~1.3 × 10¹² |
| BLS12-381 pairing (24 pairs) | ~1.6 × 10¹² |

Quantiles over all 370 passing cases (including the trivial ones): min
3,916,865; median 4,334,072; p75 23,999,621,407; p90 42,263,283,321; max
1,615,297,889,115. 111 cases exceed 10¹⁰ steps; 12 exceed 10¹¹.

Read against the challenge: a fully packed 200M-gas block needs
**10¹⁰–10¹² RISC-V steps** on the reference guest, and the BLS12-heavy cases
are about 131× the entire `tests-zkevm@v21.0.1` corpus maximum
(12,288,467,569 steps, [EEST-SPIKE.md](EEST-SPIKE.md)). Any finite `K` meant
to cover the heaviest workloads the declared-gas condition can contain must
therefore sit at the 10¹² scale for these fixtures — empirical, soft evidence
with the caveats above, not a formal bound.

## Limitations

* **One label, stopped sample.** Only the heaviest label (`0200M`, 2,528
  invocations) was measured, from a uniform random sample of 400 stopped
  after 392 completed cases; the 8 unfinished cases were not measured, and the
  other v21.0.5 labels (and both other releases) are documented but not
  measured. The reported maximum is the heaviest *completed* case, not a
  suite-wide bound; rerunning the label's largest inputs (Method) probes the
  upper end further.
* **Oracle agreement is not universal.** 22 of the 392 completed sample cases
  did not reproduce the v21.0.5 expected output (Results); the pass rate
  quantifies how far this guest's v21.0.1-era rules are from that oracle. The
  reported fixtures match exactly.
* **Proxy step counts.** Spike-retired instructions approximate the target
  evaluator's clock steps (see "Why measured steps bound the score"); the
  offset is not proved here.
* **Guest specification era.** The guest implements the v21.0.1-era Amsterdam
  rules; it matches the v21.0.5 oracle on most sampled cases (370/392) but
  not all (Results), and v21.0.7 fixtures require still newer rules (trie
  embedding and related changes) that the guest does not implement at all.
  Future guest updates may change both the compatibility picture and the
  counts.
* **Declared gas.** All benchmark fixtures declare 1T gas, so none is inside
  the challenge's formal 200M declared-gas condition; the numbers size the
  heaviest workloads the condition can contain (`gasUsed ≤ 200M`), they do
  not formally constrain `K`. A formal in-scope lower bound would require
  running inputs that declare at most 200M gas (for example a declared-gas
  subset of the pinned `tests-zkevm@v21.0.1` corpus).