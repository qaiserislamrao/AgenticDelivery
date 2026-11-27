---
title: "Contributing"
nav_order: 8
---
# Contributing

Thank you for helping improve the Agentic SDLC Maturity Framework. Issues, corrections and pull requests are welcome.

## What helps most

- Corrections to references, especially as draft NIST documents (SSDF 1.2, the Cyber AI Profile, the COSAiS agent overlays, SP 2400-102e2026, agent identity guidance) are finalised.
- Evidence from real adoption: where a guardrail was hard to verify, where a level description did not fit, or where the scoring produced a surprising result.
- New crosswalks to other frameworks or regulators, added as separate documents in `standard/`.

## Rules for changes

1. **Keep the standard and the tool in step.** A change to stages, dimensions, guardrails, scoring or the task gate must update both `standard/` and the data in `tool/index.html`. Pull requests that change one without the other will not be merged.
2. **Cite a source** for any new reference to a law, regulation or standard. Prefer the issuing body's own page.
3. **Don't copy third-party text.** Summarise and link instead. Some referenced material, such as OWASP projects, carries its own license terms.
4. **Write plainly.** Short sentences, active voice, and terms an engineering or risk manager would recognise.

## Developer Certificate of Origin

Contributions are accepted under the [Developer Certificate of Origin 1.1](https://developercertificate.org/). By signing off a commit you certify that you wrote the contribution or otherwise have the right to submit it under this repository's licenses. Sign off each commit:

```
git commit -s -m "Your message"
```

This adds a `Signed-off-by: Your Name <you@example.com>` line.

## Licensing of contributions

Contributions to `tool/` and other code are licensed under Apache 2.0. Contributions to `standard/` are licensed under CC BY 4.0.
