# Maestro — Orquestrador de Automações Distribuído

Sistema para agendar, executar e monitorar automações em máquinas distribuídas: um plano de controle central envia jobs para agentes headless, recebe telemetria em tempo real e registra cada execução.

> **EN:** Distributed automation orchestrator — a central control plane dispatches jobs to headless worker agents over WebSockets, collects live telemetry and records every execution.

## O problema

Automações corporativas costumam viver espalhadas em máquinas individuais, sem visibilidade de quem executou o quê, quando, com qual resultado — e sem noção do retorno financeiro do tempo economizado. O Maestro centraliza esse controle com isolamento multi-tenant e prepara o terreno para cálculo de ROI das automações.

## Arquitetura

```mermaid
flowchart LR
    Web[web-app<br/>Next.js + MUI] --> CP[control-plane<br/>FastAPI]
    Bot[Bot Telegram / Teams] --> CP
    CP <-->|WebSocket: telemetria e jobs| Worker[worker-agent<br/>Python headless]
    CP --> DB[(PostgreSQL<br/>multi-tenant, JSONB)]
    Worker --> Jobs[Execução local<br/>com timeout]
```

| Componente | Papel | Stack |
|---|---|---|
| [`control-plane/`](control-plane/) | API central: automações, agentes e jobs; orquestração via WebSocket; bots de controle remoto | Python, FastAPI, SQLAlchemy async, PostgreSQL/SQLite |
| [`worker-agent/`](worker-agent/) | Agente headless na máquina do cliente: heartbeat de telemetria (CPU/RAM) a cada 10s e execução de jobs com timeout | Python, websockets, psutil |
| [`web-app/`](web-app/) | Site institucional e dashboard com console ao vivo e relatórios de ROI | Next.js, React 19, MUI, TypeScript |

O modelo de dados é multi-tenant desde a fundação (`tenant_id` em todas as tabelas, JSONB para métricas e configurações dinâmicas). A arquitetura completa, incluindo o contrato WebSocket, está em [`maestro_planning_and_architecture.md`](maestro_planning_and_architecture.md), e o roteiro em fases em [`PLANEJAMENTO_MACRO.md`](PLANEJAMENTO_MACRO.md).

## O que já funciona

- Control plane FastAPI com routers de automações, agentes e jobs, parâmetros tipados e multi-agendamento.
- Comunicação em tempo real por WebSocket: handshake do agente, telemetria periódica e ciclo de vida do job (início, conclusão, erro).
- Worker headless que executa comandos com timeout e devolve exit code, stdout e stderr.
- Bot de Telegram para controle remoto e seed de banco para setup inicial.
- Dashboard web com landing, features, pricing, cadastro, console ao vivo e relatórios de ROI.

## Como rodar (desenvolvimento)

Pré-requisitos: Python 3.11+ com [uv](https://docs.astral.sh/uv/) e Node.js.

```bash
# 1. Control plane (API + WebSocket)
cd control-plane
uv sync
uv run uvicorn src.main:app --reload

# 2. Worker agent (em outro terminal)
cd worker-agent
uv sync
uv run python -m src.main

# 3. Web app (em outro terminal)
cd web-app
npm install
npm run dev
```

Variáveis de ambiente: o worker lê `MAESTRO_WS_URL` e o token do agente via `.env`; o control plane lê a URL do banco via ambiente (SQLite por padrão em desenvolvimento, PostgreSQL no desenho de produção).

## Status e limitações

Protótipo funcional da Fase 1 (core, conectividade e bots), em evolução para o MVP SaaS da Fase 2. Pontos conhecidos antes de produção: restringir CORS, endurecer a autenticação dos agentes, persistir o ciclo completo de status dos jobs, migrations com Alembic e suíte de testes automatizados. Como o worker executa comandos na máquina do cliente, ele deve rodar apenas em ambientes controlados e com agentes autenticados.
