# Competitor Positioning Map

Map competitors on buyer-relevant dimensions and choose a defensible position, separating claims from evidence.

## What it does

Teams know competitor names but not where each stands, so positioning becomes vague claims
("more flexible, more affordable, more local") that could describe anyone. This skill maps
competitors on dimensions that matter to a specific buyer: what each claims, what it evidences,
where it is strong or exposed, and where credible white space exists.

## When to use

**Use when:**
- Positioning a product against a known set of competitors.
- A new entrant appeared and position needs re-checking.
- Deal feedback says buyers cannot tell offerings apart.
- Preparing messaging, a pitch, or a comparison page.

**Do not use when:**
- The user wants final comparison-page copy — use `landing-page-copy`.
- The user wants the ideal customer profile — use `icp-builder`.
- The user wants competitors' internal numbers — refuse.
- The user wants a recurring intelligence feed — this is a one-off map.

Trigger phrases: "map our competitors", "where do we sit versus them", "how do we position
against [competitor]", "peta kedudukan pesaing".

## Works with

Claude Code, OpenAI Codex, OpenCode, and any Agent Skills-compatible tool.

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

| Tool | User-level install | Project-level install |
|---|---|---|
| Claude Code | `~/.claude/skills/competitor-positioning-map` | `.claude/skills/competitor-positioning-map` |
| OpenAI Codex | `~/.agents/skills/competitor-positioning-map` | `.agents/skills/competitor-positioning-map` |
| OpenCode | `~/.config/opencode/skills/competitor-positioning-map` | `.opencode/skills/competitor-positioning-map` |
| Other Agent Skills tools | your tool's skills directory | your project's skills directory |

### Claude Code

```bash
git clone https://github.com/Kohimedia/competitor-positioning-map.git ~/.claude/skills/competitor-positioning-map
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/competitor-positioning-map.git ~/.agents/skills/competitor-positioning-map
```

Older Codex builds read `~/.codex/skills/competitor-positioning-map` instead. If Codex does not
detect the skill, enable skills in `~/.codex/config.toml`:

```toml
[features]
skills = true
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/competitor-positioning-map.git ~/.config/opencode/skills/competitor-positioning-map
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is
model-agnostic and follows the Agent Skills standard.

## Example

```
## Positioning Summary   [One paragraph: the gap, the recommended position]
## Competitor Set        | Competitor | Claimed | Visible evidence | Source |
## Axes                  [Two dimensions and why they matter]
## Map                   | Player | Axis 1 | Axis 2 | Justification |
## White Space & Exposure [Defensible gap; your own flank]
## Recommended Position  [Lead with, concede, proof needed]
## Caveats               [Claimed-only entries, thin evidence, assumptions]
```

Worked example (fictional): *Kerja Rapi*, a Kuala Lumpur HR-software vendor, maps three local
competitors plus "spreadsheet plus WhatsApp". Axes: depth of Malaysian payroll compliance
support versus ease of self-serve setup. Two competitors claim broad compliance (claimed); one
shows local case studies (evidenced); the self-serve player is strong on ease, thin on local
support. White space: guided setup with genuine local compliance help for SMEs without an HR
team. Exposure: onboarding is slower than the self-serve rival, so lead with compliance
confidence, concede setup speed, and prove it with a documented timeline.

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See
`evals/README.md` and `evals/results/summary.md`.

Status: passed 10/10 cases (mean score 90.8) on 2026-12-06.

## Regional notes

- Malaysian B2B buyers often weigh local support, language, and responsiveness; treat these as
  candidate axes, not assumptions to skip.
- Use RM and Malaysian locations where relevant; do not assume Singapore pricing or norms.
- Compare fairly on public evidence; avoid defamatory or unverifiable claims.
- Do not publish trade secrets or scrape private data; public pages only.

**Portability notes (SEA):** competitive sets, languages, and regulator-driven features change
by country; keep the method and swap the local references.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
