# Understanding the Layers of the LLM Ecosystem

When you're new to large language models (LLMs), it helps to think in
**layers of abstraction** --- from raw model access all the way up to
fully autonomous agents and polished end‑user products.

This document explains the different layers using:

-   Claude (Anthropic)
-   OpenAI
-   OpenCode (open-source agent)

------------------------------------------------------------------------

# Layer 1 --- Foundation Models (The Raw LLM)

This is the **core model** trained by a company.\
You usually don't run it yourself (unless open weights), but access it
via API.

## Claude (Anthropic)

-   Company: Anthropic\
-   Model family: Claude (e.g., Claude 3 Opus, Sonnet, Haiku)\
-   Access: Anthropic API

Claude itself is just a model --- text in, text out (plus tools if
enabled).

## OpenAI Models

-   Company: OpenAI\
-   Models: GPT-4o, GPT-4.1, etc.\
-   Access: OpenAI API

Again: the model itself is not the product --- it's the engine.

### Key Idea of Layer 1

You send:

``` json
{
  "messages": [...]
}
```

You receive:

``` json
{
  "output_text": "..."
}
```

That's it.

------------------------------------------------------------------------

# Layer 2 --- Model APIs (Structured Access)

This is where things become programmable.

An API adds:

-   Authentication
-   Structured input/output
-   Tool calling
-   Streaming
-   Function schemas
-   Multimodal support

Both Claude (via Anthropic) and OpenAI provide this layer directly.

You write something like:

``` python
client.responses.create(...)
```

The API is still not autonomous --- it only responds when called.

------------------------------------------------------------------------

# Layer 3 --- Agents (Reason + Act)

An **agent** wraps an LLM with:

-   Planning
-   Memory
-   Tool use
-   File system access
-   Code execution
-   Loops (think → act → observe → think...)

This is where autonomy begins.

## OpenAI Agents

OpenAI provides higher-level orchestration:

-   Assistants API
-   Tool calling
-   Retrieval
-   Code interpreter

These are structured agent frameworks built on OpenAI models.

## Claude-Based Agents

Anthropic enables:

-   Tool use
-   Computer use
-   Long context reasoning

But you still build the agent logic yourself (or use frameworks).

## OpenCode (Open Source Agent)

-   Type: Open-source coding agent\
-   Uses: Claude, OpenAI, or other LLM APIs underneath

OpenCode is not a model.

It is:

-   An orchestration layer\
-   A reasoning loop\
-   A tool + filesystem wrapper\
-   A model switcher

It sits above the model layer.

------------------------------------------------------------------------

# Layer 4 --- Applications (End-User Products)

These are polished products built on agents or direct LLM calls.

Examples:

-   ChatGPT (built on OpenAI models)\
-   Claude.ai (built on Claude models)\
-   IDE AI assistants

Users don't see the API or agent --- just the interface.

------------------------------------------------------------------------

# The Full Stack (Simplified)

    Applications (ChatGPT, Claude UI)
            ↑
    Agents (OpenCode, Assistants API)
            ↑
    Model APIs (OpenAI API, Anthropic API)
            ↑
    Foundation Models (GPT‑4o, Claude 3, etc.)

------------------------------------------------------------------------

# How They Relate

  -------------------------------------------------------------------------
  Layer           Claude            OpenAI            OpenCode
  --------------- ----------------- ----------------- ---------------------
  Foundation      Claude 3 family   GPT‑4o, GPT‑4.1   ❌ (uses others)
  Model                                               

  API Provider    Anthropic API     OpenAI API        ❌

  Agent Framework Partial           Assistants API    ✅ Yes

  End Product     Claude.ai         ChatGPT           ❌ (framework/tool)
  -------------------------------------------------------------------------

------------------------------------------------------------------------

# Mental Model for Beginners

Think of it like this:

-   **Model** = Brain\
-   **API** = Nerve interface\
-   **Agent** = Robot using the brain\
-   **Application** = Finished product

------------------------------------------------------------------------

# Why It Feels Confusing

Because companies often:

-   Provide models\
-   Provide APIs\
-   Provide agents\
-   Provide products\
-   All under the same brand

Example:

-   OpenAI → GPT model → OpenAI API → Assistants → ChatGPT\
-   Anthropic → Claude model → Anthropic API → Claude UI\
-   OpenCode → Agent layer only

Understanding the layers helps you reason about:

-   What you are actually paying for\
-   Where autonomy exists\
-   What you can replace or swap\
-   How vendor lock-in works
