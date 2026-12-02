# LLM Wiki Setup Guide

Build a personal knowledge base with **Markdown, Obsidian, and an AI agent**. Keep your sources, turn them into linked notes, and reuse what you learn.

[Full setup guide](docs/SETUP.md) · [Copy-and-paste prompts](docs/PROMPTS.md) · [ภาษาไทย](README.th.md) · [Starter vault](starter/)

This repository contains a practical guide and a small starter vault. There is no server to deploy, database to configure, or model to train. You direct an agent to read sources and maintain files; nothing runs automatically in the background.

## What you will build

```mermaid
flowchart LR
    S[Raw sources] --> A[AI reads and proposes notes]
    A --> D[Drafts and human review]
    D --> W[Linked wiki pages]
    W --> Q[Questions with source references]
    Q --> D
    R[Rules and templates] -. guide .-> A
```

**Example:** Save two articles about a topic, ask your agent to compare them, review its conclusions, and keep the comparison as a wiki page. Add a third source later and update that page instead of starting over.

This approach is inspired by [Andrej Karpathy's LLM Wiki idea](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f). It keeps synthesized knowledge in files that can be inspected and revised. It can coexist with retrieval tools; it does not guarantee more accurate answers than every RAG implementation.

## What you need

| Tool | Purpose | Required? |
| --- | --- | --- |
| A text editor | Read and edit Markdown files | Yes |
| An AI agent that can work with local files | Read sources and propose changes | For the agent workflow |
| [Obsidian](https://obsidian.md/download) | Browse linked notes and the graph | Recommended |
| [Git](https://git-scm.com/downloads) | Review changes and keep local history | Optional |
| [Obsidian Web Clipper](https://help.obsidian.md/web-clipper) | Capture web pages | Optional |
| Python, a vector database, a local model | Possible later extensions | Not needed to start |

Use an agent you already have access to. Provider subscriptions, usage limits, and API costs depend on that tool. An ordinary chat app can also help, but you must copy its proposed notes into files yourself if it cannot access your folder.

## Quick start

1. Select **Code → Download ZIP** on this repository and extract the archive. [GitHub's download instructions](https://docs.github.com/en/repositories/working-with-files/using-files/downloading-source-code-archives).
2. Copy the **contents of `starter/`**, including `.gitignore`, into a new folder named `My LLM Wiki`. Keep your working vault separate from this public guide.
3. In Obsidian, open the vault manager, choose **Open folder as vault**, and select `My LLM Wiki`. [Obsidian's vault instructions](https://help.obsidian.md/Files+and+folders/Manage+vaults).
4. Open that same folder in your AI agent. Give it the prompt below.
5. Review the result in Obsidian. Then add your own first source under `raw/`.

```text
Read AGENTS.md and schema.md before working in this folder.
Read raw/example-source.md and wiki/example-topic.md.
Explain how the sample claim is supported by its source.
Then propose one question this source does not answer.
Do not change files during this first walkthrough.
```

**Expected result:** The agent cites the fictional source, distinguishes evidence from inference, and identifies a real knowledge gap. The sample is for practice, not research evidence.

## The starter vault

```text
My LLM Wiki/
├── AGENTS.md                 # Instructions for the agent
├── schema.md                 # Naming, metadata, and citation conventions
├── index.md                  # Starting point for people and agents
├── log.md                    # Record of reviewed changes
├── raw/                      # Source material; do not rewrite it
│   └── example-source.md
├── wiki/                     # Reviewed knowledge pages
│   └── example-topic.md
├── drafts/                   # Proposed changes awaiting review
├── templates/                # Reusable source and concept formats
│   ├── source.md
│   └── concept.md
└── .gitignore
```

## Your everyday workflow

1. **Capture:** Add a source with its title, origin, and date.
2. **Ingest:** Ask the agent to extract claims, cite the source, and propose related pages.
3. **Review:** Check the source, uncertainties, and conflicts. Approve useful changes.
4. **Query:** Ask questions using the index and wiki, with links back to evidence.
5. **Maintain:** Check links, stale claims, missing sources, and duplicated concepts.

The [full guide](docs/SETUP.md) walks through these steps, optional Git history, and troubleshooting. The [prompt library](docs/PROMPTS.md) provides ready-to-use instructions.

## Keep the public guide and your personal vault separate

This repository is public. Your own documents and generated notes may not be suitable for publication. Start your personal vault in a separate folder; if you later back it up on GitHub, choose the visibility deliberately. `.gitignore` does not make tracked content private, and local storage does not imply local AI processing.

## Scope and credits

This is an independent implementation guide, not an official Karpathy, Obsidian, or AI-provider product. The original concept is credited above; product-specific steps link to official documentation. The starter, examples, and workflow here are deliberately small and can be adapted to your domain.

The guide does not include an automatic ingest service, a security sandbox, a Python maintenance tool, or a local-model installer. Agent instructions guide behavior; they do not enforce filesystem permissions. Review generated claims against their sources.
