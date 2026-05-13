# NovaSilicon FA Assistant Demo

A single-page demo that shows how a fabless semiconductor company can put one shared knowledge base behind role-tuned assistants spanning the full silicon lifecycle. Built on Vectara for grounded retrieval against a multi-source corpus (JIRA tickets, customer RMAs, engineering logs, design manuals, ATE test logs, wafer probe data, FA lab reports, errata bulletins, qualification reports).

The fictional product line under investigation is the NovaSilicon VXC2100 / VXC1800.

## What it shows

The page is organized around the four phases of a silicon lifecycle, exposed as a top phase bar:

1. Pre-Silicon (Design & DFT): placeholder, coming soon.
2. Test & Bring-up (Post-Silicon Debug): placeholder, coming soon.
3. Production (Ramp & Yield): live dashboard with a four-persona sidebar (Wei Zhang / Yield Engineer, Rachel Torres / SPC Engineer, David Kim / Test Operations, Sarah Chen / Supply Chain). Picking a persona biases retrieval toward that role's data (yield reports, lot travelers, SPC control records, equipment qual records, process change notices, incoming quality reports, ATE/wafer data, JIRA).
4. Post-Production (Failure Analysis): the primary active phase, with a left-hand persona picker, a Vectara-backed chat, and additional tabs for Inventory, Reports, Glossary, and Setup.

The Post-Production phase ships with five role-tuned personas. Each runs against the same Vectara corpus but applies a different metadata filter and agent, so answers are scoped to what that role should see:

1. Dr. Rachel Mendez (Senior Failure Analysis Engineer): full access; SEM/FIB/EMMI investigations, root-cause analysis across all sources.
2. James Chen (HW Design Engineer, PCIe/DDR): design manuals, engineering logs, JIRA, errata; RTL, timing, and architecture questions.
3. Lisa Park (ATE/Product Test Engineer): ATE logs, wafer probe data, JIRA, errata; yield, parametric shifts, test coverage.
4. Marcus Washington (Field Applications Engineer): customer RMA reports, errata, JIRA; customer issues, workarounds, field deployments.
5. Samira Patel (VP of AI & Advanced Analytics): executive briefing mode; translates technical findings into PPM, yield, and revenue impact.

A debug panel in the bottom corner shows every Vectara request and response in real time, which is useful when demoing how persona filters and agent selection affect retrieval and grounding.

## Files

| File          | Purpose                                                |
|---------------|--------------------------------------------------------|
| `index.html`  | The full demo (single-page app, no build step).        |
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
2. Go to [Render -> New -> Blueprint](https://dashboard.render.com/select-repo?type=blueprint).
3. Pick this repo. Render reads `render.yaml` and provisions a static site.
4. Once the deploy finishes, Render gives you a public URL (something like `https://novasilicon-fa-demo.onrender.com`).

No build step runs; Render just serves the files in the repo root.

## Configuration

Vectara settings are defined near the top of the application script in `index.html`:

```js
const VECTARA_BASE_URL = 'https://api.vectara.io/v2';
const AGENT_KEYS = {
    fast:          'semiconductor-fa-agent-fast',
    comprehensive: 'semiconductor-fa-agent',
    executive:     'semiconductor-fa-executive'
};
const CORPUS_KEY = 'semiconductor-fa-demo';
// API_KEY is read from localStorage, falling back to a baked-in demo key.
```

The three agents are created or updated from the in-app Setup tab (Post-Production phase):

1. `semiconductor-fa-agent-fast`: quick-answer FA agent (concise root-cause analysis).
2. `semiconductor-fa-agent`: comprehensive FA agent (thorough, cross-referenced analysis).
3. `semiconductor-fa-executive`: executive-insights agent (business-impact framing for the VP persona).

All three point at the same `semiconductor-fa-demo` corpus. To target a different corpus or key, either edit those constants and redeploy (Render auto-deploys on push to the connected branch), or open the in-app Settings dialog and override the API key and corpus key at runtime; the API key is then persisted in `localStorage`.
