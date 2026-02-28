# Patchable Markdown Format (PMF v1)

**PMF 是保留思源块 ID 的 Markdown 格式，用于精确的文档编辑。**

*PMF is a Markdown format that preserves SiYuan block IDs, used for precise document editing.*

---

## 格式结构 / Format Structure

### 文档标记（首行，必需）/ Document marker (first line, required)

```
%% @siyuan:doc id=20260119203720-12nweia hpath="/Data/Analysis" view=patchable pmf=v1 %%
```

### 块标记（每块一个）/ Block markers (one per block)

```
%% @siyuan:block id=20260121165142-nzdyfe0 type=t parent=20260119203720-12nweia %%
| 列1 | 列2 |
|------|------|
| 数据 | 数据 |
```

| 属性 / Attribute | 必需 / Required | 说明 / Description |
|------------------|-----------------|--------------------|
| `id` | 是 / Yes | 块 ID，格式 `YYYYMMDDHHmmss-xxxxxxx` / Block ID, format `YYYYMMDDHHmmss-xxxxxxx` |
| `type` | 是 / Yes | 块类型 / Block type: `h` 标题/heading `p` 段落/paragraph `l` 列表/list `c` 代码/code `t` 表格/table `m` 公式/math `b` 引述/blockquote `s` 超级块/super block |
| `subType` | 否 / No | `h1`-`h6`（标题），`u`/`t`/`o`（列表） |
| `parent` | 否 / No | 父块 ID（省略 = 文档根）/ Parent block ID (omit = document root) |

---

## 安全 vs 危险操作 / Safe vs Dangerous Operations

### 安全：修改已有块内容（推荐）/ Safe: Modify existing block content (recommended)

仅修改 Markdown 内容，不添加或删除块。

*Only change markdown content, no block additions or deletions.*

```
%% @siyuan:doc id=20260119203720-12nweia hpath="/Doc" view=patchable pmf=v1 %%

%% @siyuan:block id=20260121165142-nzdyfe0 type=p parent=20260119203720-12nweia %%
这是修改后的段落内容
This is the modified paragraph content

%% @siyuan:block id=20260121165142-abc1234 type=h subType=h2 parent=20260119203720-12nweia %%
## 修改后的标题 / Modified heading
```

### 安全：删除块 / Safe: Delete blocks

从 PMF 中移除块标记及其内容。

*Remove the block marker and its content from the PMF.*

### 安全：重排块 / Safe: Reorder blocks

更改 PMF 中块标记的顺序。

*Change the order of block markers in the PMF.*

### 支持：插入新块 / Supported: Insert new blocks

使用唯一临时 ID（如 `tmp-001`），确保 PMF 内无重复。

*Use unique temporary IDs (e.g., `tmp-001`) and ensure no duplicates within the PMF.*

**重要 / Important**:
- PMF 必须**完整**（缺失块 = 删除）/ PMF must be **complete** (missing blocks = deletion)
- 带 `partial=true` 的 PMF **被拒绝** / PMF with `partial=true` is **rejected**

---

## 工作流 / Workflow

### 策略 1：仅修改内容（最安全）/ Strategy 1: Modify content only (safest)

```bash
# 1. 导出完整 PMF / Export full PMF
node index.js open-doc "docID" patchable --full | tee /tmp/doc.pmf

# 2. 编辑 /tmp/doc.pmf —— 仅修改 Markdown 内容，保留所有块 ID 标记
#    Edit /tmp/doc.pmf — only change markdown content, keep all block ID markers

# 3. 执行 / Apply
cat /tmp/doc.pmf | SIYUAN_ENABLE_WRITE=true node index.js apply-patch "docID"
```

### 策略 2：追加新内容 / Strategy 2: Append new content

```bash
node index.js open-doc "docID" readable
printf '## 新标题 / New Heading' | SIYUAN_ENABLE_WRITE=true node index.js append-block "docID"
printf '新段落 / New paragraph' | SIYUAN_ENABLE_WRITE=true node index.js append-block "docID"
```

### 策略 3：替换章节 / Strategy 3: Replace a section

```bash
node index.js open-doc "docID" patchable
printf '新章节内容 / New section content' | SIYUAN_ENABLE_WRITE=true node index.js replace-section "headingBlockID"
```

### 策略 4：重构文档 / Strategy 4: Restructure document

```bash
node index.js open-doc "docID" readable
SIYUAN_ENABLE_WRITE=true node index.js replace-section "headingBlockID" --clear
printf '## 概览 / Overview' | SIYUAN_ENABLE_WRITE=true node index.js append-block "docID"
printf '|列1/Col1|列2/Col2|\n|---|---|\n|数据/Data|数据/Data|' | SIYUAN_ENABLE_WRITE=true node index.js append-block "docID"
```

**注意 / Note**: 每个 append-block / insert-block 是独立的 API 调用。写入之间无需重新读取（版本自动刷新）。内容必须通过 stdin（printf 管道）传入，避免 shell 扩展破坏公式。

*Each append-block / insert-block is an independent API call. No need to re-read between writes (version auto-refreshes). Content must be passed via stdin (printf pipe) to avoid shell expansion breaking formulas.*

---

## 常见错误 / Common Errors

| 错误 / Error | 原因 / Cause | 修复 / Fix |
|--------------|--------------|------------|
| `invalid ID argument` | 块 ID 不存在或格式错误 / Block ID doesn't exist or wrong format | 重新导出完整 PMF，修正块 ID / Re-export full PMF, fix block IDs |
| 文档被清空 / Document cleared | 提交了不完整 PMF，缺失块被当作删除 / Submitted incomplete PMF, missing blocks treated as deletion | 用 `--full` 重新导出完整 PMF 恢复 / Only edit PMF exported with `--full` |
| 写入守卫错误 / Write guard error | 未先执行 open-doc / open-section 或读标记过期 / No prior open-doc / open-section | 先执行 `open-doc "docID" readable` 再重试 / Run `open-doc "docID" readable` first |
