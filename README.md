# Agentic AI introduction

A small, in-house sensitization project about **agentic (autonomous) AI**: what it is, how it differs from "classic" LLM chatbots, and why it matters—especially from a **security and organizational risk** perspective in research environments.

> **Disclaimer (WIP)**  
> This document/project is **work in progress (WIP)** and the information provided is **not complete** and may be incorrect or outdated.  
> It does **not** constitute **legal advice**.  
> It is **not a guidance** and **not a security best practice**.  
> It is intended as an **impulse for discussion** and internal awareness building.

## What's inside
- [**From text to action — the slide deck**](https://qbicsoftware.github.io/autonomous-agentic-ai-lecture/) — the 19-slide talk this repository supports, readable in any browser, no install needed. Sources on the last slide.
- [**Understanding the Layers of the LLM Ecosystem**](LLM_Layers_Explanation.md) — A comprehensive guide that explains the four-layer model of the LLM ecosystem (Foundation Models, APIs, Agents, Applications) with concrete examples and decision frameworks. Provides foundational knowledge of the LLM landscape that underpins agentic AI security concepts.
- A short lecture-style write-up introducing **autonomous agentic AI** concepts
- An investigation-oriented narrative focused on **security concerns** (e.g., prompt injection, data exfiltration, plugin/integration risks)
- Supporting notes/materials used to communicate these ideas in a compact format

## Focus & motivation
Agentic AI systems can **plan and act** via tools and integrations (messengers, APIs, files), which expands the attack surface compared to answer-only chatbots. This project aims to help readers recognize common risks and build practical awareness for safer adoption.

## Who this is for
- Researchers, staff in organizations (e.g., universities) evaluating or encountering agentic AI tools
- Anyone needing a quick, non-alarmist introduction to **agentic AI security implications**

## How to use
Read the lecture notes in this folder from top to bottom. The material is designed to be digestible in a short session and to spark internal discussion about safe usage and mitigations.

## The slide deck

**[From text to action](https://qbicsoftware.github.io/autonomous-agentic-ai-lecture/)** — the talk
this repository supports, published as a web deck.

It is one HTML file, one stylesheet and a folder of fonts: no build step, no JavaScript, no
network requests of its own. `Page Down` and the space bar move one slide; the `Previous`
and `Next` links in each footer jump. Press `F11` for fullscreen.

Sources are on the last slide. The deck names no product in its argument, and the readings
that back its claims are listed there with links.

The deck is published from `from-model-to-agents/presentation/` by
`.github/workflows/pages.yml` on every push to `main`. The workflow's only job is a check:
every referenced file must exist with matching case, because macOS is case-insensitive and
the Pages host is not. A reference that works on the author's machine would otherwise 404
for everyone else.

<a href="https://github.com/qbicsoftware/autonomous-agentic-ai-lecture">Autonomous Agentic AI in Core Facilities: Concepts and Security (Lecture Notes)</a> © 2026 by Sven Fillinger is licensed under <a href="https://creativecommons.org/licenses/by/4.0/">Creative Commons Attribution 4.0 International</a>.
