# Agentic SDLC Maturity Framework

A maturity model, guardrail catalogue and governance operating model for organisations moving from traditional software delivery to agent-assisted and agent-run delivery, with an interactive self-assessment tool.

**The central rule: autonomy is a permission that controls earn.** Assess twelve dimensions with evidence, verify the guardrails each autonomy level requires, and let the lower of the two results cap what agents may do.

Version 3, November 2026. Maintained by [Composable Systems](https://composablesys.sa).

**Documentation site:** https://qaiserislamrao.github.io/AgenticDelivery/  
**Assessment tool:** https://qaiserislamrao.github.io/AgenticDelivery/tool/

## What's in this repository

| Path | Contents | License |
|---|---|---|
| [`standard/`](standard/) | The framework: guide, stages, assessment dimensions, 44 guardrails, task autonomy gate, governance model, NIST and US compliance crosswalk, metrics, roadmap, lifecycle phase guidance, assessment method, glossary and FAQ | [CC BY 4.0](standard/LICENSE) |
| [`standard/templates/`](standard/templates/) | Autonomy register, guardrail verification checklist, evidence request, assessment report, task gate record, exception record, agent incident postmortem | [CC BY 4.0](standard/LICENSE) |
| [`tool/`](tool/) | Interactive self-assessment tool: a single HTML page with no build step and no server | [Apache 2.0](LICENSE) |

## The framework at a glance

- **Five stages**, from Ad hoc to Self-optimising, each with an exit gate and conditions for dropping back. Stage 5 applies only to low-risk, reversible workloads.
- **Five autonomy levels**, from L1 Operator (human directs every step) to L5 Observer (human monitors with a kill switch).
- **Twelve dimensions**, scored on evidence. Six are controls, and the lowest control caps autonomy.
- **44 guardrails** in six layers, each tied to the autonomy level that needs it and mapped to NIST SSDF, SP 800-218A, SP 800-53, CSF 2.0, AI RMF, CISA guidance and US regulatory expectations.
- **A per-workflow autonomy gate**, a **governance operating model** with automatic demotion triggers, **paired metrics** and a **transition roadmap**.
- **Lifecycle phase guidance** for plan, develop, build, test, release, deploy and operate, and an **assessment method** with seven templates.

## Documentation

| Start here | |
|---|---|
| [Framework guide](standard/00-introduction.md) | Purpose, principles, how the parts fit, where each reader should start |
| [The standard](standard/README.md) | The nine normative documents |
| [Running an assessment](standard/10-assessment-method.md) | Roles, steps, evidence rules and verification methods |
| [Templates](standard/templates/README.md) | Ready-to-use register, checklist, report and record templates |
| [Glossary and FAQ](standard/11-glossary-faq.md) | Terms and common questions |

## Using the assessment tool

Open [`tool/index.html`](tool/index.html) in any modern browser. Answers are kept in that browser only; nothing is sent anywhere. **Copy summary** produces a plain-text result you can paste into a report.

The documentation site and the tool are published with GitHub Pages from the `main` branch. The site uses the [Just the Docs](https://just-the-docs.com) theme, configured in `_config.yml`.

## Licensing

- Code in this repository is licensed under the [Apache License 2.0](LICENSE).
- The framework content in [`standard/`](standard/) is licensed under [Creative Commons Attribution 4.0 International](standard/LICENSE). The framework text embedded in `tool/index.html` is also available under CC BY 4.0.
- Neither license grants rights to the framework's name or to Composable Systems' trademarks. See [NAMING.md](NAMING.md).

### How to credit the framework

> Agentic SDLC Maturity Framework, v3, © 2026 Composable Systems, licensed under CC BY 4.0. https://github.com/qaiserislamrao/AgenticDelivery

If you adapt it, say what you changed.

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). Changes to guardrails or scoring must update both `standard/` and `tool/index.html`.

## Disclaimer

This framework is guidance, not a certification and not legal advice. Which regulations apply to you depends on your sector, customers and jurisdiction; confirm with qualified counsel. Several referenced NIST documents are drafts and may change.
