# Clean Paste AI Remote MCP

Connects [Clean Paste AI](https://cleanpasteai.com) (`https://cleanpasteai.com/mcp`) via free Streamable HTTP MCP (no API key required).

## Available Tools

- `scan_text_residue` — Inspect text for 450+ invisible Unicode characters and em-dash / smart-quote counts (read-only).
- `clean_invisible_text` — Remove hidden Unicode characters and optionally normalize em-dashes & curly quotes while protecting Emoji ZWJ, CJK punctuation, and code blocks.
- `strip_markdown` — Clean Markdown via AST parsing into plain text, shading-free Word/Google Docs HTML, or Excel/Sheets TSV while preserving code blocks and LaTeX.
- `html_to_clean_markdown` — Convert pasted rich HTML from AI chats, Google Docs, or web pages into clean Markdown.
