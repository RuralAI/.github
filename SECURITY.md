# Security Policy

## Reporting a vulnerability

If you discover a security vulnerability in any Center for Rural AI (CRAI) repository — including but not limited to credential handling, injection risks, exposed secrets, or unauthorized data access — please report it **privately**. Do not open a public GitHub Issue or discuss it in a public pull request, since that could expose the issue before it's fixed.

**Preferred: GitHub Private Vulnerability Reporting**
Most CRAI repos have GitHub's private reporting enabled. To use it:
1. Go to the repository's **Security** tab
2. Click **Report a vulnerability**
3. Fill in the details — GitHub will notify maintainers privately

**Alternative: Email**
If private reporting isn't available on a given repo, email **[info@ruralai.org](mailto:info@ruralai.org)** with the subject line `SECURITY:` followed by a short description. Please include:
- Which repository and file/component is affected
- Steps to reproduce, or a proof of concept
- The potential impact as you understand it
- Your contact information, if you'd like credit or follow-up

We aim to acknowledge reports within **5 business days** and to provide a resolution timeline once the issue is confirmed.

## What counts as a security issue here

CRAI's repos are mostly small automation pipelines and Claude Skills templates rather than production services handling sensitive personal data at scale — but several do integrate with external accounts (Airtable, Gmail, Google Drive, and similar connectors). Please report:

- Any code path that could expose API keys, tokens, or credentials (in logs, error messages, committed files, or generated output)
- Any way a skill or script could read, write, or send data beyond what its documentation describes
- Dependency vulnerabilities in anything CRAI maintains directly (note: several CRAI repos intentionally carry zero runtime dependencies to minimize this surface)
- Any scraping or data-collection behavior that could pull information the operator didn't intend to collect

Typos, broken links, or non-security bugs should go through the normal Issues process described in [`CONTRIBUTING.md`](https://github.com/RuralAI/.github/blob/main/CONTRIBUTING.md) instead.

## Credential handling standard

Repos that integrate with external services follow a documented key-handling standard — see, for example, [`docs/key-handling-standard.md`](https://github.com/RuralAI/rural-hospitality-pipeline/blob/main/docs/key-handling-standard.md) in `rural-hospitality-pipeline`. In short:
- Real credentials live only in a local, gitignored `.env.local` (or the operator's own connector auth) — never committed
- `.env.example` files contain placeholder names only, never real values
- If you find a real credential committed anywhere in a CRAI repo's history, please report it immediately via the process above — even if the repo has since been updated, the credential may still be live in git history and should be rotated

## Supported scope

Since these are small, actively maintained open templates rather than versioned software with long-term support commitments, we generally only patch the current `main` branch of each repo rather than maintaining fixes across older tagged releases. If a repo's `CHANGELOG.md` indicates otherwise, that repo's policy takes precedence.

## Acknowledgment

We're happy to credit reporters (with permission) in the relevant `CHANGELOG.md` once a fix is released.
