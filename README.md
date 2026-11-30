# killer-move

**Your plan goes in soft. It comes out bulletproof.**

killer-move is a Claude skill that runs three skills at once:

- **grill-me** asks one hard question at a time until every decision is made. No skipping the awkward parts.
- **antislop** catches "passionate", "results-driven", "leveraged synergies" and asks for the real number instead.
- **caveman** keeps Claude's side to a few words, so you spend your time answering, not reading.

Each question comes with a recommended answer, so most of the time you just say "yes". It reads your files before asking you about them. When nothing is left open, you get the final decisions, a clean rewrite of your draft in full natural sentences, and the top risks still standing.

Works on job applications, CV lines, cover letters, pitch decks, project plans and emails.

Trigger it by saying **"killer move"**. Say **"normal mode"** if you want full sentences back while the grilling continues.

## Install

**Claude.ai / Claude desktop:** zip the `killer-move/` folder and upload it under Settings > Capabilities > Skills.

**Claude Code:** copy the folder into `~/.claude/skills/` (all projects) or `.claude/skills/` in a repository:

```bash
git clone https://github.com/geebereal/killer-move
cp -r killer-move/killer-move ~/.claude/skills/
```

## Requirements

killer-move loads three other skills, which are not included here: **grill-me**, **antislop** and **caveman**. Install them separately. If one is missing, killer-move says so and carries on with the rest.

## License

MIT
