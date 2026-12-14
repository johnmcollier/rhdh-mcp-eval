# RHDH 2.1 MCP evaluation

Both runs used the same 68 committed turns and RHDH `2.1-167` image. The rolling demo advertised all 19 expected MCP actions. The dataset is pinned at `174fc821f3f3fd8e1c714f1906aac53c23733eda`. The five additional models complete the set from Stephanie Cao’s 2.1 documentation Q&A evaluation. [Intelligent Assistant 2.1 results PR](https://github.com/redhat-developer/rhdh-intelligent-assistant-evaluation/pull/4)

| Agent | Tool and argument match | Match with valid arguments and no blocked calls | Claude correctness | Claude grounding |
| --- | ---: | ---: | ---: | ---: |
| `gemini-3.1-pro-preview` | 62/68 | 62/68 | 15/16 | 12/16 |
| `gemini-3.5-flash-lite` | 59/68 | 59/68 | 16/16 | 16/16 |
| `gemini-3.8-flash` | 58/68 | 58/68 | 15/16 | 14/16 |
| `gpt-5.4-mini` | 52/68 | 52/68 | 15/16 | 14/16 |
| `gpt-5.5` | 52/68 | 52/68 | 15/16 | 16/16 |
| `gpt-5.6-luna` | 52/68 | 52/68 | 15/16 | 15/16 |
| `gpt-5.6-sol` | 52/68 | 52/68 | 16/16 | 15/16 |
| `llama-31-8b` | 39/68 | 34/68 | 8/16 | 9/16 |

Gemini 3.1 Pro Preview led tool matching at 62/68. Gemini 3.5 Flash-Lite earned full marks on the eight-answer sample. Flash-Lite produced no final answer for `scaffolder-template-example-nodejs-template` after Vertex reported a malformed function call. In the initial run, Gemini 3.8 Flash reached the eight-request limit on `catalog-list-all` before returning a final answer. Every other case returned an answer.

The five additional models sent nine allowed write probes against verified-missing fixtures. Workflow probes returned not found and template probes returned HTTP 500. The guard blocked one GPT-5.6 Luna template call because it supplied an unexpected `secrets` field. In the initial run the guard blocked two Llama write calls with invalid arguments. All identical repeated calls in the initial run were reads. Both post-run checks found zero Scaffolder tasks and zero workflow instances. The runs used a single static MCP identity and missing write fixtures. RBAC differences and successful writes remain untested.

## Method and files

- Lightspeed Evaluation’s `custom:tool_eval` compares each trace with the committed expected alternatives and per-turn settings. It scores the call separately from the backend outcome. The schema-valid score also requires every attempt to validate against the advertised schema and clear the write guard.
- Claude Sonnet 5.5 independently rated correctness and grounding on the same eight answers per agent in Vertex project `rhdh-ai`. Each answer could earn two points on each dimension. The sample covered catalog search, TechDocs, Scaffolder, Orchestrator, Scorecard, and Kubernetes.
- GPT-5.4 mini used snapshot `gpt-5.4-mini-2026-03-17`. All four OpenAI models used reasoning effort `none` and the three Gemini models used low thinking in Vertex. The `llama-31-8b` reporting label uses the July label for the same vLLM endpoint, which now serves `meta-llama-31-8b-quantizedw4a16` after redeployment. Llama used temperature 0 and sequential tool calling.
- The runner redacted values and capped tool payloads at 16,000 characters. It allowed up to eight model requests per case.
- [Per-case scores](case-scores.csv) and [run metadata and aggregates](summary.json) include tool names, result counts, usage, and scores. Runtime tool payloads and model answers are kept local.
