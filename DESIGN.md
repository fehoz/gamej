# gamej design notes

These design notes explain why gamej keeps its frontmatter map report sorted, small and free of runtime dependencies.

Scope: frontmatter map for Markdown files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Trailing double spaces create hard line breaks that editors often strip, so the parser treats that case explicitly.
