<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="Hongyun — local-first developer tools and reliability infrastructure for Yuno, ProbeScale, RawMeter, and ClaudeYun">
</p>

## Products & Public Guides

| Product | Focus | Stack & Highlights |
| --- | --- | --- |
| **[Yuno](https://getyuno.app/)** | Local desktop software | Native **macOS (Swift)** and **Windows (Rust)** utility for deterministic network routing, Zero-MITM Fail-Closed protection, AI CLI alignment, and `yuno-local-mcp` (13 local stdio tools) |
| **[ProbeScale](https://probescale.com/)** | Reliability & SEO/GEO monitoring | Read-only HTTP/TLS/CSP/Soft-404 probes, 12 AI-crawler checks, CI release gates, AgentReady Level 5 checker, GSC & Cloudflare Edge signals, and an **11-tool Meta-MCP v2** server |
| **[RawMeter](https://rawmeter.com/)** | First-party web & revenue analytics | Cookieless tracking, AI crawler & referral attribution, Core Web Vitals RUM, and exact multi-currency revenue reconciliation on **Rust + ClickHouse + PostgreSQL 17** (**12-tool Meta-MCP v2**) |
| **[ClaudeYun](https://claudeyun.com/)** | Bilingual field guide | Open troubleshooting handbooks and interactive self-checks for Claude and Claude Code workflows, with paired `.md` mirrors and `/llms.txt` |

<p align="center">
  <img src="./assets/readme/architecture.svg" width="100%" alt="Workflow diagram connecting ClaudeYun guides to Yuno local workstation guard, and ProbeScale reliability checks with RawMeter web and revenue telemetry">
</p>

Both SaaS platforms speak **Streamable HTTP MCP (`2025-03-26`)** with OAuth 2.1 + PKCE and publish full bilingual HTML + Markdown mirrors (`.md`, `llms.txt`, `/.well-known/ai-catalog.json`).

## Selected Open Source

- **[yun-ds-fetch](https://github.com/Followhongyun/yun-ds-fetch)** (`Python`) — Fetch WeChat Official Account articles cleanly into Markdown via DeepSeek Fetch.
- **[apple-corners](https://github.com/Followhongyun/apple-corners)** (`JavaScript`) — Agent skill that preserves existing UI design while replacing corner geometry with Apple-inspired G3 continuous curves.
- **[inkfish](https://github.com/Followhongyun/inkfish)** (`Rust`) — Local Markdown editor built on Quiet.md.

## Elsewhere

- **X**: [@followhongyun6](https://x.com/followhongyun6)
