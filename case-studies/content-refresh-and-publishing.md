# Content refresh and publishing system

## The project

One of our largest web properties needed a major content refresh across service and property pages. The React site was backed by MongoDB containing more than 125 million property addresses plus localized pages for states, counties, and cities.

I built the workflow used to research, write, review, and publish approximately 25,000 articles and content updates.

## How it worked

1. A research layer collected current source material.
2. Claude produced the first draft from the research and page context.
3. Haiku ran an initial review before the work reached the editorial team.
4. Human writers and editors reviewed every piece and made changes.
5. Another AI review checked the edited version for issues and inconsistencies.
6. Approved content was converted to Markdown and published to the correct React page.

Before supported research APIs were available, I used browser automation to orchestrate the research workload. The implementation changed as better interfaces became available, so the workflow was never permanently tied to one provider.

## What I owned

Workflow design, model selection and routing, browser and publishing automation, editorial handoffs, review and exception handling, Markdown conversion, and production publishing.

## Technology

Python, browser automation, Perplexity, Claude, Haiku, React, Markdown, MongoDB, queues, and publishing automation.

## Result

Professional writers and editors remained in control of final quality while repetitive research, drafting, review, conversion, and publication work was automated around them.
