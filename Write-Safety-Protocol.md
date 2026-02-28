# 写入安全协议

除 `create-doc` 和 `rename-doc` 外的所有写入操作，都受到两步安全机制保护。

## 两步写入流程

```bash
# 步骤 1：读取文档（标记为"已读"并记录版本快照）
node index.js open-doc "文档ID" readable
# 或：node index.js open-section "标题块ID" readable

# 步骤 2：使用 SIYUAN_ENABLE_WRITE=true 写入
printf '内容' | SIYUAN_ENABLE_WRITE=true node index.js append-block "文档ID"
```

## 安全机制

### 1. 读取守卫

- `open-doc` 和 `open-section` 计为"已读"；`headings`/`blocks`/`doc-tree` **不算**
- 读标记**持久化到磁盘缓存**，跨 CLI 调用有效（同一机器的不同终端共享）
- 读标记 3600 秒后过期（仅缓存清理 —— 版本检查才是真正的安全机制）

### 2. 版本检查（乐观锁）

- 写入前对比文档 `updated` 时间戳
- 若文档在读取后被其他客户端（浏览器、手机、同步）修改，写入**被拒绝**
- 每次成功写入**自动刷新**版本号：`open-doc → write → write → write` 不会冲突

### 3. 只读模式

- 默认：`SIYUAN_ENABLE_WRITE=false`
- 必须显式设置 `SIYUAN_ENABLE_WRITE=true` 才能写入

## 例外

- `create-doc` — 不需要事先 `open-doc`（文档还不存在）
- `rename-doc` — 不需要事先 `open-doc`（不需要读取内容）

## 常用写入模式

### 向文档追加内容

```bash
node index.js open-doc "文档ID" readable
printf '## 新标题' | SIYUAN_ENABLE_WRITE=true node index.js append-block "文档ID"
printf '段落内容' | SIYUAN_ENABLE_WRITE=true node index.js append-block "文档ID"
printf '- [ ] 任务项' | SIYUAN_ENABLE_WRITE=true node index.js append-block "文档ID"
```

### 在指定位置插入

```bash
node index.js open-doc "文档ID" readable
printf '在目标前' | SIYUAN_ENABLE_WRITE=true node index.js insert-block --before "目标块ID"
printf '在目标后' | SIYUAN_ENABLE_WRITE=true node index.js insert-block --after "目标块ID"
```

### 更新单个块

```bash
node index.js open-doc "文档ID" readable
printf '更新内容' | SIYUAN_ENABLE_WRITE=true node index.js update-block "块ID"
```

### 替换整个章节

```bash
node index.js open-doc "文档ID" readable
printf '新章节内容' | SIYUAN_ENABLE_WRITE=true node index.js replace-section "标题块ID"
```

### 重构文档（清空 + 重建）

```bash
node index.js open-doc "文档ID" readable
SIYUAN_ENABLE_WRITE=true node index.js replace-section "标题块ID" --clear
printf '### 子标题' | SIYUAN_ENABLE_WRITE=true node index.js append-block "标题块ID"
printf '新段落' | SIYUAN_ENABLE_WRITE=true node index.js append-block "标题块ID"
```

### 连续写入（无需重新读取）

```bash
node index.js open-doc "文档ID" readable    # 读取一次
printf '内容 1' | SIYUAN_ENABLE_WRITE=true node index.js append-block "文档ID"
printf '内容 2' | SIYUAN_ENABLE_WRITE=true node index.js append-block "文档ID"
printf '内容 3' | SIYUAN_ENABLE_WRITE=true node index.js append-block "文档ID"
# 全部成功 —— 每次写入后版本自动刷新
```

## 编辑策略决策表

| 意图 | 正确方法 | 错误方法 |
|------|---------|---------|
| 修改单个块 | `update-block` | ~~对整个文档用 apply-patch~~ |
| 删除单个块 | `delete-block` | ~~对整个文档用 apply-patch~~ |
| 批量修改已有内容 | `apply-patch`（更新/删除/重排/插入） | |
| 添加新内容 | `append-block` 或 `apply-patch` 插入 | |
| 在指定位置插入 | `insert-block --before/--after` | |
| 替换章节 | `replace-section` | ~~apply-patch 删除+插入~~ |
| 重构文档 | `replace-section --clear` + `append-block` 重建 | ~~apply-patch 删除+插入~~ |
