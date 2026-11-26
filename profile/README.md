<div align="center">
	<img src="../media/ergosphere-core-icon.svg" alt="Ergosphere" width="64" height="64" />
	<h1>Ergosphere Ecosystem</h1>
	<p>Sovereignty-first cloud tooling and platform infrastructure.</p>
	<p>
		<a href="https://opensource.org/licenses/MIT"><img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-green.svg" /></a>
		<a href="https://go.dev/"><img alt="Go" src="https://img.shields.io/badge/Go-1.26.5+-00ADD8.svg?logo=go&logoColor=white" /></a>
		<a href="https://www.typescriptlang.org/"><img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5.x-3178C6.svg?logo=typescript&logoColor=white" /></a>
		<a href="https://nextjs.org/"><img alt="Next.js" src="https://img.shields.io/badge/Next.js-16-000000.svg?logo=next.js" /></a>
		<a href="https://github.com/ergosphere/ergosphere/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/ergosphere/ergosphere.svg?logo=github" /></a>
	</p>
</div>

---

## Overview

**Ergosphere** is a sovereignty-first cloud ecosystem for building, deploying, and operating workloads across managed and self-hosted environments.

**Why Ergosphere?**
- Start managed, eject anytime without workflow rewrites
- Unified CLI, API, and UI experience across repositories
- Production-oriented deployment, observability, and control primitives

## Key Capabilities

<table>
<tr>
<td width="50%">

### Platform Operations
- Project and service lifecycle management
- Build/deploy orchestration with runtime visibility
- Domain and routing management
- Managed resource integration (DB/Redis)

### Sovereign Runtime
- Self-hosted and managed-compatible architecture
- Agent-based execution model
- Explicit control plane / compute plane separation
- Portable deployment patterns

</td>
<td width="50%">

### Developer Experience
- End-to-end CLI workflows (`login`, `up`, `deploy`, `logs`)
- Monorepo-aware delivery patterns
- Real-time diagnostics and machine-readable output
- Automation-friendly interfaces and CI wiring

### Ecosystem Building Blocks
- Core platform repository
- Standalone CLI distribution pipelines
- Documentation framework/tooling
- Reusable stack schematics

</td>
</tr>
</table>

## Tech Stack

<div align="center">

| Technology | Description |
|------------|-------------|
| ![Go](https://img.shields.io/badge/Go-Backend%20APIs-00ADD8?style=for-the-badge&logo=go&logoColor=white) | Backend services and control plane logic |
| ![Next.js](https://img.shields.io/badge/Next.js-Frontend-000000?style=for-the-badge&logo=next.js) | Dashboard and web platform |
| ![TypeScript](https://img.shields.io/badge/TypeScript-Tooling-3178C6?style=for-the-badge&logo=typescript&logoColor=white) | Frontend and developer tooling |
| ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Data-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) | Metadata and application state |
| ![Docker](https://img.shields.io/badge/Docker-Runtime-2496ED?style=for-the-badge&logo=docker&logoColor=white) | Build and runtime execution |

</div>

## Projects

| Project | Install / Access |
|---------|------------------|
| [![Core](https://img.shields.io/badge/ergosphere/core-111827?style=flat-square&logo=github)](https://github.com/ergosphere/ergosphere) | Platform source and deployment system |
| [![CLI](https://img.shields.io/badge/ergosphere/cli-4A4A4A?style=flat-square&logo=windowsterminal&logoColor=white)](https://github.com/ergosphere/ergosphere-cli) | `go install github.com/ergosphere/ergosphere-cli@latest` |
| [![Ergopress](https://img.shields.io/badge/ergosphere/ergopress-2563EB?style=flat-square&logo=github)](https://github.com/ergosphere/ergopress) | Docs framework and publishing tooling |
| [![Schematics](https://img.shields.io/badge/ergosphere/schematics-7C3AED?style=flat-square&logo=github)](https://github.com/ergosphere/schematics) | Prebuilt stack blueprints |

## Quick Start

<table>
<tr>
<td align="center" width="25%">
<img src="https://api.iconify.design/lucide:download.svg?color=%236366f1" width="48"><br>
<strong>1. Install CLI</strong><br>
<code>brew install ergosphere/tap/ergosphere</code>
</td>
<td align="center" width="25%">
<img src="https://api.iconify.design/lucide:log-in.svg?color=%236366f1" width="48"><br>
<strong>2. Authenticate</strong><br>
<code>ergosphere login</code>
</td>
<td align="center" width="25%">
<img src="https://api.iconify.design/lucide:rocket.svg?color=%236366f1" width="48"><br>
<strong>3. Deploy</strong><br>
<code>ergosphere up --watch</code>
</td>
<td align="center" width="25%">
<img src="https://api.iconify.design/lucide:bar-chart-3.svg?color=%236366f1" width="48"><br>
<strong>4. Observe</strong><br>
<code>ergosphere status</code>
</td>
</tr>
</table>

### Example: CLI Workflow

```bash
ergosphere login
ergosphere up --watch
ergosphere logs --follow
```

## Documentation

<div align="center">

| Resource | Link |
|----------|------|
| Platform setup | [ergosphere/SETUP.md](https://github.com/ergosphere/ergosphere/blob/main/SETUP.md) |
| Deployment guide | [ergosphere/README_DEPLOYMENT.md](https://github.com/ergosphere/ergosphere/blob/main/README_DEPLOYMENT.md) |
| CLI reference | [ergosphere-cli/README.md](https://github.com/ergosphere/ergosphere-cli/blob/main/README.md) |
| Docs portal | [docs.ergosphere.io](https://docs.ergosphere.io) |

</div>

## Contributing

<div align="center">

[![Contributors](https://img.shields.io/github/contributors/ergosphere/ergosphere.svg?logo=github)](https://github.com/ergosphere/ergosphere/graphs/contributors)
[![Issues](https://img.shields.io/github/issues/ergosphere/ergosphere.svg?logo=github)](https://github.com/ergosphere/ergosphere/issues)
[![Pull Requests](https://img.shields.io/github/issues-pr/ergosphere/ergosphere.svg?logo=github)](https://github.com/ergosphere/ergosphere/pulls)

</div>

We welcome contributions! See our [Contributing Guide](https://github.com/ergosphere/.github/blob/main/CONTRIBUTING.md).

| Type | Action |
|------|--------|
| Bug Report | [Open Issue](https://github.com/ergosphere/ergosphere/issues/new/choose) |
| Feature Request | [Open Issue](https://github.com/ergosphere/ergosphere/issues/new/choose) |
| Questions | [Start Discussion](https://github.com/ergosphere/ergosphere/discussions) |

## License

Ergosphere repositories are open source and primarily released under [MIT](https://opensource.org/licenses/MIT) unless stated otherwise per repository.

---

<div align="center">
	<p>
		<a href="https://ergosphere.cloud"><img alt="Website" src="https://img.shields.io/badge/Website-ergosphere.cloud-6366f1?style=for-the-badge" /></a>
		<a href="https://docs.ergosphere.io"><img alt="Docs" src="https://img.shields.io/badge/Docs-docs.ergosphere.io-6366f1?style=for-the-badge" /></a>
		<a href="https://github.com/ergosphere"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-org/ergosphere-171515?style=for-the-badge&logo=github" /></a>
	</p>
	<sub>Built with care by the Ergosphere community</sub>
</div>