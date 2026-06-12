# Security and Disclosure Policy

This repository is public. It publishes a method, not private operational state.

## Allowed to Publish

- AI roles and responsibilities.
- Workflow gates and review policy.
- Generic tool names and purposes.
- Script categories and reusable patterns.
- Public templates.
- Sanitized examples.
- Architectural principles such as role separation, evidence-first review, and runtime checks.

## Not Allowed to Publish

- Tokens, passwords, API keys, private keys, session cookies, or keychain values.
- Customer names, identity data, payroll data, receipts, or private money amounts.
- Paid LLM API credentials or instructions that would trigger metered AI APIs.
- Private infrastructure addresses, hostnames, internal IPs, or exact local user paths.
- Raw logs that may include identifiers.
- Proprietary application source code not intentionally released.

## Public Rewriting Rule

Internal references are rewritten into public patterns.

| Internal form | Public form |
|---|---|
| Personal filesystem path | "active source root" or "operational vault". |
| Private host/runtime name | "remote container runtime". |
| Work package with sensitive business data | Generic work package example. |
| Full command output with local paths | Summary plus check result. |
| Raw token or secret | Never included. |

## Secret Scan Patterns

At minimum, publication checks should scan for:

- `gho_`, `ghp_`, `ghs_`, `github_pat_`.
- `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GEMINI_API_KEY`.
- `OPENPROJECT_API_KEY`.
- `BEGIN OPENSSH PRIVATE KEY`, `BEGIN RSA PRIVATE KEY`, `BEGIN EC PRIVATE KEY`.
- Personal home directories and private IP addresses.

## Paid LLM API Rule

The method forbids unattended scripts, hooks, tests, or CI from calling paid LLM APIs. AI review is initiated explicitly by a human or an interactive agent session, not by hidden automation.

