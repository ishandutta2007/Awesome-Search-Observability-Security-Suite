<p align="center">
  <img src="assets/banner.svg" alt="Awesome Search, Observability &amp; Security Suite Banner" width="100%" />
</p>

# Awesome-Search-Observability-Security-Suite

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

## Top Search, Observability, APM & SIEM Security Suite Ecosystem

**Curated Directory of Enterprise SaaS Platforms & Open-Source GitHub Projects**  
*Focused on Unified Telemetry, OpenTelemetry (OTel), Log Management, Distributed Tracing, and Self-Hosted Security Analytics (SIEM/XDR)*  
**Last updated: March 2026**

This repository tracks leading **SaaS observability platforms** and **open-source search, monitoring, and security analytics projects**. Modern engineering and SecOps teams use these suites to converge logs, metrics, traces, RUM, and security events into a single queryable layer—replacing fragmented monitoring tools with unified search, real-time alerting, and AI-assisted root-cause investigation.

**Examples** include Elastic Stack, Splunk Cloud, Datadog, Dynatrace, New Relic, Grafana Cloud, Sumo Logic, Logz.io, Coralogix, SolarWinds Observability, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the engine and platform layers**. **OpenObserve** is a single-binary Rust platform covering logs, metrics, traces, RUM, dashboards, and alerts—claiming **140× lower storage costs than Elasticsearch** with Parquet columnar storage [citation:5][citation:14]. **SigNoz** is an OpenTelemetry-native all-in-one platform positioned as a self-hosted Datadog alternative [citation:9]. **OpenSearch** provides an Apache 2.0 search and analytics suite forked from Elasticsearch 7.10.2 [citation:7]. The gap versus SaaS is **managed operations and enterprise support**—Splunk ES Essentials lists at **$759 per GB/day per year** on top of the platform subscription [citation:1], while Datadog's host-based pricing starts at **$23 per host per month** (annual) with month-to-month adding 20% and on-demand adding 40% [citation:2][citation:12].

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## 📊 Sector Overview & Market Dynamics

The global search, observability, and security analytics (SIEM/SOAR) market is estimated at **$45B–$55B+ annually** and growing at **12%–15% CAGR** as enterprises consolidate logs, metrics, traces, and threat telemetry. The sector is **moderately fragmented**: hyperscale leaders (Datadog, Splunk, Dynatrace) command top-tier enterprise share, while open-source-rooted platforms (Grafana, OpenObserve, SigNoz, OpenSearch) and specialized challengers capture cost-sensitive and cloud-native workloads.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Datadog](https://www.datadoghq.com/)** | Full-stack observability, APM, logs, and security monitoring with 750+ integrations and Bits AI. | Starts at **$15/host/mo** (Pro Infra) or **$23/host/mo** (Enterprise annual) | **Free forever** for up to **5 hosts** with 1-day metric retention | **~$45B market cap / ~$2.7B ARR** |
| **[Splunk Cloud](https://www.splunk.com/)** | Enterprise SIEM and observability with SPL; 12 straight Gartner Leader placements, unified security & log analytics. | Starts at **$759/GB/day/year** (ES Essentials, 100–199 GB/day) or ~$139,200/yr AWS bundle | **14-day free trial** (up to 5 GB/day cloud ingest, no credit card required) | **$28B acquisition (Cisco) / ~$4.2B ARR** |
| **[Dynatrace](https://www.dynatrace.com/)** | AI-driven observability with Grail data lakehouse, DQL queries, and Davis AI root-cause analysis. | Starts at **$0.01–$0.04/host/hr** (Full-Stack ~$0.08/hr for 8 GiB host) | **15-day free trial** with full platform access, no credit card required | **~$16B market cap / ~$1.7B ARR** |
| **[New Relic](https://newrelic.com/)** | Unified telemetry platform for APM, logs, infrastructure, and security with NRQL. | **$0.60/GB** (Data Plus) + **$49/user/mo** (Core) or **$99/user/mo** (Full Platform) | **Free forever**: **100 GB/month** data ingest, 1 Full Platform user, unlimited Basic users | **$6.5B acquisition / ~$1.0B ARR** |
| **[Grafana Cloud](https://grafana.com/)** | Managed LGTM stack (Loki, Grafana, Tempo, Mimir) built on open-source foundations. | Starts at **$19/mo** (Pro platform fee + usage-based overages) | **Free forever**: **10K metric series, 50 GB logs, 50 GB traces**, 3 users, 14-day retention | **$6.0B valuation / ~$300M+ ARR** |
| **[SolarWinds Observability](https://www.solarwinds.com/)** | Hybrid observability for networks, infrastructure, databases, and applications (SaaS & self-hosted). | Starts at **$12/node/mo** (Infrastructure) or **$28/app/mo** (APM) | **30-day free trial** with full-stack monitoring, no credit card required | **~$2.2B market cap / ~$760M ARR** |
| **[Sumo Logic](https://www.sumologic.com/)** | Cloud-native SIEM, log analytics, and observability with Flex credit-based pricing. | Starts at **$3.14/GB** ingested (Essentials) or **$99/mo** starter credits | **30-day free trial** (up to 1 GB/day log ingest, no credit card required) | **$1.7B acquisition / ~$300M ARR** |
| **[Coralogix](https://coralogix.com/)** | Streama-powered observability with in-stream analytics and proprietary DataPrime query language. | Starts at **$0.42/GB** (frequent search) or **$0.05/GB** (monitoring/archive) | **14-day free trial** with full observability & SIEM features, no credit card required | **$1.0B+ valuation / ~$150M+ est. ARR** |
| **[Logz.io](https://logz.io/)** | Managed observability built on OpenSearch/ELK, Grafana, and Jaeger-compatible tracing. | Starts at **$0.92/GB/day** (Logs), **$0.40/1K series/day** (Metrics), **$0.16/M spans/day** (Tracing) | **14-day free trial** (up to 1 GB/day, no credit card required) | **~$300M+ valuation / ~$100M+ est. ARR** |

## 🛠️ Open-Source GitHub Projects

- **[Elasticsearch (open source)](https://github.com/elastic/elasticsearch)** [![GitHub_Stars](https://img.shields.io/github/stars/elastic/elasticsearch?style=social&color=white)](https://github.com/elastic/elasticsearch/stargazers)  
  **Distributed search and analytics engine**—**triple-licensed** (**SSPL 1.0, AGPLv3, and Elastic License 2.0** since version 8.16) [citation:6][citation:15]. **AGPLv3 is OSI-approved** for free portions of source code, while advanced management, security, and ML features remain under Elastic subscriptions [citation:7]. **Best for**: teams wanting the most feature-complete search DSL with an OSI-approved licensing option [citation:6][citation:7].

- **[Grafana OSS](https://github.com/grafana/grafana)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers)  
  **Open-source visualization and observability dashboarding layer**—the foundation beneath Grafana Cloud [citation:13]. Supports Prometheus, Loki, Tempo, Elasticsearch, OpenSearch, and dozens of data sources. **Best for**: teams wanting complete control over where telemetry lives without vendor lock-in.

- **[Prometheus](https://github.com/prometheus/prometheus)** [![GitHub_Stars](https://img.shields.io/github/stars/prometheus/prometheus?style=social&color=white)](https://github.com/prometheus/prometheus/stargazers)  
  **CNCF-graduated metrics collection, time-series database, and alerting toolkit**—the de facto standard for Kubernetes and cloud-native infrastructure monitoring. **Best for**: high-reliability metrics and alerting—accepting that logs and traces require companion backends.

- **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** [![GitHub_Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  **High-performance columnar OLAP database**—increasingly used as the storage engine powering modern observability and security analytics platforms (including SigNoz and custom log/trace pipelines). **Best for**: teams building ultra-fast, petabyte-scale telemetry and log analytics backends.

- **[SigNoz](https://github.com/SigNoz/signoz)** [![GitHub_Stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers)  
  **OpenTelemetry-native all-in-one observability platform**—logs, metrics, traces, and exceptions in one ClickHouse-backed store [citation:9]. **License**: **Open core** (main repo Apache-2.0, `ee/` directory proprietary) [citation:9]. **Deployment**: requires 5 services (app, ingester, ClickHouse, keeper, PostgreSQL) [citation:5]. **Best for**: teams wanting a unified OTel-native self-hosted Datadog alternative [citation:9].

- **[Grafana Loki](https://github.com/grafana/loki)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/loki?style=social&color=white)](https://github.com/grafana/loki/stargazers)  
  **Horizontally scalable, multi-tenant log aggregation system**—inspired by Prometheus, indexing only metadata labels rather than full-text log lines for cost efficiency [citation:8]. **Best for**: Kubernetes and Grafana-standardized teams wanting low-cost log storage.

- **[OpenObserve](https://github.com/openobserve/openobserve)** [![GitHub_Stars](https://img.shields.io/github/stars/openobserve/openobserve?style=social&color=white)](https://github.com/openobserve/openobserve/stargazers)  
  **Single-binary observability platform in Rust**—logs, metrics, traces, RUM, dashboards, alerts, pipelines, and AI/LLM observability in a **180 MB Docker image** [citation:5][citation:14]. Uses **Parquet columnar storage** with claimed **140× lower storage cost than Elasticsearch** [citation:14]. **License**: **AGPL-3.0** [citation:5]. **Best for**: teams wanting a self-hosted Datadog/Splunk alternative with dramatically lower storage costs [citation:5][citation:14].

- **[Jaeger](https://github.com/jaegertracing/jaeger)** [![GitHub_Stars](https://img.shields.io/github/stars/jaegertracing/jaeger?style=social&color=white)](https://github.com/jaegertracing/jaeger/stargazers)  
  **CNCF-graduated distributed tracing platform**—used for monitoring and troubleshooting microservices-based distributed systems with native OpenTelemetry support. **Best for**: teams needing dedicated, battle-tested distributed tracing.

- **[VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics)** [![GitHub_Stars](https://img.shields.io/github/stars/VictoriaMetrics/VictoriaMetrics?style=social&color=white)](https://github.com/VictoriaMetrics/VictoriaMetrics/stargazers)  
  **Fast, cost-effective time-series database and monitoring solution**—drop-in Prometheus-compatible long-term storage with significantly lower RAM and disk footprint. **Best for**: high-cardinality metrics at scale.

- **[Wazuh](https://github.com/wazuh/wazuh)** [![GitHub_Stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers)  
  **Open-source unified XDR and SIEM platform**—provides endpoint security, threat detection, compliance, and log analytics with OpenSearch/Elasticsearch integration. **Best for**: teams needing an open-source Splunk ES / SIEM alternative.

- **[OpenSearch](https://github.com/opensearch-project/OpenSearch)** [![GitHub_Stars](https://img.shields.io/github/stars/opensearch-project/OpenSearch?style=social&color=white)](https://github.com/opensearch-project/OpenSearch/stargazers)  
  **Community-driven search and analytics suite**—**Apache 2.0** licensed, forked from Elasticsearch 7.10.2 [citation:7]. Security, alerting, anomaly detection, cross-cluster replication, and searchable snapshots are included free [citation:7]. **Best for**: teams requiring strict Apache 2.0 open-source licensing with Elasticsearch-compatible query DSL [citation:7].

**Frameworks for building custom systems**: For a **single-binary observability platform with dramatically lower storage costs**, **OpenObserve** provides logs, metrics, traces, RUM, and alerts in a 180 MB Rust image—claiming 140× lower storage cost than Elasticsearch [citation:5][citation:14]. For **OpenTelemetry-native APM with ClickHouse backing**, **SigNoz** provides unified traces, metrics, and logs—accepting multi-service deployment [citation:5][citation:9]. For **strict Apache 2.0 search and analytics**, **OpenSearch** provides Elasticsearch-compatible query DSL with free security and alerting [citation:7]. For **the most feature-complete search engine with OSI-approved licensing**, **Elasticsearch** offers AGPLv3 alongside SSPL and Elastic License [citation:6][citation:15]. **No open-source project matches Splunk's mature SIEM content ecosystem** or **Datadog's broad product range and AI roadmap**—those are commercial platform capabilities [citation:1][citation:2].

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⚠️ Disclaimer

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

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Search-Observability-Security-Suite&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Search-Observability-Security-Suite&type=date&legend=top-left)

## 💖 Support

Thank you for exploring and contributing to this repository! If you found this curated list helpful, please **star**, **fork**, and **share** it with your team.

[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-pink?style=for-the-badge&logo=github)](https://github.com/sponsors/ishandutta2007) — [Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)

## Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Search-Observability-Security-Suite&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Search-Observability-Security-Suite_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Search-Observability-Security-Suite_growth.svg">
  </picture>
</a>
