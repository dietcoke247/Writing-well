# Writing-well

**Write Well** is a Claude Code skill that turns AI-generated or mediocre nonfiction into clear, human, well-crafted prose. It combines two approaches:

1. **AI Pattern Removal** — Detects and strips 30 machine-writing tells (significance inflation, promotional language, em dash overuse, filler phrases, sycophantic tone, rule-of-three, synonym cycling, and more), adapted from the [Humanizer](https://github.com/blader/humanizer) project and Wikipedia's "Signs of AI writing" guide.

2. **Zinsser Craft Principles** — Rebuilds prose using 20 nonfiction writing principles from William Zinsser's "On Writing Well": simplicity, clutter-killing, active verbs, strong leads, clean endings, specific detail over abstraction, genuine voice, narrative tension, and more.

Most tools only strip AI artifacts and leave you with something clean but lifeless. Write Well goes further — it doesn't just remove what's bad, it actively applies what makes nonfiction good.

## Features

- Draft, self-audit, and final rewrite loop
- Optional voice calibration (match your own writing style from a sample)
- Personality and soul injection for opinion/essay writing
- Zinsser checklist run on every final output
- False-positive guidance so it doesn't flatten legitimate human prose

## Installation

```bash
mkdir -p ~/.claude/skills/write-well
curl -o ~/.claude/skills/write-well/SKILL.md https://raw.githubusercontent.com/dietcoke247/Writing-well/main/SKILL.md
```

## Usage

Type `/write-well` in Claude Code, then paste your text or point it at a file.

## Credits

- AI pattern detection adapted from [Humanizer](https://github.com/blader/humanizer) by blader (MIT License)
- Craft principles drawn from William Zinsser's "On Writing Well: The Classic Guide to Writing Nonfiction" (30th Anniversary Edition)

## License

MIT
