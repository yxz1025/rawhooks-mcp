# RawHooks MCP Server

Remote Streamable HTTP [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server for **[RawHooks](https://rawhooks.com)** — a library of human-reviewed, unpolished 9:16 iPhone UGC video hooks with automatic per-download SHA-256 deduplication for TikTok Shop, Instagram Reels, and Meta Ads.

- **Remote Endpoint**: `https://rawhooks.com/api/mcp`
- **Homepage**: https://rawhooks.com
- **API & MCP Docs**: https://rawhooks.com/developers
- **Privacy Policy**: https://rawhooks.com/privacy
- **Terms of Service**: https://rawhooks.com/terms

## Available Tools

| Tool | Auth Required | Description |
| :--- | :---: | :--- |
| `search_hooks` | Free / Public | Search 9:16 iPhone UGC hook clips by `niche` (`beauty`, `fashion`, `fitness`, `home`, `tech`, `wellness`), `emotion` (`curious`, `shocked`, `skeptical`, `relieved`, `excited`), or `creator`. |
| `list_viral_formats` | Free / Public | List reverse-engineered US TikTok Shop viral opening headlines and scroll-stop psychological breakdowns. |
| `get_unique_download_url` | Agency API Key | Generate a short-lived signed download URL for a unique-fingerprint 1080×1920 30fps master MP4 (stripped metadata + fresh SHA-256 hash). |

## Quick Setup

### Claude Code / Cursor / Antigravity (`mcp.json`)

You can connect immediately with zero API key to browse `search_hooks` and `list_viral_formats`. Add your `RAWHOOKS_API_KEY` from [rawhooks.com/developers](https://rawhooks.com/developers) to unlock `get_unique_download_url` for automated 1080p master exports and FFmpeg splicing:

```json
{
  "mcpServers": {
    "rawhooks": {
      "url": "https://rawhooks.com/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_RAWHOOKS_API_KEY"
      }
    }
  }
}
```

### Example Prompts

- *"Search RawHooks for skeptical beauty UGC hooks and show me the top 5 clips."*
- *"List viral TikTok Shop opening formats for fitness supplements."*
- *"Get a unique 1080p download URL for clip `char_us_f_29_maya__scene_tiktok_topad_7432085828065001479` and splice it ahead of `product_demo.mp4` using FFmpeg."*

## Free Ad-Buyer Utilities

- [Video SHA-256 Hash & Metadata Checker](https://rawhooks.com/tools/video-hash-checker) (100% browser-local)
- [TikTok & Meta Hook Rate Calculator](https://rawhooks.com/tools/hook-rate-calculator)
- [Free TikTok Hook Generator](https://rawhooks.com/tools/tiktok-hook-generator)

## License

MIT
