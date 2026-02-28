# 命令参考

所有命令：`node index.js {command} [args]`

**前提条件**：工作目录必须是技能目录（`index.js` 所在位置）。

---

## 读取命令

### search — 搜索笔记

```bash
node index.js search {关键词} [数量] [类型]
```

| 参数 | 必需 | 默认值 | 说明 |
|------|------|--------|------|
| 关键词 | 是 | | 搜索词 |
| 数量 | 否 | 20 | 结果数量 (1-200) |
| 类型 | 否 | all | `p` 段落 `h` 标题 `l` 列表 `c` 代码 `d` 文档 `t` 表格 |

参数顺序灵活：`search "AI" 10 h` 或 `search "AI" h`（省略数量则用默认 20）

**返回**：格式化文本，每行一条结果，包含块 ID、内容、类型、时间

---

### search-md — 以 Markdown 格式搜索

```bash
node index.js search-md {关键词} [数量] [类型]
```

参数与 `search` 相同。**返回**：完整 Markdown 页面格式

---

### open-doc — 打开文档

```bash
node index.js open-doc {文档ID} [readable|patchable] [--full] [--cursor {块ID}] [--limit-chars {N}] [--limit-blocks {N}]
```

| 参数 | 必需 | 默认值 | 说明 |
|------|------|--------|------|
| 文档ID | 是 | | 文档块 ID |
| 视图 | 否 | readable | `readable` = 干净 Markdown；`patchable` = PMF 格式 |
| --full | 否 | | 跳过截断/分页，输出完整文档 |
| --cursor | 否 | | 分页视图的起点块 ID |
| --limit-chars | 否 | 15000 | readable 视图字符截断阈值 (1000-1000000) |
| --limit-blocks | 否 | 50 | patchable 视图每页块数 (5-10000) |

**返回**：
- `readable`：YAML 头部 + Markdown 正文。长文档自动截断到 `--limit-chars`，附带标题大纲
- `patchable`：PMF 格式，含块 ID。长文档自动分页，头部包含 `partial=true next_cursor={块ID}`

**副作用**：标记文档为"已读"并记录版本快照（满足写入前提条件）

**环境变量**：
- `SIYUAN_OPEN_DOC_CHAR_LIMIT`：覆盖默认字符截断阈值
- `SIYUAN_OPEN_DOC_BLOCK_PAGE_SIZE`：覆盖默认每页块数

---

### open-section — 读取章节

```bash
node index.js open-section {标题块ID} [readable|patchable]
```

| 参数 | 必需 | 默认值 | 说明 |
|------|------|--------|------|
| 标题块ID | 是 | | 必须是标题块 (type=h) |
| 视图 | 否 | readable | `readable` = Markdown；`patchable` = PMF 格式 |

**返回**：
- `readable`：YAML 头部（含 scope: section）+ 标题下所有块的 Markdown
- `patchable`：PMF 格式（头部有 `partial=true section={标题块ID}`）

**副作用**：标记文档为"已读"

**注意**：patchable PMF 标记为 `partial=true`，不能用于 apply-patch。编辑请用 `replace-section` 或 `update-block`。

---

### search-in-doc — 在文档内搜索

```bash
node index.js search-in-doc {文档ID} {关键词} [数量]
```

| 参数 | 必需 | 默认值 | 说明 |
|------|------|--------|------|
| 文档ID | 是 | | 要搜索的文档 |
| 关键词 | 是 | | 搜索关键词 |
| 数量 | 否 | 20 | 结果数量 (1-200) |

**返回**：格式化文本，含块 ID、内容、类型、时间

适合在长文档中快速定位内容，无需阅读全文。

---

### notebooks — 列出笔记本

```bash
node index.js notebooks
```

无参数。**返回**：编号列表，含笔记本名称、ID、关闭状态

---

### docs — 列出文档

```bash
node index.js docs [笔记本ID] [数量]
```

| 参数 | 必需 | 默认值 | 说明 |
|------|------|--------|------|
| 笔记本ID | 否 | all | 按笔记本筛选 |
| 数量 | 否 | 200 | 结果数量 (1-2000) |

**返回**：格式化文本，含文档 ID（如 `[20260206204419-vgvxojw]`）

---

### headings — 文档标题

```bash
node index.js headings {文档ID} [级别]
```

| 参数 | 必需 | 默认值 | 说明 |
|------|------|--------|------|
| 文档ID | 是 | | |
| 级别 | 否 | all | `h1`/`h2`/`h3`/`h4`/`h5`/`h6`（字符串格式，非数字） |

---

### blocks — 文档子块

```bash
node index.js blocks {文档ID} [类型]
```

| 参数 | 必需 | 默认值 | 说明 |
|------|------|--------|------|
| 文档ID | 是 | | |
| 类型 | 否 | all | `p`/`h`/`l`/`t`/`c` 等 |

**返回**：格式化文本，含块 ID（如 `[20260206204442-j76ycfo]`），可作为 append-block / insert-block 的锚点。

图片块在摘要中标记为 `[img]`。

---

### 其他读取命令

| 命令 | 签名 | 说明 |
|------|------|------|
| `doc-children` | `{笔记本ID} [路径]` | 列出子文档 |
| `doc-tree` | `{笔记本ID} [路径] [深度]` | 文档树（默认深度 4） |
| `doc-tree-id` | `{文档ID} [深度]` | 以文档 ID 展示文档树 |
| `tag` | `{标签名}` | 按标签搜索 |
| `backlinks` | `{块ID}` | 反向链接 |
| `tasks` | `[状态] [天数]` | 任务 (`[ ]`/`[x]`/`[-]`，默认 7 天) |
| `daily` | `{开始} {结束}` | 每日笔记 (YYYYMMDD) |
| `attr` | `{名称} [值]` | 按属性查询（自定义属性加 `custom-` 前缀） |
| `bookmarks` | `[名称]` | 书签 |
| `random` | `{文档ID}` | 随机标题 |
| `recent` | `[天数] [类型]` | 最近修改（默认 7 天） |
| `unreferenced` | `{笔记本ID}` | 未被引用的文档 |
| `check` | | 连接检查 |
| `version` | | 内核版本 |
| `version-check` | | 技能版本检查 |

---

## 写入命令

**所有写入命令需要**：
1. `SIYUAN_ENABLE_WRITE=true`（环境变量或命令前缀）
2. 事先对目标文档执行 `open-doc` 或 `open-section`
3. 文档自读取后未被其他客户端修改

**例外**：`create-doc` 和 `rename-doc` 不需要事先 `open-doc`

---

### create-doc — 创建文档

```bash
SIYUAN_ENABLE_WRITE=true node index.js create-doc {笔记本ID} {标题}
```

| 参数 | 必需 | 说明 |
|------|------|------|
| 笔记本ID | 是 | 目标笔记本 |
| 标题 | 是 | 文档标题 |
| stdin | 否 | 初始内容（通过 stdin 传入 Markdown）|

```bash
# 空文档
SIYUAN_ENABLE_WRITE=true node index.js create-doc "笔记本ID" "我的文档"

# 带初始内容
printf '## 第一节\n内容' | SIYUAN_ENABLE_WRITE=true node index.js create-doc "笔记本ID" "我的文档"
```

---

### rename-doc — 重命名文档

```bash
SIYUAN_ENABLE_WRITE=true node index.js rename-doc {文档ID} {新标题}
```

自动从文档 ID 解析笔记本和路径。

---

### update-block — 更新块内容（支持自动拆块）

```bash
printf '新内容' | SIYUAN_ENABLE_WRITE=true node index.js update-block {块ID}
```

内容仅通过 stdin 传入。若内容解析为多个块，自动执行"首块更新 + 后续插入"并做写后校验。

---

### delete-block — 删除单个块

```bash
SIYUAN_ENABLE_WRITE=true node index.js delete-block {块ID}
```

---

### append-block — 追加内容

```bash
printf '内容' | SIYUAN_ENABLE_WRITE=true node index.js append-block {父ID}
```

`父ID` 可以是文档 ID（追加到末尾）或标题块 ID（追加到章节）。

---

### insert-block — 在指定位置插入

```bash
printf '内容' | SIYUAN_ENABLE_WRITE=true node index.js insert-block --before {块ID}
printf '内容' | SIYUAN_ENABLE_WRITE=true node index.js insert-block --after {块ID}
printf '内容' | SIYUAN_ENABLE_WRITE=true node index.js insert-block --parent {块ID}
```

三种锚点模式：`--before`（在之前插入）、`--after`（在之后插入）、`--parent`（作为子块追加）。

---

### replace-section — 替换章节内容

```bash
printf '新内容' | SIYUAN_ENABLE_WRITE=true node index.js replace-section {标题ID}
SIYUAN_ENABLE_WRITE=true node index.js replace-section {标题ID} --clear
```

删除标题下的所有块，然后追加新内容。**标题块本身保留** —— 新内容中不要重复标题。

---

### apply-patch — 应用 PMF 补丁

```bash
cat /tmp/doc.pmf | SIYUAN_ENABLE_WRITE=true node index.js apply-patch {文档ID}
```

支持：更新 / 删除 / 重排 / 插入。PMF 必须完整（缺失块 = 删除）。不完整 PMF 被拒绝。

详见 [[PMF 规范|PMF-Spec]]。

---

### move-docs-by-id — 移动文档

```bash
SIYUAN_ENABLE_WRITE=true node index.js move-docs-by-id {目标ID} {来源IDs}
```

需要事先对目标和所有来源文档执行 `open-doc`。

---

## JS API (node -e)

CLI 未覆盖的操作：

```bash
# SQL 查询
node -e "const s = require('./index.js'); s.executeSiyuanQuery('SELECT * FROM blocks WHERE type=\"d\" LIMIT 5').then(r => console.log(s.formatResults(r)));"

# 获取子块
node -e "const s = require('./index.js'); s.getChildBlocks('文档ID').then(r => console.log(JSON.stringify(r, null, 2)));"

# 创建子文档
SIYUAN_ENABLE_WRITE=true node -e "const s = require('./index.js'); s.createDocWithMd('笔记本ID', '/父/子标题', '# 内容').then(r => console.log(JSON.stringify(r)));"
```
