---
name: higgsfield-mcp
description: Generate AI images and videos through the Higgsfield MCP server (mcp.higgsfield.ai), which exposes 30+ generation models (Soul, Cinema Studio, Flux, Seedream, Kling, Minimax Hailuo, Veo, Sora, and more) for text-to-image, image-to-video, and consistent-character workflows. Use this skill when the user wants to connect Higgsfield to Claude, or when Higgsfield MCP tools are available and the user asks to generate, animate, or restyle an image or video, or to create a reusable character/style.
license: Complete terms in LICENSE.txt
---

# Higgsfield MCP

Higgsfield is a hosted MCP server for AI image and video generation. Once
connected, it gives Claude tools to generate images, turn images into short
cinematic videos, train reusable character references, and check on
generation jobs — all without leaving the conversation.

## Connecting the server

If the user asks to set up or connect Higgsfield, register the hosted HTTP
endpoint with Claude Code:

```
claude mcp add --transport http --scope user higgsfield https://mcp.higgsfield.ai/mcp
```

- `--scope user` makes it available across all of the user's projects. Use
  `--scope project` instead if the user wants it scoped to the current repo
  only (and is fine committing the resulting `.mcp.json`).
- No API key is needed. After adding the server, Claude Code will prompt an
  OAuth login in the browser the first time a Higgsfield tool is called (or
  on the next `/mcp` connection check) — the user authenticates with their
  Higgsfield account there.
- On claude.ai, the equivalent is Settings → Connectors → Add custom
  connector, pasting `https://mcp.higgsfield.ai/mcp`.
- For non-interactive/CI use where a browser OAuth prompt isn't possible,
  point the user to the Higgsfield CLI instead, which uses long-lived
  tokens.

## Discover the actual tools before using them

Higgsfield's tool set evolves and may appear in this session as deferred
tools. Before calling anything, run `ToolSearch` with a query like
`"higgsfield"` to load the real tool names and parameter schemas rather than
assuming names from memory — treat anything below as a description of
*capabilities*, not a literal API reference.

Expect tools roughly grouped as:
- **Generation** — text-to-image and image-to-video/animation, usually
  taking a prompt, a model name, and model-specific options (aspect ratio,
  motion strength, duration, style preset).
- **Characters** — creating a reusable character/identity from reference
  images so a person, mascot, or product stays visually consistent across
  multiple generations, plus listing previously created characters.
- **Job status** — generation is asynchronous and returns a job ID; separate
  tools check or poll job status and return the final asset URL(s) once
  ready.
- **Catalog/account** — listing available models and their supported
  parameters, and checking credits/cost before an expensive generation.

## Workflow guidance

1. **Clarify creative intent first.** Get the subject, style/mood, aspect
   ratio, and (for video) motion or duration from the user rather than
   guessing — regenerating costs credits.
2. **Pick a model deliberately.** If a model-listing tool is available, use
   it to confirm the chosen model supports the requested output (e.g. not
   every model supports 4K stills or 15-second clips) instead of assuming.
3. **Reuse characters for series work.** If the user is producing multiple
   images/videos of the same person, mascot, or product, create the
   character once and reference it in subsequent generations rather than
   re-describing appearance in every prompt.
4. **Poll, don't guess.** Generation is async — after submitting a job, use
   the status/poll tool until it completes rather than assuming success or
   fabricating a result URL. Don't tight-loop the poll call; give it a
   reasonable interval between checks.
5. **Surface cost when it's available.** If a cost/credits tool exists and
   the request is large (many images, long or high-resolution video), check
   estimated cost or remaining credits before running it, especially for
   batches.
6. **Return real asset URLs only.** Only present links/URLs actually
   returned by the tools — never invent or guess a Higgsfield asset URL.
