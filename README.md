# savant-ple

A long-horizon engineering agent harness for
[Physical-Engineering's Last Exam (PLE)](https://ple-bench.com), the
competition on [Kaggle](https://www.kaggle.com/competitions/physical-engineerings-last-exam).

The harness speaks the PLE serve protocol over a WebSocket, drives a
Google-sponsored model through an OpenAI-compatible endpoint, acts in the task
container (shell, files, and the task's own MCP app tools), and finishes with an
independent verification pass before it reports `done`.

## Layout

| File | Purpose |
|---|---|
| `submission.yaml` | Declared model, install command, serve command, non-secret settings |
| `serve.py` | Agent loop, tools, MCP discovery, context compaction, deadline handling, verifier |
| `taskbridge.py` | Serve-protocol implementation (WebSocket server, sessions, requests) |
| `requirements.txt` | Pinned `openai` and `websockets` |
| `artifacts/` | Dev-set outputs exported by `uv run python eval/run.py`, committed with the harness |
| `LICENSE` | Apache-2.0 |

## How it works

1. **Task intake.** The evaluator sends the verbatim instruction, the workdir,
   the limits (6-hour agent budget), and any local MCP servers. The harness
   keeps the instruction pinned at the head of the conversation for the whole
   task.
2. **Explore and plan.** The model inventories the project files, opens the
   ones that matter, and keeps a running plan and deliverable checklist in
   `.savant-plan.md` inside the task container.
3. **Work in verified steps.** Every tool call runs inside the task container:
   `bash`, `read_file`, `write_file`, `edit_file`, plus the project's own MCP
   app tools (documents, spreadsheets, email, CAD). Independent calls of one
   turn run concurrently (the protocol allows eight in flight). Numbers are
   computed with code, and deliverables are written early and refined.
4. **Context management.** Long tool outputs are head/tail clipped; older
   results are trimmed and the middle of the conversation is summarized into
   notes when the prompt crosses the compaction threshold. Claude prompts mark
   the system prompt and newest message for prompt caching.
5. **Independent verification.** When the agent first says it is done, a
   fresh read-only verifier conversation (only the instruction, the summary,
   and `bash`/`read_file`) opens every deliverable and checks paths, formats,
   required content, and recomputed numbers. Its findings open one fix round;
   the harness finishes only after the verifier passes or the budget runs out.
6. **Deadline discipline.** The harness reserves time for a final summary,
   caps every command to the remaining time, and always sends `done` with the
   best available summary.

## Local development

The entry runs locally against any OpenAI-compatible endpoint. For example,
with a local [LiteLLM](https://docs.litellm.ai) proxy in front of an Anthropic
key:

```yaml
# submission.yaml (local runs only)
model_api: openai-compatible/claude-sonnet-5-5
model_base_url: https://llm.example.org/v1
```

```bash
# local.env (outside this repository)
MODEL_API_KEY=<the proxy's key>

uv run python -m kit check ../my-harness --env-file ../local.env \
    --model-base-url http://localhost:4000/v1
uv run python eval/run.py ../my-harness --env-file ../local.env \
    --model-base-url http://localhost:4000/v1
```

The competition itself accepts only `google-cloud/<id>` models; for the
submitted commit `model_api` names the sponsored model and no key is needed.

## Reproduction

`uv run python eval/run.py ../my-harness` re-runs the 29 public dev tasks and
rewrites `artifacts/`; `uv run python -m kit artifacts ../my-harness` validates
the committed artifacts offline.
