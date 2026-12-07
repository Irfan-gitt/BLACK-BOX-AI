# BLACKBOX

BLACKBOX is a local execution debugger for Python AI applications. Add a callback config to an existing LangGraph or LangChain invocation, inspect the recorded run, describe the intended behavior and confirm the rules. The investigation links divergences and suggested repairs to the recorded spans.

## Start the local service

From the repository root with Python 3.11+ and uv installed:

```powershell
uv sync --locked --no-dev
uv run --no-dev black-box-ai
```

Open **http://127.0.0.1:8000** for the dashboard or **http://127.0.0.1:8000/docs** for the API. The prebuilt dashboard is included. SQLite history lives under `.blackbox/` relative to the startup directory. No cloud key or Node installation is required to use the built dashboard.

## Connect an existing application

Run this in the external application’s environment, adjusting the checkout path as needed:

```powershell
uv pip install "D:\Eternal-codes\BLACK-BOX-AI\packages\blackbox-sdk"
```

```python
from blackbox import BlackBox

with BlackBox(project="my-agent") as bb:
    result = graph.invoke(inputs, config=bb.config())
```

For declared graph edges and existing application settings, use `bb.config(existing_config, graph=graph)`. For async use `await graph.ainvoke(inputs, config=bb.config())`. In a service, retain one recorder across requests and close it at shutdown. The SDK is also buildable as a wheel and has no backend dependency. No package has been published. [SDK reference](docs/SDK_REFERENCE.md)

## Try a real working example

Keep the server running and use a second terminal in the checkout. The consumer needs only the SDK and LangGraph.

```powershell
uv venv .consumer --python 3.11
uv pip install --python .consumer/Scripts/python.exe ./packages/blackbox-sdk "langgraph==1.2.25"
.consumer\Scripts\python examples/policy_agent.py
```

Refresh the dashboard and select **benchmark-wrong_route**. The application finishes and answers “20 days”. Its classifier emitted `{"route":"chat"}` for a company-policy question. The confirmed route oracle expects `policy`, so the report flags the classifier and links its state update. The healthy control gives the same answer with the expected route. The samples use controlled documents and a LangChain fixture model; no paid inference is involved. [Recorded walkthrough](workflows/10_END_TO_END_WALKTHROUGH.md)

## Investigate your own run

1. Select a run, inspect its graph or timeline, and open a span. Solid gray edges show nesting. Dashed edges have inferred route provenance. Blue edges represent explicit application predecessors.
2. In **Expected workflow**, enter “Require retrieve. Run retrieve before answer.” Extract the draft, edit rules and confirm the version. Add retrieve to covered only when its invocation is known to generate a callback.
3. In **Investigation**, choose the confirmed version and select **Analyze run**. Follow evidence buttons, inspect competing explanations and trade-offs, and export JSON or Markdown.

## Privacy and optional cloud

Metadata-only capture is the default. Set `capture="redacted"` on the SDK to include sanitized inputs, state updates, outputs and errors. Redaction is best effort. Use allow/deny policies for sensitive applications. Explicitly set the following in the **server process environment** only if cloud analysis is wanted:

```powershell
$env:BLACKBOX_CLOUD="1"
$env:BLACKBOX_PROVIDER="groq"
$env:BLACKBOX_MODEL="<model ID enabled for your account with JSON output>"
# Supply GROQ_API_KEY through your local secret management.
uv run --no-dev black-box-ai
```

OpenRouter uses `BLACKBOX_PROVIDER=openrouter` and `OPENROUTER_API_KEY`. Model selection is explicit. The UI has separate consent controls for intent extraction and trace investigation. No background paid analysis is scheduled. Optional timeout, fallback model and output-token settings are documented in the [implementation report](docs/FINAL_IMPLEMENTATION_REPORT.md). Review available models in the [Groq catalog](https://console.groq.com/docs/models) or the [OpenRouter API reference](https://openrouter.ai/docs/api/reference/overview).

## Develop and verify

```powershell
uv sync --locked --all-packages
uv run pytest -q
uv run ruff check src packages tests examples
uv run mypy
npm --prefix frontend ci
npm --prefix frontend test
npm --prefix frontend run build
uv build --all-packages
```

Use `npm --prefix frontend run dev` alongside the local server for Vite development. [Evaluation and external/browser verification](workflows/09_EVALUATION.md) · [System walkthrough](workflows/00_SYSTEM_OVERVIEW.md) · [Architecture decisions](docs/ARCHITECTURE.md) · [Interview guide](docs/INTERVIEW_GUIDE.md) · [Implementation log](docs/IMPLEMENTATION_LOG.md) · [Verification report](docs/FINAL_IMPLEMENTATION_REPORT.md)

BLACKBOX is a single-user loopback service. Unsupported framework operations need manual instrumentation, and absent evidence can produce unknown results. Recommendations remain unverified until independently checked. [Known limitations](docs/KNOWN_LIMITATIONS.md)

