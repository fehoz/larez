# larez design notes

These design notes explain why larez keeps its tls audit report sorted, small and free of runtime dependencies.

Goals: tls audit for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Access-Control-Allow-Origin cannot be '*' when credentials are included, so the parser treats that case explicitly.
