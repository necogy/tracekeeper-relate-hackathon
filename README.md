# Tracekeeper

**A preflight impact check for AI agent actions, powered by Relate.**

Before an agent changes a workflow, Tracekeeper traces the proposed change through dependent milestones, owners, decisions, and evidence. The reviewer sees the graph-derived path before deciding whether to proceed.

## Try it

Open the live demo: **GitHub Pages link will appear here after deployment.**

Choose Billing, Safety, or Vendor, or type a question such as “What breaks if the billing cutover slips?” The app runs a parameterized Cypher query against a Relate database instantiated in the browser. Results show affected milestones, status, owner, decision, and evidence reference.

## Why Relate

The useful context is relational: workstreams depend on milestones; milestones have owners and may be blocked by decisions; decisions are supported by evidence. Tracekeeper stores and traverses those explicit edges with Relate, so an agent can ground a proposed action in reviewable dependencies instead of relying on a free-form summary.

## Design

- Relate WASM runs in memory in the browser; no backend or API key.
- All fixtures are synthetic. Evidence links use `demo://` references and are illustrative, not external claims.
- Scenario selection is a small deterministic router. The demo does not call an LLM or claim autonomous approval.
- A human retains the release decision. Missing owners or evidence are displayed as missing.
- The single-file app uses the Relate 1.6.0 browser package from jsDelivr.

## Run locally

Serve this folder over HTTP so the browser can load WebAssembly:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.

## License

MIT. Relate is linked under its own Apache-2.0 license.
