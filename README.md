# snashopportunityskill

**Scored 7/10 by Claude** (self-assessed, see "Capability score" below, not a third-party audit).

A Claude Code skill that turns Claude into a standing scholarship / fellowship / grant / competition application assistant: it tracks opportunities in a plain-folder vault, filters hard eligibility disqualifiers before drafting anything, keeps AI-detection scores under a hard ceiling while preserving your real voice, never ghostwrites personal-reflection essays on your behalf, and runs every application outcome, accepted or rejected, through a critique pass against the funder's own published judging criteria.

This grew out of real, repeated use managing dozens of live applications across scholarships, fellowships, hackathons, and grants. The rules in the skill are the ones that turned out to matter in practice, not a theoretical checklist.

## Capability score: 7/10

This is Claude's own self-assessment of this skill's current maturity, scored against five dimensions, not a benchmark or a third-party audit:

- **Groundedness (4/5):** the judging-criteria section cites specific language fetched directly from funders' own published pages (MIT Solve, Echoing Green), not generic application advice. One point off because that sourcing is done manually per funder, not automated.
- **Concreteness (4/5):** hard rules come with a worked example (a real eligibility exclusion, quoted evidence and all) rather than abstract principles. One point off because the AI-detection technique is empirically tuned to one detector family and may not generalize to every tool.
- **Safety and honesty (5/5):** hard-codes eligibility rigor before drafting, a ban on ghostwriting personal reflection, truthful AI-disclosure, and a clear line between pre-authorized submission and third-party messages that always need fresh confirmation.
- **Reusability (3/5):** the vault structure and rules are user-agnostic, but the skill assumes a single applicant running their own workflow, not a team or a multi-user tool.
- **Maturity (3/5):** built from real repeated use, not a one-off design exercise, but still young: no automated testing, and the "10X improvement loop" critique process is new as of December 2026.

Total: 19/25, rounded to 7/10.

## What's in this repo

- `.claude/skills/opportunity-apply/SKILL.md`, the skill itself. Install it into your own project's `.claude/skills/` folder (or copy just this one skill directory).
- `templates/Applications-Vault/`, empty starting templates for the vault structure the skill expects. Copy this folder somewhere durable, fill it in with your own real information, and point Claude at it.

## Setup

1. Copy `templates/Applications-Vault/` to wherever you want your vault to live (Obsidian is a nice way to browse it, but it's just markdown files, any editor works).
2. Fill in `01 - Profile/Profile.md` and `01 - Profile/Portfolio Registry.md` with your real information. Don't invent placeholder achievements; an empty field beats a fabricated one.
3. Copy `.claude/skills/opportunity-apply/` into your own project's `.claude/skills/` directory.
4. Tell Claude where your vault lives, and start handing it opportunities.

## No personal data included

This repo ships with empty templates only. None of the original author's personal information, organisation details, or application content is included; you're expected to set up your own vault and your own profile data from scratch.

## License

PolyForm Noncommercial License 1.0.0. Free to read, use, fork, and adapt for any noncommercial purpose. Commercial use (reselling it, offering it as a paid product or service, or any other for-profit use) is not permitted under this license; contact the copyright holder directly for that.
