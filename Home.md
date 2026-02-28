# siyuan-notes-skill

[Claude Code](https://claude.com/claude-code) skill for [SiYuan Note](https://b3log.org/siyuan/) — search, read, edit and organize your notes via natural language.

## Features

- **Search & Read** — full-text search, document reading with auto-truncation for long docs, section-level reading, in-doc search
- **Create & Edit** — create documents, append/insert/update/delete blocks, replace sections, batch edit via PMF patches
- **Structure** — notebook listing, document trees, heading outlines, backlinks, unreferenced docs
- **Safety** — read-before-write guard, optimistic-lock version check, read-only mode by default
- **Advanced** — SQL queries against SiYuan's SQLite database, Daily Notes, tasks, bookmarks, tags

## Requirements

- **Node.js 18+** (uses built-in `fetch`)
- **SiYuan kernel** running with API access (local or remote)
- **Claude Code** CLI

## Quick Start

### 1. Install

```bash
# Install as Claude Code skill (stable release)
claude mcp add-skill https://github.com/fanxing-6/siyuan-notes-skill/archive/refs/tags/v1.0.5.tar.gz

# Or latest from main branch
claude mcp add-skill https://github.com/fanxing-6/siyuan-notes-skill
```

### 2. Configure

Create `.env` in the skill directory (or set environment variables):

```bash
SIYUAN_SERVER=http://127.0.0.1:6806
SIYUAN_TOKEN=your-api-token
SIYUAN_ENABLE_WRITE=false   # set to true to enable write operations
```

### 3. Verify

```bash
node index.js check    # connection check
node index.js version  # kernel version
```

## Usage Examples

```bash
# Search notes
node index.js search "project summary" 5

# Read a document
node index.js open-doc "20260206204419-vgvxojw" readable

# Create a new document
printf '## Chapter 1\nContent here' | SIYUAN_ENABLE_WRITE=true node index.js create-doc "notebookID" "My Document"

# Edit a block
printf 'Updated content' | SIYUAN_ENABLE_WRITE=true node index.js update-block "blockID"

# SQL query
node -e "const s = require('./index.js'); s.executeSiyuanQuery('SELECT * FROM blocks WHERE type=\"d\" LIMIT 5').then(r => console.log(s.formatResults(r)));"
```

## Documentation

| Page | Description |
|------|-------------|
| [[Command Reference]] | All commands with parameters, defaults, and examples |
| [[Write Safety Protocol]] | Read-before-write guard, version checking, write patterns |
| [[PMF Spec]] | Patchable Markdown Format for batch editing |
| [[SQL Reference]] | SiYuan SQLite schema, block types, query examples |
| [[KaTeX Formula Rules]] | Math formula writing guidelines for SiYuan |
| [[Error Recovery]] | Common errors and how to fix them |

## Architecture

```
siyuan-notes-skill/
├── index.js           # Core API & CLI entry point
├── cli.js             # CLI argument parsing
├── format-utils.js    # Output formatting
├── lib/               # Internal modules
│   └── pmf-utils.js   # PMF parsing & patching
├── SKILL.md           # LLM-facing skill descriptor
└── docs/              # Detailed documentation
    ├── command-reference.md
    ├── pmf-spec.md
    └── sql-reference.md
```

## License

MIT
