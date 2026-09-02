# ADI Fab Assistant Demo

A single-page demo of a Vectara-backed assistant for fab process engineers. One shared corpus (`analog_devices`) sits behind four role-tuned personas; each role writes a different set of metadata filters into its agent session, so the same agent retrieves different evidence depending on who is asking.

The corpus covers three planted scenarios: a chamber temperature drift on an Applied Materials etch tool (S1), a lot with high sheet resistance on a Tokyo Electron diffusion furnace (S2), and a Lam Research roughing pump trending toward failure (S3). 28 documents across five source types (FDC alerts, SPC/readings tables, tribal knowledge, qual deviations, vendor procedures), plus three MCP tools for live numbers (datalog, measurement trend, spec compliance by lot).

## What it shows

The page is organized around a four-phase fab operations bar (Monitor, Investigate, Disposition, Maintain). Investigate is the live phase; the other three are placeholders.

The Investigate phase has a left-hand role picker, a chat backed by the `adi_manufacturing_assistant` agent, and two more tabs: Inventory (a live listing of the corpus with stat cards by source type, module, vendor, scenario and lot) and Glossary (fab terms used in the corpus).

The four roles:

1. Priya Raman, Process Engineer: full access to every source and the numeric tools.
2. Tom Alvarez, Equipment Engineer: alerts, readings and vendor procedures. No tribal notes, no QD tickets.
3. Mei-Lin Wu, Quality Engineer: alerts, readings and every qual-deviation ticket. No vendor procedures, no tribal notes.
4. Derek Holt, Shift Lead: FDC alert narratives and tribal notes only. No readings tables, vendor procedures or QD tickets.

Every answer is a structured investigation (summary, timeline, evidence, root cause, recommended fix, precedents considered). Each claim carries numbered citation chips; clicking one opens the cited document from the corpus in a preview pane, scrolled to the retrieved section. Citations to the numeric tools open that tool call's full input and output in the investigation trace instead.

An API debug panel in the bottom corner shows every Vectara request and response in real time.

## Files

| File          | Purpose                                                |
|---------------|--------------------------------------------------------|
| `index.html`  | The full demo (single-page app, no build step, no external dependencies). |
| `render.yaml` | Render Blueprint: one-click static-site deploy.        |
| `README.md`   | This file.                                             |

## Local preview

Any static file server works. From the repo root:

```bash
python3 -m http.server 8080
# then open http://localhost:8080
```

## Deploying to Render

The repo includes `render.yaml`, so:

1. Push the repo to GitHub.
2. Go to Render, New, Blueprint, and pick this repo. Render reads `render.yaml` and provisions a static site.
3. Once the deploy finishes, Render gives you a public URL.

No build step runs; Render just serves the files in the repo root.

## Configuration

Defaults are defined near the top of the application script in `index.html`:

```js
const DEFAULTS = {
    apiKey: '...',                          // demo key for the analog_devices corpus
    agentKey: 'adi_manufacturing_assistant',
    corpusKey: 'analog_devices'
};
```

All three can be overridden at runtime from the Settings dialog (gear icon, top right); overrides persist in this browser's `localStorage` under `adi_api_key`, `adi_agent_key` and `adi_corpus_key`.

## How the role filters reach the agent

Each of the agent's four `corpora_search` tools reads its metadata filter from the session rather than from a fixed string:

```json
"metadata_filter": { "$ref": "session.metadata.filter_vendor" }
```

with one key per tool: `filter_alerts`, `filter_vendor`, `filter_tribal`, `filter_qual`. When a role is selected, the app creates a session whose metadata carries that role's four filters. A source the role must not see gets a filter that matches nothing (`doc.source_type = '__blocked__'`), so the tool still runs but returns no results.

Because the agent now depends on those session keys, any other client of `adi_manufacturing_assistant` must set them too, or its search tools will have nothing to filter on.

## Streaming and multi-turn

Every turn sends `since: "start"`, so Vectara replays the whole session history before streaming the new turn's events. The app de-duplicates by each event's stable `id` (never by position: the replay omits some event types the live stream included, so positional counting drifts on turn two). The final `structured_output` event is rendered as the answer; `tool_input` and `tool_output` events drive the live investigation widget and populate the citation registry.
