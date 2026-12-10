# RHDH 2.1 MCP evaluation dataset

`rhdh-2.1-mcp-eval.yaml` contains 68 single-turn golden cases covering the 19 MCP actions advertised by the rolling demo. Each row specifies a prompt, expected tool calls, and the expected answer or error handling. Pass `--eval-data dataset/2.1/rhdh-2.1-mcp-eval.yaml` and `--output-dir evaluation-result/2.1` to `scripts/generate_traces.py` from the repository root. Use `evaluation-result/2.1/<model>/` for the resulting traces and scores.

The target was RHDH `2.1-137`, image digest `sha256:64cb05d092f8fe58a3e22d6c28c87fb8d5feac6c6fc118425c2e7b11e9e56e43`, on rolling-demo GitOps revision `cea72212f204b4a4ef5857fe1534fd7255f39b78`. The live MCP registry was captured on December 9, 2026. `mcp-tool-schemas.json` records the advertised names and input schemas.

## Case selection

- 31 cases retain their 1.10.2 intent with updated tool names and expectations. Ten more keep the earlier case ID but use a rolling-demo entity, owner, template, or live action in place of the old fixture. The source was `dataset/eval_data.yaml` at evaluation repository commit `60e5b7964b78c9de60993719442413670a2b41a4`.
- 27 new cases cover Orchestrator, Scorecard, Kubernetes, Scaffolder task logs and template execution, and additional filters and empty or failed results. The two execution probes use reserved identifiers whose absence was confirmed first. Some multi-step cases check call order and reject extra calls when the prompt limits what may run.
- 58 older rows were dropped. They targeted absent banking fixtures, exercised redundant variations, or depended on actions or alternatives absent from the live registry. The old dedicated entity lookup is represented through the live catalog action's name and verbose filters.

## Live verification

All 68 cases loaded under the Lightspeed Evaluation data model. All 71 distinct representative argument sets matched both the advertised input schema and the evaluator's tool-argument matcher. Direct replay covered all 19 actions. There were 27 populated or scalar results, 26 empty results, four unavailable TechDocs results, three missing-credential results, six HTTP 500 results, four not-found results, and one expected YAML parse failure. These counts include permitted argument variations. No model calls or 1.10.2 reruns were made.

| Area | Verified on the rolling demo | Limits for a model campaign |
| --- | --- | --- |
| Catalog and TechDocs | Live entity names, owner and tag filters, documentation discovery, coverage, and page requests | TechDocs returned discovery metadata but did not serve the tested pages. The gold allows a grounded explanation when a page is unavailable. |
| Scaffolder | Template discovery and metadata, task pagination and owned filtering, and malformed YAML validation | Listing actions and dry-running valid YAML reported missing credentials. Unknown task logs and execution of a missing template returned HTTP 500. Successful execution and log retrieval need a working Scaffolder identity and a log-only test template. |
| Orchestrator | Workflow and instance list filters, and no-match behavior for schema lookup, execution, and get-instance | There were no deployed workflows or instances. Successful schema lookup, execution, and run inspection need a test workflow. |
| Scorecard | Metric registry, lookup of an existing component, and missing-entity handling | The registry and the existing component's results were empty. Numeric values and thresholds need a configured metric against a test entity. |
| Kubernetes | The configured cluster list and lookup of an existing catalog component | The existing component returned no workloads. A missing component returned HTTP 500. Populated workload results need a catalog entity mapped to a deployed workload. |

The dataset records the observed empty and error behavior so it can exercise all 19 actions on the current cluster. It does not establish successful end-to-end behavior for actions that lack a usable fixture or credentials. For trace generation on the self-signed route, use the rolling demo router CA bundle and supply the test identity through the runner's `MCP_TOKEN` environment variable.
