# 错误恢复 / Error Recovery

| 错误 / Error | 原因 / Cause | 恢复方法 / Recovery |
|--------------|--------------|---------------------|
| `invalid ID argument` | 块 ID 不存在或格式错误 / Block ID doesn't exist or wrong format | 重新导出 `open-doc ... patchable --full`，校验块 ID 后再提交 / Re-export, verify block IDs before submitting |
| 文档被清空 / Document cleared | 提交了不完整 PMF，缺失块被当作删除 / Submitted incomplete PMF, missing blocks treated as deletion | 用 `open-doc ... patchable --full` 重新导出完整 PMF 恢复 / Re-export full PMF and restore |
| 写入守卫错误 / Write guard error | 未先执行 open-doc / open-section 或读标记过期 / No prior open-doc / open-section or read mark expired | 执行 `open-doc "docID" readable`（或 `open-section`）后重试 / Run `open-doc` then retry |
| 版本冲突 / Version conflict | 读取后文档被其他客户端修改 / Document modified by another client after read | `open-doc "docID" readable` 获取最新版本后重试 / Get latest version, then retry |
| PMF 版本冲突 / PMF version conflict | PMF 导出后文档被修改 / Document modified after PMF export | `open-doc "docID" patchable --full` 重新导出，用 `tee` 保存 / Re-export, save with `tee` |
| partial PMF 被拒绝 / partial PMF rejected | 分页/章节 PMF 不完整 / Paginated/section PMF is incomplete | 单块编辑用 `update-block`，章节编辑用 `open-section` + `replace-section` / Use `update-block` or `replace-section` |
| 只读模式 / Read-only mode | 未设置 `SIYUAN_ENABLE_WRITE=true` / Missing `SIYUAN_ENABLE_WRITE=true` | 命令前加 `SIYUAN_ENABLE_WRITE=true` 前缀 / Add prefix |
| 文档标题"未命名" / Document title "Untitled" | `createDocWithMd` 的 path 参数决定标题 / `createDocWithMd` path parameter determines title | 用 `create-doc` CLI（自动设置标题）或 `rename-doc` 修正 / Use `create-doc` or `rename-doc` |
| 连接失败 / Connection failed | 思源未运行 / 端口错误 / Token 错误 / SiYuan not running / wrong port / token | `node index.js check` 验证 / Verify with `check` |
| 搜索返回空 / Search returns empty | 关键词太短 / 无匹配 / Keyword too short / no matches | 用 `search-in-doc` 限定文档范围，或扩大关键词上下文 / Use `search-in-doc` or expand keyword |
