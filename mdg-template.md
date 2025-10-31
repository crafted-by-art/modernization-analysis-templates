# Microservices Decomposition Guide (MDG)

## Version History
| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0     | [Insert date] | [Insert name] | [Insert initial version notes] |

## 1. Introduction
### 1.1 Purpose and Scope
[Insert purpose and scope: e.g., target: 50-100 services from 1M LOC]

### 1.2 Prerequisites
[Insert prerequisites: reference MDS docs]

### 1.3 Decomposition Principles
[Insert principles: e.g., Single Responsibility, Loose Coupling via Conway's Law. Bullets.]

### 1.4 Tools
[Insert tools: e.g., Structurizr for modeling, EventStorming workshops]

## 2. Domain Analysis
### 2.1 Ubiquitous Language Glossary
[Insert glossary: terms from BPUCD. Table.]

| Term | Definition |
|------|------------|
| [Insert] | [Insert] |

### 2.2 Bounded Contexts Identification
[Insert identification: table - context name, core domains from ERDs/DFDs]

| Context Name | Core Domains |
|--------------|--------------|
| [Insert]    | [Insert]    |

### 2.3 Subdomain Mapping
[Insert mapping: core/supporting/generic; prioritize by business value from SORD. Table.]

## 3. Service Decomposition
### 3.1 Candidate Services Inventory
[Insert inventory: table - service name, LOC extracted, dependencies from CIAR]

| Service Name | LOC Extracted | Dependencies |
|--------------|---------------|--------------|
| [Insert]    | [Insert]     | [Insert]    |

### 3.2 Boundary Definition
[Insert boundaries: UML context maps; anti-corruption layers for legacy. Embed diagram.]

### 3.3 Patterns Applied
[Insert patterns: e.g., Strangler Fig for incremental extraction; table with rationale]

| Pattern | Rationale | Application |
|---------|-----------|-------------|
| [Insert] | [Insert] | [Insert] |

## 4. Data and Integration Strategy
### 4.1 Database-per-Service
[Insert strategy: from DMFD; eventual consistency via CQRS/ES]

### 4.2 API Contracts
[Insert contracts: OpenAPI specs for inter-service comms]

### 4.3 Event-Driven Flows
[Insert flows: Kafka/RabbitMQ mappings from data flows]

## 5. Migration Roadmap
### 5.1 Phasing
[Insert phasing: waves - e.g., Wave 1: low-risk CRUD services; embed Gantt chart.]

### 5.2 Testing and Deployment
[Insert testing: contract testing, CI/CD pipelines]

### 5.3 Metrics for Success
[Insert metrics: e.g., deployment frequency, MTTR. Table.]

## 6. Risks and Governance
### 6.1 Decomposition Risks
[Insert risks: e.g., distributed transactions; from RGAR. Table.]

### 6.2 Service Ownership Matrix
[Insert matrix: teams per context. Table.]

| Service/Context | Owner Team | Responsibilities |
|-----------------|------------|------------------|
| [Insert]       | [Insert]  | [Insert]        |

### 6.3 Review Cadence
[Insert cadence: quarterly architecture fitness functions]

## 7. Appendices
### A. Workshop Outputs
[Insert outputs: EventStorming sticky notes digitized. Embed or list.]

### B. Prototype Examples
[Insert examples: e.g., one extracted service PoC. Links or descriptions.]

### C. Traceability to MDS
[Insert traceability: e.g., service X from module Y in CIAR. Table.]

**Standards Alignment**: DDD (Ubiquitous Language, Bounded Contexts), ISO/IEC 42010:2011 (views for service architecture), UML 2.5.1 for service diagrams.

**Traceability**: [Insert links to MDS docs]