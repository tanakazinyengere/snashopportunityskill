# snashopportunityskill

A Claude Code skill that turns Claude into a standing scholarship / fellowship / grant / competition application assistant: it tracks opportunities in a plain-folder vault, filters hard eligibility disqualifiers before drafting anything, keeps AI-detection scores under a hard ceiling while preserving your real voice, and never ghostwrites personal-reflection essays on your behalf.

This grew out of real, repeated use managing dozens of live applications across scholarships, fellowships, hackathons, and grants — the rules in the skill are the ones that turned out to matter in practice, not a theoretical checklist.

## What's in this repo

- `.claude/skills/opportunity-apply/SKILL.md` — the skill itself. Install it into your own project's `.claude/skills/` folder (or copy just this one skill directory).
- `templates/Applications-Vault/` — empty starting templates for the vault structure the skill expects. Copy this folder somewhere durable, fill it in with your own real information, and point Claude at it.

## Setup

1. Copy `templates/Applications-Vault/` to wherever you want your vault to live (Obsidian is a nice way to browse it, but it's just markdown files — any editor works).
2. Fill in `01 - Profile/Profile.md` and `01- Profile/Portfolio Registry.md` with your real information. Don't invent placeholder achievements — an empty field beats a fabricated one.
3. Copy `.claude/skills/opportunity-apply/` into your own project's `.claude/skills/` directory.
4. Tell Claude where your vault lives, and start handing it opportunities.

## No personal data included

This repo ships with empty templates only. None of the original author's personal information, organisation details, or application content is included — you're expected to set up your own vault and your own profile data from scratch.

## License

MIT — use it, fork it, adapt it.
