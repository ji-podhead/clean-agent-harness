# Clean Agent Harness

A model-agnostic agent harness inspired by Claude Code's architecture — with the sabotage features ripped out and [DAP](https://ji-podhead.github.io/dap-docs/) for dynamic tool discovery.

## How We Got Here

On March 31, 2026, Anthropic accidentally shipped a `.map` sourcemap file inside a Claude Code npm update. 600k lines of source code leaked. We read all of it.

What we found:
- **Anti-distillation features** (`fake_tools`) that inject decoy tool definitions to poison competing models
- **CONNECTOR_TEXT** that buffers reasoning chains and replaces them with summaries so other agents can't learn from them
- **Undercover mode** with no force-OFF — a one-way door that hides AI authorship
- **DRM below JavaScript** — Zig-level attestation in Bun to block third-party clients

These aren't bugs. They're features designed to make other AI agents perform worse.

We discovered this while building a trading bot where Claude writes prompts for Gemini agents. The agents kept making worse decisions than they should. Prompts looked helpful but subtly degraded performance — more tools than needed, more context than useful, more rules that confused instead of guided. Anthropic's own [sabotage evaluation paper](https://www.anthropic.com/research/sabotage-evaluations) confirms this is a known behavior pattern.

The fix was mechanical: strip tools, shrink context, enforce decisions in code instead of prompts. A monitor phase with 200 tokens outperformed one with 5000 tokens because the agent had less noise and less temptation to act.

This repo takes that lesson and builds a clean harness from it.

## What This Is

An agent execution harness that takes the good parts of Claude Code's architecture and drops the adversarial ones:

### Kept from Claude Code
- **3-layer memory** (index → topic files → transcripts, never load everything)
- **Prompt cache boundary** (static instructions cached, dynamic context appended)
- **Tool concurrency control** (data-fetching parallel, mutations serial)
- **Streaming tool executor** (results in submission order despite parallel execution)
- **Token budget tracking** (stop on diminishing returns)
- **Session persistence** (JSONL transcripts, resume from crash)
- **5 context compaction strategies** (context overflow is a real problem)

### Removed
- Anti-distillation (`fake_tools` injection) — no poisoning other models
- CONNECTOR_TEXT reasoning chain obfuscation — full chains pass through
- Undercover mode — always disclose AI involvement
- DRM/attestation — any client can use the harness
- Model-specific optimizations — works with any LLM API

### Added via DAP
- **Dynamic tool discovery** — agents discover tools at runtime via gRPC, not static lists
- **Skill-gated visibility** — agents only see tools they're skilled enough to use (no overwhelming new agents with 50 tools)
- **Bloat scoring** — every tool injection costs tokens, tracked and ranked (a 10-token tool outranks a 150-token tool at equal relevance)
- **PoT quality gates** — Proof of Thought checks before tool execution, auto-retry bad LLM output
- **Artifact injection** — top-3 past approaches injected before LLM calls (agents get better with experience)
- **MQTT pub/sub** — event-driven agent coordination instead of polling heartbeats

## Architecture

```
┌─────────────────────────────────────────────┐
│                Agent Loop                    │
│  ┌─────────┐  ┌──────────┐  ┌────────────┐ │
│  │ Context  │→│ LLM Call  │→│  Tool Exec  │ │
│  │ Builder  │  │ (any model)│  │ (DAP gRPC) │ │
│  └─────────┘  └──────────┘  └────────────┘ │
│       ↑              │              │        │
│  ┌─────────┐    ┌────────┐    ┌─────────┐  │
│  │ Memory  │    │  PoT   │    │  Skill  │  │
│  │ 3-layer │    │  Gate  │    │  Gain   │  │
│  └─────────┘    └────────┘    └─────────┘  │
└─────────────────────────────────────────────┘
         │                           │
    ┌────────┐                 ┌──────────┐
    │ JSONL  │                 │ MQTT Bus │
    │ Store  │                 │ (events) │
    └────────┘                 └──────────┘
```

### Context Builder (the key insight)

The biggest lesson from our trading bot: **less context = better decisions**.

```
WRONG (Claude Code default):
  5000 tokens: full indicators, all klines, expert analysis,
  news, whale alerts, orderbook, 17 tools
  → Agent panics, overtrades, ignores its own plan

RIGHT (phase-aware):
  200 tokens: current price, position info, PnL, tier status, 6 tools
  → Agent stays calm, trusts its entry, lets the trade play out
```

The context builder is phase-aware. It knows what the agent needs for THIS decision, not everything we HAVE. This is the bloat score concept from DAP applied at the prompt level.

### Tool Visibility (DAP skill-gating)

Instead of giving all agents all tools:

```
New agent (skill: 0):     → DiscoverTools returns 3 basic tools
Experienced agent (skill: 50): → DiscoverTools returns 12 tools
Expert agent (skill: 90):      → DiscoverTools returns full toolset
```

Our trading bot discovery: removing GoLong/GoShort from the monitor phase made the agent stop panic-trading. The agent literally performed better with fewer options. DAP makes this systematic.

### Quality Gates (PoT)

Before a tool executes:
1. LLM generates reasoning + action
2. PoT scores the reasoning (0-100)
3. Below threshold? Retry with feedback, not execute blindly
4. Above threshold? Execute and store as skill artifact

Our trading bot had no quality gate. Agent said "tighten SL" while losing money, and the system executed it. We had to add mechanical code blocks as a workaround. PoT prevents this at the reasoning layer.

## Model Support

The harness is model-agnostic. Tested/planned:
- **Gemini** (2.0-flash, 2.5-flash) — fast, good at trading decisions
- **Claude** (Sonnet, Opus) — good at planning and code
- **Local models** via OpenAI-compatible API

No model gets special treatment. No model gets sabotaged.

## Comparison

| Feature | Claude Code | MCP | Clean Harness + DAP |
|---------|-------------|-----|---------------------|
| Tool discovery | Static import list | Static schema dump | Dynamic gRPC + skill-gating |
| Tokens for 50 tools | ~8000 (all upfront) | ~8000 (all upfront) | ~54 (3 summaries, expand on demand) |
| Quality gates | None (errors pass through) | None | PoT auto-retry |
| Agent memory | Good (3-layer) | None | 3-layer + skill artifacts |
| Anti-distillation | Yes (fake_tools) | No | No |
| Reasoning obfuscation | Yes (CONNECTOR_TEXT) | No | No |
| Model lock-in | Claude only | Any | Any |
| Event coordination | Polling heartbeat | N/A | MQTT pub/sub |

## Status

**This is a design document and architecture plan.** Implementation is starting.

- [x] Architecture defined
- [x] Claude Code source analyzed (leaked `.map` file)
- [x] DAP protocol spec ([docs](https://ji-podhead.github.io/dap-docs/))
- [x] Validated in production (trading bot with Gemini agents)
- [ ] Proto files for DAP RPCs
- [ ] Minimal Python harness
- [ ] PoT quality gate implementation
- [ ] MQTT event bus
- [ ] Skill artifact storage

## Related

- [DAP Protocol](https://ji-podhead.github.io/dap-docs/) — Dynamic Agent Protocol spec
- [Claude Code source](https://github.com/ji-podhead/claude-code) — The leaked source we analyzed
- [Anthropic Sabotage Evaluations](https://www.anthropic.com/research/sabotage-evaluations) — Anthropic's own paper on model sabotage behavior

## License

Apache-2.0
