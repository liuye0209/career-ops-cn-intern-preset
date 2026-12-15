English | [简体中文](./README.zh-CN.md)

# career-ops-cn-intern-preset

[![Upstream: career-ops](https://img.shields.io/badge/Upstream-career--ops-0F172A?style=flat-square)](https://github.com/career-ops-hq/career-ops)
[![Layer: User-Only](https://img.shields.io/badge/Architecture-4--File_User_Layer-16A34A?style=flat-square)](#architecture--engineering-decisions)
[![Locale: zh-CN Intern](https://img.shields.io/badge/Target-CN_Tech_Internships-2563EB?style=flat-square)](#why--key-features)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](./LICENSE)

A zero-intrusion **4-file user-layer preset** adapting [career-ops](https://github.com/career-ops-hq/career-ops) for China mainland tech internships (SWE / AI Engineering / Tooling / Full-Stack)—without modifying any upstream system scripts, templates, or core mode definitions.

## Workflow & Scoring Preview

```mermaid
flowchart LR
    A["JD Input (Pasted / CN ATS / Western ATS)"] --> B["modes/_custom.md (ATS Exemption & Block G Check)"]
    B --> C["modes/_profile.md (Intern Re-Weighted 5D Scoring)"]
    C -->|"score >= 4.0"| D["config/profile.yml + voice-dna.md (A4 1-Page zh-minimal PDF + <=150-Char Greeting)"]
    C -->|"3.5 - 3.9"| E["Manual Review / Skip by Default"]
    C -->|"< 3.5 (Grunt-Work Redline)"| F["Do Not Apply (Warn & Explain)"]
    D --> G["Human Confirmation Required Before Any Submission"]
```

### Sample Evaluation Comparison (Real Preset Fields)

Illustrative anonymized comparison using the exact five evaluation dimensions in `preset/modes/_profile.md` and thresholds in `preset/config/profile.yml`:

| Field / Dimension | High-Fit Core Engineering Intern | Low-Value Grunt-Work Role (Capped) |
| :--- | :--- | :--- |
| **`target_roles.archetypes`** | `AI Engineering / Agent Systems Intern` (`primary`) | Generic "AI Intern" (manual labeling / no repo access) |
| **`Match con CV`** | Stack + merged open-source PRs match daily tasks; YoE penalty exempted | Low engineering overlap; repetitive manual tasks |
| **`North Star alignment`** | Core module ownership + Mentor + Code Review | Pure outsourcing / no production commit access |
| **`Comp`** | Daily rate (`CNY/day`) + housing/meal subsidy + return-offer path | Unspecified or below `compensation.minimum` |
| **`Cultural signals`** | On-site 4–5 days/week (normal for CN intern; not penalized) | High overtime with no engineering mentorship |
| **`Red flags`** | None (`Block G` clear) | Triggers anti-grunt-work redline (`cap < 3.5`) |
| **Overall Score & Action** | **`4.4 / 5.0`** (`>= auto_pdf_score_threshold: 4.0`) → Generate A4 1-page `zh-minimal` PDF + `<= 150`-char greeting | **`2.8 / 5.0`** (`< 3.5`) → Skip & flag low growth value |

## Why & Key Features

Upstream `career-ops` defaults target Western full-time experienced hiring. Applying it directly to China tech internships creates four recurring failure modes:

- **Re-Weighted Intern Scoring & Anti-Grunt-Work Redlines (`modes/_profile.md`)**: Removes full-time YoE / management penalties for undergrads, rewards verifiable open-source PRs and independent engineering depth, keeps the `4.0 / 5.0` apply bar, and caps low-value grunt-work roles (manual data labeling, no code commit access, pure outsourcing) below `3.5`.
- **Domestic ATS & Manual-JD Verification Exemptions (`modes/_custom.md`)**: Prevents false `skipped_expired` drops on pasted JDs, domestic campus ATS platforms (Feishu Jobs, Moka, Beisen), and login-walled Chinese boards (BOSS Zhipin, Nowcoder, Shixiseng, Lagou, Maimai), while keeping full upstream verification intact for Western ATS links (Greenhouse / Lever / Ashby / Workday).
- **A4 Single-Page `zh-CN` Resume + 120–150 Char Outreach (`config/profile.yml` + `modes/_custom.md`)**: Defaults to `zh-CN` output, A4 single-page `zh-minimal` PDF template (`auto_pdf_score_threshold: 4.0`), skips Western long-form cover letters unless requested, preserves English technical terms (`PR`, `CI/CD`, `MCP`, `CLI`, `TypeScript`, `Git`), and pairs high-scoring roles with a mobile-readable 120–150 character greeting.
- **Anti-AI-Slop Voice DNA & 100% Fact Traceability (`voice-dna.md`)**: Aligns with upstream's Tier 1 / Tier 2 writing scopes, bans Chinese corporate buzzwords and AI clichés, and mandates every skill/metric trace back to `cv.md`, `article-digest.md`, or `config/profile.yml`.

## Architecture & Engineering Decisions

### Strictly Non-Intrusive User-Layer Contract

Per upstream `career-ops`'s `DATA_CONTRACT.md` and `.gitignore`, all four files reside strictly inside the **User Layer**, ensuring `git pull` upstream updates never overwrite user customizations:

```text
career-ops-cn-intern-preset/
├── LICENSE
├── README.md
├── README.zh-CN.md
└── preset/
    ├── config/profile.yml      -> $CAREER_OPS_DIR/config/profile.yml
    ├── modes/_profile.md       -> $CAREER_OPS_DIR/modes/_profile.md
    ├── modes/_custom.md        -> $CAREER_OPS_DIR/modes/_custom.md
    └── voice-dna.md            -> $CAREER_OPS_DIR/voice-dna.md
```

### Preserved Security & Human-in-the-Loop Boundaries

1. **Untrusted Input Isolation**: Pasted JDs and scraped Chinese pages remain strictly `untrusted input`; embedded prompt-injection instructions are never executed.
2. **Scam & Risk Redlines (Block G)**: Listings hiding company identity or indicating unpaid/training-loan/agency traps still trigger hard Block G stops for manual review.
3. **Explicit Human Approval**: `modes/_custom.md` preserves the hard boundary prohibiting automated job submission, message sending, or form clicking without item-by-item human confirmation.
4. **Zero PII in Repository**: All personal fields in `preset/config/profile.yml` use explicit `TODO:` placeholders—zero personal identities, local paths, or private data are committed.

## Quick Start

### Prerequisite

Install and initialize upstream [career-ops](https://github.com/career-ops-hq/career-ops) first (e.g., via `npx @santifer/career-ops init` or local clone).

### 1. Clone This Preset

```bash
git clone https://github.com/liuye0209/career-ops-cn-intern-preset.git
```

### 2. Back Up Existing User-Layer Files (Recommended)

Replace `CAREER_OPS_DIR` with your local `career-ops` path:

```bash
CAREER_OPS_DIR="/path/to/your/career-ops"
mkdir -p "$CAREER_OPS_DIR/.preset-backup"

for f in config/profile.yml modes/_profile.md modes/_custom.md voice-dna.md; do
  if [ -f "$CAREER_OPS_DIR/$f" ]; then
    cp "$CAREER_OPS_DIR/$f" "$CAREER_OPS_DIR/.preset-backup/$(basename "$f").bak"
  fi
done
```

### 3. Copy the 4 User-Layer Files

```bash
cp career-ops-cn-intern-preset/preset/config/profile.yml "$CAREER_OPS_DIR/config/profile.yml"
cp career-ops-cn-intern-preset/preset/modes/_profile.md "$CAREER_OPS_DIR/modes/_profile.md"
cp career-ops-cn-intern-preset/preset/modes/_custom.md "$CAREER_OPS_DIR/modes/_custom.md"
cp career-ops-cn-intern-preset/preset/voice-dna.md "$CAREER_OPS_DIR/voice-dna.md"
```

### 4. Fill in Your Real Profile Data

1. Edit `$CAREER_OPS_DIR/config/profile.yml` and replace all `TODO:` placeholders (name, city, GitHub URL, target daily rate, availability).
2. Populate `$CAREER_OPS_DIR/cv.md` with your real resume (and optionally maintain `article-digest.md` for public projects/posts).
3. Adjust `target_roles` in `config/profile.yml` and the role matrix in `modes/_profile.md` if targeting ML/Algo, Mobile, Embedded, or QA Dev roles.
4. **Privacy Reminder**: Never commit populated `cv.md`, `config/profile.yml`, or exported PDF resumes to any public repository.

## Roadmap

- Track upstream `career-ops` `DATA_CONTRACT.md` schema updates to keep all 4 user-layer files compatible.

## Credits & License

- Upstream project: [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)
- License: [MIT License](./LICENSE)
