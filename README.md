# n8n × oneM2M practice

Lab files for the **oneM2M n8n applications** lecture: n8n workflows that talk to a oneM2M CSE
([Mobius4](https://github.com/iotketi/mobius4)) over HTTP, react to notifications, detect missing
time-series data, and let an AI agent use oneM2M operations as tools (also over MCP).

Tested on 2026-11-30 with **n8n 2.49.8** and **Mobius4 v4.25.1**.

## Start the stack

**Mobius4 from source (default)** — install and run it on your PC as in the Mobius4 README
(`node mobius4.js`, HTTP port 7599). Then run n8n in Docker:

```bash
docker run -d --name n8n -p 5678:5678 \
  --add-host mobius4:host-gateway \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n:2.49.8
```

Open http://localhost:5678 and create the owner account.

- `--add-host mobius4:host-gateway` makes the name `mobius4` inside the n8n container point to your PC,
  so the workflows reach Mobius4 at `http://mobius4:7599/Mobius` (`Mobius` is the CSEBase name).
- Mobius4 sends notifications to n8n through the published port: `http://localhost:5678/webhook/...`.

**Mobius4 in Docker instead** — `cd mobius4 && docker compose up -d`, same n8n command. Only one value changes:

| | Mobius4 from source | Mobius4 in Docker |
|---|---|---|
| n8n → Mobius4 | `http://mobius4:7599/Mobius` | same (port 7599 is published) |
| `notifyBase` in workflow 12 (Mobius4 → n8n) | `http://localhost:5678` | `http://host.docker.internal:5678` |

Inside a container `localhost` is the container itself, so a containerised Mobius4 reaches n8n via
`host.docker.internal`.

If you publish n8n on a host port other than 5678, also set `N8N_EDITOR_BASE_URL` and `WEBHOOK_URL`
to that address (Google OAuth redirect and the chat approval buttons depend on it).

## Import a workflow

Overview › **Create workflow ▾** › **Import from file** → `workflows/NN-*.json`.

Updating to a newer file? Delete (archive) the old workflow first and import again from the Overview page. Importing from inside an open workflow adds the nodes to that canvas, so you end up with two copies side by side (`Settings` and `Settings1`).

After importing, open each Webhook node and check **Path**: the import can replace it with a random value, and then Mobius4's notifications never arrive. Set it back to `onem2m-notify` (13), `onem2m-log` (14), `onem2m-missing` (21), `onem2m-recover` (22) or `onem2m-diagnose` (32), then Publish.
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
| `12-resource-setup.json` | 1 | Create AE → `ctrl` container → `ts` timeSeries → five subscriptions (`nu` = `notifyBase` + `/webhook/<path>`); one run builds `sensor1` and `sensor2`; a second run passes on 4105 (409); any other status stops with a message |
| `13-threshold-alert.json` | 1 | Notification receiver → Discord when temperature > 24 °C |
| `14-sheets-logger.json` | 1 | Notification receiver → Google Sheets row |
| `21-silent-sensor.json` | 2 | Missing-data notification (`net` 8, `m2m:tsn`) → Discord |
| `22-restart-recovery.json` | 2 | On missing data: send `restart`, wait 30 s, check `ts/la`, report recovered or escalate |
| `23-dataset-logger.json` | 2 | Every 10 s: both sensors' values into one sheet row, `missing` where the slot is in `missingDataList` |
| `31-onem2m-agent-chat.json` | 3 | Chat agent with oneM2M tools; the device-command tool needs human approval (use the hosted chat URL) |
| `32-missing-pattern-diagnosis.json` | 3 | AI diagnoses missing-data patterns; a person approves a restart via a form link sent to Discord |
| `33-mcp-server.json` | 3 | MCP Server Trigger exposing the read-only oneM2M tools at `/mcp/onem2m` |
| `34-mcp-client-agent.json` | 3 | Chat agent that gets its tools from the MCP server (n8n as MCP client) |

Workflow 12 creates both sensors (`sensor1`, `sensor2`) in one run — add a name to the list in its Settings node for more. Run order: 12 → 00 → 13 → 14.
It also creates every subscription the labs use: `sub-alert`, `sub-log` (net 3) and
`sub-missing`, `sub-recover`, `sub-diagnose` (net 8). Publish the receiving workflow when its lab starts.

## Postman

`postman/onem2m-simulator.postman_collection.json` — send commands (stop, run, drop 3, drop-every 5) to sensor1 of the simulator (workflow 00).

`postman/onem2m-mcp.postman_collection.json` — talk to the MCP server (workflow 33) by hand:
`initialize` (saves `mcp-session-id`) → `notifications/initialized` → `tools/list` → `tools/call` ×2.
Collection variable `mcpUrl` defaults to `http://localhost:5678/mcp/onem2m`.
