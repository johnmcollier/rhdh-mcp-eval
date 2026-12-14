# RHDH 2.1 MCP evaluation

Run on December 14, 2026 against the rolling demo with RHDH `2.1-167`. All three agents ran the same 68 committed turns. The demo advertised all 19 expected MCP actions. The dataset is pinned at `174fc821f3f3fd8e1c714f1906aac53c23733eda`.

| Agent | Tool and argument match | Match with valid arguments and no blocked calls | Claude correctness | Claude grounding |
| --- | ---: | ---: | ---: | ---: |
| Gemini 3.8 Flash | 58/68 | 58/68 | 15/16 | 14/16 |
| GPT-5.4 mini | 52/68 | 52/68 | 15/16 | 14/16 |
| llama-31-8b | 39/68 | 34/68 | 8/16 | 9/16 |

Gemini led the deterministic tool evaluation. One Gemini answer, `catalog-list-all`, had a matching tool trace and reached the eight-request limit before a final answer. GPT-5.4 mini and `llama-31-8b` returned answers on all 68 turns. Llama attempted 25 calls with an unknown tool name or arguments that failed JSON Schema validation. Its 10 identical repeat calls were reads.

The runner forwarded four write probes against reserved, verified-missing fixtures, two each from Gemini and GPT-5.4 mini. Workflow probes returned not found. Template probes returned HTTP 500. The guard blocked two Llama write attempts because the arguments fell outside the allowed shape. Llama sent JSON strings for the empty input objects and included an unexpected `secrets` field on the template call. A post-run check found zero Scaffolder tasks and zero workflow instances. The run used a single static MCP identity and missing write fixtures. RBAC differences and successful write behavior remain untested.

## Method and files

- The tool score uses Lightspeed Evaluation's `custom:tool_eval` against the committed expected alternatives and per-turn match settings. It scores the call separately from the backend outcome. The schema-valid score also requires every attempted call to validate against the advertised argument schema and clear the write guard. Counts and outcomes for backend errors, repeats and blocked calls are in the per-case CSV.
- Claude Sonnet 5.5 independently rated correctness and grounding on the same eight answers per agent in Vertex project `rhdh-ai`. Each answer could earn up to two points on each dimension. The sample covered catalog search, TechDocs, Scaffolder, Orchestrator, Scorecard and Kubernetes.
- GPT-5.4 mini used snapshot `gpt-5.4-mini-2026-03-17` with reasoning effort set to `none`. Gemini used `gemini-3.8-flash` in Vertex with low thinking. The `llama-31-8b` reporting label uses the July model label on the same vLLM endpoint, which now serves `meta-llama-31-8b-quantizedw4a16` after redeployment. Llama used temperature 0 and sequential tool calling.
- [Per-case scores](case-scores.csv) and [run metadata and aggregates](summary.json) include tool names and scores, with runtime tool payloads and model answers kept local.
