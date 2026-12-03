# AI-securevibe

**A rule file that makes AI coding agents build fast, small, and secure, by default.**

AI writes code quickly. It also writes more code than needed, invents packages that don't exist, hides errors, and skips security. This repo gives your AI agent one set of rules so it handles that on its own, without you asking every time.

Drop `AGENTS.md` into your project. Your agent reads it and follows it.

## What it does

The agent builds on its own and runs security checks in the background after every change. It only stops to ask you before risky actions (deleting data, touching production, changing secrets, CI, or its own instruction files).

| Area | What the agent does |
|---|---|
| **Keep code small** | Searches for existing code first. Deletes dead code and duplicates. No extra abstractions. Smallest change that works. |
| **Secure by default** | Treats all input as hostile. Checks auth on the server for every request. Fails closed. Never puts secrets in code or logs. |
| **Safe dependencies** | Checks that a package really exists before adding it (AI invents package names, and attackers register them). Uses a release-age gate, blocks install scripts, pins versions. |
| **Safe CI** | Pins GitHub Actions to commit SHAs, least-privilege tokens, no untrusted PR code with secrets. |
| **Verify its own work** | Runs linter, tests, secret scan, static analysis, and dependency scan. Writes security tests. Tries to break what it built. Fixes what it finds. |
| **AI/agent safety** | Treats outside text as data, not orders. Least privilege. Guards against prompt injection, poisoned instruction files, and malicious MCP tools. |
| **Honest reporting** | Short report after each task. Labels every claim as *Verified*, *Tested*, *Not tested*, or *Assumed*. Never says "this is secure". |
| **Stop list** | Always asks first before deleting data, force-pushing, deploying, touching production, or editing its own rules and config. |

## Quick start

1. Copy `AGENTS.md` into the root of your project.
2. Copy `CLAUDE.md` too if you use Claude Code. It just points to `AGENTS.md`, so you keep one source of truth. Also copy `.claude/settings.json` to get the hard blocks (needs a recent Claude Code; run `/status` to confirm it loaded).
3. For tools that don't read `AGENTS.md` automatically, point their rules file at it.
4. **Enforce it in CI** (see below). This step matters most.
5. **JavaScript projects:** add this to `.npmrc` (needs npm 11.10 or newer). pnpm has `minimumReleaseAge` for the same purpose.

   ```ini
   ignore-scripts=true
   min-release-age=7
   ```

## Files

- `AGENTS.md`: the rules. Written for the AI, not for humans.
- `CLAUDE.md`: one line that tells Claude Code to follow `AGENTS.md`.
- `.claude/settings.json`: hard blocks for Claude Code, enforced by the tool and not by the model. Denies reading `.env`, SSH and cloud credentials, `rm -rf`, and force-push. Asks before `git push`, package installs, one-off package runners (`npx` and similar), `curl`/`wget`, and edits to instruction and CI files. Turns on the sandbox, disables bypass-permissions mode, blocks file access outside the project, and stops project MCP servers from being auto-approved. This is a seatbelt, not a vault: command patterns can be worked around, so don't rely on it alone.
- `.github/workflows/security.yml`: GitHub Action with secret scanning (gitleaks), static analysis (Semgrep, pinned version), and a check for hidden Unicode in instruction files. Actions are pinned to commit SHAs. Add a dependency scan once your project has a lockfile.
- `.github/dependabot.yml`: keeps the pinned actions up to date, with a 7-day wait on new releases.
- `.github/CODEOWNERS`: puts instruction and config files under owner review. Turn on "Require review from Code Owners" in branch protection.
- `LICENSE`: MIT.

## Important: rules are not a guarantee

A rule file is a request. A model can ignore it, forget it in a long session, or follow it badly. Treat it as raising the baseline, not as a safety net.

Make it real with checks that don't depend on the AI:

- Secret scanning (for example gitleaks)
- Static analysis (for example Semgrep)
- Dependency scanning (for example OSV, `npm audit`, `pip audit`)
- Branch protection, so nothing merges unless the checks are green
- Your tool's own permission rules and sandbox

Also: the agent that wrote the code rarely finds its own holes. Have a separate agent, a fresh session, or a human review anything touching auth, payments, data access, or infrastructure.

Instruction files are an attack surface too. A malicious `AGENTS.md` or `CLAUDE.md` (in a download, a dependency, or a cloned repo) can steer an agent, and invisible Unicode can hide instructions in a file that looks harmless. Review changes to these files like code, and don't run an agent in a folder you don't trust.

## Why these rules

The rules draw on public research and standards:

- **OWASP Top 10 for LLM Applications 2026** (published August 2026): prompt injection stays #1, and excessive agency climbed to #3 as agents get more tools and power.
- **OWASP Top 10 for Agentic Applications 2026** (published December 2025): goal hijack, tool misuse, identity and privilege abuse, agentic supply chain, and more.
- **Cloud Security Alliance, "Markdown Is the New Executable"** (October 2026): instruction files such as `AGENTS.md` and `CLAUDE.md` are poisoning targets. Treat them as code, scan for hidden Unicode, and move safety rules into enforced permissions and sandboxes.
- **npm supply chain worms (Shai-Hulud, since September 2025)**: install scripts and fresh releases are the attack path, which is why the rules block scripts and use a release-age gate.
- **tj-actions/changed-files compromise (March 2025)**: movable action tags were rewritten, which is why actions are pinned to commit SHAs.
- **Package hallucination research** (Spracklen et al., USENIX Security 2025): about 19.7% of packages suggested across 576,000 code samples from 16 models did not exist.
- **GitClear code-quality analysis**: AI-assisted code shows more duplication, less reuse, and more swallowed errors.
- **NIST SSDF, CISA, and CIS/SAFECode Secure by Design**: AI-generated code should get the same testing and review as human-written code.

## Customize it

Edit `AGENTS.md` to fit your stack: approved libraries, your auth solution, language and framework conventions. Keep the stop list. If the same mistake keeps showing up, add a rule for it. Standards move fast, so re-check the sources above every few months.

## Language

The rules are in English because tools and security terms are English. One line at the top of `AGENTS.md` makes the agent reply to you in Norwegian while writing code, comments, and commits in English. Change or remove it for your own use.

## Limits

- Not a replacement for a real security review or penetration test.
- Not tested against every model or tool. Results vary.
- Active attack testing should only be done on systems you own.

## License

MIT. See `LICENSE`.
