<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
BITSTREAM-EVIDENCE-CI — repository foundation
-->

<p align="center">
  <img src="docs/assets/bitstream-evidence-ci_header.png" width="1280" alt="Bitstream Evidence CI: Reproducible FPGA build inputs, toolchain and bitstream evidence">
</p>

# Bitstream Evidence CI

[![Repository correctness](https://github.com/anulum/bitstream-evidence-ci/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anulum/bitstream-evidence-ci/actions/workflows/ci.yml)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/anulum)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-anulum-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/anulum)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![REUSE status](https://api.reuse.software/badge/github.com/anulum/bitstream-evidence-ci)](https://api.reuse.software/info/github.com/anulum/bitstream-evidence-ci)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/17572/badge)](https://www.bestpractices.dev/projects/17572)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24981888.svg)](https://doi.org/10.5281/zenodo.24981888)

Bitstream Evidence CI is being built to preserve source-pinned FPGA build attempts, exact tool-reported metrics and independently checked rebuild decisions. This checkout contains repository validation tooling and documentation. Full foundation qualification is in progress. There is no installed build-evidence package, vendor build runner, public build-evidence command or qualified bitstream result.

Bitstream Evidence CI is part of the **SC Neuromorphic Computing Systems** group (SC-NEUROMORPHIC-COMPUTING-SYSTEMS). The [group and project map](docs/ecosystem.md), shared by every repository of the group, shows the whole programme and where this repository sits in it.

<p align="center">
  <a href="docs/ecosystem.md"><img src="docs/assets/sc_neurocore_group_map.svg" width="960" alt="Group map of the SC Neuromorphic Computing Systems programme: every repository and where it sits"></a>
</p>

## Boundary

This project owns the planned complete build-input admission, version-specific adapter, attempt capture, exact report interpretation, rebuild comparison and immutable build-history semantics. Evidence Manifest Toolkit owns shared evidence assembly and verification. Experiment Ledger owns generic experiment storage. Existing source projects retain their RTL, Tcl, generator and CI implementations.

Libero is the first intended vendor adapter. Later Vivado and Quartus adapters need their own actual source, tool, report and output-stage qualification. A synthesis checkpoint, netlist, presence/version probe or screenshot is not a successfully produced final programming artefact.

## Current tooling

Seven repository controls inspect metadata, source attribution, workflows, dependency alignment, native documentation, inventory and preflight orchestration. The selected native-tool bootstrap verifies development executable and licence bytes. The descriptor declares architecture-only maturity and empty implemented domain capability and claim inventories.

Use the exact development environment in [Contributing](CONTRIBUTING.md). Named entry points are make metadata, make source-provenance, make workflows, make dependencies, make docs, make inventory and make licence. Full CI/preflight belongs in CI or an explicitly admitted pre-push environment. See [Validation](VALIDATION.md) for scope and limits.

## Intended evidence

A complete future run binds exact input and environment identities, target and toolchain, a unique attempt, raw required reports, explicit success/failure and final artefact identity. Exact printed timing/resource/power values retain their complete cohorts and units. Release acceptance requires actual independently captured rebuild comparison and an external policy/baseline; recording a failed attempt remains a successful recording operation.

## Documentation and support

[Architecture](ARCHITECTURE.md), [support](SUPPORT.md), [security reporting](SECURITY.md) and [citation metadata](CITATION.cff) describe this checkout's scope. No hosted service, package release, reproducible vendor build, device measurement or performance advantage is claimed.

## Licence

Source is licensed under [AGPL-3.0-or-later](LICENSE). A commercial licence is available through the contact in [NOTICE](NOTICE.md).

<!-- standards:start -->
<!-- tier0v2:hand-written pending-regeneration -->
## Standards

**Implements:** REUSE · SPDX 2.1 · CycloneDX 1.6 · CFF 1.2.0 · OpenSSF Best Practices (passing)

**Practices:** typed (mypy strict) · tested with 100 % statement and branch coverage · CodeQL · Bandit · Gitleaks · dependency-audited · hash-locked dependencies · independently reviewed. Details in [PRACTICES.md](PRACTICES.md); full statement with evidence in [COMPLIANCE.md](COMPLIANCE.md).
<!-- standards:end -->

<p align="center">
  <a href="https://www.anulum.li">
    <img src="docs/assets/protoscience_logo.png" height="44" alt="PROTOSCIENCE">
  </a>
  <br><br>
  <a href="https://www.anulum.li">
    <img src="docs/assets/brand/anulum_aaa_transparent.png" height="70" alt="ANULUM">
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.anulum.li">
    <img src="docs/assets/fortis_studio_logo.jpg" height="70" alt="Fortis Studio">
  </a>
  <br>
  <em>Developed by <a href="https://www.anulum.li">ANULUM</a> / Fortis Studio under PROTOSCIENCE</em>
</p>

## Text and data mining reservation

The rightsholder, Miroslav Šotek (ANULUM), expressly reserves the use of the
works in this repository for text and data mining, including the collection of
this content for, and its use in, training, fine-tuning or evaluating machine
learning and artificial intelligence models, in accordance with Article 4(3) of
Directive (EU) 2019/790 and the national provisions transposing it.

No permission for such use has been granted beyond what the licence in
`LICENSE` grants. This reservation does not change that licence: uses the
licence permits remain permitted on its terms, including its attribution and
share-alike conditions.

Reservation made on 2026-10-19. Requests for permission: contact the
rightsholder through the contact listed in this repository.
