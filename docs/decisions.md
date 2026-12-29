# Decisions

| Date | Decision | Reason |
| --- | --- | --- |
| 2026-12-27 | `AGENTS.md` stays the main rule file, and `CLAUDE.md` imports it. | One source of truth for every assistant. |
| 2026-12-27 | SQLite stays in production instead of the team default, PostgreSQL. | The site has one owner and a small write load. |
| 2026-12-27 | The site keeps its own owner dashboard instead of the shared team dashboard. | It already works and has tests. |
| 2026-12-27 | Claude branches use the prefix `claude/`. Existing `codex/` branches stay as they are. | Team branch standard. |
