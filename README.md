# RenderDeck MCP Server

[![Website](https://img.shields.io/badge/Website-renderdeck.dev-2563EB)](https://renderdeck.dev)
[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-10B981)](https://renderdeck.dev/api/mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-zinc)](./LICENSE)

Hosted **Model Context Protocol (MCP)** server and Agent Skill for [RenderDeck](https://renderdeck.dev) — the visual rendering API for developers and AI agents.

Turn structured JSON or raw HTML/CSS into hosted HTTPS links for **LinkedIn PDF carousels**, **Instagram 4:5 PNG slides**, **social preview cards**, **e-commerce product banners**, and **custom PDFs**—with zero drag-and-drop template setup.

---

## Hosted MCP Endpoint

```
https://renderdeck.dev/api/mcp
```

Get a free API key (**50 free credits/month**, no credit card required) at **[renderdeck.dev/dashboard](https://renderdeck.dev/dashboard)**.

---

## Quick Setup (Claude Desktop, Claude Code, Cursor)

Add `renderdeck` to your MCP client configuration:

```json
{
  "mcpServers": {
    "renderdeck": {
      "url": "https://renderdeck.dev/api/mcp",
      "headers": {
        "Authorization": "Bearer rd_live_YOUR_API_KEY"
      }
    }
  }
}
```

### Install as an Agent Skill
```bash
npx skills add joelcmk/renderdeck-mcp
```

---

## Available Tools

| Tool | Credits | Description |
|---|---|---|
| `list_themes` | Free | List all built-in design themes (`obsidian`, `editorial`, `terminal`, `swiss`, `cobalt`) and supported formats. |
| `create_carousel` | 2 credits | Render a multi-slide LinkedIn PDF carousel and/or Instagram PNG slides from clean JSON. Returns hosted `pdf_url` and `slide_urls`. |
| `create_social_image` | 1 credit | Render a 1200×630 social preview card (`og_image`), `stat_card`, `quote_card`, or e-commerce `product_card` (with price & strikethrough). Returns hosted `image_url`. |
| `render_html_to_image` | 1 credit | Render arbitrary HTML & CSS to PNG, JPEG, or PDF via serverless Chromium. Returns hosted `url`. |

---

## Example Prompts

- *"Use RenderDeck to create a 5-slide LinkedIn PDF carousel in the `editorial` theme summarizing our latest release notes."*
- *"Generate a `swiss` theme e-commerce product card for Merino Travel Hoodie ($79, compare at $129, 38% OFF badge)."*
- *"Render this HTML invoice to a PDF using `render_html_to_image` and give me the download URL."*

---

## Links

- **Live Studio & Playground:** https://renderdeck.dev
- **API & MCP Documentation:** https://renderdeck.dev/docs
- **Free Carousel Generator:** https://renderdeck.dev/tools/linkedin-carousel-generator
- **E-Commerce Visual API:** https://renderdeck.dev/use-cases/ecommerce
- **Support:** support@renderdeck.dev
