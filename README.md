# CODEGUARD
### Software Supply-Chain Risk Analyzer

> A software supply-chain risk analysis system for dependency inventory, SBOM generation, and explainable prioritisation of software-component risks.


## 1. Problem

Modern applications rely on direct and transitive dependencies. A project may inherit outdated or vulnerable components several layers deep, making it difficult for developers to understand what is included and which findings deserve attention first.

CODEGUARD explores a developer-focused workflow for dependency visibility and risk triage.

## 2. Project objectives

- Parse dependency manifests and lockfiles for a selected ecosystem.
- Build a transparent inventory of direct and transitive dependencies.
- Produce a Software Bill of Materials (SBOM) in a documented format where feasible.
- Enrich dependency records with vulnerability information from an appropriate public source.
- Prioritise findings using explainable factors rather than severity alone.

## 3. System architecture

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

## 4. Core components

| Component | Responsibility |
|---|---|
| Manifest parser | Read supported dependency files |
| Dependency model | Represent package names, versions, and relationships |
| SBOM output | Export a machine-readable component inventory |
| Advisory lookup | Match packages and versions against a documented vulnerability source |
| Risk triage | Explain prioritisation factors and uncertainty |
| Report | Present actionable findings for developer review |

## 5. Evaluation methodology

The prototype will be tested against small projects with known dependency trees and documented advisory examples. Evaluation will examine parsing correctness, dependency coverage, version matching, duplicate handling, and the clarity of prioritisation explanations.

Vulnerability data can be incomplete or delayed; the tool will report data-source and timestamp context. No scan coverage or detection-rate claims are made yet.

## 6. Technology stack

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

## 8. Scope and design boundaries

CODEGUARD focuses on static analysis of software dependency manifests and lockfiles for a clearly defined package ecosystem. Its scope includes dependency inventory, dependency-relationship analysis, SBOM generation, advisory matching, and explainable prioritisation of findings.

The accuracy and completeness of results depend on supported file formats, available version information, and the freshness and coverage of external vulnerability data. The tool does not perform dynamic application testing, source-code security analysis, exploit validation, or guarantee that a software project is free of vulnerabilities. Findings are intended to support developer review rather than replace it.

---
*Exploring practical visibility and risk prioritisation in software supply chains.*
