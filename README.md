<p align="center">
  <img src="assets/banner.svg" alt="Awesome Universal Service Monitoring" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Universal-Service-Monitoring/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Universal-Service-Monitoring?style=flat-square" alt="GitHub stars"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🔭 Awesome Universal Service Monitoring

## 🚀 Top Universal Service Monitoring Tools Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Zero-Instrumentation Observability, eBPF Service Discovery, Golden Signals & Service Dependency Mapping*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Universal Service Monitoring (USM)**. These tools automatically discover microservices, map service-to-service dependencies, and track RED/golden metrics (requests, errors, duration) without code changes using eBPF, service meshes, and kernel-level instrumentation.



**Examples** include Datadog USM (Universal Service Monitoring), Groundcover, Pixie (New Relic), Cilium Hubble, Dynatrace OneAgent, DeepFlow, Coroot, Istio (Kiali), Linkerd, and Apache SkyWalking (the category leaders).



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted eBPF observability, zero-code auto-instrumentation, service mesh telemetry, and open-source APM — ideal for SREs, platform engineers, and DevOps teams building low-overhead, kernel-level visibility.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)

- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)

- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)

- [🤝 How to Contribute](#-how-to-contribute)

- [⚠️ Disclaimer](#️-disclaimer)

- [⭐ Star History](#-star-history)

- [💖 Support](#-support)



## 📊 Sector Overview & Market Dynamics

The global Application Performance Management (APM) and observability market is estimated at **$10.3B–$15.8B in 2026** (up from ~$9.4B–$12.2B in 2025, growing at ~11%–15% CAGR). The sector exhibits a **dual structure**: heavily **concentrated at the top** among a few enterprise platform giants (Datadog, Dynatrace, Cisco/Splunk/AppDynamics, New Relic), yet **moderately fragmented** across the broader ecosystem due to OpenTelemetry standardization and specialized eBPF/cloud-native challengers.



## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Splunk Observability Cloud](https://splunk.com)** | Enterprise APM and infrastructure monitoring suite featuring automated service discovery, always-on profiling, and real-time service maps. | $15/host/month | **Free Forever:** Up to 15 hosts with full feature access (metrics, traces, APM). Also offers a 14-day free trial for larger environments. | ~$63.3B annual revenue (Cisco FY26; Splunk acquired for $28B) |
| **[AppDynamics (Cisco Observability)](https://appdynamics.com)** | Enterprise application performance monitoring platform offering automated business transaction discovery and dynamic service topology mapping. | $6/vCPU/month (Infrastructure) or $33/vCPU/month (Premium APM) | **Free Trial:** 30-day SaaS free trial with full-stack APM and diagnostics (no credit card required). | ~$63.3B annual revenue (Cisco FY26; AppDynamics acquired for $3.7B) |
| **[Datadog Universal Service Monitoring (USM)](https://datadoghq.com)** | eBPF-powered service discovery and monitoring solution providing instant visibility into service health, RED metrics, and topology maps without code instrumentation. | $15/host/month (Infra Pro) + $36–$48+/host/month (APM) | **Free Trial:** 14-day full-suite free trial including USM, APM, Infrastructure, and Logs. | ~$56B–$62B market cap (~$4.28B TTM revenue) |
| **[Dynatrace OneAgent](https://dynatrace.com)** | Automated agent technology that discovers all running processes, services, and dependencies across hosts and containers with zero manual configuration. | $0.01–$0.04/host-hour (~$58/month for an 8 GiB full-stack host) | **Free Trial:** 15-day full-stack platform free trial (sandbox/environment size limits apply; no permanent free tier). | ~$13B–$13.6B market cap (~$2.02B annual revenue) |
| **[Grafana Cloud Application Observability](https://grafana.com)** | Managed OpenTelemetry and eBPF-backed service monitoring providing out-of-the-box RED metrics, service graphs, and trace correlation. | $19/month platform fee + usage ($6.50 per 1k active series) | **Free Forever:** 10,000 active metric series, 50 GB logs, 50 GB traces, 50 GB profiles/month, 14-day retention, 3 active users. | $9B valuation (>$600M ARR) |
| **[New Relic (Pixie Integration)](https://newrelic.com)** | Full-stack observability platform integrating eBPF-based Kubernetes auto-telemetry for instant service maps, protocol tracing, and code-level insights. | $0.40/GB data ingest + $49–$99+/user/month | **Free Forever:** 100 GB/month data ingest (stops ingesting at cap), 1 full platform user, unlimited basic users, 8-day retention. | $6.5B acquisition valuation (~$960M–$1B annual revenue) |
| **[Chronosphere](https://chronosphere.io)** | Cloud-native observability platform offering high-cardinality metrics, service dependency graphing, and automated telemetry control. | Enterprise contracts priced per persisted writes (DPPS) | **Free Trial:** No public self-serve free tier or trial; offers custom Proof-of-Concept (PoC) pilots with production data. | $3.4B acquisition valuation (Palo Alto Networks; ~$160M pre-acquisition revenue) |
| **[Groundcover](https://groundcover.com)** | eBPF-first cloud-native APM and observability platform offering zero-instrumentation service maps, traces, logs, and in-cloud data storage. | $30/host/month (Pro) | **Free Forever:** BYOC deployment with 12-hour data retention and community support (no credit card required); free trial available for Pro/Enterprise. | $500M valuation ($160M total funding) |
| **[Honeycomb](https://honeycomb.io)** | High-cardinality observability platform built for exploring microservice dependencies, distributed traces, and real-time service performance. | $130–$150/month (Pro, 50M–100M events/month) | **Free Forever:** Up to 20M events/month, 100M time-series data points, unlimited user seats. | ~$480M valuation ($147M total funding) |
| **[Logz.io Open 360](https://logz.io)** | Unified SaaS observability platform built on open-source Prometheus, OpenTelemetry, and Jaeger for automated microservice health tracking. | $0.92/GB/day (Logs/Tracing) & $0.40/1k series/day (Metrics) | **Free Trial:** 14-day free trial with up to 5 GB/day data, 4-day retention, and unlimited users (no credit card required). | ~$30M–$50M estimated ARR ($148M total funding) |





## 🛠️ Open-Source GitHub Projects

- **[Netdata](https://github.com/netdata/netdata)** [![GitHub Stars](https://img.shields.io/github/stars/netdata/netdata?style=social&color=white)](https://github.com/netdata/netdata/stargazers)  
  Real-time, zero-configuration infrastructure and application monitoring agent using eBPF collectors to track per-service sockets, latency, and processes.

- **[Prometheus](https://github.com/prometheus/prometheus)** [![GitHub Stars](https://img.shields.io/github/stars/prometheus/prometheus?style=social&color=white)](https://github.com/prometheus/prometheus/stargazers)  
  Industry-standard monitoring system and time-series database for scraping and alerting on standardized service RED/USE metrics across cloud-native environments.

- **[SigNoz](https://github.com/SigNoz/signoz)** [![GitHub Stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers)  
  Open-source OpenTelemetry-native APM providing unified service maps, RED metrics, distributed tracing, and logs in a single interface.

- **[Grafana Loki](https://github.com/grafana/loki)** [![GitHub Stars](https://img.shields.io/github/stars/grafana/loki?style=social&color=white)](https://github.com/grafana/loki/stargazers)  
  Horizontally-scalable, highly-available log aggregation system inspired by Prometheus, designed to correlate service logs with metrics and traces.

- **[Apache SkyWalking](https://github.com/apache/skywalking)** [![GitHub Stars](https://img.shields.io/github/stars/apache/skywalking?style=social&color=white)](https://github.com/apache/skywalking/stargazers)  
  CNCF APM and observability analysis platform supporting service mesh telemetry, eBPF profiling (SkyWalking Rover), and automated service topology mapping.

- **[Jaeger](https://github.com/jaegertracing/jaeger)** [![GitHub Stars](https://img.shields.io/github/stars/jaegertracing/jaeger?style=social&color=white)](https://github.com/jaegertracing/jaeger/stargazers)  
  CNCF end-to-end distributed tracing platform featuring dynamic service dependency diagrams, latency histograms, and root-cause analysis.

- **[OpenObserve](https://github.com/openobserve/openobserve)** [![GitHub Stars](https://img.shields.io/github/stars/openobserve/openobserve?style=social&color=white)](https://github.com/openobserve/openobserve/stargazers)  
  Cloud-native observability platform built in Rust for logs, metrics, traces, and RUM with built-in SQL/PromQL analytics and low storage overhead.

- **[Vector](https://github.com/vectordotdev/vector)** [![GitHub Stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers)  
  High-performance observability data pipeline for routing, transforming, and aggregating logs and metrics across services.

- **[Kubeshark](https://github.com/kubeshark/kubeshark)** [![GitHub Stars](https://img.shields.io/github/stars/kubeshark/kubeshark?style=social&color=white)](https://github.com/kubeshark/kubeshark/stargazers)  
  API traffic viewer and real-time protocol-level inspector (HTTP, gRPC, Kafka, Redis) for Kubernetes clusters.

- **[Grafana Pyroscope](https://github.com/grafana/pyroscope)** [![GitHub Stars](https://img.shields.io/github/stars/grafana/pyroscope?style=social&color=white)](https://github.com/grafana/pyroscope/stargazers)  
  Open-source continuous profiling platform supporting eBPF and SDK-based profiling to pinpoint service-level performance bottlenecks.

- **[Linkerd](https://github.com/linkerd/linkerd2)** [![GitHub Stars](https://img.shields.io/github/stars/linkerd/linkerd2?style=social&color=white)](https://github.com/linkerd/linkerd2/stargazers)  
  Ultralight CNCF service mesh providing out-of-the-box golden metrics (success rates, latencies, request volumes) and live service topology via Linkerd Viz.

- **[HyperDX](https://github.com/hyperdxio/hyperdx)** [![GitHub Stars](https://img.shields.io/github/stars/hyperdxio/hyperdx?style=social&color=white)](https://github.com/hyperdxio/hyperdx/stargazers)  
  Open-source observability platform powered by ClickHouse and OpenTelemetry, unifying logs, metrics, traces, and session replays.

- **[Coroot](https://github.com/coroot/coroot)** [![GitHub Stars](https://img.shields.io/github/stars/coroot/coroot?style=social&color=white)](https://github.com/coroot/coroot/stargazers)  
  Open-source eBPF-based observability and APM tool featuring automated service dependency maps, SLO tracking, and root-cause analysis.

- **[OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector)** [![GitHub Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector/stargazers)  
  Vendor-agnostic telemetry pipeline for receiving, processing, and exporting traces, metrics, and logs, including service-graph generation.

- **[Pixie](https://github.com/pixie-io/pixie)** [![GitHub Stars](https://img.shields.io/github/stars/pixie-io/pixie?style=social&color=white)](https://github.com/pixie-io/pixie/stargazers)  
  CNCF open-source observability tool for Kubernetes that uses eBPF to automatically capture protocol traces, resource metrics, and service maps with zero code changes.

- **[Tempo](https://github.com/grafana/tempo)** [![GitHub Stars](https://img.shields.io/github/stars/grafana/tempo?style=social&color=white)](https://github.com/grafana/tempo/stargazers)  
  High-scale, object-storage-backed distributed tracing backend with automated service graph metrics generation.

- **[Parca](https://github.com/parca-dev/parca)** [![GitHub Stars](https://img.shields.io/github/stars/parca-dev/parca?style=social&color=white)](https://github.com/parca-dev/parca/stargazers)  
  Open-source eBPF-based continuous profiling platform for tracking CPU and memory usage across services down to the line-of-code level with minimal overhead.

- **[Cilium Hubble](https://github.com/cilium/hubble)** [![GitHub Stars](https://img.shields.io/github/stars/cilium/hubble?style=social&color=white)](https://github.com/cilium/hubble/stargazers)  
  Distributed networking and security observability platform built on Cilium and eBPF for deep L3/L4/L7 service dependency maps and traffic visibility.

- **[DeepFlow](https://github.com/deepflowio/deepflow)** [![GitHub Stars](https://img.shields.io/github/stars/deepflowio/deepflow?style=social&color=white)](https://github.com/deepflowio/deepflow/stargazers)  
  eBPF and Wasm-powered zero-code observability platform providing universal service maps, continuous profiling, and full-stack distributed tracing.

- **[Uptrace](https://github.com/uptrace/uptrace)** [![GitHub Stars](https://img.shields.io/github/stars/uptrace/uptrace?style=social&color=white)](https://github.com/uptrace/uptrace/stargazers)  
  Open-source OpenTelemetry APM built on ClickHouse offering automated service graphs, RED metrics, and high-speed trace analysis.

- **[Kiali (Istio Observability)](https://github.com/kiali/kiali)** [![GitHub Stars](https://img.shields.io/github/stars/kiali/kiali?style=social&color=white)](https://github.com/kiali/kiali/stargazers)  
  Management console and service mesh observability UI for Istio offering real-time service topology graphs, health telemetry, and traffic validation.

- **[Inspektor Gadget](https://github.com/inspektor-gadget/inspektor-gadget)** [![GitHub Stars](https://img.shields.io/github/stars/inspektor-gadget/inspektor-gadget?style=social&color=white)](https://github.com/inspektor-gadget/inspektor-gadget/stargazers)  
  CNCF collection of eBPF-based tools ("gadgets") for debugging, inspecting, and monitoring Kubernetes workloads, network flows, and system calls.

- **[Grafana Beyla](https://github.com/grafana/beyla)** [![GitHub Stars](https://img.shields.io/github/stars/grafana/beyla?style=social&color=white)](https://github.com/grafana/beyla/stargazers)  
  eBPF-based auto-instrumentation tool that inspects application executables and OS networking layers to generate OpenTelemetry RED metrics and traces automatically.

- **[Caretta](https://github.com/groundcover-com/caretta)** [![GitHub Stars](https://img.shields.io/github/stars/groundcover-com/caretta?style=social&color=white)](https://github.com/groundcover-com/caretta/stargazers)  
  Lightweight, open-source eBPF tool by Groundcover that instantly generates a live Kubernetes service dependency map connected directly to Grafana.

- **[Kepler](https://github.com/sustainable-computing-io/kepler)** [![GitHub Stars](https://img.shields.io/github/stars/sustainable-computing-io/kepler?style=social&color=white)](https://github.com/sustainable-computing-io/kepler/stargazers)  
  CNCF eBPF-based exporter that monitors process- and container-level power consumption and resource metrics across Kubernetes services.

- **[OpenTelemetry eBPF Instrumentation (OBI)](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation)** [![GitHub Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-ebpf-instrumentation?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/stargazers)  
  Official OpenTelemetry project providing zero-code, kernel-level eBPF auto-instrumentation for HTTP/HTTPS, gRPC, and database protocols.

- **[SkyWalking Rover](https://github.com/apache/skywalking-rover)** [![GitHub Stars](https://img.shields.io/github/stars/apache/skywalking-rover?style=social&color=white)](https://github.com/apache/skywalking-rover/stargazers)  
  eBPF-based metrics collector and profiler for Apache SkyWalking enabling zero-code network topology analysis and CPU/off-CPU profiling.

**🧩 Frameworks for building custom systems**: Combine **Grafana Beyla** (zero-code eBPF instrumentation), **OpenTelemetry Collector** (telemetry pipeline & service graph processor), **Prometheus + Tempo** (storage), and **Grafana** (visualization) for a complete, open-source Universal Service Monitoring stack.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- eBPF-based monitoring tools require compatible Linux kernel versions (typically Linux 4.18+ or 5.x+) and elevated privileges (`CAP_BPF`, `CAP_SYS_ADMIN`).

- Self-hosted observability stacks require proper storage sizing, sampling policies, and RBAC hardening to manage high-cardinality telemetry safely.



---

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Universal-Service-Monitoring&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Universal-Service-Monitoring&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Universal-Service-Monitoring&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Universal-Service-Monitoring&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Universal Service Monitoring**! 🙏 If you found this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your SRE, DevOps, and platform engineering teams

☕ [Buy me a coffee via GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

---

**Made for SREs, platform engineers, DevOps teams, and cloud-native architects.** 🚀
