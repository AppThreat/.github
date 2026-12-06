# vulnerability-db: kernels, runtimes, GPU drivers and C functions

| | |
| --- | --- |
| Epic | https://github.com/AppThreat/vulnerability-db/issues/326 |
| Owner | @prabhu |
| AI use | Auto |
| Corpus | none; each deliverable adds search fixtures to vulnerability-db's tests |

## Why

dep-scan is adding analyzers for host and container escape, CPU, memory and GPU side channels, and memory safety ([depscan-isolation.md](https://github.com/owasp-dep-scan/.github/blob/main/plans/depscan-isolation.md), [depscan-hardware-isolation.md](https://github.com/owasp-dep-scan/.github/blob/main/plans/depscan-hardware-isolation.md), [depscan-v7-memory-safety.md](https://github.com/owasp-dep-scan/.github/blob/main/plans/depscan-v7-memory-safety.md)). They need vulnerability-db to match things it was not built around: the kernel a host runs, the container runtimes and GPU drivers installed from vendors' repositories, and, for C and C++ libraries, the functions an advisory affects.

On 2026-12-06 AI agents probed the full database built on 2026-12-05:

- **Kernels.** `VDB_IGNORE_LINUX_KERNEL` is on by default and NVD's operating-system and hardware CPEs are dropped (`vdb/lib/nvd.py`), so only distro kernel rows exist. A host with a cloud-vendor, custom, Talos or Bottlerocket kernel cannot be matched at all. The same CPE rule drops VMware ESXi, so CVE-2025-22224 matches Workstation but not ESXi.
- **Vendor repositories.** `docker-ce`, `containerd.io`, `nvidia-container-toolkit`, `libnvidia-container1` and the `pkgs.k8s.io` `kubelet` packages are not distro packages, so distro feeds have no rows for them and a BOM probe matched none. Their advisories exist under `pkg:golang/...`, `pkg:docker/engine` and `pkg:generic/nvidia/...`. CVE-2025-23266 (NVIDIA Container Toolkit) has apk, golang and rpm rows only, so an Ubuntu host that installs the toolkit from NVIDIA's apt repository is not matched.
- **Gaps for landmark escapes.** CVE-2019-5736 (runc), CVE-2016-5195 (Dirty COW) and CVE-2025-9074 (Docker Desktop) return no rows, and CVE-2026-119101 (runc, published only as GHSA-g2c3-j8g3-7gpw) has three distro rows and no Go row.
- **NVIDIA drivers.** NVD pairs the driver CPE with an operating-system CPE; vulnerability-db drops the operating-system part and merges the Linux and Windows ranges under `pkg:generic/nvidia/gpu_display_driver`. A fixed Linux 535.309.01 driver then falls in the Windows range `>=535 <539.72` (CVE-2025-33221, CVE-2026-24182, CVE-2026-24187, CVE-2026-24190). NVIDIA coverage also thins after 2023 (9, 1 and 11 CVEs on the driver purls for 2024, 2025 and 2026, while NVIDIA's bulletins list far more), and CVE-2025-33217 and CVE-2025-33218 are missing.
- **C functions.** `affected_symbols` is mostly empty for C libraries, because CNAs rarely fill `programRoutines`, so dep-scan cannot tell whether a project calls the function a C advisory names.

## Scope

Matching and data for kernels, container runtimes, GPU drivers and toolkits, and derived affected functions for C and C++ advisories. Collecting the facts that carry these identifiers is cdxgen's, cdx-hbom's and blint's work ([cdxgen-isolation-facts.md](https://github.com/cdxgen/.github/blob/main/plans/cdxgen-isolation-facts.md)).

## Approach

Nothing here changes what an application scan matches by default. The upstream kernel is a separate flavor or shard, so application databases keep their size. Aliases from vendor-repository packages to upstream advisories are a small documented table with a version transform, applied only when the package's origin is that vendor. Platform-specific ranges keep their platform, and a query without one returns both with a flag saying so. Derived data, such as functions taken from a fix commit's diff, is labelled as derived with its source, and a record without a fix commit carries none.

## Deliverables

### D1. The upstream kernel in an opt-in flavor

[vulnerability-db#327](https://github.com/AppThreat/vulnerability-db/issues/327). The kernel CNA's CVE records carry semver ranges per stable branch; ingest them as `vers:generic` ranges on `pkg:generic/linux` in a `kernel` flavor or shard. Done when `pkg:generic/linux@6.6.30` reports CVE-2024-1086 as fixed and `@6.6.14` as affected from that flavor, and the default `full` flavor is unchanged in size.

### D2. Vendor-repository packages of runtimes and NVIDIA tools

[vulnerability-db#328](https://github.com/AppThreat/vulnerability-db/issues/328). A documented alias table from `docker-ce`, `containerd.io`, `nvidia-container-toolkit`, `libnvidia-container1`, `cuda-*`, `nvidia-driver-*`, `kubelet` and `kubeadm` (by package name and repository origin) to their upstream purls, with version transforms such as `5:24.0.0-1~ubuntu.22.04~jammy` to `24.0.0`. Done when an Ubuntu BOM with those packages at known-vulnerable versions matches CVE-2024-21626 (through the runc bundled in `containerd.io`), CVE-2024-0132, CVE-2025-23266 and CVE-2023-5528, and fixed versions match nothing.

### D3. Landmark escape CVEs and repository-only advisories

[vulnerability-db#329](https://github.com/AppThreat/vulnerability-db/issues/329). Ingest the runc, containerd and moby repository advisories, extend the app-ecosystem floor exemption to their Go rows, and keep operating-system CPEs for hypervisors (ESXi) that no distro feed owns. Done when CVE-2019-5736, CVE-2016-5195, CVE-2025-9074, CVE-2026-119101 and ESXi's CVE-2025-22224 each return at least one upstream row.

### D4. NVIDIA driver ranges kept apart by operating system

[vulnerability-db#330](https://github.com/AppThreat/vulnerability-db/issues/330). Keep the platform from NVD's AND node as a qualifier the search honours (`?os=linux`) or as separate prefixes. Done when `pkg:generic/nvidia/gpu_display_driver@535.309.01?os=linux` returns none of the four CVEs above and `@535.288.01?os=linux` returns all four.

### D5. NVIDIA advisories from NVIDIA's own CVE records

[vulnerability-db#331](https://github.com/AppThreat/vulnerability-db/issues/331). NVIDIA is a CNA and publishes affected products and versions in its CVE 5 records; ingest them for the GPU display driver, vGPU, the CUDA toolkit and the container toolkit, split by operating system. Done when the CVEs of the January, May and September 2026 driver bulletins resolve for releases before and after their fixes.

### D6. Affected functions for C and C++ advisories from fix commits

[vulnerability-db#332](https://github.com/AppThreat/vulnerability-db/issues/332). For OSV and GHSA records that name a fix commit, derive the functions the fix's hunks touch and store them as derived `affected_symbols` with their source. Done when a sample of C CVEs with fix commits (for example zlib's CVE-2022-37434 and `inflateGetHeader`) carries derived symbols labelled as such, and a CVE without a fix commit carries none.

## Order of work

D1 to D5 serve dep-scan's isolation and hardware-isolation analyzers, which come after dep-scan 7.0.0 (the maintainer's choice on 2026-12-06), so the epic and those issues are Horizon Later with no milestone. D4 also fixes wrong NVIDIA driver matches that users see today and can be taken up on its own. D6 serves the memory-safety analyzer and was already Horizon Later.

D4 and D2 first, because they fix wrong and missing matches on data vulnerability-db already has. D1, D3 and D5 next. D6 is independent.

## Risks and open questions

- **Kernel CVE volume.** The kernel CNA assigns thousands of CVEs a year. The flavor is opt-in, and dep-scan groups kernel findings by subsystem.
- **Backports.** Upstream ranges are wrong for distro kernels. The kernel flavor applies only to `pkg:generic/linux`, never to distro kernel packages.
- **Aliases go stale.** Each alias row names the vendor repository and the date it was checked, and a test fails when a vendor changes its package naming.
- **Derived symbols are approximate.** A fix can touch helper functions that are not the vulnerable one. They are labelled derived so consumers can treat them as weaker than a CNA's own list.

## Outcome

Filled in when the work ends.
