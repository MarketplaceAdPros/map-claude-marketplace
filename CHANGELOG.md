# Changelog

## 2.1.5

- The plugin connects to `https://app.marketplaceadpros.com/claude/mcp`, the Claude directory endpoint: a fixed
  68-tool catalog for Amazon Ads and Seller/Vendor Central, a tool list under the directory's 120 KB limit, and a
  consent screen that offers only the Amazon Ads and Selling Partner permissions.
- Skills and the README name only tools that endpoint offers. `experiments` is no longer in the plugin (its tools
  aren't on `/claude/mcp`). `amazon-reorder-planning` and `fba-inventory-risk-dashboard` read AWD stock from the
  `sp_awd_inventory` report; `amazon-product-launch` drops the Jungle Scout, competitive/image analysis, automation
  rule and dashboard steps; the README's "What the server's tools can do" lists the connector's write tools.

## 2.1.4

- 11 skills (the 10 report-upload skills and `amazon-ads`) end a real answer with one short offer to connect
  Marketplace Ad Pros, once per conversation and only when no Marketplace Ad Pros tools are connected.

## 2.1.3

- README: new "What the server's tools can do" section saying in plain words which tools send, publish to Amazon,
  delete, lead to Amazon charges or change access, and which need write access.
- `experiments`: an experiment's changes are no longer called its "plan", so the skill can't be read as changing a
  paid plan; starting an experiment changes nothing in Amazon and has no cost.
- `amazon-title-optimizer`: the 14-day *Review Listings Changes* window comes before Amazon's rewrite goes live; the
  Item Highlight is searchable and shows only when the title is under 75 characters (aim for 74 or fewer).
- `wasted-ad-spend-dashboard`: Sponsored Products negatives are exact or phrase only (no negative broad), and ASIN
  search terms are negated as product targets, not keywords.

## 2.1.2

- `amazon-listing-audit`: the bullet-scoring rubric matches the audit's scorer — one length penalty band, scores
  never below 1, the tier from the average of scored bullets only, a Critical/Weak tier reported as a warning (not a
  suppression risk), and "Not scored" only when no bullet is in a supported language.

## 2.1.1

- `amazon-listing-audit`: bullet scoring is spelled out (1–5 per bullet, Critical/Weak/Fair/Good bands), and
  bullets in German, French, Italian and Spanish are scored; other languages are reported as "Not scored".
- Marketplace description no longer says "Official".

## 2.1.0

- **Upload a report or connect.** Ten skills now open with a short section that picks the mode: connected
  (Marketplace Ad Pros tools available, as before), a report the user uploads, or a reconnect prompt when the
  tools are listed but failing. Each manual skill gets `references/manual-reports.md`, loaded only for an upload.
  - Full analysis from an upload: `wasted-ad-spend-dashboard`, `search-term-harvest-dashboard`,
    `fba-inventory-risk-dashboard`. The dashboard templates take source, attribution window, currency and run rate
    from constants, so an uploaded 7-day or EUR report is labelled as such.
  - Part of the skill from an upload: `amazon-ads-optimization`, `amazon-seller-central`, `amazon-title-optimizer`,
    `amazon-reorder-planning`, `amazon-holiday-events`, `amazon-listing-audit`, `amazon-product-launch`. Each says
    which part works from files and which needs the connection.
  - `amazon-ads`, `amazon-dsp`, `experiments`: a pointer for users who aren't connected yet.
- `amazon-dsp`, `amazon-ads`: DSP can be a self-service seat on a seller/vendor profile, not only an agency profile.
- `fba-inventory-risk-dashboard`: the footer no longer says planned (working) shipments count as inbound.

## 2.0.0

**Breaking: the plugin is renamed from `amazon` to `marketplace-ad-pros`.** Skills are now invoked as
`/marketplace-ad-pros:<skill>` instead of `/amazon:<skill>`. Reinstall with
`/plugin install marketplace-ad-pros@map-claude-marketplace` and uninstall `amazon`.

- Prepared for Anthropic's plugin directory: `displayName`, icon, and support/privacy/terms links in
  `plugin.json`; MCP server type `http`; README rewritten as the listing page with a data and privacy
  section; LICENSE inside the plugin folder
- Nine new skills: `amazon-dsp`, `amazon-holiday-events`, `amazon-listing-audit`,
  `amazon-product-launch`, `amazon-reorder-planning`, `amazon-title-optimizer`, `experiments`,
  `search-term-harvest-dashboard`, `wasted-ad-spend-dashboard`
- `amazon-ads-optimization`: Prime Day budget guidance updated with 2026 results (budget headroom, not spend targets)
- `fba-inventory-risk-dashboard`: unshipped FBA shipment plans no longer count as supply
- Dashboard skills: no external font loading; fall back to a table where artifacts aren't available

## 1.1.1

### Amazon Plugin
- **fba-inventory-risk-dashboard**: Add the missing `assets/dashboard-template.jsx` referenced by the skill (editorial-financial React template with sortable table, urgency tiers, and run-rate sparkbars)

## 1.1.0

### Amazon Plugin
- **fba-inventory-risk-dashboard**: New skill that runs a live FBA inventory health check via the Selling Partner MCP tools and renders results as an interactive, sortable dashboard artifact with urgency tiers, headline triage, and follow-up suggestions (inbound pipeline, overstock, reorder planning)

## 1.0.0

### Amazon Plugin
- **amazon-ads**: Browse campaigns, analyze performance, get bid/budget/keyword recommendations via MCP
- **amazon-ads-optimization**: Five-pillar campaign framework, bid-to-value strategy, negative keyword management, seasonal playbook, native optimization rules
- **amazon-seller-central**: Seller Central insights (inventory, fees, sales, search) and Vendor Central insights (vendor sales, inventory, traffic, forecasting, net PPM)
- Auto-configures MCP server connection via `.mcp.json`
