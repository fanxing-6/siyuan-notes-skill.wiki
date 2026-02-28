# KaTeX Formula Rules

**Core Principle: No Silent Rewrite.**

Written content must match model output exactly. **No implicit rewriting** before or during write.

## Required Rules

- Math delimiters: inline `$...$`, display `$$...$$` only
- **No nested `$`** inside math mode (`$$ ... $x$ ... $$` is wrong)
- Use `e^*` or `e^{\ast}` for starred exponents, **never** `e^\*`
- Counters: write `N_{web\_search}`, not `#web_search`
- Don't copy "text escaping" into math mode (avoid `\_`, `\=`, `\*` in math)

## Common Errors vs Correct

| Wrong | Correct |
|-------|---------|
| `$$ ... $s_0,a_0^j,o_1^j$ ... $$` (nested `$`) | `$$ ... s_0, a_0^j, o_1^j ... $$` |
| `$-\lambda \cdot #web_search$` | `$-\lambda \cdot N_{web\_search}$` |
| `$\hat e = e^\*$` | `$\hat e = e^*$` |

## Post-Write Verification (Required)

1. Immediately `open-doc {docID} readable` to verify
2. Search for these high-risk strings:
   - `KaTeX parse error`
   - `Undefined control sequence`
   - `e^\*`
   - `#web_search`
   - `#tokens`
3. If found, fix the document content directly — **do not add automatic rewriting in the tool layer**
