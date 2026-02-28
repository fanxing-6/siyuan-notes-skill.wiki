# Patchable Markdown Format (PMF v1)

PMF is a Markdown format that preserves SiYuan block IDs, used for precise document editing.

## Format Structure

### Document marker (first line, required)

```
%% @siyuan:doc id=20260119203720-12nweia hpath="/Data/Analysis" view=patchable pmf=v1 %%
```

### Block markers (one per block)

```
%% @siyuan:block id=20260121165142-nzdyfe0 type=t parent=20260119203720-12nweia %%
| Col1 | Col2 |
|------|------|
| Data | Data |
```

| Attribute | Required | Description |
|-----------|----------|-------------|
| `id` | Yes | Block ID, format `YYYYMMDDHHmmss-xxxxxxx` |
| `type` | Yes | Block type: `h` heading `p` paragraph `l` list `c` code `t` table `m` math `b` blockquote `s` super block |
| `subType` | No | `h1`-`h6` (headings), `u`/`t`/`o` (lists) |
| `parent` | No | Parent block ID (omit = document root) |

---

## Safe vs Dangerous Operations

### Safe: Modify existing block content (recommended)

Only change markdown content, no block additions or deletions.

```
%% @siyuan:doc id=20260119203720-12nweia hpath="/Doc" view=patchable pmf=v1 %%

%% @siyuan:block id=20260121165142-nzdyfe0 type=p parent=20260119203720-12nweia %%
This is the modified paragraph content

%% @siyuan:block id=20260121165142-abc1234 type=h subType=h2 parent=20260119203720-12nweia %%
## Modified heading
```

### Safe: Delete blocks

Remove the block marker and its content from the PMF.

### Safe: Reorder blocks

Change the order of block markers in the PMF.

### Supported: Insert new blocks

Use unique temporary IDs (e.g., `tmp-001`) and ensure no duplicates within the PMF.

**Important**:
- PMF must be **complete** (missing blocks = deletion)
- PMF with `partial=true` is **rejected**

---

## Workflow

### Strategy 1: Modify content only (safest)

```bash
# 1. Export full PMF
node index.js open-doc "docID" patchable --full | tee /tmp/doc.pmf

# 2. Edit /tmp/doc.pmf — only change markdown content, keep all block ID markers

# 3. Apply
cat /tmp/doc.pmf | SIYUAN_ENABLE_WRITE=true node index.js apply-patch "docID"
```

### Strategy 2: Append new content

```bash
node index.js open-doc "docID" readable
printf '## New Heading' | SIYUAN_ENABLE_WRITE=true node index.js append-block "docID"
printf 'New paragraph' | SIYUAN_ENABLE_WRITE=true node index.js append-block "docID"
```

### Strategy 3: Replace a section

```bash
node index.js open-doc "docID" patchable
printf 'New section content' | SIYUAN_ENABLE_WRITE=true node index.js replace-section "headingBlockID"
```

### Strategy 4: Restructure document

```bash
node index.js open-doc "docID" readable
SIYUAN_ENABLE_WRITE=true node index.js replace-section "headingBlockID" --clear
printf '## Overview' | SIYUAN_ENABLE_WRITE=true node index.js append-block "docID"
printf '|Col1|Col2|\n|---|---|\n|Data|Data|' | SIYUAN_ENABLE_WRITE=true node index.js append-block "docID"
```

**Note**: Each append-block / insert-block is an independent API call. No need to re-read between writes (version auto-refreshes). Content must be passed via stdin (printf pipe) to avoid shell expansion breaking formulas.

---

## Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `invalid ID argument` | Block ID doesn't exist or wrong format | Re-export full PMF, fix block IDs |
| `PMF docID mismatch` | Doc ID in PMF doesn't match target | Check document ID |
| `Duplicate block id` | PMF has duplicate block IDs | Ensure unique IDs |
| Document cleared | Submitted incomplete PMF | Only edit PMF exported with `--full` |
| Write guard error | No prior open-doc / open-section | Run `open-doc "docID" readable` first |
