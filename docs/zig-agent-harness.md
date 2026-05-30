# Zig Agent Harness Starter

## Overview

This document outlines a practical starting architecture for a general-purpose agent harness in Zig, inspired by the layered shape used by Pi Mono while simplifying the first version for learning, speed, lower memory, safer execution, easier deployment, and better debuggability. The core pattern is to keep provider access, the agent loop, runtime state, and user interface as separate layers so each concern can evolve independently. [1]

The recommended first version is intentionally small: a provider adapter for an OpenAI-compatible endpoint such as OpenRouter, a compact message model, a sequential tool loop, in-memory sessions, a plain CLI, and a tiny tool set. This matches the documented Pi flow, where a prompt enters a session/runtime layer, passes into an agent loop, calls the model, executes tools, appends results, and repeats until completion. [1]

## Design goals

The harness should optimize for:

- Low steady-state memory usage.
- Fast cold start and low overhead per turn.
- Clear failure modes and strong debuggability.
- Safer tool execution with explicit approvals.
- Minimal deployment surface area, ideally one binary plus config.

Language speed alone is unlikely to be the only advantage. Most practical gains come from tighter ownership over memory, explicit control of data structures, simpler runtime behavior, and fewer framework abstractions. [1]

## Architecture shape

Pi Mono’s documented architecture centers on four packages: `ai` for provider abstraction, `agent` for the model/tool loop, `coding-agent` for sessions and runtime features, and `tui` for terminal UI. The dependency direction is one-way, with higher layers building on lower ones rather than mixing concerns. [1]

A Zig version can mirror that shape with fewer moving parts:

```text
src/
  main.zig
  config/
  llm/
    types.zig
    openai_compat.zig
    openrouter.zig
  agent/
    types.zig
    message.zig
    loop.zig
    tool_call.zig
    events.zig
  runtime/
    session.zig
    state.zig
    approval.zig
    limits.zig
  tools/
    registry.zig
    read_file.zig
    write_file.zig
    bash.zig
    list_dir.zig
  cli/
    repl.zig
    format.zig
  util/
    arena_pool.zig
    time.zig
    json_io.zig
```

The dependency rule should be strict:

- `llm` knows only how to talk to model providers.
- `agent` knows only messages, loop control, and tool dispatch contracts.
- `runtime` knows sessions, policies, approvals, and limits.
- `cli` knows rendering and user interaction.
- `tools` implement side effects behind a narrow interface.

That separation follows the same architectural principle as Pi’s package split and keeps the core loop portable. [1]

## What to build first

### Phase 0: Thin provider layer

The `ai`-equivalent layer does not need to be very complicated at first. Pi uses it to normalize model access and insulate the rest of the system from vendor-specific details; a first Zig version can start with only an OpenAI-compatible chat-completions adapter and later generalize. [1]

Start with these interfaces:

```zig
pub const Role = enum { system, user, assistant, tool };

pub const Message = struct {
    role: Role,
    content: []const u8,
    tool_call_id: ?[]const u8 = null,
    name: ?[]const u8 = null,
};

pub const ToolSpec = struct {
    name: []const u8,
    description: []const u8,
    json_schema: []const u8,
};

pub const CompletionRequest = struct {
    model: []const u8,
    messages: []const Message,
    tools: []const ToolSpec,
    temperature: f32 = 0,
    max_tokens: ?u32 = null,
};

pub const ToolCall = struct {
    id: []const u8,
    name: []const u8,
    arguments_json: []const u8,
};

pub const CompletionResponse = struct {
    text: []const u8,
    tool_calls: []const ToolCall,
    finish_reason: []const u8,
};

pub const Provider = struct {
    ctx: *anyopaque,
    complete: *const fn (ctx: *anyopaque, allocator: std.mem.Allocator, req: CompletionRequest) anyerror!CompletionResponse,
};
```

This is enough to ship a first adapter for OpenRouter or any OpenAI-compatible endpoint. Zig’s standard library already provides an HTTP client and JSON facilities you can lean on while keeping the abstraction thin. [2][3]

### Phase 1: Core agent loop

The loop is the heart of the harness. Pi’s documented flow is straightforward: collect messages, call the model, stream or receive output, execute tools if requested, append tool results, and continue until the model stops asking for tools or a limit is hit. [1]

A first loop should be strictly sequential:

```text
user input
  -> assemble prompt
  -> provider.complete()
  -> parse tool calls
  -> if no tool calls, return answer
  -> execute one or more tools
  -> append tool result messages
  -> repeat up to max_iterations
```

Keep this layer deterministic and observable. Add event hooks such as `on_request_built`, `on_response_received`, `on_tool_started`, `on_tool_finished`, and `on_loop_end` from day one so debugging is built into the architecture instead of retrofitted later.

### Phase 2: In-memory sessions

Do not start with durable branching sessions. A first runtime can keep one in-memory conversation object:

```zig
pub const Session = struct {
    allocator: std.mem.Allocator,
    messages: std.ArrayList(Message),
    turn_index: usize,
    max_context_messages: usize,
};
```

Support only:

- append message
- truncate oldest non-system messages when limits are hit
- reset session
- export session as JSON for inspection

This keeps the first version easy to reason about. Pi’s full session layer adds JSONL persistence, branching, compaction, and resource loading, but those are better added after the loop is working well. [1]

### Phase 3: Safe tool runtime

The initial tool set should stay tiny:

- `read_file`
- `write_file`
- `list_dir`
- `bash`

Every tool call should go through one approval gate. The runtime should be able to label tools by risk level, for example `read_only`, `workspace_write`, and `shell_exec`, then require explicit approval for everything above read-only. This matches the goal of making the harness safer and easier to debug.

### Phase 4: Plain CLI

Do not build a full TUI yet. Pi has a dedicated terminal UI layer, but a Zig learning project benefits from a simpler surface first. [1]

A good first CLI supports:

- `harness chat`
- `harness run prompt.txt`
- `harness inspect-session`
- `harness tool-test bash`
- `harness doctor`

## Debuggability plan

Make debugging a first-class feature:

- Log each loop iteration with a unique request ID.
- Save raw provider request and response payloads behind a debug flag.
- Emit timing for provider latency, tool latency, JSON parsing, and total turn duration.
- Keep a ring buffer of recent events in memory.
- Add a `--trace` mode that prints a structured event stream.

A useful internal event shape might be:

```zig
pub const EventKind = enum {
    request_built,
    response_received,
    tool_selected,
    tool_started,
    tool_finished,
    approval_requested,
    approval_decided,
    session_trimmed,
    loop_completed,
    loop_failed,
};
```

This makes the system inspectable even before durable sessions exist.

## Performance plan

Focus on a few controllable wins first:

- Reuse allocators carefully and avoid unnecessary copies of prompt and response buffers.
- Keep JSON parsing narrow by decoding only the fields needed for the current provider contract.
- Use a small number of stable internal structs instead of generic dynamic maps.
- Avoid streaming until the non-streaming path is rock solid.
- Treat tool execution as sequential at first to keep memory and state simpler.

Benchmark the following before optimizing deeper:

- cold start time
- prompt-to-first-byte time
- full completion latency
- memory after 1, 10, and 100 turns
- tool call overhead
- session export cost

## Deployment plan

The easiest deployment target is one binary plus environment variables or one config file. Zig’s build system is designed around a graph of build steps, supports concurrency and caching, and exposes standard build options such as target and optimization mode, which makes it a good fit for packaging a single-binary tool. [4]

Suggested config order:

1. CLI flags
2. environment variables
3. local config file
4. defaults

Example variables:

- `HARNESS_BASE_URL`
- `HARNESS_API_KEY`
- `HARNESS_MODEL`
- `HARNESS_DEBUG`
- `HARNESS_APPROVAL_MODE`

## What the `ai` package should and should not do

The `ai` layer should do only these things:

- shape internal request types into provider-specific HTTP payloads
- send the request
- parse the provider response
- normalize tool calls and finish reasons
- return usage metadata if available

It should not:

- own session history
- execute tools
- know about approvals
- mutate runtime policy
- own UI logic

That boundary is the reason the abstraction stays small. Pi uses its `ai` package as a lower layer rather than a giant framework, and that is the right instinct to copy. [1]

## Suggested milestones

| Milestone | Outcome |
|---|---|
| M0 | Provider adapter for OpenRouter over OpenAI-compatible API |
| M1 | End-to-end single-turn prompt/response |
| M2 | Tool call parsing and one safe read-only tool |
| M3 | Basic multi-step loop with max-iteration guard |
| M4 | In-memory session object and export |
| M5 | Approval gate for shell and writes |
| M6 | Debug trace mode and timing metrics |
| M7 | Durable JSONL sessions |
| M8 | Branching, compaction, and richer CLI/TUI |

## Good first reads

- Pi architecture docs, for the layered package shape and session/runtime split. [1]
- Zig standard library HTTP client source/docs, for building the provider layer. [2]
- Zig JSON parsing guides and standard library docs, for decoding request/response payloads cleanly. [3]
- Zig build system docs, for packaging, tests, and target configuration. [4]

## First-week task list

1. Create `build.zig`, `build.zig.zon`, and a `src/main.zig` binary target. [4]
2. Implement a tiny OpenAI-compatible POST request using Zig HTTP primitives. [2]
3. Define internal `Message`, `ToolSpec`, `ToolCall`, `CompletionRequest`, and `CompletionResponse` types. [1]
4. Hardcode one tool and manually test one tool-calling response path.
5. Build a loop with `max_iterations = 8` and a clear stop condition. [1]
6. Add `--debug` to dump raw JSON payloads.
7. Add in-memory session export to a single JSON file.

## A small warning

There is a temptation to over-abstract providers, streaming, memory pools, compaction, tools, and UI before the first real end-to-end turn works. Resist that. The shortest route is a thin provider adapter, a boring deterministic loop, a tiny tool registry, and one real CLI path.

Once that works, the right next step is not “more features” but “better introspection.” Faster systems are usually the systems that are easier to reason about.
