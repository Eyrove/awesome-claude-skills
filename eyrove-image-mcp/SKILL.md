---
name: eyrove-image-mcp
description: Reverse-engineer or compose image prompts with the EYROVE Image MCP server. Use it when an agent must turn a reference image into an editable prompt, search a 100,000+ prompt library across GPT Image 2.5, Gemini, Midjourney, Seedream, Grok and Flux, or generate an image without leaving the task.
---

# EYROVE Image MCP

## Overview

EYROVE Image MCP connects an agent to EYROVE, a prompt library and image generator for GPT Image 2.5, Gemini, Midjourney, Seedream, Grok and Flux. It is built for tasks where the agent needs a prompt it can edit and reuse, not a one-line guess.

Landing page: EYROVE Image MCP, https://eyrove.com

## When to use this skill

- A user drops a reference image and wants the prompt behind it.
- A user wants variations of a style and needs a structured prompt first.
- A user asks what prompt would produce a poster, product photo, blog cover or portrait.
- An agent needs a free, no-signup image for a draft page.

## Tools

- `reverse_prompt` takes an image URL or upload and returns eight separate dimensions: subject, composition, style, light and colour, material, pose and expression, layout and constraints.
- `search_prompts` queries the library by model, visual type, topic or keyword and returns prompt text with example outputs.
- `generate_image` renders a prompt with the selected model and returns an image URL.

## Workflow

1. Reverse the reference image with `reverse_prompt` when one is supplied.
2. Edit the dimensions the user cares about instead of rewriting the whole prompt.
3. Search the library with `search_prompts` to borrow proven phrasing for the same visual type.
4. Generate with `generate_image`, then show the prompt next to the result so the user can keep iterating.

## Prompt shape

Keep each dimension on its own line. Subject and layout are the ones to change first; light, material and constraints usually stay fixed across variations. If the source image still carries generation metadata, ask for the original prompt before rewriting, it is usually closer to what the user wants.

## Notes

- Free daily credits apply; the library and the generator need no account.
- Prefer the guide pages for model-specific phrasing: GPT Image 2.5, Midjourney, Seedream, Gemini, Flux and Grok each keep their own prompt conventions.
