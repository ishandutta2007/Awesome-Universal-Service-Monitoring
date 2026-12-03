# Awesome-Universal-Service-Monitoring

# Awesome-Universal-Service-Monitoring

# Top Universal Service Monitoring Tools Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Zero-Instrumentation Observability, eBPF Service Discovery, Golden Signals & Service Dependency Mapping*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Universal Service Monitoring (USM)**. These tools automatically discover microservices, map service-to-service dependencies, and track RED/golden metrics (requests, errors, duration) without code changes using eBPF, service meshes, and kernel-level instrumentation.

**Examples** include Datadog USM (Universal Service Monitoring), Groundcover, Pixie (New Relic), Cilium Hubble, Dynatrace OneAgent, DeepFlow, Coroot, Istio (Kiali), Linkerd, and Apache SkyWalking (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted eBPF observability, zero-code auto-instrumentation, service mesh telemetry, and open-source APM — ideal for SREs, platform engineers, and DevOps teams building low-overhead, kernel-level visibility.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Datadog Universal Service Monitoring (USM)](https://datadoghq.com)**  
  eBPF-powered service discovery and monitoring solution providing instant visibility into service health, RED metrics, and topology maps without code instrumentation.

- **[Groundcover](https://groundcover.com)**  
  eBPF-first cloud-native APM and observability platform offering zero-instrumentation service maps, traces, logs, and in-cloud data storage.

- **[New Relic (Pixie Integration)](https://newrelic.com)**  
  Full-stack observability platform integrating eBPF-based Kubernetes auto-telemetry for instant service maps, protocol tracing, and code-level insights.

- **[Dynatrace OneAgent](https://dynatrace.com)**  
  Automated agent technology that discovers all running processes, services, and dependencies across hosts and containers with zero manual configuration.

- **[Chronosphere](https://chronosphere.io)**  
  Cloud-native observability platform offering high-cardinality metrics, service dependency graphing, and automated telemetry control.

- **[Honeycomb](https://honeycomb.io)**  
  High-cardinality observability platform built for exploring microservice dependencies, distributed traces, and real-time service performance.

- **[Splunk Observability Cloud](https://splunk.com)**  
  Enterprise APM and infrastructure monitoring suite featuring automated service discovery, always-on profiling, and real-time service maps.

- **[Grafana Cloud Application Observability](https://grafana.com)**  
  Managed OpenTelemetry and eBPF-backed service monitoring providing out-of-the-box RED metrics, service graphs, and trace correlation.

- **[AppDynamics (Cisco Observability)](https://appdynamics.com)**  
  Enterprise application performance monitoring platform offering automated business transaction discovery and dynamic service topology mapping.

- **[Logz.io Open 360](https://logz.io)**  
  Unified SaaS observability platform built on open-source Prometheus, OpenTelemetry, and Jaeger for automated microservice health tracking.


## Open-Source GitHub Projects

- **[Pixie](https://github.com)**  
  CNCF open-source observability tool for Kubernetes that uses eBPF to automatically capture protocol traces, resource metrics, and service maps with zero code changes.

- **[Cilium Hubble](https://github.com)**  
  Distributed networking and security observability platform built on Cilium and eBPF for deep L3/L4/L7 service dependency maps and traffic visibility.

- **[DeepFlow](https://github.com)**  
  eBPF and Wasm-powered zero-code observability platform providing universal service maps, continuous profiling, and full-stack distributed tracing.

- **[Coroot](https://github.com)**  
  Open-source eBPF-based observability and APM tool featuring automated service dependency maps, SLO tracking, and root-cause analysis.

- **[Grafana Beyla](https://github.com)**  
  eBPF-based auto-instrumentation tool that inspects application executables and OS networking layers to generate OpenTelemetry RED metrics and traces automatically.

- **[OpenTelemetry eBPF Instrumentation (OBI)](https://github.com)**  
  Official OpenTelemetry project providing zero-code, kernel-level eBPF auto-instrumentation for HTTP/HTTPS, gRPC, and database protocols.

- **[Odigos](https://github.com)**  
  Open-source enterprise-grade OpenTelemetry control plane that uses eBPF to automatically instrument applications and generate distributed traces without code changes.

- **[Kiali (Istio Observability)](https://github.com)**  
  Management console and service mesh observability UI for Istio offering real-time service topology graphs, health telemetry, and traffic validation.

- **[Linkerd](https://github.com)**  
  Ultralight CNCF service mesh providing out-of-the-box golden metrics (success rates, latencies, request volumes) and live service topology via Linkerd Viz.

- **[Apache SkyWalking](https://github.com)**  
  CNCF APM and observability analysis platform supporting service mesh telemetry, eBPF profiling (SkyWalking Rover), and automated service topology mapping.

- **[Inspektor Gadget](https://github.com)**  
  CNCF collection of eBPF-based tools ("gadgets") for debugging, inspecting, and monitoring Kubernetes workloads, network flows, and system calls.

- **[Caretta](https://github.com)**  
  Lightweight, open-source eBPF tool by Groundcover that instantly generates a live Kubernetes service dependency map connected directly to Grafana.

- **[Kepler](https://github.com)**  
  CNCF eBPF-based exporter that monitors process- and container-level power consumption and resource metrics across Kubernetes services.

- **[Parca](https://github.com)**  
  Open-source eBPF-based continuous profiling platform for tracking CPU and memory usage across services down to the line-of-code level with minimal overhead.

- **[Grafana Pyroscope](https://github.com)**  
  Open-source continuous profiling platform supporting eBPF and SDK-based profiling to pinpoint service-level performance bottlenecks.

- **[SigNoz](https://github.com)**  
  Open-source OpenTelemetry-native APM providing unified service maps, RED metrics, distributed tracing, and logs in a single interface.

- **[Uptrace](https://github.com)**  
  Open-source OpenTelemetry APM built on ClickHouse offering automated service graphs, RED metrics, and high-speed trace analysis.

- **[Jaeger](https://github.com)**  
  CNCF end-to-end distributed tracing platform featuring dynamic service dependency diagrams, latency histograms, and root-cause analysis.

- **[Netdata](https://github.com)**  
  Real-time, zero-configuration infrastructure and application monitoring agent using eBPF collectors to track per-service sockets, latency, and processes.

- **[SkyWalking Rover](https://github.com-rover)**  
  eBPF-based metrics collector and profiler for Apache SkyWalking enabling zero-code network topology analysis and CPU/off-CPU profiling.

### Additional Strong Open-Source Options

- **[Prometheus](https://github.com)** for scraping and alerting on standardized service RED/USE metrics across cloud-native environments.
- **[OpenTelemetry Collector](https://github.com)** for vendor-agnostic ingestion, processing, and service-graph generation from telemetry streams.
- **[Vector](https://github.com)** for high-performance observability data routing and transformation across metrics and logs.
- **[Tempo](https://github.com)** for high-scale, object-storage-backed distributed tracing with automated service graph metrics generation.
- **[kubeshark](https://github.com)** for API traffic viewing and real-time protocol-level inspection (HTTP, gRPC, Kafka, Redis) inside Kubernetes.

**Frameworks for building custom systems**: Combine **Grafana Beyla** or **Odigos** (zero-code eBPF instrumentation), **OpenTelemetry Collector** (telemetry pipeline & service graph processor), **Prometheus + Tempo** (storage), and **Grafana** (visualization) for a complete, open-source Universal Service Monitoring stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- eBPF-based monitoring tools require compatible Linux kernel versions (typically Linux 4.18+ or 5.x+) and elevated privileges (`CAP_BPF`, `CAP_SYS_ADMIN`).
- Self-hosted observability stacks require proper storage sizing, sampling policies, and RBAC hardening to manage high-cardinality telemetry safely.

---

**Made for SREs, platform engineers, DevOps teams, and cloud-native architects.**
