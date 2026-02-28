# Write Safety Protocol

All write operations (except `create-doc` and `rename-doc`) are protected by a two-step safety mechanism.

## Two-Step Write Process

```bash
# Step 1: Read the document (marks as "read" and records version snapshot)
node index.js open-doc "docID" readable
# or: node index.js open-section "headingBlockID" readable

# Step 2: Write with SIYUAN_ENABLE_WRITE=true
printf 'content' | SIYUAN_ENABLE_WRITE=true node index.js append-block "docID"
```

## Safety Mechanisms

### 1. Read Guard

- `open-doc` and `open-section` count as "read"; `headings`/`blocks`/`doc-tree` do **not**
- Read marks are **persisted to disk cache**, effective across CLI invocations (shared across terminals on the same machine)
- Read marks expire after 3600 seconds (cache cleanup only — version check is the real safety mechanism)

### 2. Version Check (Optimistic Lock)

- Before writing, compares document `updated` timestamp
- If the document was modified by another client (browser, phone, sync) after your read, the write is **rejected**
- Each successful write **auto-refreshes** the version number: `open-doc → write → write → write` works without conflict

### 3. Read-Only Mode

- Default: `SIYUAN_ENABLE_WRITE=false`
- Must explicitly set `SIYUAN_ENABLE_WRITE=true` to enable writes

## Exceptions

- `create-doc` — no prior `open-doc` needed (document doesn't exist yet)
- `rename-doc` — no prior `open-doc` needed (no content read required)

## Common Write Patterns

### Append content to document

```bash
node index.js open-doc "docID" readable
printf '## New Heading' | SIYUAN_ENABLE_WRITE=true node index.js append-block "docID"
printf 'Paragraph content' | SIYUAN_ENABLE_WRITE=true node index.js append-block "docID"
printf '- [ ] Task item' | SIYUAN_ENABLE_WRITE=true node index.js append-block "docID"
```

### Insert at specific position

```bash
node index.js open-doc "docID" readable
printf 'Before target' | SIYUAN_ENABLE_WRITE=true node index.js insert-block --before "targetBlockID"
printf 'After target' | SIYUAN_ENABLE_WRITE=true node index.js insert-block --after "targetBlockID"
```

### Update single block

```bash
node index.js open-doc "docID" readable
printf 'Updated content' | SIYUAN_ENABLE_WRITE=true node index.js update-block "blockID"
```

### Replace entire section

```bash
node index.js open-doc "docID" readable
printf 'New section content' | SIYUAN_ENABLE_WRITE=true node index.js replace-section "headingBlockID"
```

### Restructure document (clear + rebuild)

```bash
node index.js open-doc "docID" readable
SIYUAN_ENABLE_WRITE=true node index.js replace-section "headingBlockID" --clear
printf '### Sub-heading' | SIYUAN_ENABLE_WRITE=true node index.js append-block "headingBlockID"
printf 'New paragraph' | SIYUAN_ENABLE_WRITE=true node index.js append-block "headingBlockID"
```

### Consecutive writes (no re-read needed)

```bash
node index.js open-doc "docID" readable    # Read once
printf 'Content 1' | SIYUAN_ENABLE_WRITE=true node index.js append-block "docID"
printf 'Content 2' | SIYUAN_ENABLE_WRITE=true node index.js append-block "docID"
printf 'Content 3' | SIYUAN_ENABLE_WRITE=true node index.js append-block "docID"
# All succeed — version auto-refreshes after each write
```

## Editing Strategy Decision Table

| Intent | Correct method | Wrong method |
|--------|---------------|--------------|
| Modify single block | `update-block` | ~~apply-patch entire doc~~ |
| Delete single block | `delete-block` | ~~apply-patch entire doc~~ |
| Batch modify existing | `apply-patch` (update/delete/reorder/insert) | |
| Add new content | `append-block` or `apply-patch` insert | |
| Insert at position | `insert-block --before/--after` | |
| Replace section | `replace-section` | ~~apply-patch delete+insert~~ |
| Restructure document | `replace-section --clear` + `append-block` rebuild | ~~apply-patch delete+insert~~ |
