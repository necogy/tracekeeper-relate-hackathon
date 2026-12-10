# Tracekeeper

**A preflight impact check for AI agent actions, powered by Relate.**

Tracekeeper follows a proposed change through its dependent milestones, owners, decisions, and evidence so a person can review the likely impact before an agent acts.

## Live demo

https://necogy.github.io/tracekeeper-relate-hackathon/

Choose Billing, Safety, or Vendor, or enter a question. The app queries Relate and displays affected milestones, status, owner, decision, and evidence.

## How it uses Relate

- **Mode:** in-memory Relate WASM database in the browser.
- **Graph:** workstreams depend on milestones; milestones have owners and may be blocked by decisions; decisions are supported by evidence.
- **Why this mode:** the synthetic fixture runs locally in the browser with no account, server, API key, or paid service. The fixture in index.html rebuilds the same graph on each page load; the live demo shows the graph-derived paths and results.

All data is synthetic. demo:// references are illustrative, not external evidence. The scenario router is deterministic; the demo does not use an LLM or approve actions autonomously. A human retains the release decision.

## Run locally

Serve the folder over HTTP so the browser can load WebAssembly:

    python3 -m http.server 8000

Then open http://localhost:8000/ . The page loads @relate/relate-wasm v1.5.0 from unpkg.

## AI use disclosure

OpenAI Codex was used for project ideation, implementation assistance, documentation, and debugging. The project uses synthetic data and no LLM at runtime.

## License

MIT. Relate is distributed under its own Apache-2.0 license.
