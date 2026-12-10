# Dataset

Shared golden evaluation tasks for RHDH MCP tools (RHIDP-14578).

| File | Purpose |
| --- | --- |
| `eval_data.yaml` | RHDH 1.10.2 golden cases |
| [`2.1/rhdh-2.1-mcp-eval.yaml`](2.1/rhdh-2.1-mcp-eval.yaml) | RHDH 2.1 golden cases for the rolling demo |

Per-model traces (`tool_calls`, `response`, `contexts`) are written under
`evaluation-result/<model>/evaluation_dataset.yaml` by `scripts/generate_traces.py`.

Rebuild the 1.10.2 dataset:

```bash
.venv/bin/python scripts/build_gold_dataset.py
```

The 1.10.2 tool names use Backstage MCP form: `<pluginId>.<action-name>`.
