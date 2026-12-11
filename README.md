### Hi, I'm Martin Meyer 👋

**AI Data Engineer & Forward Deployed Engineer** based in Berlin — currently **Data Engineer @ DB Systel (Deutsche Bahn)**, previously Business Analytics Consultant @ Deutsche Bahn Connect and Mobility Operations/Analytics @ MOIA & Via. Dual M.Sc. in Industrial Engineering & Management (**TU Berlin**) and Transportation Engineering (**Universidad de Chile**).

I build **end-to-end data pipelines, geospatial decision engines, and governed multi-agent systems** that turn messy real-world data (multi-GB government registers, OGC WFS zoning layers, EU procurement graphs, live grid telemetry) into deployed operational software.

[![Portfolio — Mission Control](https://img.shields.io/badge/Live_Site-martin.martin--agent.win-10b981?style=flat-square)](https://martin.martin-agent.win)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Martin_Meyer-0a66c2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/martin-meyer-450b50147)

---

### Featured Systems & Engineering Showcases

| System | Problem & Engineering Architecture | Stack | Live / Repo |
|---|---|---|---|
| **[🔥 KilnPilot](https://github.com/martinmeyer489/kilnpilot)** | Real-data **Agentic Factory OS** for heavy industry across **134,320 real SCADA rows** (80,882 1-min rotary cement kiln rows, 18,398 paper-mill sheet-break rows, 35,040 15-min 110 kV substation rows) + 52 German cement plants, MaStR ORC units, live eFÜ CEMS & DE-LU EPEX Spot, empirical Ridge ARX system ID, and a **7-rule deterministic safety interlock gate** for operator-in-the-loop control. | `Python (Stdlib)` · `React 18` · `TypeScript` · `SQLite` · `Docker` | **[Live App ↗](https://kiln.martin-agent.win)** · [Repo](https://github.com/martinmeyer489/kilnpilot) |
| **[⚡ DE Energy Live](https://github.com/martinmeyer489/de-energy-live)** | Streams Germany's **9.7M-unit MaStR** power & battery register (~3.3 GB archive) via custom HTTP Range-Request ZIP64 indexing + constant-memory UTF-16 streaming into SQLite, paired with live European spot prices, carbon intensity, and 4-TSO grid load reconciliation. | `Python (Stdlib)` · `SQLite` · `Leaflet` · `Docker` | **[Live App ↗](https://energy.martin-agent.win)** · [Repo](https://github.com/martinmeyer489/de-energy-live) |
| **[🏙️ Berlin Gewerbe Map](https://github.com/martinmeyer489/berlin-gewerbe-map)** | End-to-end commercial site-selection & **Café lease decision engine**: incremental classifieds scraper, binary GeoPackage WKB spatial grid, pure-Python `EPSG:25833` UTM + OGC WFS 2.0 zoning join (Berlin FNP & B-Plan), 5-pillar lease economics model, **Cloudflare D1** history, and **Next.js 15 + shadcn/ui** explorer. | `Python` · `Cloudflare D1` · `Next.js 15` · `TypeScript` · `OGC WFS` | **[Live App ↗](https://gewerbe.martin-agent.win)** · [Repo](https://github.com/martinmeyer489/berlin-gewerbe-map) |
| **[🤖 MartinAgent](https://github.com/martinmeyer489/MartinAgent)** | Production governance & tooling harness for running **4 AI coding agents** (Claude Code, Google Antigravity, Devin, OpenCode) concurrently on one server: deterministic `PreToolUse` guard hooks, session telemetry briefs, zero-leakage secret execution (`agent-secret`), tree-sitter AST code graphs (`graphify`), and shared Chromium QA. | `Python` · `Tree-Sitter` · `Playwright` · `Docker` · `AgentOps` | [Architecture & Toolkit](https://github.com/martinmeyer489/MartinAgent) |
| **[🇪🇺 TED Procurement Agent](https://github.com/martinmeyer489/ted-agent)** | Agentic B2G workspace over European Union public tenders (*Tenders Electronic Daily*): orchestrates structured **TED API v3** expert search, **SPARQL** knowledge-graph queries, and notice analysis over SSE to dynamically drive a sortable **Next.js 15 + shadcn/ui** tender table. | `FastAPI` · `Agno` · `SPARQL` · `Next.js 15` · `PostgreSQL` | [Architecture & Repo](https://github.com/martinmeyer489/ted-agent) |

---

### Recent Hackathons & Competitive AI Systems

- **Siemens Mobility Hackathon — Supplier Risk Intelligence (2026):** Built a parallel multi-agent deep-research pipeline (DuckDB + tiered LLM routing + Tavily web intelligence + live SSE streaming) scoring real suppliers across 8 risk dimensions alongside a 10,000-supplier Next.js dashboard ([team repo](https://github.com/Sy-D/suppler-risk-intelligence-siemens-hackathon)).
- **AWS Agentic Football Cup (2026):** Built real-time autonomous 5v5 multi-agent tactics on Amazon Bedrock AgentCore / Strands Agents SDK under a strict 1-second tick latency budget.

---

### Core Stack

- **Data Engineering & Storage:** Python, SQL, PostgreSQL / Supabase, SQLite, Cloudflare D1, DuckDB, Databricks (Delta Lake, Mosaic AI), Streaming XML / WKB / GML ETL
- **AI & Agentic Systems:** Multi-agent orchestration (Agno, Claude Code, Antigravity, Devin), Tool-calling & SPARQL/SQL generation, Deterministic Guard Hooks, Context & AST Graph Engineering (`graphify`)
- **Geospatial & Full-Stack Delivery:** OGC WFS 2.0, Coordinate Projections (`EPSG:25833` / `EPSG:3857`), Next.js 15, TypeScript, Tailwind CSS, shadcn/ui, FastAPI, Docker, Cloudflare Tunnels
