# 4 tips for Claude Opus 5.6

The CLAUDE.md and the four tips from my reel on Opus 5.6.

Everything here comes from Anthropic's guide, [Getting the most out of Opus 5.6](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/) by Addy Osmani, and the [Opus 5.6 launch post](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6).

## The CLAUDE.md

[CLAUDE.md](CLAUDE.md) holds the four testing lines from tip 3.

- No CLAUDE.md yet: put this file in your project's root folder.
- You already have one: paste its `## Testing` section into yours.

Claude Code reads it at the start of every session.

## 1. Give it the whole job and a way to check it

Tell it the goal and how the result will be checked, then let it work out the steps. Like telling a chef the dish, not every step of the recipe.

In Anthropic's test, Opus 5.6 was asked to build a chess engine in one hour, with no internet and no chess software. Nobody asked it to train a neural network. It did anyway, and its engines beat Opus 5.5's 98 games out of 100 (2 draws, no losses).

A prompt in this shape: "Build X. It's done when Y passes. Check your work against Z."

## 2. Show it, don't describe it

Give it the screenshot, photo or sketch of what you want instead of describing it in words. Opus 5.6 reads drawings and screenshots more reliably than Opus 5.5.

- A whiteboard sketch of three app screens, full of notes, became a working app.
- From 12 repair drawings of an old building, it made a bid sheet for a contractor and got all 31 quantities right, five times out of five.

## 3. Tell it how much to test

Opus 5.6 checks its own work more than small jobs need, and waits for those checks to finish. That's what you want for a migration, not for a one-line edit.

The four lines in [CLAUDE.md](CLAUDE.md) set the level:

1. Test what you changed, once.
2. Run the full suite once, at the end.
3. No extra benchmarks or re-runs unless you ask.
4. Check deeply only for hard bugs and risky changes.

Lines from the same guide that help too, if you want them:

- To keep it on the task: "Do what I asked. If you notice other work worth doing, list it at the end and leave it alone."
- To see what it's doing during a quiet stretch: "Before you start, tell me in a sentence or two what you plan to do. While you work, give me a short update whenever you start a major new part of the work, change your plan, or launch something slow."

## 4. Clear old writing rules out of your CLAUDE.md

Rules written for older models, like "sacrifice grammar" to save tokens, can make Opus 5.6's replies hard to read. Take them out and keep the rest of your file.

In the latest Claude Code, `/doctor prompt-audit` finds rules like that for you.

## One more

Start at medium effort, the default. Effort levels don't map across models, so retest whatever level you used on Opus 5.5. Try low on tasks you can check quickly.
