# Monipix: Watermark Remover (`monipix-watermark-remover`)

Clean camera date stamps, timestamps, draft marks, and corner overlays from photos you own or have permission to edit with Monipix: Watermark Remover.

Powered by **Monipix** Remote MCP (`https://watermark-remover.plugins.monipix.com/mcp`) with OAuth 2.1 + PKCE dynamic discovery — works across **Gemini CLI**, **Google Antigravity**, **Claude Code**, **Cursor**, and **Codex**.

## Install

### Gemini CLI
```bash
gemini extensions install https://github.com/monipix/ai-watermark-remover-skill
```

### Google Antigravity
```bash
agy plugin install https://github.com/monipix/ai-watermark-remover-skill
```

### Direct Remote MCP
```json
{
  "mcpServers": {
    "monipix-watermark-remover": {
      "url": "https://watermark-remover.plugins.monipix.com/mcp"
    }
  }
}
```

## Example Prompts
- `Remove the orange camera date stamp in the bottom-right corner of my own vacation photo (quote credits first)`
- `Clean the 'DRAFT' review overlay from my own product proof photo while keeping high detail`
- `Open Monipix: Watermark Remover Studio to see supported cleanup modes and my credits`

## Links
- Product page: https://monipix.com/tools/object-remover
- Organization: https://github.com/monipix
- Privacy Policy: https://monipix.com/privacy
- Terms of Service: https://monipix.com/terms
