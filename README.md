# Awesome-Artifact-Metadata-Management

## Top Artifact Metadata Management Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Artifact Metadata Management, Provenance & Supply-Chain Lineage, SBOM/AI-BOM Catalogs & Schema Registries*  

**Last updated: January 2027**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Artifact Metadata Management**. These tools capture, index, query, and govern rich metadata across software binaries, container images, ML models, training datasets, and CI/CD pipelines—connecting build provenance, SBOM/AI-BOM inventories, cryptographic attestations, vulnerability scan results, ownership, and end-to-end lineage.



**Examples** include JFrog Metadata Server, Atlan, Alation, Collibra, DataHub, Amundsen, OpenMetadata, Sonatype Nexus, Cloudsmith, and Harbor (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, GraphQL/REST metadata servers, software supply-chain metadata graphs (GUAC, Grafeas, in-toto), OCI artifact referrers, and unified data/ML metadata catalogs — ideal for platform engineers, DevSecOps teams, data/MLOps architects, and software supply-chain leads.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## Sector Overview & Market Dynamics

The global artifact and metadata management market (spanning enterprise data catalogs, software supply-chain security, and binary repositories) is estimated at **$12B–$15B+ in 2026–2027**, driven by AI/ML governance, SBOM mandates, and cloud-native DevSecOps adoption. The sector is **moderately fragmented**, with hyperscalers and incumbents (Google, Databricks, JFrog, Collibra) dominating enterprise suites while specialized active-metadata and supply-chain startups (Atlan, Cloudsmith, Acryl Data) compete on developer experience and open standards.

## SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Google Cloud Artifact Analysis](https://google.com)** | Managed metadata storage and vulnerability/attestation tracking service storing container image vulnerabilities, build provenance, and binary authorization notes. | `$0.26/image scan` (initial push; re-scans free) | `0.5 GiB Artifact Registry storage/mo` (no free continuous vuln scanning) | `~$2T+ market cap` (Alphabet) |
| **[Databricks Unity Catalog](https://databricks.com)** | Unified metadata and governance layer for data and AI providing automated column-to-model lineage, custom tags, and discovery across tables, files, and ML artifacts. | `$0.07/DBU` (included free with Premium/Enterprise compute) | Community Edition (non-commercial; production requires paid workspace) | `~$62B valuation` (~$3B ARR) |
| **[Collibra](https://collibra.com)** | Enterprise data and AI governance platform linking business glossaries, regulatory compliance tags, dataset provenance, and registered AI models into an auditable metadata system. | `~$5,000/mo` (est. enterprise starting tier) | Sales-led evaluation / POC (no public free tier) | `~$5.25B valuation` (~$400M+ ARR) |
| **[JFrog Metadata Server (Artifactory & Xray)](https://jfrog.com)** | Centralized metadata service powering JFrog Artifactory and Xray that indexes package properties, build-info, SBOMs, security scan verdicts, and GraphQL dependency lineage across 30+ formats. | `$150/mo` (Pro Plan, 25 GB storage/transfer) | `2 GB storage, 10 GB transfer/mo` (or 14-day Pro trial) | `~$4B+ market cap` (~$428M+ rev) |
| **[Docker Hub & Scout (Artifact Metadata & Attestations)](https://docker.com)** | Container registry and supply-chain intelligence platform indexing OCI image manifests, SBOM layers, SLSA provenance, and base-image lineage. | `$5/mo` (Pro) / `$9/user/mo` (Team) | Personal: `1 private repo, 1 Scout-enabled repo, 100–200 pulls/6h` | `~$2.1B valuation` (~$150M+ ARR) |
| **[Alation](https://alation.com)** | AI-powered enterprise data intelligence and metadata catalog providing behavioral usage insights, lineage tracking, glossary management, and governance across data and AI assets. | `~$2,500/mo` (est. enterprise starting tier) | Sales-led POC / guided demo (no public free tier) | `~$1.7B valuation` (~$150M+ est. rev) |
| **[Sonatype Nexus Repository (Pro & Cloud)](https://sonatype.com)** | Universal binary repository manager capturing component coordinates, license/security metadata, custom attributes, and lifecycle promotion states across build artifacts. | `$1,950/yr` (Cloud) / `$7,500/yr` (Self-hosted) | Community Edition: `40,000 components, 100,000 requests/day` | `~$1.5B+ valuation` (~$200M+ est. rev) |
| **[Atlan](https://atlan.com)** | Active metadata platform and catalog unifying discovery, lineage, ownership, and governance policies across data warehouses, BI tools, vector stores, and AI/ML artifacts. | `~$2,000/mo` (est. enterprise starting tier) | Sales-led POC / guided demo (no public free tier) | `~$750M valuation` (~$50M+ est. rev) |
| **[DataHub Cloud (Acryl Data)](https://datahubproject.io)** | Managed enterprise metadata control plane built on open-source DataHub offering real-time lineage, data/AI contracts, impact analysis, and governance automation. | `~$1,500/mo` (est. managed cloud) | DataHub Core: `Unlimited self-hosted (Apache 2.0)` | `~$100M+ est. valuation` ($35M+ raised) |
| **[Cloudsmith](https://cloudsmith.com)** | Cloud-native universal artifact management platform indexing package metadata, checksums, SLSA provenance attestations, SBOMs, and custom tags across multi-format repositories. | `$149/mo` (Pro Plan, 5 GB storage, 25 GB delivery) | Core Plan: `500 MB storage, 1 GB delivery/mo` (50 GB / 200 GB for OSS) | `~$100M+ est. valuation` ($38M+ raised) |



## Open-Source GitHub Projects



- **[DataHub](https://github.com)**  

  Leading open-source metadata platform featuring a schema-first Metadata Graph, real-time streaming ingestion, end-to-end data/ML lineage, and native MCP server integration.



- **[OpenMetadata](https://github.com)**  

  Unified open-source metadata, discovery, and governance platform built on JSON Schemas supporting 80+ connectors, ML model entities, lineage graphs, and custom property extensions.



- **[Amundsen](https://github.com)**  

  Popular open-source data discovery and metadata engine powered by Neo4j/Atlas that indexes dataset schemas, ownership, popularity scores, and lineage for engineering teams.



- **[Harbor (OCI Artifact & Attestation Metadata)](https://github.com)**  

  CNCF graduated open-source OCI registry storing rich artifact metadata, SBOM attachments, Cosign signatures, Trivy scan reports, and OCI referrer graphs.



- **[GUAC (Graph for Understanding Artifact Composition)](https://github.com)**  

  Open-source supply-chain metadata graph (supported by Google, Kusari, and OpenSSF) aggregating SBOMs, SLSA attestations, VEX documents, and OCI metadata for rapid dependency queries.



- **[Grafeas](https://github.com)**  

  Open-source artifact metadata API specification and server designed to store, query, and audit software supply-chain metadata such as build details, vulnerabilities, and cryptographic attestations.



- **[Apache Atlas](https://github.com)**  

  Extensible open-source metadata management and governance framework providing rich type systems, classification propagation, and lineage tracking across enterprise data ecosystems.



- **[Apache Gravitino (Incubating)](https://github.com)**  

  High-performance, geo-distributed open-source metadata lake unifying relational tables, unstructured filesets, messaging topics, and AI/ML model metadata under one catalog.



- **[Egeria (LF AI & Data)](https://github.com)**  

  Open-source metadata standard and synchronization engine enabling automated peer-to-peer metadata exchange across heterogeneous catalogs, repositories, and DevOps tools.



- **[OpenLineage & Marquez](https://github.com)**  

  Open-source metadata service implementing the OpenLineage standard to collect, version, and visualize job, dataset, and artifact lineage across CI/CD and data pipelines.



- **[ORAS (OCI Registry As Storage)](https://github.com)**  

  CNCF open-source CLI and SDKs for attaching arbitrary JSON metadata, SBOMs, and signatures to container images and AI artifacts via OCI 1.1 Referrers API.



- **[in-toto](https://github.com)**  

  CNCF graduated open-source framework for capturing and cryptographically verifying end-to-end software supply-chain metadata across every build, test, and packaging step.



- **[Dependency-Track (OWASP)](https://github.com)**  

  Intelligent open-source Component Analysis platform that ingests, indexes, and continuously monitors CycloneDX/SPDX SBOM metadata across artifact portfolios.



- **[Apicurio Registry](https://github.com)**  

  Open-source metadata and schema registry for storing, versioning, and validating OpenAPI, AsyncAPI, Avro, Protobuf, and JSON Schema artifacts with rule-based compatibility checks.



- **[KitOps (ModelKits)](https://github.com)**  

  Open-source OCI packaging standard (`Kitfile`) that embeds structured YAML metadata alongside model weights, datasets, and code into a single verifiable registry artifact.



- **[MLflow Tracking & Model Registry](https://github.com)**  

  Open-source MLOps metadata store tracking model parameters, metrics, dataset digests, signatures, tags, and artifact lineage across experiments and production stages.



### Additional Strong Open-Source Options



- **[Syft (Anchore)](https://github.com)** for extracting deep package and file metadata from container images and filesystems into CycloneDX/SPDX SBOMs.

- **[Cosign (Sigstore)](https://github.com)** for signing OCI artifacts and storing verifiable SBOM and SLSA provenance metadata directly alongside images.

- **[DVC (Data Version Control)](https://github.com)** for Git-tracked `.dvc` metadata pointers linking large datasets and model binaries to reproducible pipeline stages.

- **[Pulp Project](https://github.com)** for managing immutable repository versions and rich package metadata across RPM, DEB, PyPI, Container, and File artifacts.

- **[Sonatype Nexus Repository OSS](https://github.com)** for self-hosted binary repository management with searchable component attributes and REST metadata APIs.



**Frameworks for building custom systems**: Combine **DataHub** or **OpenMetadata** (enterprise discovery & lineage graph) with **GUAC + Grafeas** (software supply-chain & SBOM metadata graph), **Harbor + ORAS + Cosign** (OCI artifact & attestation storage), and **OpenLineage / Marquez** (automated pipeline provenance) for an end-to-end open-source artifact metadata management platform.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Artifact metadata management relies on automated CI/CD instrumentation (such as OpenLineage, SLSA provenance, and SBOM generation) to prevent metadata drift; manually maintained catalogs quickly become stale without pipeline integration.
