# 🤖 AI-Powered SOC Triage Agent

![Status](https://img.shields.io/badge/status-in_progress-yellow)
![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![Claude](https://img.shields.io/badge/AI-Claude%20API-purple)
![MCP](https://img.shields.io/badge/protocol-MCP-darkblue)
![License](https://img.shields.io/badge/license-MIT-green)

## 📌 Description

An agentic AI system that acts as a virtual L1 SOC analyst. It receives a simulated Elastic security alert, autonomously orchestrates a multi-step investigation — threat intel lookups, WHOIS queries, correlated log searches — and produces a structured triage decision with full reasoning. Built on Anthropic's Claude API and exposed as a Model Context Protocol (MCP) server, making it composable with any MCP-compatible host (Claude Desktop, custom agents, CI pipelines). This is not a chatbot wrapper: it is a tool-using agent that runs an investigation loop and terminates with an actionable verdict.

---

## 🏗️ Architecture

<!-- REPLACE with your draw.io export PNG -->
```
[architecture.png goes here — export from draw.io and commit to /docs/]
```
> **Draw.io file:** [`/docs/architecture.drawio`](./docs/architecture.drawio)

**Agent loop:**
```
Elastic Alert (JSON)
    → Claude Agent (reasoning)
        → Tool: Threat Intel lookup (AbuseIPDB / OTX)
        → Tool: WHOIS query
        → Tool: Log correlation search
        → Tool: MITRE technique lookup
    → Structured Triage Report (verdict + evidence + confidence)
```

---

## 🧰 Tech Stack

| Layer | Tool | Purpose |
|---|---|---|
| AI Core | `Claude API (claude-sonnet)` | Reasoning + tool orchestration |
| Protocol | `MCP (Model Context Protocol)` | Expose agent as composable server |
| Threat Intel | `AbuseIPDB`, `OTX`, `WHOIS` | Autonomous enrichment tools |
| Log Search | `Elasticsearch Python client` | Correlated log queries |
| Alert Input | `JSON (Elastic alert schema)` | Simulated alert ingestion |
| Output | `Structured JSON + Markdown` | Triage report |

---

## ⚙️ Installation

```bash
# 1. Clone
git clone https://github.com/Djabri-Abdelkader/soc-triage-agent.git
cd soc-triage-agent

# 2. Install dependencies
pip install -r requirements.txt

# 3. Set environment variables
cp .env.example .env
# Add: ANTHROPIC_API_KEY, ABUSEIPDB_KEY, OTX_KEY, ELASTIC_URL

# 4. Run as standalone agent
python agent.py --alert ./sample_alerts/suspicious_powershell.json

# 5. Run as MCP server
python mcp_server.py
```

### MCP Client config (Claude Desktop)
```json
{
  "mcpServers": {
    "soc-triage": {
      "command": "python",
      "args": ["/path/to/soc-triage-agent/mcp_server.py"]
    }
  }
}
```

---

## 🚀 Usage Examples

### Input: Simulated Elastic Alert
```json
{
  "rule": { "name": "Suspicious PowerShell Download", "id": "T1059.001" },
  "source": { "ip": "185.220.101.45" },
  "host": { "name": "DESKTOP-WIN10" },
  "process": { "command_line": "powershell -enc IEX(New-Object Net.WebClient)..." },
  "timestamp": "2025-01-15T14:32:01Z"
}
```

### Output: Triage Report
```
════════════════════════════════════════════
  SOC TRIAGE REPORT
  Alert: Suspicious PowerShell Download
  Verdict: TRUE POSITIVE — ESCALATE
  Confidence: HIGH (87%)
════════════════════════════════════════════

  EVIDENCE GATHERED:
  ✓ Source IP 185.220.101.45
    → AbuseIPDB: 98/100 abuse score, Tor exit node
    → OTX: Linked to 3 C2 campaigns (2024)

  ✓ WHOIS: IP registered to known hosting abuse AS

  ✓ Log Correlation: Same host had 4 failed logins
    in the 10 minutes before this alert

  ✓ MITRE T1059.001: PowerShell encoded command
    matches known LOLBas download cradle pattern

  RECOMMENDED ACTION:
  Isolate DESKTOP-WIN10, escalate to L2,
  open incident ticket. Preserve memory dump.

  REASONING CHAIN: [12 steps — see full_report.json]
════════════════════════════════════════════
```

---

## 📖 What I Learned

<!-- ADD entries as you progress — one bullet per discovery, dated -->

### MCP Protocol
- [ ] *[DATE]* — How MCP tool definitions work (name, description, input schema)
- [ ] *[DATE]* — Difference between MCP resources vs tools vs prompts
- [ ] *[DATE]* — How Claude Desktop discovers and calls MCP servers

### Agentic AI Design
- [ ] *[DATE]* — How to structure a system prompt so the agent terminates with a verdict instead of looping
- [ ] *[DATE]* — Why tool descriptions matter more than the system prompt for tool selection
- [ ] *[DATE]* — How to handle tool errors gracefully in an agent loop

### Security Context
- [ ] *[DATE]* — What a real L1 analyst does in the first 5 minutes of triage
- [ ] *[DATE]* — How Elastic alert schema maps to raw log fields

### Engineering
- [ ] *[DATE]* — How to stream Claude API responses and display intermediate steps
- [ ] *[DATE]* — Why structured output (JSON mode) matters for downstream tool consumption

---

## 📋 Project Progress

> Tracked via [GitHub Issues](https://github.com/USERNAME/soc-triage-agent/issues)

| Milestone | Status |
|---|---|
| Project structure + Claude API connected | ⬜ |
| Sample alert JSON schema defined | ⬜ |
| First tool: threat intel lookup | ⬜ |
| Second tool: WHOIS query | ⬜ |
| Third tool: Elastic log correlation | ⬜ |
| Agent loop: receives alert → runs tools → outputs verdict | ⬜ |
| Structured triage report output | ⬜ |
| MCP server wrapper | ⬜ |
| MCP tested in Claude Desktop | ⬜ |
| End-to-end demo: alert in → report out | ⬜ |

---

## 📁 Repo Structure

```
soc-triage-agent/
├── agent.py                     # Standalone agent entry point
├── mcp_server.py                # MCP server wrapper
├── tools/
│   ├── threat_intel.py          # AbuseIPDB + OTX lookup
│   ├── whois_lookup.py          # WHOIS query tool
│   ├── log_correlation.py       # Elastic search tool
│   └── mitre_lookup.py          # MITRE technique lookup
├── prompts/
│   └── triage_system_prompt.txt # Agent system prompt
├── sample_alerts/
│   ├── suspicious_powershell.json
│   ├── lateral_movement.json
│   └── data_exfiltration.json
├── docs/
│   ├── architecture.drawio
│   ├── architecture.png
│   └── mcp-setup.md
├── .env.example
├── requirements.txt
└── README.md
```

---

## 🔗 Related Projects

- [Home SOC Lab](https://github.com/Djabri-Abdelkader/home-soc-lab) — generates the alerts this agent triages
- [Log Parser CLI](https://github.com/Djabri-Abdelkader/log-parser-cli) — provides enriched log context to the agent