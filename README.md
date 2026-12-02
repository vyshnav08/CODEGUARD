# CODEGUARD
### Software Supply-Chain Risk Analyzer

> A proof-of-concept tool for inspecting software dependency metadata, producing an SBOM-oriented inventory, and prioritising dependency risks for developer review.

**Status:** In design · Proof of concept planned

## 1. Problem

Modern applications rely on direct and transitive dependencies. A project may inherit outdated or vulnerable components several layers deep, making it difficult for developers to understand what is included and which findings deserve attention first.

CODEGUARD explores a developer-focused workflow for dependency visibility and risk triage.

## 2. Project objectives

- Parse dependency manifests and lockfiles for a selected ecosystem.
- Build a transparent inventory of direct and transitive dependencies.
- Produce a Software Bill of Materials (SBOM) in a documented format where feasible.
- Enrich dependency records with vulnerability information from an appropriate public source.
- Prioritise findings using explainable factors rather than severity alone.

## 3. Proposed architecture

```mermaid
flowchart TD
    A[Project manifests and lockfiles] --> B[Dependency parser]
    B --> C[Dependency graph]
    C --> D[Component inventory / SBOM]
    D --> E[Vulnerability data]
    E --> F[Risk prioritisation]
    F --> G[Developer report]
    H[Configuration and policy] --> F
```

## 4. Planned proof-of-concept features

| Component | Responsibility |
|---|---|
| Manifest parser | Read supported dependency files |
| Dependency model | Represent package names, versions, and relationships |
| SBOM output | Export a machine-readable component inventory |
| Advisory lookup | Match packages and versions against a documented vulnerability source |
| Risk triage | Explain prioritisation factors and uncertainty |
| Report | Present actionable findings for developer review |

## 5. Evaluation plan

The prototype will be tested against small projects with known dependency trees and documented advisory examples. Evaluation will examine parsing correctness, dependency coverage, version matching, duplicate handling, and the clarity of prioritisation explanations.

Vulnerability data can be incomplete or delayed; the tool will report data-source and timestamp context. No scan coverage or detection-rate claims are made yet.

## 6. Proposed technology

- Python
- Standard package-manifest formats for the selected ecosystem
- JSON and an SBOM format such as CycloneDX
- Public vulnerability/advisory data sources
- pytest

The initial version will deliberately support a limited ecosystem rather than claiming universal package-manager coverage.

## 7. Roadmap

- [ ] Choose the first package ecosystem to support
- [ ] Define supported manifest and lockfile formats
- [ ] Implement dependency parsing and graph construction
- [ ] Generate an initial SBOM
- [ ] Integrate a documented vulnerability data source
- [ ] Add explainable risk prioritisation
- [ ] Test against known dependency examples
- [ ] Document coverage gaps and false-positive cases

## 8. Scope and limitations

CODEGUARD is intended for defensive software maintenance. It will analyse dependency metadata and report risks; it is not an exploit tool, malware scanner, or guarantee that a project is secure. Findings require human review and should be interpreted in the context of how a dependency is used.

## 9. Current state

This repository currently documents the project concept and implementation plan. Source code, screenshots, and measured results will be added as development progresses.

---
*Exploring practical visibility and risk prioritisation in software supply chains.*
