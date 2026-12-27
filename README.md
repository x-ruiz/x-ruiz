<p align="center">
  <img src="assets/banner.svg" alt="Xavier Ruiz — Data Engineer" width="100%"/>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/x-ruiz/"><img src="https://img.shields.io/badge/LinkedIn-x--ruiz-7C3AED?style=flat-square&logo=linkedin&logoColor=white&labelColor=18181B" alt="LinkedIn"/></a>
  <img src="https://img.shields.io/badge/Focus-Data%20Engineering-7C3AED?style=flat-square&labelColor=18181B" alt="Focus: Data Engineering"/>
  <img src="https://img.shields.io/badge/Clouds-GCP%20%7C%20AWS-52525B?style=flat-square&labelColor=18181B" alt="Clouds: GCP and AWS"/>
</p>

Platform engineer focused on **lakehouse architectures, streaming & batch pipelines, and cloud data platforms** on GCP.

**Currently working on:** a cloud-agnostic Apache Iceberg lakehouse SDK in Java, a GitOps-managed unified data platform on GCP, and AI agents built with Google ADK.

<p>
  <img src="https://img.shields.io/badge/Java-18181B?style=flat-square&logo=openjdk&logoColor=A78BFA" alt="Java"/>
  <img src="https://img.shields.io/badge/Python-18181B?style=flat-square&logo=python&logoColor=A78BFA" alt="Python"/>
  <img src="https://img.shields.io/badge/Go-18181B?style=flat-square&logo=go&logoColor=A78BFA" alt="Go"/>
  <img src="https://img.shields.io/badge/SQL-18181B?style=flat-square&logo=postgresql&logoColor=A78BFA" alt="SQL"/>
  <img src="https://img.shields.io/badge/Apache%20Iceberg-18181B?style=flat-square&logo=apache&logoColor=A78BFA" alt="Apache Iceberg"/>
  <img src="https://img.shields.io/badge/Spark-18181B?style=flat-square&logo=apachespark&logoColor=A78BFA" alt="Spark"/>
  <img src="https://img.shields.io/badge/Kafka-18181B?style=flat-square&logo=apachekafka&logoColor=A78BFA" alt="Kafka"/>
  <img src="https://img.shields.io/badge/Flink-18181B?style=flat-square&logo=apacheflink&logoColor=A78BFA" alt="Flink"/>
  <img src="https://img.shields.io/badge/Airflow-18181B?style=flat-square&logo=apacheairflow&logoColor=A78BFA" alt="Airflow"/>
  <img src="https://img.shields.io/badge/Terraform%20%2F%20OpenTofu-18181B?style=flat-square&logo=terraform&logoColor=A78BFA" alt="Terraform / OpenTofu"/>
  <img src="https://img.shields.io/badge/GCP-18181B?style=flat-square&logo=googlecloud&logoColor=A78BFA" alt="GCP"/>
  <img src="https://img.shields.io/badge/AWS-18181B?style=flat-square&logo=amazonwebservices&logoColor=A78BFA" alt="AWS"/>
  <img src="https://img.shields.io/badge/Docker-18181B?style=flat-square&logo=docker&logoColor=A78BFA" alt="Docker"/>
</p>

<img src="assets/divider.svg" width="100%" alt=""/>

## How I Learn: The Mastery Framework

I organize my learning in **[obsidian-notes](https://github.com/x-ruiz/obsidian-notes)**, a knowledge base built around six engineering categories. Each category is split into focus areas that I use as note tags. Each one also has a *leadership lens*: alongside the technical skill, I think about how I'd guide a team through it.

| Category | Focus areas | Where it shows up in my repos |
|---|---|---|
| **Cloud Infrastructure** | Architecture design, IaC, containers, networking, cloud services | GCP Org bootstrap, Unified data platform, Steam analytics platform, GCP env CLI, container from scratch |
| **Data Processing** | ETL/ELT, big data frameworks, storage, streaming, data quality | Lakehouse SDK, Premier League, F1, CTA tracker, Airflow ETL |
| **Information Security** | Secure coding, authN/Z, secrets management, threat modeling, compliance | KMS-encrypted state, Org Policies & keyless WIF auth in GCP Org bootstrap |
| **Software Engineering** | Design principles & patterns, testing, build & CI/CD | Lakehouse SDK (SPI plugins, Template Method), LeetCode, GRE Compass |
| **System Resiliency** | Observability, fault tolerance, chaos engineering, incident response, DR | *Up next* |
| **AI Engineering** | ML pipelines, agent development, MLOps, ethical AI | Obsidian notes ADK agent, ADK agents & skills in playground-ai-engineering |

Notes and reading → hands-on experiments → real projects. The repos below are the hands-on part.

<img src="assets/divider.svg" width="100%" alt=""/>

## How My Repos Are Organized

Every repo name starts with a prefix that says what stage it's at:

| Prefix | Purpose |
|---|---|
| **`playground-*`** | **Where everything starts.** Incubator monorepos, one per discipline: data, cloud, software, and AI engineering. Here I prototype, write specs, take notes from books and courses, and iterate fast with no pressure to be "done." |
| **`project-*`** | **A self-contained build** with a clear goal and end-to-end scope. An idea graduates from a playground once it has a defined problem, a design, and enough substance to stand on its own. |
| **`foundation-*`** | **The org-level base, one per cloud.** Sets up the cloud organization itself: folders, org policies, keyless CI identity, and encrypted state. Every platform is built on a foundation. |
| **`platform-*`** | **Shared infrastructure built on a foundation.** Services that other projects deploy onto and build on, each with a short acronym (e.g. UDP, USP). They grow out of the `playground-*` repos. |
| **`sdk-*`** | **Standalone libraries.** When a library built in a playground becomes stable enough to publish and version, it moves into its own `sdk-*` repo. |
| **`agent-*`** | **Standalone AI agents.** Self-contained AI agents (e.g., Google ADK) with their own tools, skills, and tests that graduate out of `playground-ai-engineering`. |
| `tutorial-*` | Short, focused exercises for learning a single concept. |

**Foundations vs. platforms:** a *foundation* is set up once per cloud and owns the organization-level base. *Platforms* are built on top of a foundation and deliver a capability, such as data (UDP) or secrets (USP). Platforms are named for what they do, not the technology behind them; a foundation is named for the cloud it sets up (e.g. `foundation-google-cloud`, GCF).

```mermaid
%%{init: {"theme": "base", "themeCSS": "svg { background-color: #09090B !important; border-radius: 8px; }", "themeVariables": {"darkMode": true, "background": "#09090B", "mainBkg": "#18181B", "textColor": "#F4F4F5", "primaryColor": "#18181B", "primaryTextColor": "#F4F4F5", "primaryBorderColor": "#7C3AED", "lineColor": "#A855F7", "secondaryColor": "#16141F", "tertiaryColor": "#0F0F14", "edgeLabelBackground": "#18181B", "clusterBkg": "#0F0F14", "clusterBorder": "#52525B", "titleColor": "#D8B4FE", "fontFamily": "Inter, ui-sans-serif, system-ui, -apple-system, sans-serif", "fontSize": "13px"}, "flowchart": {"curve": "basis", "nodeSpacing": 42, "rankSpacing": 56, "padding": 14}}}%%
flowchart LR
    subgraph Knowledge["1. Knowledge Base"]
        N[("obsidian-notes\nMastery Framework · 6 Pillars\nStudy, Specs & Plan")]
    end

    subgraph Incubator["2. Discipline Monorepos"]
        P["playground-*\nData · Cloud · Software · AI Monorepos\nPrototype & Iterate · Self-Contained"]
    end

    subgraph Graduated["3. Standalone Repositories"]
        PR["project-*\nEnd-to-End Builds\nClear Problem & Scope"]
        FD["foundation-*\nOrg-Level Base · One per Cloud\nOrgs · Policies · Keyless CI"]
        PL["platform-*\nShared Platforms\nBuilt on a Foundation"]
        SDK["sdk-*\nVersioned Libraries\nPublished & Reusable"]
        AG["agent-*\nStandalone AI Agents\nADK Tools, Skills & Workflows"]
    end

    N -->|"concepts & specs"| P
    P ==>|"clear goal & scope"| PR
    P ==>|"org foundation"| FD
    P ==>|"shared infrastructure"| PL
    FD -.->|"underpins"| PL
    P ==>|"reusable library"| SDK
    P ==>|"standalone agent"| AG
    PL -.->|"hosts"| PR
    SDK -.->|"used by"| PR
    SDK -.->|"used by"| PL
    PR -.->|"lessons learned"| N
    AG -.->|"stages notes"| N

    classDef core fill:#2E1065,stroke:#A855F7,stroke-width:2px,color:#F5F3FF
    classDef service fill:#18181B,stroke:#7C3AED,stroke-width:1.5px,color:#F4F4F5
    classDef store fill:#09090B,stroke:#C084FC,stroke-width:1.5px,color:#EDE9FE

    class P core
    class N store
    class PR,FD,PL,SDK,AG service

    style Knowledge fill:#18181B,stroke:#52525B,stroke-width:1.25px,stroke-dasharray:5 4,color:#A1A1AA
    style Incubator fill:#16141F,stroke:#6D28D9,stroke-width:1.25px,stroke-dasharray:4 3,color:#C4B5FD
    style Graduated fill:#0F0F14,stroke:#52525B,stroke-width:1.5px,color:#D8B4FE
```

Each project inside a playground is self-contained, with no imports across projects. That way it can be split out into its own repo, along with its CI workflows, when it's ready.

<img src="assets/divider.svg" width="100%" alt=""/>

## Playgrounds

| Repo | What's inside |
|---|---|
| [playground-data-engineering](https://github.com/x-ruiz/playground-data-engineering) | The Lakehouse SDK, a weather pipeline, and notes from *Spark: The Definitive Guide* and *Taming Big Data* |
| [playground-cloud-engineering](https://github.com/x-ruiz/playground-cloud-engineering) | Infrastructure-as-code and GitOps patterns. Graduated: [`foundation-google-cloud`](https://github.com/x-ruiz/foundation-google-cloud) and [`platform-unified-data`](https://github.com/x-ruiz/platform-unified-data) |
| [playground-software-engineering](https://github.com/x-ruiz/playground-software-engineering) | Application and software design prototypes. Graduated: [`project-gre-compass`](https://github.com/x-ruiz/project-gre-compass) |
| [playground-ai-engineering](https://github.com/x-ruiz/playground-ai-engineering) | Google ADK agents and agent skills |
| [playground-information-security](https://github.com/x-ruiz/playground-information-security) | Secrets management and identity: the Unified Secrets Platform (USP, backed by Infisical with keyless GitHub OIDC) |

## Projects

### Data Engineering
| Project | What it does | Stack |
|---|---|---|
| [project-premier-league-analytics](https://github.com/x-ruiz/project-premier-league-analytics) | Ingests Premier League stats from a football API into GCS as Avro, transforms them into team and player tables, and serves a dashboard. Ingestion schedules are managed with Terraform. | Java, Avro, Jib, GCS, Terraform |
| [project-formula-1-wc-analytics](https://github.com/x-ruiz/project-formula-1-wc-analytics) | Historical F1 championship dashboards. Airflow ETL loads Kaggle data into GCS as Parquet and enriches it with city population data. Built for UChicago Applied Data Analytics. | Python, Airflow (Astro), Pandas, GCS, Parquet |
| [project-cta-tracker](https://github.com/x-ruiz/project-cta-tracker) | Streams real-time transit data: a Python producer publishes to Kafka and a Flink job consumes it. | Python, Kafka, Flink, Java |
| [project-market-data-airflow-etl](https://github.com/x-ruiz/project-market-data-airflow-etl) | Airflow DAGs that extract and process market data. | Python, Airflow |
| [project-apple-analysis](https://github.com/x-ruiz/project-apple-analysis) | An introductory extract → transform → load pipeline built with factory-pattern classes, run on Databricks. | Python, PySpark, Databricks |
| [sdk-lakehouse](https://github.com/x-ruiz/sdk-lakehouse) | Java SDK for declarative GitOps of lakehouse namespaces and tables across Apache Iceberg catalogs (local Docker + MinIO, AWS REST, GCP BigLake) via YAML specs and a `ServiceLoader` catalog SPI. | Java 17, Maven, Apache Iceberg, MinIO, BigLake |

### Cloud & Platform Engineering
| Project | What it does | Stack |
|---|---|---|
| [foundation-google-cloud](https://github.com/x-ruiz/foundation-google-cloud) | **GCF (Google Cloud Foundation)**, the base every GCP platform builds on. Generalized OpenTofu GCP Organization bootstrap: Seed project, Cloud KMS-encrypted GCS state, multi-folder & Org Policies, and per-folder keyless GitHub Actions WIF. | OpenTofu, GCP, Cloud KMS, WIF, GitHub Actions |
| [platform-unified-data](https://github.com/x-ruiz/platform-unified-data) | GCP unified data platform: separately released platform and domains stacks, keyless GitOps CI/CD with tag-promoted `dev` → `uat` → `prod`, and per-domain Bronze lakehouse storage (BigLake Iceberg catalog, BigQuery connection) onboarded from `domain.yaml` manifests. | OpenTofu, Terragrunt, GCP, BigLake, WIF, GitHub Actions |
| [platform-unified-app](https://github.com/x-ruiz/platform-unified-app) | **UAP (Unified App Platform)**, a GCP platform for deploying software projects quickly, built on the foundation. Bootstrapping; spec roadmap in its `OVERVIEW.md`. | OpenTofu, Terragrunt, GCP |
| [project-steam-analytics-platform](https://github.com/x-ruiz/project-steam-analytics-platform) | A Steam gaming analytics app with a Go (Gin) API, a React + Nivo charts frontend, and GCP infrastructure provisioned with Terraform. | Go, React, Terraform, GCP |
| [project-go-image-uploader](https://github.com/x-ruiz/project-go-image-uploader) | A containerized web app for uploading images to Google Cloud Storage. | Go, Gin, GCS, Docker |
| [cli-gcp-environment-configuration](https://github.com/x-ruiz/cli-gcp-environment-configuration) | A Python CLI that automates setting up a new GCP project environment. | Python, GCP |
| [backstage-ansible-awx](https://github.com/x-ruiz/backstage-ansible-awx) | A Backstage developer-portal plugin that integrates Ansible AWX. | TypeScript, Backstage |

### Software Engineering
| Project | What it does | Stack |
|---|---|---|
| [project-gre-compass](https://github.com/x-ruiz/project-gre-compass) | A local, AI-driven GRE prep analyzer. Upload graded practice sets (PDF or screenshots) and it logs scores and topics, explains why each miss happened, keeps a test-day study guide, and charts causes and strengths. Google sign-in with separate data per account. Built spec-first. | Python, FastAPI, SQLite, Claude API, Google OAuth |

### AI Engineering
| Project | What it does | Stack |
|---|---|---|
| [agent-obsidian-notes](https://github.com/x-ruiz/agent-obsidian-notes) | Google ADK URL-driven agent and bundled skill that turns YouTube videos, engineering blogs, and technical docs into Mastery Framework Obsidian notes or targeted Update Drafts. | Python, Google ADK, Gemini, SQLite, uv |

## Tutorials & Learning

| Repo | What it covers |
|---|---|
| [obsidian-notes](https://github.com/x-ruiz/obsidian-notes) | The Mastery Framework knowledge base described above |
| [tutorial-go-container-from-scratch](https://github.com/x-ruiz/tutorial-go-container-from-scratch) | A minimal container runtime in Go, built from Linux namespaces, cgroups, and chroot |
| [tutorial-go-url-shortener](https://github.com/x-ruiz/tutorial-go-url-shortener) | A URL shortener HTTP service in Go |
| [tutorial-tf-website-bucket](https://github.com/x-ruiz/tutorial-tf-website-bucket) | Hosting a static website from a cloud bucket provisioned with Terraform |
| [tutorial-hadoop-word-count](https://github.com/x-ruiz/tutorial-hadoop-word-count) | The classic Hadoop MapReduce word count |
| [gcp-associate-cloud-engineer-course](https://github.com/x-ruiz/gcp-associate-cloud-engineer-course) | Course material and code for the GCP Associate Cloud Engineer certification |
| [leetcode](https://github.com/x-ruiz/leetcode) | Algorithm practice in Go |
| [resources](https://github.com/x-ruiz/resources) | Cheat sheets and reference links |

<details>
<summary><b>Sunset projects</b></summary>

- [project-ps5-trophy-tracker](https://github.com/x-ruiz/project-ps5-trophy-tracker): a proof of concept for a PlayStation trophy tracker (JavaScript, Cloud Functions). It was sunset because the unofficial PSN API's authentication broke.

</details>

<img src="assets/divider.svg" width="100%" alt=""/>

<p align="center">
  <a href="https://www.linkedin.com/in/x-ruiz/"><img src="https://img.shields.io/badge/Connect%20on%20LinkedIn-7C3AED?style=for-the-badge&logo=linkedin&logoColor=white" alt="Connect on LinkedIn"/></a>
</p>
