# SGS.ai — Product Overview

**AI-Powered Metadata Management, Discovery & Intelligence Platform**  
*Zero-Trust · Air-Gapped · Disconnected · On-Premise*

**AI Research & Engineering:** Alex Mylnikov · Deependra Kumar

---

## 1. What Is SGS.ai?

SGS.ai (Self-Generative Systems AI) is an enterprise-grade, **AI-Powered Metadata Management, Discovery & Intelligence Platform** built for organizations that treat data architecture as a security-critical asset. Inspired by John von Neumann's theory of self-reproducing automata, SGS.ai is designed to autonomously collect, catalog, index, and intelligently search metadata across all data sources within an organization — entirely on-premise, with **zero outbound data flows**.

> 🔒 **Disconnected from the Internet by Design.** SGS.ai operates with no internet connection required — ever. It makes no outbound network calls, sends no telemetry, and contacts no external servers. Your metadata never leaves your network perimeter.

> *"Humans define ideas → AI implements → Systems evolve autonomously."*

---

## 2. The Enterprise Problem

Large enterprises accumulate data across dozens of heterogeneous systems — relational databases (MySQL, MSSQL, PostgreSQL), flat files (CSV), unstructured documents (PDF, Word, Markdown), and scientific datasets (HDF5). Without a unified catalog, organizations face:

| Problem | Business Impact |
|---------|----------------|
| **Fragmented data landscape** | Analysts spend 40–60% of their time just searching for data |
| **No schema visibility** | Broken pipelines, failed audits, and duplicated datasets |
| **Metadata as a security blind spot** | SaaS-based catalog tools silently transmit schema blueprints to vendor clouds |
| **Regulatory exposure** | Incomplete catalogs trigger GDPR (up to €20M) and HIPAA ($1.5M–$2.1M) violations |
| **No semantic search** | Teams cannot query metadata in natural language; discovery is entirely manual |
| **Vendor lock-in** | Every competing solution requires cloud connectivity, external telemetry, or vendor-held encryption keys |

**Metadata is the blueprint of your data.** An attacker who obtains metadata does not need the data itself — they have the complete map of every database, table, column, relationship, and data type in the organization. SGS.ai is the only platform that solves this problem without creating a new risk by sending that blueprint to a third party.

---

## 3. The SGS.ai Solution

### 3.1 End-to-End Metadata Pipeline

```
Data Sources → Automated Collection → Tokenization & Indexing → AI-Powered Discovery → Graph Visualization
```

All processing occurs entirely within the client's network perimeter.

### 3.2 Core Capabilities

#### Multi-Source Metadata Collection
SGS.ai connects to every major enterprise data source through a dedicated **MCP (Metadata Collection Protocol) server**:
- **Relational databases:** MySQL, MSSQL, PostgreSQL — extracts schemas, column types, constraints, foreign keys, row counts, and cardinality estimates
- **File-based sources:** CSV, PDF, Word, Markdown, JSON, YAML, HTML — bulk multi-file upload with structure extraction
- **Unified normalization:** All collected metadata is normalized into a consistent schema regardless of source type

#### Metadata Catalog with Content-Addressed Storage
Every metadata entity — database, table, column, file — is registered in a Redis-backed catalog using a **deterministic SHA-1 content hash** as its unique identity key. This ensures:
- Automatic deduplication across sources
- Tamper-evident storage (any modification changes the hash)
- Full provenance tracking with commit IDs and timestamps

#### AI-Powered Semantic Search
- Natural language queries (e.g., *"Show me all tables containing customer data"*)
- AI translates plain English to graph traversal queries
- Hierarchical relevance scoring: database → table → column → file
- Automatic discovery of related tables through foreign-key chains

#### Probabilistic Analytics (HLLSet Algebra)
Built on a novel **HyperLogLog-based set algebra** engine (Julia-powered):
- Cardinality estimation without full data materialization
- Union, intersection, and difference operations across metadata tokens
- 50% memory reduction vs. traditional set implementations
- Jaccard and cosine similarity metrics for dataset relationship scoring

#### Interactive Graph Visualization
- Force-directed graph rendering of the complete metadata landscape
- Color-coded nodes: databases, tables, columns, files, folders
- Relationship edges: `has_table`, `has_column`, `foreign_key`, `contains_file`
- Interactive exploration with zoom, pan, and node inspection

---

## 4. Platform in Action

The following screenshots demonstrate SGS.ai's two primary user-facing capabilities: the interactive metadata graph after ingesting a multi-table relational database, and the AI-powered semantic search returning ranked results across the full catalog.

### 4.1 Ingested Database Graph

After connecting a data source and running metadata collection, SGS.ai renders the full schema as an interactive force-directed graph. Each node type is color-coded — databases (blue), tables (teal), columns (gray), files (orange) — and edges represent structural relationships (`has_table`, `has_column`, `foreign_key`). Users can zoom, pan, and click any node to inspect its metadata details.

![SGS.ai — Ingested Database Graph Visualization](./assets/graph_visualization.png)

> *Screenshot: Graph view after ingesting the sample e-commerce database (MySQL). Tables `orders`, `customers`, `products`, and `order_items` are shown with their foreign-key relationships as directed edges.*

---

### 4.2 AI-Powered Semantic Search Results

The search interface accepts natural language queries. SGS.ai tokenizes the query, runs probabilistic HLLSet similarity scoring across the full metadata catalog, and returns hierarchically ranked results — databases first, then tables, then individual columns and files — with relevance scores.

![SGS.ai — AI-Powered Semantic Search](./assets/semantic_search.png)

> *Screenshot: Query "show me all tables related to customer orders" returning ranked results across the ingested database catalog, with match scores and source paths displayed.*

---

> **Note for document editors:** Replace the placeholder images above with actual screenshots from the running application.
> - Graph screenshot: open `http://localhost:3000` → Sources → select a database → click **Graph**
> - Search screenshot: open `http://localhost:3000` → Search → enter a natural language query
> - Save screenshots to `docs/assets/graph_visualization.png` and `docs/assets/semantic_search.png`

---

## 5. Architecture

### 5.1 System Components

| Component | Technology | Role |
|-----------|-----------|------|
| **Frontend** | React / TypeScript / Nginx | Web UI — search, graph visualization, source management |
| **Backend API** | FastAPI / Python | Business logic, auth, metadata orchestration |
| **MCP Server** | Python | Source-specific metadata collectors (MySQL, MSSQL, CSV, documents) |
| **Redis** | Redis Stack | Metadata catalog, graph store, semantic index, cache |
| **MySQL** | MySQL 8 | User authentication, role management |
| **HDF5 Server** | Python | Scientific / binary dataset metadata |
| **Julia Engine** | Julia / HLLSets | High-performance probabilistic set operations |

### 5.2 Deployment Architecture (On-Premise)

```
┌─────────────────────────────────────────────────────────┐
│                  CLIENT NETWORK PERIMETER               │
│                                                         │
│  ┌────────────┐  ┌────────────┐  ┌────────────────────┐ │
│  │  Frontend  │  │  Backend   │  │   MCP Server       │ │
│  │  React/    │──│  FastAPI   │──│  Metadata          │ │
│  │  Nginx     │  │  Python    │  │  Collection        │ │
│  │  :3000     │  │  :8000     │  │  :8001             │ │
│  └────────────┘  └─────┬──────┘  └─────────┬──────────┘ │
│                        │                   │            │
│  ┌─────────────────────┴──┐  ┌─────────────┴───────┐    │
│  │    Redis               │  │    MySQL            │    │
│  │  Graph + Search +      │  │  Auth + User Mgmt   │    │
│  │  Metadata Catalog      │  │                     │    │
│  └────────────────────────┘  └─────────────────────┘    │
│                                                         │
│  ┌──────────────────────────────────────────────────┐   │
│  │           Julia Runtime (HLLSets Engine)         │   │
│  └──────────────────────────────────────────────────┘   │
│                        ALL DATA STAYS HERE              │
└─────────────────────────────────────────────────────────┘
```

---

## 6. Security & Compliance

---

> ## 🔒 Key Data Security Feature: Internet-Disconnected (Air-Gapped) Operation
>
> **SGS.ai is fully disconnected from the internet.** This is not a configuration option — it is a foundational architectural guarantee.
>
> - **No outbound network calls** — the platform never contacts external servers, vendor clouds, or license servers
> - **No telemetry or usage tracking** — zero data leaves the organization's network boundary
> - **No internet required to operate** — can run indefinitely in fully isolated, air-gapped environments
> - **Your metadata stays yours** — schema blueprints, table structures, and column definitions never reach a third party
>
> This makes SGS.ai uniquely suitable for **defense, intelligence, healthcare, government, and critical infrastructure** environments where internet connectivity is either prohibited or a security risk.

---

### Zero-Trust Security Model

| Security Layer | Implementation |
|---------------|---------------|
| **Zero data exfiltration** | No outbound network calls; no telemetry; no license verification servers |
| **Air-gap capable** | Entire platform operates without internet connectivity |
| **Encrypted authentication** | JWT (HS256) with client-managed keys; PBKDF2-SHA256 password hashing |
| **Role-Based Access Control** | Admin/user roles enforced at every API endpoint via JWT claims |
| **Content-addressed storage** | SHA-1 hashes on all metadata — tamper-evident by design |
| **Immutable audit trail** | Every operation logged with timestamps, commit IDs, and provenance chains |
| **Full source code delivery** | Clients receive and own the complete source — no obfuscation, no binary blobs |

### Regulatory Alignment
- **GDPR** — Data never leaves the client's jurisdiction; full data residency control
- **HIPAA** — No PHI transmitted externally; full audit trail for compliance verification
- **NIS2 / DORA** — Air-gapped deployment satisfies critical infrastructure requirements
- **ISO 27001** — Content-addressed immutable audit logs support audit evidence requirements

---

## 7. Self-Generative Architecture

SGS.ai's underlying framework is built on von Neumann's automata principles, enabling the system to autonomously evolve:

| Component | Role | Operation |
|-----------|------|-----------|
| **Constructor (A)** | Creates new metadata entities | `A(Y) → Z` |
| **Copier (B)** | Replicates and versions state | `B(Y) → Z` |
| **Controller (C)** | Orchestrates workflows | `C(X,Y) → X(Y)` |
| **Perceptron (D)** | Interfaces with data sources | `D(Y) → Z` |

**Self-Healing Loop:**
```
Collect (D) → Index (A) → Version (B) → Orchestrate (C) → Repeat
```

- Post-upgrade self-diagnostic checks (Redis, HDF5, Julia connectivity)
- Automatic rollback on failure
- Metadata integrity guaranteed across all system updates

---

## 8. Metadata Management in Detail

Large enterprises face a critical metadata problem: data is scattered across heterogeneous sources with no unified catalog to understand what data exists, where it lives, or how it relates to other assets. This lack of visibility leads to duplicated datasets, broken data pipelines, failed audits, and costly manual discovery efforts that can consume weeks of analyst time. SGS.ai solves this through an automated, multi-source metadata management pipeline: a dedicated MCP server connects to each data source and extracts rich structural metadata — table schemas, column types, row counts, foreign-key relationships, and document summaries — using source-specific collectors. This metadata is then normalized into a consistent schema and persisted into a Redis-backed catalog, where every database, table, column, and file is registered with a deterministic SHA-1 content hash as its unique identity key. Semantic search is further enabled by encoding column-level tokens into HyperLogLog-based probabilistic sets, allowing fast similarity queries across the entire metadata graph. The result is a living, self-updating data catalog where any team member or AI agent can instantly discover, navigate, and analyze enterprise data assets — without ever touching the underlying source systems directly.

---

## 9. Licensing & Deployment

| Model | Details |
|-------|---------|
| **License type** | One-time perpetual license — no subscriptions, no renewals |
| **Source code** | Full source code delivered at purchase |
| **Deployment** | On-premise Docker Compose or Kubernetes; no cloud dependency |
| **Support** | Engineering support included; SLA options available |
| **Customization** | Client teams may extend and modify under license terms |

---

## 10. Getting Started

```bash
# Bootstrap in one command
bash bootstrap.sh

# Verify installation
curl http://localhost:8000
# Response: {"message":"Hello, SGS.core!"}
```

Access the web UI at `http://localhost:3000` to begin ingesting data sources and exploring your metadata graph.

---

## 11. Target Enterprise Customers

SGS.ai is purpose-built for organizations where metadata security, regulatory compliance, and data sovereignty are non-negotiable. The following enterprise segments represent the highest-fit customer profiles.

### 11.1 Defense & Intelligence Agencies

| Fit Factor | Detail |
|------------|--------|
| **Primary driver** | Air-gapped, zero-trust operation — no external connectivity ever required |
| **Use case** | Cataloging classified data assets across isolated networks and legacy systems |
| **Key capability** | Full source code delivery enables independent security audit; no vendor callbacks |
| **Compliance** | Satisfies strict data handling requirements (e.g., NIST 800-53, ITAR, NATO standards) |

*Example scenario:* A national intelligence agency manages hundreds of isolated databases across separate classification levels. SGS.ai provides a unified metadata catalog per network segment — enabling analysts to discover assets without cross-network data movement.

---

### 11.2 Healthcare & Life Sciences

| Fit Factor | Detail |
|------------|--------|
| **Primary driver** | HIPAA compliance — PHI metadata must never leave the organization's perimeter |
| **Use case** | Unified discovery across EHR systems, clinical trial databases, lab data, and DICOM repositories |
| **Key capability** | Immutable audit trail with timestamps and commit IDs satisfies HIPAA audit requirements |
| **Compliance** | HIPAA, FDA 21 CFR Part 11, GDPR (for EU clinical data) |

*Example scenario:* A hospital network with 12 independently deployed EHR systems and 200+ data tables cannot answer a simple compliance question: "Where is all patient data stored?" SGS.ai catalogs every schema automatically and answers it in seconds.

---

### 11.3 Financial Services & Banking

| Fit Factor | Detail |
|------------|--------|
| **Primary driver** | Data lineage, governance, and regulatory audit requirements |
| **Use case** | Cross-system metadata discovery across core banking, trading, risk, and reporting platforms |
| **Key capability** | SHA-1 content-addressed hashing provides tamper-evident proof of metadata state at any point in time |
| **Compliance** | GDPR, DORA, MiFID II, Basel III data quality requirements, SOX |

*Example scenario:* A tier-1 bank needs to produce a full data map for a DORA resilience audit in 72 hours. SGS.ai's automated collection and graph visualization deliver the complete catalog without manual schema documentation.

---

### 11.4 Government & Public Sector

| Fit Factor | Detail |
|------------|--------|
| **Primary driver** | Data sovereignty — government data must remain within national borders on government-owned infrastructure |
| **Use case** | Whole-of-government data catalogs spanning ministries, agencies, and legacy systems |
| **Key capability** | One-time perpetual license with full source code — no ongoing vendor dependency or foreign SaaS risk |
| **Compliance** | NIS2, national data localization laws, ISO 27001, eIDAS |

*Example scenario:* A ministry managing 30+ legacy databases from different eras needs a unified catalog for a digital transformation initiative. SGS.ai deploys on existing on-premise infrastructure with no cloud dependency.

---

### 11.5 Critical Infrastructure Operators

| Fit Factor | Detail |
|------------|--------|
| **Primary driver** | Operational technology (OT) environments are physically isolated — no cloud catalog tools are compatible |
| **Use case** | Metadata management for SCADA systems, historian databases, sensor data archives, and operational logs |
| **Key capability** | Air-gapped deployment works in fully disconnected environments; CSV and document collectors handle OT data exports |
| **Compliance** | NIS2, IEC 62443, NERC CIP (energy sector) |

*Example scenario:* A national power grid operator needs to document all data assets across 15 control centers. SGS.ai deploys locally at each site and catalogs historian and SCADA metadata without any internet connectivity.

---

### 11.6 Pharmaceutical & Chemical Manufacturing

| Fit Factor | Detail |
|------------|--------|
| **Primary driver** | Regulatory data integrity requirements across R&D, manufacturing, and quality systems |
| **Use case** | Unified metadata catalog spanning LIMS, ERP, MES, and clinical document management systems |
| **Key capability** | Immutable audit trail and SHA-1 provenance hashing support GxP data integrity validation |
| **Compliance** | FDA 21 CFR Part 11, EU GMP Annex 11, ICH Q10 |

*Example scenario:* A pharmaceutical company undergoing an FDA inspection must demonstrate full data lineage for a drug compound from R&D database through manufacturing to QC. SGS.ai's graph catalog traces the complete chain automatically.

---

### 11.7 Legal & Professional Services

| Fit Factor | Detail |
|------------|--------|
| **Primary driver** | Attorney-client privilege and confidentiality — client data must never touch third-party cloud infrastructure |
| **Use case** | Discovery and cataloging of document repositories, case management systems, and contract databases |
| **Key capability** | Document metadata collector (PDF, Word, Markdown) enables catalog-level search without exposing document content |
| **Compliance** | GDPR, legal professional privilege requirements, ISO 27001 |

*Example scenario:* A global law firm with 500,000+ documents across 20 practice group repositories needs e-discovery support. SGS.ai catalogs document metadata (file name, type, size, extracted keywords) enabling instant discovery without reading privileged content.

---

### 11.8 Telecommunications

| Fit Factor | Detail |
|------------|--------|
| **Primary driver** | Massive, fragmented data landscapes across network, billing, CRM, and OSS/BSS systems |
| **Use case** | Enterprise-wide data catalog to support AI/ML initiatives, regulatory reporting, and customer data governance |
| **Key capability** | HLLSet probabilistic analytics handles cardinality estimation across billions of records without full scans |
| **Compliance** | GDPR, national telecom data retention laws, NIS2 |

*Example scenario:* A tier-1 telecoms operator with 80+ databases across 6 business units cannot track where subscriber data is stored for a GDPR subject access request. SGS.ai discovers and catalogs all relevant schemas in hours.

---

### 11.9 Aviation (Airlines & Airports)

| Fit Factor | Detail |
|------------|--------|
| **Primary driver** | Safety-critical operational data must never be exposed to external vendors or cloud metadata harvesting |
| **Use case** | Unified metadata catalog across reservations, Maintenance-Repair-Overhaul (MRO), flight operations, safety reporting, and ground handling systems |
| **Key capability** | Multi-source collection (MySQL, MSSQL, CSV, documents) covers the mix of modern and legacy systems common in airline IT estates |
| **Compliance** | EASA Part-CAMO, FAA AC 120-78, GDPR (passenger data), IATA data governance standards |

*Example scenario:* An international airline operates 14 separate databases — reservations, MRO, crew scheduling, safety occurrence reporting, and baggage. Compliance auditors need a full map of where passenger PII and safety data reside. SGS.ai catalogs all schemas automatically and produces the audit-ready data map without any data leaving the airline's network.

---

### 11.10 Rail & Mass Transit Operators

| Fit Factor | Detail |
|------------|--------|
| **Primary driver** | Railway operations combine IT and OT systems in air-gapped environments; cloud catalog tools are architecturally incompatible |
| **Use case** | Metadata catalog across ticketing, timetabling, SCADA/signaling, track maintenance, rolling stock management, and safety event systems |
| **Key capability** | Air-gapped deployment and CSV/document collectors handle data exports from legacy OT historian and signaling systems that cannot be connected to any external service |
| **Compliance** | NIS2 (critical infrastructure), ERA (European Union Agency for Railways) TSI requirements, ISO 27001, national railway safety regulations |

*Example scenario:* A national rail operator managing 3,000+ route-km needs to inventory all data assets across 9 legacy operational systems before a digital transformation programme. SGS.ai deploys on-premise at the network operations center and delivers a complete, searchable metadata catalog in days rather than months.

---

### 11.11 Enterprise Customer Summary

| Segment | Primary Driver | Key Regulation | Deployment Model |
|---------|---------------|----------------|-----------------|
| Defense & Intelligence | Air-gap, zero-trust | NIST 800-53, ITAR | Fully isolated on-premise |
| Healthcare | HIPAA compliance | HIPAA, FDA 21 CFR | On-premise hospital/clinic network |
| Financial Services & Banking | Data lineage & audit | DORA, GDPR, SOX | On-premise data center |
| Government | Data sovereignty | NIS2, ISO 27001 | Government-owned infrastructure |
| Critical Infrastructure | OT/air-gap compatibility | NIS2, IEC 62443 | Site-level isolated deployment |
| Pharmaceutical | GxP data integrity | FDA 21 CFR Part 11, EU GMP | On-premise validated environment |
| Legal Services | Client confidentiality | GDPR, legal privilege | On-premise firm infrastructure |
| Telecommunications | Scale & GDPR | GDPR, NIS2 | On-premise data center |
| Aviation | Safety-critical ops, no cloud | EASA, FAA, GDPR | On-premise airline/airport network |
| Rail & Mass Transit | OT/air-gap, NIS2 critical infra | NIS2, ERA TSI, ISO 27001 | On-premise operations center |

---

*SGS.ai Engineering — April 2026*  
*Document Classification: Public*
