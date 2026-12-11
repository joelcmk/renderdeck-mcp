---
name: renderdeck
description: "Generate ready-to-post LinkedIn PDF carousels, Instagram PNG slides, social preview cards, e-commerce product banners, and HTML-to-PNG/PDF assets using the RenderDeck API or hosted MCP server (renderdeck.dev). Use whenever the user asks an AI agent to create visual carousels, social graphics, product cards, or render HTML/CSS to PNG/PDF."
metadata:
  version: 1.1.0
---

# RenderDeck Visual & Carousel Rendering Skill

Use **RenderDeck** (`https://renderdeck.dev`) to turn structured JSON or HTML/CSS into hosted HTTPS PNG and PDF URLs without opening Canva or managing Chromium locally.

## Hosted MCP Server (Recommended)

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

Tools exposed:
- `list_themes` — Discover built-in themes (`obsidian`, `editorial`, `terminal`, `swiss`, `cobalt`)
- `create_carousel` — Render a multi-slide LinkedIn PDF + Instagram PNG slides (2 credits flat, returns `pdf_url` & `slide_urls`)
- `create_social_image` — Render `og_image`, `stat_card`, `quote_card`, or `product_card` (1 credit, returns `image_url`)
- `render_html_to_image` — Render custom HTML/CSS to PNG, JPEG, or PDF (1 credit, returns `url`)

## Direct REST API Endpoints

- `POST https://renderdeck.dev/api/v1/carousels`
- `POST https://renderdeck.dev/api/v1/images`
- `POST https://renderdeck.dev/api/v1/render/html`

Full docs: https://renderdeck.dev/docs  
Get a free API key (50 credits/mo): https://renderdeck.dev/dashboard
