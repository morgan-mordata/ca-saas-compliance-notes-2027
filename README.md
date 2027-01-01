# SaaS Compliance Engineering Reference

**Independent • Source-first • Non-operational • AI-agent friendly**

A compact research and engineering reference for developers identifying compliance-related assumptions in SaaS systems and tracing questions to official California sources.

This is not a compliance product, legal/tax service, audit, certification, or implementation guide. It does not determine which laws apply to any person, business, product, transaction, or deployment.

## Intended use
- Find primary statutes, regulations, agency publications, and official forms.
- Distinguish effective, operative, compliance, and expiration dates.
- Identify software-design questions for further investigation.
- Give compatible AI coding assistants instructions to flag assumptions rather than decide legal questions.
- Suggest corrections to source links and factual documentation.

This repository intentionally contains no runnable compliance code, tax/legal decision engine, production integration, user-data collection, or copy-and-paste legal contract language.

## How to use
1. Start with [SOURCES.md](SOURCES.md).
2. Open the canonical record in [sources/california-2027.md](sources/california-2027.md).
3. Use a checklist as questions for investigation, not as a complete review.
4. Open and verify current official sources yourself.
5. Obtain qualified advice where decisions depend on specific facts.

Stable IDs (`CA-TAX-01`, etc.) are used throughout. Update the canonical source record first when a source changes, then review every reference to its ID.

## AI assistant instructions
The root [AGENTS.md](AGENTS.md) contains general instructions for compatible tools. Discovery behavior changes; verify current product documentation:
- Codex and other AGENTS.md-aware tools: place this file in the repository root and verify it is recognized.
- Claude Code: supported versions/configurations may discover `AGENTS.md`; if an existing `CLAUDE.md` takes precedence, add `@AGENTS.md` to import it and test the behavior.
- Cursor: use root `AGENTS.md` where supported; scoped rules belong under `.cursor/rules/` using the current documented `.mdc` format and frontmatter.
- GitHub Copilot and other assistants: verify support; otherwise provide `AGENTS.md` as context manually.

No guarantee is made that an AI tool will read, follow, or correctly interpret these instructions.

## Scope and maintenance
Selected California topics only: digital-product tax provisions, automatic renewals, and CCPA automated decisionmaking technology. This is not a complete survey of California or federal law.

**Last source review:** January 1, 2027  
**Status:** Draft reference, v0.1.1

A review date is not a guarantee of currency. Recheck official sources before relying on them. See [CONTRIBUTING.md](CONTRIBUTING.md) for the narrow correction process.

## License and disclaimer
See [LICENSE](LICENSE) and [DISCLAIMER.md](DISCLAIMER.md). This independent project is not affiliated with or endorsed by any government agency or software vendor.
