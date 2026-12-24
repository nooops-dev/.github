<div align="center">

<img src="https://raw.githubusercontent.com/nooops-dev/nooops/main/docs/assets/banner.png" alt="NoOops - Ship the vibe, never the key" width="100%" />

# NoOops

**Stop letting AI coding agents read your `.env` and `secrets.md`.**

Encrypted API key vault, scoped credential proxy, and phone passkey approvals for Claude Code, Cursor, Codex, OpenCode, and MCP agents.

[![Website](https://img.shields.io/badge/website-nooops.dev-4BE277.svg)](https://nooops.dev) [![App](https://img.shields.io/badge/vault-app.nooops.dev-141C24.svg)](https://app.nooops.dev) [![Release](https://img.shields.io/github/v/release/nooops-dev/nooops?color=4BE277)](https://github.com/nooops-dev/nooops/releases/latest) [![Discussions](https://img.shields.io/badge/community-Discussions-4BE277.svg)](https://github.com/nooops-dev/nooops/discussions)

</div>

---

**In short:** you save your API keys in NoOops, encrypted. Your AI agent gets a device token instead. When it makes a call, NoOops checks your rules, adds the real key and sends it on. Risky requests wait for your approval.

<img src="https://raw.githubusercontent.com/nooops-dev/nooops/main/docs/assets/dashboard-approvals.png" alt="The approvals page: two risky requests waiting, with buttons to stop the device, deny or approve" width="100%" />

---

## Start Here

- **[`nooops-dev/nooops`](https://github.com/nooops-dev/nooops)** - **NoOops Community Edition** (Vault, Proxy, Dashboard, CLI, Linux `nooopsd` daemon, and standalone Docker + SQLite self-hosting).
- **[Self-Hosting Guide](https://github.com/nooops-dev/nooops/blob/main/docs/SELF_HOSTING.md)** - Run on Docker, TrueNAS SCALE, or Tailscale Serve in one command (`docker compose up -d --build`) with zero cloud dependencies.
- **[Hosted app](https://app.nooops.dev)** - We run it for you. New accounts need an invite from a member.
- **[Security & Threat Model](https://nooops.dev/security)** - Plaintext key boundaries, AES-256-GCM + AAD encryption, TUF 2-of-3 signed releases, and coordinated disclosure.

---

## How to Participate

We love feedback from developers, homelabbers, and security researchers:

| Want to... | Go here |
| --- | --- |
| **Ask questions or share your setup** (Docker, TrueNAS, Tailscale, MCP) | [GitHub Discussions](https://github.com/nooops-dev/nooops/discussions) |
| **Request a built-in API service** or feature | [Feature / Service Request](https://github.com/nooops-dev/nooops/issues/new?template=feature_request.yml) |
| **Report a bug** | [Bug Report](https://github.com/nooops-dev/nooops/issues/new?template=bug_report.yml) |
| **Report a security vulnerability** (private, coordinated 90-day disclosure) | [Private Security Advisory](https://github.com/nooops-dev/nooops/security/advisories/new) · `security@nooops.dev` |
