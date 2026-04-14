---
name: yvonneaura-webapp-dev
description: Master development and maintenance workflow for the YvonneAura webapp ecosystem, covering Cloudflare Workers/D1, landing page integration, and cross-device sync.
---

# YvonneAura Webapp Development Skill

Use this skill when developing, maintaining, or extending the YvonneAura webapp repository. This system is a lightweight webinar and lead magnet management platform built on the Cloudflare ecosystem.

## Core Philosophical Principles
1. **Low Friction**: Use Vanilla JS and Native HTML to avoid build tool overhead for simple landing pages.
2. **Dynamic Integration**: Content should be managed via the backend and synced to the frontend using the `data-lp` attribute pattern.
3. **Cross-Device Sync**: Always follow the GitHub SOP to ensure code consistency across different development environments.

## Development Workflow

### 1. Requirements & Planning
- Before starting a new feature, refer to [prd.md](file:///Users/kuo/Documents/github_clone/yvonneaura_website/prd.md).
- If creating a new Campaign or Feature, document it in an artifact first.

### 2. Frontend Landing Page Integration
Follow the "Dynamic Replacement" pattern:
- Use `data-lp="{field-name}"` on HTML elements (e.g., `<h1 data-lp="hero-title">`).
- Use specific IDs for system components:
    - `#registrationForm`: Main form ID.
    - `#session-selector` & `#session-select`: For event sessions.
    - `#dynamic-fields`: For admin-defined fields.
    - `#success-view` & `#form-view`: For state switching.
- Always include the core integration script at the bottom of the page (see [landing_page_integration_sop.md](file:///Users/kuo/Documents/github_clone/yvonneaura_website/landing_page_integration_sop.md)).

### 3. Backend & Database (Cloudflare)
- **Workers**: API logic is handled in `src/index.js` (or similar).
- **D1 Database**: All data is in SQLite via D1. Use [Database Schema.sql](file:///Users/kuo/Documents/github_clone/yvonneaura_website/Database%20Schema.sql) as reference.
- **Wrangler**: Use `npx wrangler dev` for local testing and `npx wrangler d1 execute` for DB changes.

### 4. Maintenance & Synchronization
**CRITICAL**: You MUST run `/github_sop` at the start and end of every session.
- **Start**: `git pull origin main --rebase`
- **End**: `git add .`, `git commit -m "..."`, `git push origin main`

## Common Tasks

### Creating a new Landing Page
1. Duplicate `public/index.html` or a template.
2. Adjust the visual design using Tailwind CSS.
3. Ensure all `data-lp` and `id` tags are correctly placed.
4. Test locally using `?id={campaign_id}`.

### Modifying API Logic
1. Check `wrangler.toml` for bindings.
2. Edit `src/index.js` (or the relevant worker script).
3. Test using `wrangler dev`.

### Troubleshooting
- Check the `system_documentation.md` for internal logic.
- Use the maintenance SOP if you encounter "git conflicts".
