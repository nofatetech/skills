# NoFate skills

Agent skills from [NoFate Technology](https://nofate.net): Markdown files that teach an AI coding agent (Claude Code, Codex, and others that read `SKILL.md`) how to do a job, plus small scripts that do the work.

| Skill | What it does |
|---|---|
| [`obsidian`](skills/obsidian/SKILL.md) | Work safely in an Obsidian vault: syntax cheat sheet, backlinks, broken links, and renaming notes without breaking links. Stdlib Python, no dependencies. |
| [`vids1`](skills/vids1/SKILL.md) | Write, render and check animated videos with [Vids1](https://github.com/nofatetech/LeoLucasGame1/tree/main/Vids1/vids-1): a Markdown script becomes an MP4 (wide, vertical or square), then gets checked without anyone watching it (contact sheet + loudness). Needs Godot 4, ffmpeg and Piper. |
| [`shopify-publish`](skills/shopify-publish/SKILL.md) | Publish a Markdown note as a Shopify blog article or a store page, headless: dry run, draft, then live. Pages get an accessibility check and can be added to the site menus. Uploads images, GIFs and videos to Shopify Files. Needs [`uv`](https://docs.astral.sh/uv/) and a Shopify custom app. |

## Install

```bash
npx skills add nofatetech/skills
```

Or copy a folder from `skills/` into `~/.claude/skills/` (all projects) or `<repo>/.claude/skills/` (one project).

## Story

These came out of building [Vids1](https://github.com/nofatetech/LeoLucasGame1/tree/main/Vids1/vids-1), a Godot tool that turns Markdown scripts into animated videos. The write-up: [I made skills and a video creator with Godot and Markdown files](https://nofate.net/blogs/nofate-blog-newsletter/i-made-skills-and-a-video-creator-with-godot-and-markdown-files).

## License

MIT
