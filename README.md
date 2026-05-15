# kb-ingest-skill

Hermes Agent skill for unified knowledge-base ingestion into Obsidian.

This skill routes requests like “抓 xxx”, “导出 xxx”, “同步 xxx”, or “存到 Obsidian” to the proper source-specific tool, then normalizes output with a consistent frontmatter schema for RAG / knowledge-base workflows.

## Covered sources

- Cubox
- Get笔记
- 飞书妙记 / Lark Minutes
- 微信公众号 / WeChat public accounts
- 小鹅通圈子
- bilibili
- douban
- zhihu
- weread
- xiaohongshu
- youtube
- generic websites via fallback tools

## Files

- `SKILL.md` — main Hermes skill instructions and routing rules.
- `references/roadmap.md` — roadmap / future source integration notes.

## Notes

This repository contains the skill logic only. It does not include API keys, tokens, synced article content, or Obsidian vault data. Runtime credentials should be configured locally in the relevant source-specific tools.
