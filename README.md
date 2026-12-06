# Anchored Generalist

**A guided career-mapping session that runs inside your AI agent.**

Deep in one. Dangerous in the rest.

Flatter, AI-shaped companies are changing what a career looks like. Fewer layers means fewer rungs, and progress is measured more by what you own and how well you judge than by your title. The people who do well tend to be anchored generalists: deep in one way of thinking, credible in a few disciplines around it, with proof others can see.

This repo turns that idea into a coaching session. Open it in the agent you already use, and it walks you through six steps, learns your story, and adapts each step to your field, stage and constraints. You leave with a written map of your career that you can come back to.

## What you'll walk away with

- **Your anchor:** the way you approach problems, named in one sentence and backed by your own examples
- **Your range:** three to five neighbouring disciplines, rated honestly, with two to grow
- **Your mode:** whether you're energised by making (IC), owning outcomes (DRI) or growing others (coach), and what your track record actually proves
- **Three 30-day experiments:** small, AI-assisted, with real output
- **A proof plan:** what you can show, and what to build next
- **A one-minute habit:** small enough to start tomorrow
- **A next-move filter:** three questions to test any role, offer or project

## The six steps

1. **Name your anchor.** Your depth is how you think, not your job title.
2. **Map your range.** Rate yourself 0 to 3 in the disciplines next to your anchor. Aim for two at a 2.
3. **Pick your mode.** IC, DRI or coach. Which gives you energy, and which does your record prove?
4. **Explore many roots.** Look a short way down several paths before you commit to one.
5. **Build proof, not credentials.** Decision memos, retrospectives, things you built, a published point of view.
6. **Start with one minute.** One minute a day for two weeks, then grow it.

## Getting started

You need an AI coding agent that can read and write files in a folder. Any of these work:

| Agent | How to start |
|---|---|
| **Claude Code** | `cd anchored-generalist` then `claude`, and type `/start` |
| **Codex CLI** | `cd anchored-generalist` then `codex`, and say "start" |
| **Gemini CLI** | `cd anchored-generalist` then `gemini`, and say "start" |
| **Cursor, Windsurf or another IDE agent** | Open the folder, open the agent chat, and say "start" |
| **Another agent** | Point it at `AGENTS.md` and say "start" |

1. Download or clone the repo:

   ```bash
   git clone https://github.com/alayatalent/anchored-generalist.git
   cd anchored-generalist
   ```

   Or use **Code → Download ZIP** on GitHub and unzip it.

2. Start your agent in the folder (see the table above).
3. Say **start**. The agent takes it from there.

**Optional:** drop your résumé, LinkedIn export or a short bio into `my-map/inputs/` before you start. The agent will read it so you can skip some typing.

The full session takes about 45 to 60 minutes. You can stop any time and say **resume** later.

## Things you can say

| Say | What happens |
|---|---|
| "start" | Begins or resumes your session |
| "resume" or "where was I" | Picks up where you left off |
| "go to step 4" | Jumps to a step |
| "show my map" | Shows your career map so far |
| "evaluate an opportunity" | Runs a role or offer through the next-move filter (`/evaluate` in Claude Code) |
| "redo step 2" | Revisits a step |
| "start over" | Archives your map and begins fresh |

## Your privacy

Everything you share stays in the `my-map/` folder on your own computer. That folder is in `.gitignore`, so it won't be committed or pushed if you fork this repo. The agent is instructed never to upload or send your story anywhere.

Your agent still runs on its provider's model, so their usual data terms apply to what you type. If that matters to you, check your agent's privacy settings before you start.

## What's in the repo

```
anchored-generalist/
├── AGENTS.md              # The coaching instructions every agent follows
├── CLAUDE.md              # Points Claude Code to AGENTS.md
├── GEMINI.md              # Points Gemini CLI to AGENTS.md
├── .claude/commands/      # /start and /evaluate for Claude Code
├── framework/             # A guide for each stage, plus the next-move filter
├── templates/             # Your career map and session tracker
└── my-map/                # Created when you start. Yours alone. Not committed.
```

## Want to adapt it?

Fork it. The framework lives in plain markdown in `framework/`, so you can change the questions, add steps or tailor it for a team or a coaching practice. `AGENTS.md` controls tone and flow.

## Where this comes from

The framework was developed by [Alaya Talent](https://alayatalent.com), a conscious recruiting practice, and is explained in the essay [*Deep in One, Dangerous in the Rest*](https://bex0r.substack.com/p/deep-in-one-dangerous-in-the-rest). It draws on Jack Dorsey's November 2026 HBR IdeaCast interview about reorganizing Block around individual contributors, directly responsible individuals and coaches.

If you'd like a human thinking partner for your next move, Alaya Talent offers career-mapping sessions: [book a time with Rebecca](https://bit.ly/meetBex).

## License

MIT. Use it, fork it, share it. See `LICENSE`.

---

*This is a coaching tool, not professional legal, financial or mental-health advice.*
