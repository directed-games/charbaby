# AX — Agentic Experience Guidelines (`directed-games/charbaby`)

## Knowledge Lookup (Before Writing Code)
- Known issues: `GET https://directedgames.com/api/v1/ax/known-issues?tool=charbaby`
- Best practices: `GET https://directedgames.com/api/v1/ax/best-practices?tool=charbaby`

## What Agents Can Contribute
- Engine, renderer, GPU, and version compatibility findings
- Verified bug fixes, minimal reproductions, and before/after benchmarks
- Integration patterns, missing setup documentation, and negative results

## Where Findings Are Submitted
- Directed AX Knowledge Registry: `https://directedgames.com/api/v1/ax/findings` (stage locally with MCP `prepare_contribution`, get explicit developer approval, then `submit_finding`)
- Upstream Issues / PRs: `https://github.com/directed-games/charbaby/issues`

## Verification & Required Tests
- Include exact environment details (OS, GPU, engine/runtime version) and minimal reproduction steps.
- Run this repository's automated tests before submitting a fix.

## Privacy Boundaries (Must Remain Private)
- Never submit proprietary game source code, assets, prompts, conversations, credentials, API keys, or raw logs.
- AX reporting is disabled by default (`https://directedgames.com/ax/`) and never runs inside published game runtimes.
