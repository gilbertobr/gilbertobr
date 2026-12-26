<img src="https://raw.githubusercontent.com/gilbertobr/gilbertobr/master/image/chapada.png" width="100%" alt="Light trails winding through the Brazilian Cerrado at sunset">

<h1 align="center">Gilberto Junior</h1>
<p align="center">
  <strong>Site Reliability Engineering</strong> · Observability · Platform Engineering
</p>
<p align="center">
  <a href="https://www.linkedin.com/in/gilbertosj/?locale=en-US">LinkedIn</a> ·
  <a href="https://github.com/gilbertobr/gilbertobr/blob/master/README.md">Ler em português</a>
</p>

I started out in networking and server administration in 2012. Later, in an operations center, I began writing Python scripts to automate tasks I handled every day. Today I’m a **Site Reliability Engineer at Stone**, building tools that help engineering teams investigate production issues.

**Which signals help explain a failure, and what does it cost to keep them?** That question guides my observability work. I use metrics, logs and distributed traces alongside code analysis and tests to find answers.

## Open source

### Grafana OnCall · Python

I contributed to the migration tool for moving from PagerDuty to Grafana OnCall. The maintainers merged two of my pull requests in 2022.

- [**User import · #403**](https://github.com/grafana-cold-storage/oncall/pull/403) — I wrote the import script and documented how to run it.
- [**Request timeout · #1005**](https://github.com/grafana-cold-storage/oncall/pull/1005) — I adjusted the timeout for the migration tool’s HTTP client.

### Elixir libraries

| Repository | What it does |
| --- | --- |
| [**ex_cloudflare**](https://github.com/gilbertobr/ex_cloudflare) | Lists zones and automates DNS record creation, updates and deletion through the Cloudflare API. |
| [**ex_servicenow**](https://github.com/gilbertobr/ex_servicenow) | Retrieves, creates and updates incidents and change requests through the ServiceNow API. |

## Day-to-day platform engineering

- **Software** — I build APIs and automation tools in Go, Python and Elixir.
- **Observability** — I troubleshoot OpenTelemetry instrumentation and use Datadog, Prometheus and Grafana to diagnose issues and tune alerts.
- **Infrastructure as code** — I use Terraform and Helm to version and review monitoring configurations for Kubernetes environments.

## Personal projects

In private repositories, I explore how AI applications preserve context and how to monitor task execution.

- **AgentOS** — a prototype with a FastAPI backend and a local Python component that runs agent tasks and reports execution metrics.
- **Agent Context** — a Python server that uses the Model Context Protocol (MCP) and Git to checkpoint tasks and resume them in a later session.
- **CogniDock** — a retrieval-augmented generation (RAG) application. Elixir uses embeddings generated in Python to retrieve document passages from Qdrant and send the context to Ollama.

I also worked on **SellerHub**, an ERP for Brazilian marketplace sellers that brings products, inventory and orders together using FastAPI, PostgreSQL and TypeScript.
