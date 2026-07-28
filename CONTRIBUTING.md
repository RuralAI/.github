# Contributing to Center for Rural AI projects

Thanks for your interest in contributing to CRAI's open work. This document covers general guidelines that apply across repositories in the `RuralAI` GitHub organization. Individual repos may add their own `CONTRIBUTING.md` with project-specific detail — if one exists, follow that repo's version first, and use this document to fill in the gaps.

## Who this is for

CRAI's repos are used by two different kinds of people, and both are welcome to contribute:

- **Operators** — rural business owners, nonprofit staff, or community members using a CRAI template (like `rural-hospitality-pipeline`) as-is, or adapting it for their own organization
- **Maintainers/developers** — people improving the underlying code, fixing bugs, or extending functionality

You don't need to be a professional software engineer to contribute. Fixing a typo in documentation, reporting that a setup step didn't work as described, or suggesting a clearer explanation are all genuinely useful contributions.

## Before you start

1. Read that repo's `README.md` to understand what the project does and how it's structured.
2. Check open [Issues](https://github.com/RuralAI/rural-hospitality-pipeline/issues) and [Pull Requests](https://github.com/RuralAI/rural-hospitality-pipeline/pulls) to see if your idea or bug is already being discussed.
3. All participation is governed by our [Code of Conduct](https://github.com/RuralAI/.github/blob/main/CODE_OF_CONDUCT.md).

## How to contribute

### Reporting a bug or issue

Open a GitHub Issue in the relevant repo. Please include:
- What you expected to happen
- What actually happened
- Steps to reproduce, if applicable
- Any error messages (redact API keys, tokens, or other secrets before pasting)

### Suggesting an improvement

Open an Issue describing the idea before writing code, especially for larger changes — this avoids duplicated effort and lets a maintainer weigh in on direction first.

### Submitting a pull request

1. Fork the repo and create a branch from `main` with a descriptive name (e.g., `fix/contact-scraper-timeout`)
2. Make your changes. If the repo has a source-of-truth pattern (like `rural-hospitality-pipeline`'s `src/` → `skills/` → `dist/` sync model), edit the canonical source — never hand-edit a generated or bundled copy
3. Run the repo's test suite locally if one exists (check `package.json` scripts or the repo's README)
4. Commit with a clear message describing *why*, not just *what*
5. Open a pull request against `main`, describing the change and linking any related Issue
6. Respond to review feedback — a maintainer will merge once it's ready

### Documentation-only contributions

Typo fixes, clarity improvements, and broken-link fixes are welcome via pull request without needing to open an Issue first.

## What we're looking for

CRAI's repos exist to be **reused by other rural organizations**, not just to serve CRAI internally. When contributing, favor changes that:

- Keep setup accessible to non-technical operators
- Avoid adding dependencies or complexity that raise the bar to self-host
- Preserve or improve documentation clarity alongside any code change

## Security issues

Please do **not** open a public Issue for a security vulnerability or credential-handling concern. See [`SECURITY.md`](https://github.com/RuralAI/.github/blob/main/SECURITY.md) for how to report those privately.

## Questions

If anything here is unclear, or you're not sure whether something counts as a good contribution, reach out at [info@ruralai.org](mailto:info@ruralai.org) before investing significant time.
