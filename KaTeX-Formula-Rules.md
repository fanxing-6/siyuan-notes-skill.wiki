# KaTeX 公式规则 / KaTeX Formula Rules

**核心原则：禁止静默重写 / Core Principle: No Silent Rewrite**

写入内容必须与模型输出完全一致。禁止在写入前或写入期间对公式做任何隐式重写。

*Written content must match model output exactly. **No implicit rewriting** before or during write.*

---

## 必须遵守 / Required Rules

- 数学定界符只用两种 / Math delimiters: 行内 `$...$`，独立 `$$...$$` / inline `$...$`, display `$$...$$` only
- 数学模式内**禁止**再次出现 `$`（`$$ ... $x$ ... $$` 是错误的）/ **No nested `$`** inside math mode
- 需要乘幂星号时写 `e^*` 或 `e^{\ast}`，**绝不**写 `e^\*` / Use `e^*` or `e^{\ast}` for starred exponents, **never** `e^\*`
- 计数项：写 `N_{web\_search}`，不要 `#web_search` / Counters: write `N_{web\_search}`, not `#web_search`
- 不要把"给普通文本用的转义"直接搬进数学模式（避免数学模式内用 `\_`、\=`、`\*`）/ Don't copy "text escaping" into math mode

---

## 常见错误 vs 正确写法 / Common Errors vs Correct

| 错误 / Wrong | 正确 / Correct |
|--------------|----------------|
| `$$ ... $s_0,a_0^j,o_1^j$ ... $$`（数学模式内嵌套 `$` / nested `$`） | `$$ ... s_0, a_0^j, o_1^j ... $$` |
| `$-\lambda \cdot #web_search$` | `$-\lambda \cdot N_{web\_search}$` |
| `$\hat e = e^\*$` | `$\hat e = e^*$` |

---

## 写后验证（必须）/ Post-Write Verification (Required)

1. 立即执行 `open-doc {docID} readable` 回读验证 / Immediately read back to verify
2. 搜索以下高风险字符串 / Search for these high-risk strings:
   - `KaTeX parse error`
   - `Undefined control sequence`
   - `e^\*`
   - `#web_search`
   - `#tokens`
3. 若命中，直接修正文档内容本身 —— **不要在工具层添加自动重写** / If found, fix document directly — **do not add automatic rewriting in the tool layer**
