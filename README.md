<img src="https://raw.githubusercontent.com/gilbertobr/gilbertobr/master/image/chapada.png" width="100%" alt="Trilhas de luz entre as chapadas do Cerrado ao pôr do sol">

<h1 align="center">Gilberto Junior</h1>
<p align="center">
  <strong>Site Reliability Engineering</strong> · Observabilidade · Engenharia de Plataforma
</p>
<p align="center">
  <a href="https://www.linkedin.com/in/gilbertosj/">LinkedIn</a> ·
  <a href="https://github.com/gilbertobr/gilbertobr/blob/master/README.en.md">Read in English</a>
</p>

Comecei em 2012 com redes e servidores. Mais tarde, no centro de operações, passei a automatizar tarefas rotineiras com Python. Hoje sou **Site Reliability Engineer na Stone** e desenvolvo ferramentas para ajudar equipes de engenharia a investigar falhas em produção.

**Quais dados ajudam a explicar uma falha e quanto custa mantê-los?** Essa pergunta orienta meu trabalho com observabilidade. Para responder, combino métricas, logs e rastreamento distribuído com análise de código e testes.

## Código aberto

### Grafana OnCall · Python

Contribuí com a ferramenta de migração do PagerDuty para o Grafana OnCall. Em 2022, os mantenedores do projeto aceitaram dois dos meus pull requests.

- [**Importação de usuários · #403**](https://github.com/grafana-cold-storage/oncall/pull/403) — escrevi o script de importação e documentei como executá-lo.
- [**Tempo limite das requisições · #1005**](https://github.com/grafana-cold-storage/oncall/pull/1005) — ajustei o tempo de espera do cliente HTTP usado na migração.

### Bibliotecas em Elixir

| Repositório | O que o código faz |
| --- | --- |
| [**ex_cloudflare**](https://github.com/gilbertobr/ex_cloudflare) | Consulta zonas e automatiza a criação, atualização e remoção de registros DNS pela API da Cloudflare. |
| [**ex_servicenow**](https://github.com/gilbertobr/ex_servicenow) | Consulta, abre e atualiza incidentes e solicitações de mudança pela API do ServiceNow. |

## Engenharia de plataforma no dia a dia

- **Software** — desenvolvo APIs e ferramentas de automação em Go, Python e Elixir.
- **Observabilidade** — investigo a instrumentação com OpenTelemetry e trabalho com Datadog, Prometheus e Grafana para diagnosticar problemas e ajustar alertas.
- **Infraestrutura como código** — uso Terraform e Helm para versionar e revisar configurações de monitoramento em ambientes Kubernetes.

## Projetos pessoais

Em projetos de código privado, exploro como manter o contexto de aplicações de IA e acompanhar a execução de tarefas.

- **AgentOS** — protótipo com FastAPI e um componente local em Python para executar tarefas de agentes e acompanhar métricas de execução.
- **Agent Context** — servidor em Python que usa o Model Context Protocol (MCP) e Git para registrar o progresso de uma tarefa e retomá-la em outra sessão.
- **CogniDock** — aplicação de geração aumentada por recuperação (RAG). O código em Elixir usa embeddings gerados em Python para buscar trechos de documentos no Qdrant e enviar o contexto ao Ollama.

Também trabalhei no **SellerHub**, um ERP para marketplaces brasileiros que reúne produtos, estoque e pedidos com FastAPI, PostgreSQL e TypeScript.
