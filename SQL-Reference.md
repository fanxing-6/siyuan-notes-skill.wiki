# SQL 参考 / SQL Reference

思源使用 SQLite。默认查询限制：64 行。

*SiYuan uses SQLite. Default query limit: 64 rows.*

---

## 主要表 / Main Tables

### blocks — 所有内容块 / All content blocks

| 字段 / Field | 类型 / Type | 说明 / Description |
|--------------|-------------|--------------------|
| id | TEXT | 块 ID `YYYYMMDDHHmmss-xxxxxxx` / Block ID |
| parent_id | TEXT | 父容器 ID / Parent container ID |
| root_id | TEXT | 文档根 ID / Document root ID |
| hash | TEXT | 内容哈希 / Content hash |
| box | TEXT | 笔记本 ID / Notebook ID |
| path | TEXT | 文档路径 / Document path |
| hpath | TEXT | 可读路径 / Human-readable path |
| name | TEXT | 块名称 / Block name |
| alias | TEXT | 别名 / Alias |
| memo | TEXT | 备注 / Memo |
| tag | TEXT | 标签（逗号分隔）/ Tags (comma-separated) |
| content | TEXT | 纯文本内容 / Plain text content |
| fcontent | TEXT | 格式化内容 / Formatted content |
| markdown | TEXT | Markdown 内容 / Markdown content |
| length | INTEGER | 内容长度 / Content length |
| type | TEXT | 块类型 / Block type |
| subtype | TEXT | 子类型 / Subtype |
| ial | TEXT | 内联属性 / Inline attributes |
| sort | INTEGER | 排序 / Sort order |
| created | TEXT | 创建时间 `YYYYMMDDHHmmss` / Creation time |
| updated | TEXT | 更新时间 `YYYYMMDDHHmmss` / Update time |

**块类型 / Block types**: `d` 文档/document, `h` 标题/heading, `p` 段落/paragraph, `l` 列表/list, `c` 代码/code, `t` 表格/table, `m` 公式/math, `b` 引述/blockquote, `s` 超级块/super block

**标题子类型 / Heading subtypes**: `h1`, `h2`, `h3`, `h4`, `h5`, `h6`

**列表子类型 / List subtypes**: `u` 无序/unordered, `t` 待办/todo, `o` 有序/ordered

---

### refs — 块引用（链接）/ Block references (links)

| 字段 / Field | 说明 / Description |
|--------------|--------------------|
| id | 引用 ID / Reference ID |
| block_id | 源块 / Source block |
| root_id | 源文档 / Source document |
| box | 笔记本 / Notebook |
| path | 文档路径 / Document path |
| def_block_id | 定义块（目标）/ Definition block (target) |
| def_block_root_id | 定义文档 / Definition document |
| def_block_box | 定义笔记本 / Definition notebook |
| def_block_path | 定义路径 / Definition path |

---

### attributes — 自定义属性 / Custom attributes

| 字段 / Field | 说明 / Description |
|--------------|--------------------|
| id | 属性 ID / Attribute ID |
| block_id | 块 ID / Block ID |
| root_id | 文档 ID / Document ID |
| box | 笔记本 / Notebook |
| path | 文档路径 / Document path |
| name | 属性名 / Attribute name |
| value | 属性值 / Attribute value |
| type | `block` |
| block_type | 块类型 / Block type |

---

## 查询示例 / Query Examples

### 按标题查找文档 / Find documents by title

```sql
SELECT id, content, hpath, updated
FROM blocks
WHERE type = 'd' AND content LIKE '%项目总结%'
ORDER BY updated DESC
LIMIT 10
```

### 查找文档中的标题 / Find headings in document

```sql
SELECT id, content, subtype, updated
FROM blocks
WHERE root_id = 'docID' AND type = 'h'
ORDER BY sort ASC
```

### 查找最近块 / Find recent blocks

```sql
SELECT id, type, content, updated
FROM blocks
WHERE type != 'd'
ORDER BY updated DESC
LIMIT 20
```

### 查找今日创建的块 / Find blocks created today

```sql
SELECT * FROM blocks
WHERE created >= strftime('%Y%m%d%H%M%S', 'now', 'start of day', 'localtime')
ORDER BY created DESC
```

### 按日期范围查找 / Find blocks by date range

```sql
SELECT * FROM blocks
WHERE created BETWEEN '20250101000000' AND '20250131235959'
ORDER BY created DESC
```

### 查找反向链接 / Find backlinks

```sql
SELECT * FROM refs
WHERE def_block_id = 'blockID'
```

### 查找块引用的内容 / Find references from a block

```sql
SELECT * FROM refs
WHERE block_id = 'blockID'
```

### 按属性查找块 / Find blocks by attribute

```sql
SELECT b.* FROM blocks b
JOIN attributes a ON b.id = a.block_id
WHERE a.name = 'custom-priority' AND a.value = 'high'
```

### 查找无标签文档 / Find untagged documents

```sql
SELECT id, content, hpath
FROM blocks
WHERE type = 'd' AND (tag = '' OR tag IS NULL)
```

### 内容长度统计 / Content length statistics

```sql
SELECT type, COUNT(*), AVG(length), SUM(length)
FROM blocks
GROUP BY type
ORDER BY COUNT(*) DESC
```

---

## JS API

```javascript
const s = require('./index.js');

// 执行查询 / Execute query
s.executeSiyuanQuery('SELECT * FROM blocks WHERE type="d" LIMIT 5')
  .then(rows => console.log(s.formatResults(rows)));
```

---

## 时间格式 / Time Format

所有时间戳：`YYYYMMDDHHmmss`（14 位数字，无分隔符）

*All timestamps: `YYYYMMDDHHmmss` (14 digits, no separators)*

SQLite 函数：
- `strftime('%Y%m%d%H%M%S', 'now', 'localtime')` — 当前时间 / current time
- `strftime('%Y%m%d%H%M%S', 'now', 'start of day', 'localtime')` — 今天开始 / start of today
- `strftime('%Y%m%d%H%M%S', 'now', '-7 days', 'localtime')` — 7 天前 / 7 days ago
