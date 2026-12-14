<div align="center">

<img src="assets/mgantlett_profile_banner.jpg" alt="Mark Gantlett - Gantlett Systems Inc. and SophiaLabs" width="100%" />

**Agents guess; Git cannot.** Founder & Principal Systems Architect at **[Gantlett Systems Inc.](https://gantlett.io)** (sovereign AI infrastructure & executive systems advisory) and **[SophiaLabs](https://sophialabs.ca)** (deterministic R&D lab building **[Nomos](https://github.com/mgantlett/nomos)**).

[![Nomos Release](https://img.shields.io/github/v/release/mgantlett/nomos?label=Nomos&color=7C3AED)](https://github.com/mgantlett/nomos/releases/latest)
[![Nomos X-Ray](https://sophialabs.ca/api/xray/badge/mgantlett/nomos.svg)](https://sophialabs.ca/mgantlett/nomos)
[![SophiaLabs](https://img.shields.io/badge/SophiaLabs-sophialabs.ca-0EA5E9)](https://sophialabs.ca)
[![Gantlett Systems](https://img.shields.io/badge/Gantlett_Systems-gantlett.io-D97706)](https://gantlett.io)
[![X](https://img.shields.io/badge/@__sophialabs-09090B?logo=x&logoColor=white)](https://x.com/_sophialabs)

</div>

---

### What I Build

**[Nomos](https://github.com/mgantlett/nomos)** is a single `~20 MB` static Go binary (`Apache 2.0`, `0` LLM tokens, zero cloud account) that sits between any coding agent (**Claude Code**, **Cursor**, **OpenCode**, **Codex**, **Gemini CLI**, **Antigravity**, **Windsurf**, **VS Code / Copilot**) and Git. It enforces **58 deterministic AST & Software Physics gates** across **12 languages** (`Go`, `TypeScript/JavaScript`, `Svelte`, `Python`, `Rust`, `Ruby`, `C/C++`, `Java`, `Kotlin`, `C#`, `PHP`) and the **7 Laws (`7x3` Invariant Matrix)** in `~24ms` single-file radar and `~460ms` full diff verification.

- **Try in 5 seconds (zero install):** Replace `github.com` with `sophialabs.ca` in any public repo URL (for example [sophialabs.ca/mgantlett/nomos](https://sophialabs.ca/mgantlett/nomos)) or paste a repo at [sophialabs.ca/xray](https://sophialabs.ca/xray) for an instant 12-language AI Hangover Score and Day-0 baseline.
- **Drop into any repo in 30 seconds:**
  ```bash
  curl -fsSL https://sophialabs.ca/install | bash
  cd your-project && nomos xray .   # read-only ~4s structural health & drift scan
  nomos init                        # Branch Guard + Day-0 debt ratchet + agent hooks (or --local)
  nomos status                      # Shield Scorecard (caught shortcuts) & graduation ladder
  ```

<div align="center">
  <img src="assets/nomos_hero_blueprint_v1_5.jpg" alt="Nomos Dual-Core Architecture Blueprint - 58 Deterministic AST Probes across the 7 Laws" width="100%" />
</div>

### The Dual-Core Architecture

<table>
  <tr>
    <td width="50%" valign="top">
      <div align="center">
        <img src="assets/sophia_bust.webp" alt="Sophia - Seven-Strata Obsidian Totem and Constellation Core" width="124" />
      </div>
      <h4 align="center">Sophia (Intent Core)</h4>
      <p>Architectural synthesis, specification authoring, institutional memory continuity (<code>mneme.db</code>), and orthogonal conformance review across cloud frontier models or dedicated air-gapped GPU silicon.</p>
    </td>
    <td width="50%" valign="top">
      <div align="center">
        <img src="assets/nomos_bust.webp" alt="Nomos - Deterministic Substrate Core" width="124" />
      </div>
      <h4 align="center">Nomos (Substrate Core)</h4>
      <p>Compiled Go execution physics: read-only <code>main</code> Branch Guard, <code>58</code> polyglot AST &amp; Software Physics gates, <code>~4ms</code> pre-tool security airlock (<code>nomos hook</code>), CI diff-mutation proofs, and optional parallel Git worktrees.</p>
    </td>
  </tr>
</table>

### Open Source & Distribution

| Project | Focus |
| :--- | :--- |
| **[nomos](https://github.com/mgantlett/nomos)** | Apache 2.0 static Go execution substrate: Branch Guard & Day-0 baseline ratchet, `58` polyglot AST & Software Physics gates across `12` languages, `~4ms` pre-tool security airlock, receipt-gated SQLite memory (`mneme.db` / `nomos mcp`), CI diff-mutation proofs with OASIS SARIF, and optional parallel Git worktrees. |
| **[nomos-tracetrial](https://github.com/mgantlett/nomos-tracetrial)** | Reproducibility harness, raw container traces, and paired scorecards across TraceTrial-Bench (`190` runs), Terminal-Bench 2.0, SlopCodeBench, and AgentDojo. |
| **[nomos-harbor](https://github.com/mgantlett/nomos-harbor)** | Official Nomos deterministic substrate adapter for Harbor and Terminal-Bench agent evaluations. |
| **[devcontainer-features](https://github.com/mgantlett/devcontainer-features)** · **[homebrew-tap](https://github.com/mgantlett/homebrew-tap)** · **[scoop-bucket](https://github.com/mgantlett/scoop-bucket)** | Official cross-platform installers for Codespaces/DevPod, Homebrew, and Windows Scoop (plus `npx @mgantlett/nomos`, `uvx nomos-cli`, Nix flakes, OCI images, and Arch/Omarchy PKGBUILD). |

### Empirical Benchmarks

- **Workhorse Brownfield Lift (`N = 108` paired):** `86.1%` vs. `27.8%` stock (`3.1x` lift) on `14B-32B` open-weight models across Python, TypeScript, and Go while cutting token spend `-43%` to `-57%`.
- **Prompt-Injection & Security (`1,481` traces):** `0.00%` attack success rate across `AgentDojo v1.2.2` (`0/949`) and `SecBench-Live 1.0` (`0/200`) with `85.04%` benign utility.
- **Monorepo Scale:** `~24ms` single-file AST radar and `~460ms` full 58-gate diff verification certified up to `3.60M` LOC (`0` LLM tokens).

---

<div align="center">
  <a href="https://gantlett.io"><strong>Gantlett Systems Inc.</strong> (Executive Advisory & Sovereign AI Infrastructure)</a> · <a href="https://sophialabs.ca"><strong>SophiaLabs</strong> (Engineering Handbook, Empirical Dispatches & Public X-Ray)</a>
</div>
