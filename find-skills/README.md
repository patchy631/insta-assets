# The Claude skill that finds all the others

The setup from my reel. The skill is called [find-skills](https://www.skills.sh/vercel-labs/skills/find-skills). An engineer from Vercel built it, and it's free and open source.

You tell Claude the job. It searches a public directory of 1.8 million skills, shows you the best matches, and installs the one you say yes to.

## Set it up

You need [Node.js](https://nodejs.org) 22.20 or later. Run `node -v` to see yours.

Open a terminal in your project's folder and run:

```bash
npx skills add https://github.com/vercel-labs/skills --skill find-skills -a claude-code
```

The first time, `npx` asks to download the `skills` tool. Press Enter. Then the installer asks two questions:

1. **Installation scope.** Project puts it in this folder only. Global gives it to Claude Code in every folder.
2. **"Security findings flagged above. Proceed with installation anyway?"** The answer is set to No, so pressing Enter cancels the install. Read the next section, then choose Yes if you're happy with it.

Then open Claude Code. If it was already open, restart it.

Using Codex or Cursor? Change `claude-code` to `codex` or `cursor`.

## Why you see a security warning

Three scanners check this skill. Two of them pass it: Gen says Safe, and Socket has 0 alerts. Snyk says Critical.

[Snyk's report](https://www.skills.sh/vercel-labs/skills/find-skills/security/snyk) calls it "a legitimate skill-discovery guide that requires user confirmation before installs". Its main worry is that updating without naming a skill updates all of them, and can replace your own edits without asking. It also notes that the skill reads search results other people wrote, and that it can change which skills you have.

That report is from December 22, 2026. On December 29, Vercel changed the skill to ask you before it updates anything.

It's one page, so [read the skill's file](https://github.com/vercel-labs/skills/blob/main/skills/find-skills/SKILL.md) before you decide.

## Use it

Tell Claude the job in plain words:

- "Find me a skill for editing videos."
- "Is there a skill for making slides?"
- "Find a skill that can help me fix my resume."

It checks how many people installed each match, who made it, and what the security audits say. Then it shows you the best ones, with a link to read more.

## Before you say yes to a skill

- Open its `SKILL.md` and read it. A skill is a set of instructions Claude will follow.
- Look at who made it and how many people installed it. find-skills itself is careful with anything under 100 installs.
- Look at its security audits on [skills.sh](https://www.skills.sh/).

Snyk scanned 3,984 skills in February 2026, and [13.4% had at least one critical security issue](https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub/).

## Update or remove it

```bash
npx skills check                 # see what has an update
npx skills update find-skills    # update only this one
npx skills remove find-skills    # take it out
```

Updating a skill replaces any edits you made to it.
