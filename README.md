# Databricks Genie Enterprise Context Kit

Starter templates for the Towards AI guide: **[Giving Your AI Coworker Enterprise Context with Databricks Genie](https://pub.towardsai.net/giving-your-ai-coworker-enterprise-context-with-databricks-genie-a3bc8113790f)**.

This repository holds the copy-paste Markdown files only. For the full explanation of the four-layer context model, precedence rules, character limits, conflict resolution, debugging steps, platform comparisons, governance, and rollout checklist, read the canonical guide on Towards AI:

> **[Read the full guide on Towards AI →](https://pub.towardsai.net/giving-your-ai-coworker-enterprise-context-with-databricks-genie-a3bc8113790f)**

## Files in this repository

```text
databricks-genie-enterprise-context-kit/
├── instructions/
│   ├── .assistant_instructions.md
│   ├── .assistant_workspace_instructions.md
│   ├── .genie_workspace_instructions.md
│   └── AGENTS.md
├── skills/
│   ├── pipeline-review/SKILL.md
│   └── monday-brief/SKILL.md
├── ontology/
│   ├── active_customer_page.md
│   ├── mrr_and_churn_page.md
│   └── fiscal_calendar_page.md
├── memory/
│   └── monthly_memory_audit_prompts.md
└── examples/
    └── anti-pattern-monday-brief-hardcoded/SKILL.md
```

## Using these templates

1. Read [Giving Your AI Coworker Enterprise Context with Databricks Genie](https://pub.towardsai.net/giving-your-ai-coworker-enterprise-context-with-databricks-genie-a3bc8113790f) for where each file belongs and how Databricks resolves conflicts across layers.
2. Clone this repository into a Databricks Git folder.
3. Copy the files from `instructions/`, `ontology/`, and `memory/`, or register `skills/` directly under **Customizations > Skills**.

## Citation

- Praneeth Paikray, *[Giving Your AI Coworker Enterprise Context with Databricks Genie](https://pub.towardsai.net/giving-your-ai-coworker-enterprise-context-with-databricks-genie-a3bc8113790f)*, Towards AI (updated November 2026).

*Disclosure: I work at Databricks. Opinions here are my own. All sample data and company names in these templates are fictional.*
