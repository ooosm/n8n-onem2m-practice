# n8n × oneM2M practice

Lab files for the **oneM2M n8n applications** lecture: n8n workflows that talk to a oneM2M CSE
([Mobius4](https://github.com/iotketi/mobius4)) over HTTP, react to notifications, detect missing
time-series data, and let an AI agent use oneM2M operations as tools (also over MCP).

Tested on 2026-11-30 with **n8n 2.49.8** and **Mobius4 v4.25.1**.

## Start the stack

```bash
git clone https://github.com/iotketi/mobius4 && cd mobius4
docker compose up -d                       # Mobius4 + PostgreSQL + MQTT on network mobius4_default

docker run -d --name n8n --network mobius4_default -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  -e GENERIC_TIMEZONE=Asia/Seoul -e TZ=Asia/Seoul \
  docker.n8n.io/n8nio/n8n:2.49.8
```

Open http://localhost:5678 and create the owner account.

- n8n reaches Mobius4 at `http://mobius4:7599/Mobius`; Mobius4 sends notifications to `http://n8n:5678/webhook/...`.
  The workflows assume these names — keep the container name `n8n`.
- If you publish n8n on a host port other than 5678, also set `N8N_EDITOR_BASE_URL` and `WEBHOOK_URL`
  to that address (Google OAuth redirect and the chat approval buttons depend on it).

## Import a workflow

Overview › **Create workflow ▾** › **Import from file** → `workflows/NN-*.json`.
Nodes that need a credential show a warning — select your own:

| Credential | Used by |
|---|---|
| Discord Webhook (a channel webhook URL) | 13, 21, 22, 32 |
| Google Sheets OAuth2 | 14, 23 — replace `<YOUR_SPREADSHEET_ID>` in the Sheets node |
| Google Gemini (PaLM) API key — model `gemini-3.5-flash-lite` | 31, 32, 34 |

Workflows that start from a webhook, schedule or chat must be **Published** to run in production.

## Workflows

| File | Part | What it does |
|---|---|---|
| `00-sensor-simulator.json` | 2 | Simulated sensors `sensor1`, `sensor2`: every 10 s on the clock, read the latest command in `{sensor}/ctrl` and create a `<timeSeriesInstance>` in `{sensor}/ts`. Commands (`con` of a contentInstance in `ctrl`): `run`, `stop`, `restart`, `drop N`, `drop-every K` |
| `11-hello-csebase.json` | 1 | Retrieve `<CSEBase>` |
| `12-resource-setup.json` | 1 | Create AE → `ctrl` container → `ts` timeSeries → subscription; a second run passes on 4105 (409) |
| `13-threshold-alert.json` | 1 | Notification receiver → Discord when temperature > 24 °C |
| `14-sheets-logger.json` | 1 | Notification receiver → Google Sheets row |
| `21-silent-sensor.json` | 2 | Missing-data notification (`net` 8, `m2m:tsn`) → Discord |
| `22-restart-recovery.json` | 2 | On missing data: send `restart`, wait 30 s, check `ts/la`, report recovered or escalate |
| `23-dataset-logger.json` | 2 | Every 10 s: both sensors' values into one sheet row, `missing` where the slot is in `missingDataList` |
| `31-onem2m-agent-chat.json` | 3 | Chat agent with oneM2M tools; the device-command tool needs human approval (use the hosted chat URL) |
| `32-missing-pattern-diagnosis.json` | 3 | AI diagnoses missing-data patterns; a person approves a restart via a form link sent to Discord |
| `33-mcp-server.json` | 3 | MCP Server Trigger exposing the read-only oneM2M tools at `/mcp/onem2m` |
| `34-mcp-client-agent.json` | 3 | Chat agent that gets its tools from the MCP server (n8n as MCP client) |

Workflow 12 creates one sensor per run — change `sensor` / `origin` in its Settings node and run it again
for `sensor2`. Subscriptions for workflows 14, 21, 22, 32 are created as described in the lecture
(their `nu` is `http://n8n:5678/webhook/<path>` of the receiving workflow).

## Postman

`postman/onem2m-mcp.postman_collection.json` — talk to the MCP server (workflow 33) by hand:
`initialize` (saves `mcp-session-id`) → `notifications/initialized` → `tools/list` → `tools/call` ×2.
Collection variable `mcpUrl` defaults to `http://localhost:5678/mcp/onem2m`.
