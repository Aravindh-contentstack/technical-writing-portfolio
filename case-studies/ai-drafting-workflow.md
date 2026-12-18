---
title: "Case study: AI documentation pipeline"
---

# Cutting first-draft time from 4 weeks to a couple of hours with a five-agent documentation pipeline

[Back to portfolio](../index.md)

**Company:** Contentstack (B2B SaaS headless CMS)
**My role:** Technical Writer II, owner of the Studio and Platform documentation
**Tools:** Claude Code, Claude agents and routines, MCP connectors, Playwright, Python, Markdown, GitHub pull requests

## The problem

Each new feature needs a full documentation set before release: feature guides, how-to guides, troubleshooting articles and release notes. I gathered inputs from product requirement documents (PRDs), technical requirement documents (TRDs), code, Jira and SME interviews, then wrote every page by hand. A first draft for a new feature took about 4 weeks.

AI drafting alone did not solve the problem. A fast draft with wrong facts costs more review time than it saves.

## The approach

I built a pipeline of five Claude agents. Each agent does one job, and each one hands its output to the next.

| Agent | What it does |
|---|---|
| Info gather | Reads the PRDs, TRDs, code repositories, Slack threads, Jira tickets and SME meeting transcripts for the feature. |
| Docs scoper | Decides which pages to create, which to update and which to leave alone. |
| Doc fix | Runs the lint rules and fixes every issue they find. |
| Docs QA | Tests the documented UI steps in the product with Playwright. |
| Source-checker | Checks that a source backs every statement in the draft, and flags any claim without one. |

**Triggers:** Claude routines start the pipeline when QA finishes testing a new feature. A support ticket also starts it when a classification filter decides the ticket needs documentation.

**Output:** I receive a pull request that is already drafted, linted, tested and source-checked. I review it, and an SME or developer approves it before it publishes.

## Prompt design

- **Templates:** Each document type has a fixed Markdown template, so every page follows the same structure.
- **Few-shot examples:** Each prompt shows good examples of the document type.
- **Rules and negative examples:** Each prompt lists the rules and shows examples of what not to write.
- **Multi-step chains:** No agent does everything at once. Each step has one narrow task.
- **Style guide as code:** I converted our PDF style guide to Markdown and split it into one skill per section. I then turned each skill into a Python script, so the agents run checks instead of reading the guide every time.

**AI governance:** I use only company-approved AI tools. I never put customer or private data into prompts.

## Errors the pipeline catches

Real errors in AI drafts shaped the design. Each new error became a new rule, so the same error does not return.

| Error in the AI draft | Fix |
|---|---|
| Statements with no source behind them (hallucinations). | The source-checker agent flags every unsupported claim. |
| Internal code methods from the repository appeared in public developer docs. | A skill rule that limits developer docs to public methods. |
| Code vulnerabilities appeared as product limitations. | Instructions that separate a security issue from a documented limitation. |
| Jargon and vague terms. | Growing jargon and vague-term lists. The agent checks the codebase before it uses a term. |
| Wrong UI steps. | The docs QA agent tests each step with Playwright. |

One problem is still open: AI drafts tend to over-explain. A minimalism skill and new rules catch most cases, but not all edge cases.

## The result

- First-draft time for a new feature dropped from about 4 weeks to a couple of hours.
- After the source-checker, engineering corrections on review dropped to near zero.
- I spend the saved time on review, SME conversations and gap analysis.

## What I learned

- Speed comes from the drafting. Accuracy comes from the checks.
- One narrow agent per step is easier to test and fix than one agent that does everything.
