# atom, chen and atom-tools facts for dep-scan's new analyzers

| | |
| --- | --- |
| Epic | https://github.com/AppThreat/atom/issues/441 |
| Owner | @prabhu |
| AI use | Auto |
| Corpus | none; each deliverable adds fixtures to the repository it lands in |

## Why

dep-scan's memory-safety and cryptography analyzers ([depscan-v7-memory-safety.md](https://github.com/owasp-dep-scan/.github/blob/main/plans/depscan-v7-memory-safety.md), [depscan-v7-crypto.md](https://github.com/owasp-dep-scan/.github/blob/main/plans/depscan-v7-crypto.md)) read atom's findings and slices. On 2026-12-06 AI agents checked atom, chen and atom-tools main for what those analyzers need and found six gaps.

- `atom memory-safety` writes `rule`, a `"CWE-787"` string and a 64-hex fingerprint with an occurrence counter, while the shared plugin contract ([cdxgen-plugins-bin#171](https://github.com/cdxgen/cdxgen-plugins-bin/issues/171), closed without atom) uses `ruleId`, an integer CWE and a 16-hex fingerprint, so C and C++ findings cannot be compared or baselined like the others.
- `.cu` units are preprocessed as host C++ and device code is skipped without a trace in `--parse-report` (`toolchains.json` notes it), so a CUDA project looks fully assessed.
- Python's native boundaries (`ctypes`, `cffi`, extension module loading) and JVM bytecode's (`native` methods, `sun.misc.Unsafe`, JNA, FFM restricted methods in dependency jars) have no producer.
- chen's `PiiTagsPass` tags `sensitive-data`, `pii-*`, `phi-*` and `pci-*`, but atom applies it only to JVM front ends, so a harvest-now-decrypt-later view has no data classification for Python, JavaScript, PHP, Ruby, C or C++.
- Only dosai flags a MAC, hash or signature compared with an early-exit comparison; chen has no tag for it in the languages it reads.
- atom-tools `crypto-reach` joins dosai, rusi, golem and kosi, but not scalasem or atom's own crypto records.

## Scope

Output shapes, coverage entries, tags and joins that dep-scan reads. New memory-safety rules for device code are a later step after the coverage entry.

## Deliverables

Milestones: atom and chen v5.0.0 unless stated.

### D1. Memory-safety findings in the shared contract

[atom#442](https://github.com/AppThreat/atom/issues/442). `atom memory-safety --format contract`, or a documented mapping in `MemorySafetyFinding.json.md`, producing `ruleId`, an integer `cwe` and the contract fingerprint, with no source text in notes. Done when atom's output for the plugins' golden finding validates against `scripts/memsafe/finding.schema.json` in cdxgen-plugins-bin.

### D2. CUDA device code reported in the parse report

[chen#364](https://github.com/AppThreat/chen/issues/364). A skipped `__global__` or `__device__` body is a `partial` unit with a reason; OpenCL and HIP files are listed as not read. Parsing device code is a later step.

### D3. Python native boundaries

[atom#443](https://github.com/AppThreat/atom/issues/443). Tags and usage records for `ctypes.CDLL`, `cdll.LoadLibrary`, `ctypes.memmove`, `string_at`, `cast`, `from_address`, `cffi.FFI().cdef`, `dlopen` and `buffer`, and imports of extension modules.

### D4. Native and `Unsafe` inventory for JVM bytecode dependencies

[atom#444](https://github.com/AppThreat/atom/issues/444). `native` methods, `sun.misc.Unsafe` and `jdk.internal.misc.Unsafe` calls, JNA `Native.load` and FFM `Linker` and `MemorySegment.reinterpret` in dependency jars, with the jar's purl, through the SootUp front end.

### D5. Sensitive-data tags on every front end

[atom#445](https://github.com/AppThreat/atom/issues/445). `PiiTagsPass` and the privacy-flow collector for Python, JavaScript and TypeScript, PHP, Ruby, C and C++, with precision measured on fixtures.

### D6. Non-constant-time comparison tags

[chen#365](https://github.com/AppThreat/chen/issues/365). Tags for a MAC, hash or signature compared with `Arrays.equals`, `==` on `hmac.digest`, `===` and similar, and none when the constant-time helper (`MessageDigest.isEqual`, `hmac.compare_digest`, `crypto.timingSafeEqual`) is used or the compared value is not a MAC.

### D7. scalasem and atom inputs to `crypto-reach`

[atom-tools#113](https://github.com/AppThreat/atom-tools/issues/113). atom-tools joins scalasem's crypto records and atom's structured crypto records ([atom#431](https://github.com/AppThreat/atom/issues/431)) to entry points, each with its own granularity label. Milestone: the next atom-tools release.

## Order of work

dep-scan 7.0.0 takes the memory-safety analyzer, post-quantum readiness and crypto reachability (the maintainer's choice on 2026-12-06). D1, D2, D3 and D7 are what it reads. D5 (sensitive-data tags) feeds the harvest-now-decrypt-later view and D6 (constant-time tags) the crypto side-channel grading, both after 7.0.0, so they are Horizon Later with no milestone, as D4 already was.

D1, D2 and D7 first; D3 to D6 are independent.

## Risks and open questions

- **PII tags are heuristics.** Name and value matching has limited precision; D5 measures it and dep-scan shows the classification as evidence, not as a fact about the data.
- **Bytecode inventories can be large.** D4 reports counts per jar with the call sites behind a flag.

## Outcome

Filled in when the work ends.
