# Error Recovery for AI Agents

This package ships error handling and recovery patterns for improved reliability of AI Agents, as a native [Pydantic AI 2.0](https://github.com/pydantic/pydantic-ai) capability.

> [!NOTE]
> This package is in early development, the API might still change before v1.0.

## Motivation

Agentic tool calling can fail for many reasons, and adding error handling and retries to every tool is cumbersome. For third-party tools and MCPs, it's often impossible. `ToolErrorRecovery` is a standardized capability for AI agents to recover from errors during tool calls. Similar in spirit to [FastAPI's exception handlers](https://fastapi.tiangolo.com/tutorial/handling-errors/#install-custom-exception-handlers), but for agents.

## Related Work

This package combines the ideas and vocabulary of [pydantic-ai-harness PR #171](https://github.com/pydantic/pydantic-ai-harness/pull/171) with its own mechanics: it uses a `classify` callable rather than a per-tool strategy map for more flexibility; a single `wrap_tool_execute` hook rather than two; and does not expose `str(error)` to the agent by default for added security. It is intended as a stand-alone capability, but also as a proposal of how to make progress on PR #171.

## Quick Start

```bash
pip install pydantic-ai-error-recovery
```

```python
from pydantic_ai import Agent
from pydantic_ai_error_recovery import ToolErrorRecovery

agent = Agent('openai:gpt-5', capabilities=[ToolErrorRecovery()])
```

Out of the box, errors raised before a request was sent (refused connections, connect timeouts) are retried, bugs are propagated, and everything else is reported to the model, preventing a crash of the agent run. Continue reading to learn how to customize the capability.

## Features

The `ToolErrorRecovery` capability supports four different recovery outcomes:

| Outcome | Effect |
|---|---|
| **retry** | Re-attempt the tool call a number of times (invisible to the model) |
| **inform** | Report a terminal failure to the model via `ToolFailed` (`outcome='failed'`) |
| **fallback** | Return a substitute value as the tool result |
| **propagate** | Re-raise the exception, will crash the run unless caught by another wrapper |


## Error Classification

`ToolErrorRecovery` intercepts tool execution errors and applies a per-error reaction. A `classify` callable you supply inspects each failure and returns the intended recovery outcome:

```python
def classify(ctx: RunContext[Any], call: ToolCallPart, error: BaseException) -> RecoveryOutcome:
    if isinstance(error, SomeException):
        return RecoveryOutcome.inform(
            label='Tool call ran into SomeException',
            expose_message=False,
        )
    # and so on
```

**Notes:**
- You can classify on a tool's name and other properties of the tool call, on the exception type, or both.
- The `ctx: RunContext` parameter is included for cases in which your classification logic additionally depends on the run context.
- To not interfere with existing error handling, the following exceptions from the Pydantic AI control flow are never classified: `SkipToolExecution`, `CallDeferred`, `ApprovalRequired`, `ModelRetry`, `ToolRetryError`, `ToolFailed`, `ToolFailedError`, a sub-agent's `RunCancelled`, which Pydantic AI reports to the model itself for a call the model made, and the `ToolRetriesExceeded` that ends the run once a tool used up its own retries.
- Special care must be taken when classifying an exception which is a subclass, be careful about the order of `isinstance(...)` calls, or use `type(...) is` instead.
- The `inform` text and the `fallback` value are produced after every `after_tool_execute` hook and outside innermost wrappers such as `ToolGuardrail`, so result screening does not see them. Only expose exception text (`expose_message`, `include_traceback`, `format_error`) you trust to reach the model.
- Pydantic AI Harness's `ReportToolErrors` wraps the toolset, so it handles a tool's exception before `ToolErrorRecovery` sees it, whatever the order of capabilities. Combine the two only with a narrow `ReportToolErrors(exceptions=...)` that leaves the types you classify to `ToolErrorRecovery`.

## Default Behaviour

As mentioned above, control flow exceptions are never classified. Our default classifier is:

```python
def classify(ctx: RunContext[Any], call: ToolCallPart, error: BaseException) -> RecoveryOutcome:
    if isinstance(error, DEFAULT_BUG_TYPES):
        return RecoveryOutcome.propagate()
    if isinstance(error, HookTimeoutError):
        return RecoveryOutcome.inform()
    if isinstance(error, DEFAULT_TRANSIENT_TYPES):
        return RecoveryOutcome.retry(3)
    return RecoveryOutcome.inform()
```

A tool marked idempotent or read-only with Pydantic AI's `ToolAnnotations` can also be retried after a request was sent, since repeating it has no further effect. MCP tools get these annotations from their server, so rely on them only for servers you trust:

```python
import httpx
from pydantic_ai_error_recovery import RecoveryOutcome, default_classify


def classify(ctx: RunContext[Any], call: ToolCallPart, error: BaseException) -> RecoveryOutcome | None:
    annotations = ctx.tools[call.tool_name].annotations
    if annotations and (annotations.idempotent or annotations.read_only) and isinstance(error, httpx.ReadTimeout):
        return RecoveryOutcome.retry(3)
    return default_classify(ctx, call, error)
```

The classification function is the key piece required to construct your own RecoveryPolicy via `RecoveryPolicy(classify=classify)`. A fully custom example could look like this:

```python
from pydantic_ai import Agent
from pydantic_ai_error_recovery import ToolErrorRecovery

def classify(...):
    # your classification logic

agent = Agent('openai:gpt-5', capabilities=[
    ToolErrorRecovery(
        policy=RecoveryPolicy(
            classify=classify,
            format_error=my_formatter,
            max_message_len=450,
            include_traceback=False,
            logger=my_logger,
        ),
        max_recoveries=10,
        per_tool_recoveries={'my_tool_name': 5},
    )
])
```

## Contributing

We welcome community contributions under Apache-2.0. Please create an issue to discuss an improvement, or submit a pull request. Clone the repository, then run:

```bash
make install   # uv sync --extra dev
make all       # lint, format, typecheck, and tests with 100% branch coverage
```

Please ensure that `make all` passes before committing. Coding standards, file layout, and testing patterns can be found in [AGENTS.md](https://github.com/aixbrain/pydantic-ai-error-recovery/blob/main/AGENTS.md).

## License

[Apache-2.0](https://github.com/aixbrain/pydantic-ai-error-recovery/blob/main/LICENSE)
