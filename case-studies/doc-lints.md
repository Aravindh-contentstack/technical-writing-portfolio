---
title: "Case study: doc-lints"
---

# Turning a style guide into 181+ scripted lint rules

[Back to portfolio](../index.md)

**Company:** Contentstack (B2B SaaS headless CMS)
**My role:** Owner of the documentation style guide and content rule book, developer of the lint repository
**Repository:** [github.com/Aravindh-contentstack/doc-lints](https://github.com/Aravindh-contentstack/doc-lints)
**Tools:** Python, Node.js, JSON, Markdown, GitHub pull requests, Claude

## The problem

Several writers contribute to the Contentstack documentation. The style guide existed as a document, and reviewers checked it by hand. A rule that only lives in prose is a suggestion.

AI review alone did not solve it either. Asking a model to find every style issue in every document costs tokens on every review.

## The approach

I turned each style guide rule into a script that a machine can run.

1. **Collect samples:** For each rule, Claude pulled 100 examples from our existing documentation.
2. **Correct the samples:** I fixed each example by hand, so every rule had a set of correct and incorrect versions.
3. **Write the rule script:** Claude wrote a script for each rule from my fixes. Each script catches one type of documentation issue.
4. **Close the gaps:** When manual review finds an issue that no script caught, that issue becomes a new rule.
5. **Keep judgment calls separate:** Rules that need judgment, such as tone, go to Claude-based judges. Everything else stays a script.

## How it runs

- The rules run on every documentation pull request as a required check. A pull request merges only when it passes.
- The same rules run inside the AI documentation pipeline, so AI drafts and human drafts follow one rule set.
- Claude only runs the scripts. It spends no tokens finding the issues.

## The result

| Measure | Result |
|---|---|
| Scripted rules | 181+ |
| Samples per rule | 100 |
| Tokens per document review | From about 500K to under 200K |

- Every writer gets the same feedback on the same issue.
- Reviewers spend their time on accuracy and structure, not on style comments.
- I developed the repository, and the whole documentation team now maintains it with me.

## What I learned

- A style guide only scales when a machine enforces it.
- A script is cheaper and more consistent than asking a model the same question on every review.
