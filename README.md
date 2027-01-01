# Awesome-Search-Observability-Security-Suite

## Top Search, Observability & Security Suite Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Unified Telemetry Platforms, Security Analytics & Self-Hosted Observability Stacks*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Search, Observability & Security Suites**. These platforms converge logs, metrics, traces, and security events into a single queryable layer—replacing fragmented tools with unified search, dashboards, alerting, and increasingly AI-assisted investigation.

**Examples** include Elastic Stack, Splunk Cloud, Datadog, Dynatrace, New Relic, Grafana Cloud, Sumo Logic, Logz.io, Coralogix, SolarWinds Observability, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the engine and platform layers**. **OpenObserve** is a single-binary Rust platform covering logs, metrics, traces, RUM, dashboards, and alerts—claiming **140× lower storage costs than Elasticsearch** with Parquet columnar storage [citation:5][citation:14]. **SigNoz** is an OpenTelemetry-native all-in-one platform positioned as a self-hosted Datadog alternative [citation:9]. **OpenSearch** provides an Apache 2.0 search and analytics suite forked from Elasticsearch 7.10.2 [citation:7]. The gap versus SaaS is **managed operations and enterprise support**—Splunk ES Essentials lists at **$759 per GB/day per year** on top of the platform subscription [citation:1], while Datadog's host-based pricing starts at **$23 per host per month** (annual) with month-to-month adding 20% and on-demand adding 40% [citation:2][citation:12].

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Splunk Cloud](https://www.splunk.com/)**  
  **Enterprise SIEM and observability with SPL**—**12 straight Gartner Leader placements** [citation:1]. **Splunk ES Essentials**: **$759 per GB/day per year** at 100–199 GB/day; **$465.75** at 1,000–1,999 GB/day [citation:1]. **Splunk ES Premier**: **$1,784 per GB/day per year** at 100–199 GB/day [citation:1]. **AWS Marketplace bundled**: ~$139,200/year at 100 GB/day [citation:1]. **Cisco-heavy enterprises** get **50% weighted ingest** for eligible telemetry [citation:1]. **Best for**: large enterprises with high ingest needing mature SIEM—accepting that ES layer pricing sits on top of the platform subscription.

- **[Datadog](https://www.datadoghq.com/)**  
  **Full-stack observability with host-based and product-based meters**—**Enterprise host tier $23/host/month annual**, $27 on demand [citation:2][citation:12]. **APM includes 150 GB span ingestion per host per month** summed across hosts [citation:12]. **Extra ingested spans $0.10/GB**; **indexed spans 15-day retention $1.70/million annual**, $2.55 on demand [citation:2]. **AI Credits**: $500/month for 500 credits, **bundles do not roll over** [citation:12]. **Critical billing nuance**: month-to-month adds **20%**, on-demand adds **40%** to annual baseline [citation:2]. **Best for**: cloud-native teams wanting the broadest product range and active AI roadmap—accepting many separate meters and term premiums [citation:2].

- **[Dynatrace](https://www.dynatrace.com/)**  
  **AI-driven observability with hourly host meters**—**$0.01 and $0.04 per host per hour** [citation:2]. **Grail data lakehouse** powers DQL queries and Davis AI across all telemetry. **FedRAMP Class D (High) Initial Implementation** status announced October 2026 [citation:2]. **Best for**: enterprises wanting AI-driven root-cause analysis with a unified data lakehouse—accepting consumption against commitment.

- **[New Relic](https://newrelic.com/)**  
  **Usage-based pricing with 100 GB/month free ingest**—**Data Plus $0.60/GB** [citation:2]. **Basic users free**, **Core users $49/month** [citation:2][citation:12]. **Pro/Enterprise** can opt for full consumption pricing with no user licenses. **Best for**: teams wanting one price for all data with a no-risk free tier for small groups—accepting that user fees dominate at low volume and ingest dominates at high volume [citation:2].

- **[Grafana Cloud](https://grafana.com/)**  
  **Managed LGTM stack with $19/month Pro platform fee**—free tier includes **10K metric series, 50GB logs, 50GB traces, 3 users, 14-day retention** [citation:13]. **Pro** adds usage-based billing beyond allowances. **Advanced** starts at **$25,000 annual commit** [citation:13]. **Underlying stack is open source end to end**—Grafana OSS is free and self-hostable, closing data residency and egress concerns [citation:13]. **Best for**: teams wanting a fully open-source-rooted stack to avoid vendor lock-in—accepting 14-day retention on free tier.

- **[Sumo Logic](https://www.sumologic.com/)**  
  **Cloud-native SIEM and observability**—**Flex pricing** with credits as a flexible value pool. **Gartner Peer Insights**: 4.3 stars with 6 reviews (limited sample) [citation:4]. **Best for**: security operations teams wanting SIEM with predictable credit-based pricing.

- **[Logz.io](https://logz.io/)**  
  **Managed observability built on open-source tools**—ELK Stack for logs, Grafana for infrastructure, Jaeger-compatible tracing [citation:13]. **Pricing**: Log Management **~$0.92 per ingested GB per day**, Infrastructure Monitoring **$0.40 per 1,000 time-series metrics per day**, Distributed Tracing **$0.16 per million spans per day** [citation:13]. **14-day free trial** no credit card. **Overage billed at 1.4× subscription rate** [citation:13]. **Best for**: teams wanting managed open-source-style log management with Lucene-based queries—accepting that it is SaaS-only [citation:13].

- **[Coralogix](https://coralogix.com/)**  
  **Observability with proprietary DataPrime query language**—**ISG Product Experience B++ (61.2%)**, **Customer Experience B (12.8%)** [citation:3]. **Critical limitation**: proprietary query language lock-in, cloud egress costs, and learning curve drive teams to explore alternatives [citation:13]. **Best for**: teams wanting a log-first platform with deep trace-and-metrics routing—accepting DataPrime learning curve.

- **[SolarWinds Observability](https://www.solarwinds.com/)**  
  **Hybrid observability with SaaS and self-hosted options**—**Gartner Peer Insights 4.3 stars with 1,050 reviews** [citation:4]. **Best for**: organizations wanting a proven enterprise vendor with broad monitoring module coverage.

## Open-Source GitHub Projects

- **[OpenObserve](https://github.com/openobserve/openobserve)**  
  **Single-binary observability platform in Rust**—logs, metrics, traces, RUM, dashboards, alerts, pipelines, and AI/LLM observability in one tool [citation:14]. **Storage economics**: **Parquet columnar storage** with claimed **140× lower storage cost than Elasticsearch** [citation:14]. **Architecture**: S3-native design, stateless architecture, native multi-tenancy, partitioning/indexing/smart caching that **reduces search space by up to 99%** [citation:14]. **Deployment**: **180 MB Docker image**, no ClickHouse, no Kafka, no companion database—all data on one volume [citation:5]. **Ingestion**: OpenTelemetry collectors, Vector, Fluent Bit, or any agent speaking OpenSearch/Elasticsearch-compatible API [citation:5]. **License**: **AGPL-3.0**—running unmodified image is fine; modified hosted builds must offer source [citation:5]. **Scale**: **23,265 GitHub stars**, **6,074 stars/year**—third-fastest climbing tool in the basket [citation:9]. **Best for**: teams wanting a self-hosted Datadog/Splunk alternative with dramatically lower storage costs and single-binary simplicity—accepting AGPL licensing and single-node design for the Railway template [citation:5][citation:14].

- **[SigNoz](https://github.com/SigNoz/signoz)**  
  **OpenTelemetry-native all-in-one observability platform**—logs, metrics, traces, and exceptions in one ClickHouse-backed store [citation:9]. **Positioning**: self-hosted alternative to Datadog or Splunk [citation:9]. **Scale**: **32,778 GitHub stars**, **5,545 stars/year** [citation:9]. **License**: **Open core**—main repo Apache-2.0, but `ee/` directory carries separate proprietary license [citation:9]. **Deployment**: requires **5 services** (app, ingester, ClickHouse, keeper, PostgreSQL)—more operational overhead than OpenObserve's single binary [citation:5]. **Best for**: teams wanting a unified OTel-native APM on a single backend—accepting ClickHouse operational ownership and multi-service deployment.

- **[OpenSearch](https://github.com/opensearch-project/OpenSearch)**  
  **Community-driven search and analytics suite**—**Apache 2.0** licensed, forked from Elasticsearch 7.10.2 [citation:7]. **Free features**: security, alerting, anomaly detection, cross-cluster replication, and searchable snapshots included at no cost [citation:7]. **Critical advantage vs. Elasticsearch**: strict Apache 2.0 open-source licensing without SSPL/Elastic License restrictions [citation:7]. **Best for**: teams requiring permissive open-source licensing with Elasticsearch-compatible query DSL—accepting slower feature cadence than Elasticsearch [citation:7].

- **[Elasticsearch (open source)](https://github.com/elastic/elasticsearch)**  
  **Distributed search and analytics engine**—**triple-licensed**: **SSPL 1.0, AGPLv3, and Elastic License 2.0** since version 8.16 (August 2024) [citation:6][citation:15]. **AGPLv3 is OSI-approved**—covers "free portions" of source code, while advanced management, security, and ML features remain under Elastic subscriptions [citation:7]. **X-Pack** became source-inspectable under Elastic License in 2018—not open source [citation:7]. **Best for**: teams wanting the most feature-complete search DSL with an OSI-approved licensing option—accepting that enterprise features require paid subscriptions [citation:6][citation:7].

### Additional Strong Open-Source Options

- **Grafana OSS** — Fully free and self-hostable visualization layer—the open-source foundation beneath Grafana Cloud [citation:13]. **Best for**: teams wanting complete control over where telemetry lives—accepting that you assemble and operate the stack.
- **Prometheus** — CNCF-graduated metrics collection and alerting toolkit—pairs with Grafana for dashboards. **Best for**: Kubernetes and cloud-native metrics—accepting that logs and traces require additional components.
- **Loki / Tempo / Mimir** — Grafana Labs' open-source log, trace, and metrics backends—together form the LGTM stack [citation:8]. **Best for**: teams standardized on Prometheus/OpenTelemetry wanting a fully open-source observability backend.

**Frameworks for building custom systems**: For a **single-binary observability platform with dramatically lower storage costs**, **OpenObserve** provides logs, metrics, traces, RUM, and alerts in a 180 MB Rust image—claiming 140× lower storage cost than Elasticsearch [citation:5][citation:14]. For **OpenTelemetry-native APM with ClickHouse backing**, **SigNoz** provides unified traces, metrics, and logs—accepting multi-service deployment [citation:5][citation:9]. For **strict Apache 2.0 search and analytics**, **OpenSearch** provides Elasticsearch-compatible query DSL with free security and alerting [citation:7]. For **the most feature-complete search engine with OSI-approved licensing**, **Elasticsearch** offers AGPLv3 alongside SSPL and Elastic License [citation:6][citation:15]. **No open-source project matches Splunk's mature SIEM content ecosystem** or **Datadog's broad product range and AI roadmap**—those are commercial platform capabilities [citation:1][citation:2].

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Search vs. observability vs. security suites overlap but are not identical**: **Elasticsearch** and **OpenSearch** are **search and analytics engines**—they provide query DSL and indexing [citation:6][citation:7]. **OpenObserve** and **SigNoz** are **observability platforms**—they add dashboards, alerts, and RUM on top of storage [citation:9][citation:14]. **Splunk ES** is a **SIEM**—it adds security-specific detection content and correlation [citation:1]. These solve different problems and are often combined.
- **Splunk ES pricing sits on top of the platform subscription**: **$759 per GB/day per year** for Essentials at 100–199 GB/day is the **ES layer alone**—the platform subscription is separate [citation:1]. **Cisco-heavy enterprises** get **50% weighted ingest** for eligible telemetry—a significant discount lever [citation:1].
- **Datadog billing term premiums are substantial**: Month-to-month adds **20%**, on-demand adds **40%** to the annual baseline [citation:2]. **AI Credits do not roll over**—unused credits are lost [citation:12]. **Retention extensions** to 6, 9, or 12 months are add-ons—audit requirements translate directly into cost [citation:12].
- **OpenObserve is AGPL-3.0**: Running the unmodified image is fine—**a modified hosted build must offer its source** [citation:5]. The Railway template uses **one replica** intentionally for the single-node design—no HA without additional architecture [citation:5].
- **SigNoz is open core, not fully open source**: The main repo is Apache-2.0, but the **`ee/` directory carries a separate proprietary license** [citation:9]. Verify which features you need before assuming the open-source edition covers them.
- **Elasticsearch's AGPLv3 covers only "free portions"**: Advanced management, security, and ML features remain under **Elastic subscriptions** [citation:7]. **X-Pack** is source-inspectable under Elastic License—not open source [citation:7]. Public cloud providers must comply with SSPL, AGPLv3, or Elastic License if they offer post-8.16 versions as a service [citation:6].
- **OpenSearch vs. Elasticsearch licensing is a strategic choice**: OpenSearch is **strictly Apache 2.0** with security, alerting, anomaly detection, and searchable snapshots free [citation:7]. Elasticsearch requires **Enterprise license** for SSO, cross-cluster replication, and advanced security—without a published price [citation:7]. Choose based on your licensing requirements and feature needs.
- **Coralogix's proprietary DataPrime query language is a lock-in risk**: Teams cite **proprietary query language lock-in, cloud egress costs, and learning curve** as reasons to explore alternatives like Grafana Cloud or Logz.io [citation:13]. Evaluate query portability before committing.
- **STCLab achieved 72% cost reduction with OpenTelemetry + LGTM**: Migrating from a vendor to OpenTelemetry instrumentation and the LGTM stack (Loki, Grafana, Tempo, Mimir) delivered **72% cost reduction**, **100% APM trace coverage** (up from 5% sampled), and **zero vendor lock-in** [citation:8]. This is a real-world proof point for open-source observability at scale—**3.5 million simultaneous users** across 200 countries [citation:8].

---

**Made for platform engineers, SREs, and security architects evaluating unified search, observability, and security suite infrastructure.**  
Let's make suite choices more open, licensing-aware, and honestly scoped.
