# LLM Docs

This project is a collection of custom-tailored documentations for AI agents. The goal is to provide concise and focused documentation that can be used as AI agent prompts.

## Svelte

Svelte has its own rather good version of llm.txt. Here it has been distilled to provide a useful subset that is safe to use (in my opinion) and small enough to be included in each request.

### Files

*   [svelte/core.md](svelte/core.md): The main, distilled documentation (22kb, >6k tokens). This is the file you should use with your AI agent.
*   [svelte/animations.md](svelte/animations.md): Information about Svelte animations, extracted from the main documentation.
*   [svelte/other.md](svelte/other.md): Information about Svelte features that are discouraged from use by LLM agents, such as certain use-cases for `bind`, `svelte:window` tags, tags, stores, `$inspect`, and `$host`. Those features have their place, but should be added by organic agents.
*   [svelte/original.md](svelte/original.md): The original llm version of Svelte documentation, from which the distilled version was created

### Usage with AI Agents

*   **Cursor**: Copy to the project and register `svelte/core.md` as a cursor rule file for `*.svelte` files.
*   **Claude**: Add `svelte/core.md` to the folder where your Svelte files reside and rename it to `CLAUDE.md`. Each time files from this folder are accessed, Claude will use the information in `CLAUDE.md` as context.

# License

All rights on content of documentation belongs to original authors.
This project is licensed under the MIT License.
