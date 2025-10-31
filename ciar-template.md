# Code Inventory and Analysis Report (CIAR)

## Version History
| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0     | [Insert date] | [Insert name] | [Insert initial version notes] |

## 1. Introduction
### 1.1 Purpose
[Insert purpose: Granular breakdown of codebase for identifying dead code, tech debt, and migration candidates.]

### 1.2 Methodology
[Insert methodology: e.g., static analysis tools: Understand, Structure101]

### 1.3 LOC Metrics
[Insert LOC metrics: total, by language/module. Table.]

| Language/Module | LOC | % of Total |
|-----------------|-----|------------|
| [Insert]       | [Insert] | [Insert] |

## 2. Inventory
### 2.1 File/Module Listing
[Insert listing: Table - path, LOC, dependencies]

| Path | LOC | Dependencies |
|------|-----|--------------|
| [Insert] | [Insert] | [Insert] |

### 2.2 Dependency Map
[Insert dependency map: Describe inbound/outbound; embed graph.]

[Insert graph placeholder: ![Dependency Graph](path/to/graph.png)]

### 2.3 Third-Party Libraries
[Insert libraries: versions, vulnerabilities via OWASP Dependency-Check. Table.]

| Library | Version | Vulnerabilities |
|---------|---------|-----------------|
| [Insert] | [Insert] | [Insert] |

## 3. Analysis Results
### 3.1 Quality Metrics
[Insert metrics: duplication %, complexity scores. Table.]

| Metric | Value | Threshold |
|--------|-------|-----------|
| [Insert] | [Insert] | [Insert] |

### 3.2 Hotspots
[Insert hotspots: top 10% by coupling/cohesion. List.]

### 3.3 Technical Debt Estimation
[Insert estimation: SonarQube debt ratio]

## 4. Recommendations
### 4.1 Refactoring Priorities
[Insert priorities: Bullet list or table.]

### 4.2 Migration Feasibility
[Insert feasibility: e.g., Java to Kotlin scores. Table.]

## 5. Appendices
### A. Tool Outputs
[Insert raw CSV exports: Embed or link.]

### B. Glossary of Metrics
[Insert glossary: Metric - Definition]

**Standards Alignment**: ISO/IEC 42010:2011 (Architecture views), ISO/IEC 25010:2011 (Maintainability).

**Traceability**: [Insert links to other docs]