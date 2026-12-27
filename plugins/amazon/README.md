# Marketplace Ad Pros for Amazon

Marketplace Ad Pros is an Amazon advertising analytics and optimization platform. This plugin connects Claude to your Amazon Advertising, Seller Central and Vendor Central data through the Marketplace Ad Pros MCP server. You can ask about performance in plain English and act on the answers.

Ask "what's my ACoS this month?", "which search terms are wasting spend?" or "what's about to stock out?" and get answers computed from your own campaign, keyword, search-term, sales and inventory data. The plugin also includes playbooks for optimization, product launches, sales events like Prime Day, listing audits and reorder planning.

## What you need

- A [Marketplace Ad Pros](https://marketplaceadpros.com/?ref=claude-plugin-directory) account with an Amazon Advertising and/or Amazon Selling Partner (Seller Central or Vendor Central) account connected. Connecting your accounts is free; using the tools needs a paid plan. A $20 two-week trial gives full access. See [plans](https://marketplaceadpros.com/plans/?ref=claude-plugin-directory).
- The first time Claude uses a Marketplace Ad Pros tool, you sign in to Marketplace Ad Pros and approve access. The connection uses OAuth, so you never paste API keys or passwords into Claude.

Some skills use features that depend on your plan or on optional integrations, such as Selling Partner data, Amazon DSP, AMC, experiments or Jungle Scout. When a tool isn't available on your account, the skill says so and works with what you have.

## Install

In Claude, add **Marketplace Ad Pros for Amazon** from the plugin directory. In Claude Code you can also install it from our marketplace:

```
/plugin install marketplace-ad-pros --marketplace MarketplaceAdPros/map-claude-marketplace
```

## Skills

| Skill | What it does |
|-------|--------------|
| `amazon-ads` | Browse campaigns, ad groups, keywords and targets; ask the report analyst about spend, sales, ACoS and ROAS; get bid, budget and keyword recommendations |
| `amazon-ads-optimization` | Optimization playbook: five-pillar campaign framework, bid-to-value, negative keywords, seasonal prep |
| `amazon-dsp` | Analyze and manage Amazon DSP display, video and audio campaigns |
| `amazon-holiday-events` | Plan and run Prime Day, Prime Big Deal Days, Black Friday / Cyber Monday and holiday campaigns |
| `amazon-listing-audit` | Audit Seller Central and Vendor Central listings for quality, compliance and security issues |
| `amazon-product-launch` | Research-first launch playbook: product neighborhood, listing, campaigns and day-one negatives |
| `amazon-reorder-planning` | Reorder plans, replenishment recommendations and PO drafts for FBA, AWD and Vendor Central |
| `amazon-seller-central` | Seller and Vendor Central insights: sales, traffic, inventory, fees, search query performance |
| `amazon-title-optimizer` | Rewrite product titles to fit Amazon's 75-character limit without losing the words that sell |
| `experiments` | Run Marketplace Ad Pros optimization experiments: review proposals, apply changes and log results |
| `fba-inventory-risk-dashboard` | Live FBA stockout-risk check, rendered as an interactive dashboard |
| `search-term-harvest-dashboard` | Find converting search terms to promote to exact match, rendered as an interactive dashboard |
| `wasted-ad-spend-dashboard` | Find search terms spending without sales, rendered as an interactive dashboard |

Claude picks the right skill from your question. In Claude Code you can also call one directly, e.g. `/marketplace-ad-pros:amazon-ads`. Where artifacts aren't available, the dashboard skills return the same analysis as a table.

## Try asking

- "List my brands and Amazon Ads profiles."
- "What was my ACoS by campaign over the last 14 days?"
- "Which search terms spent the most with no sales in the last 30 days?"
- "Which FBA SKUs are at risk of stocking out in the next two weeks?"
- "Audit my listings for quality and compliance issues."
- "Help me plan budgets for Prime Big Deal Days."

## Data and privacy

- **One network destination.** The plugin connects to a single MCP server, `https://app.marketplaceadpros.com/claude/mcp`, operated by Marketplace Ad Pros. It installs no hooks, scripts or local servers. The three dashboard skills have Claude build an interactive artifact from a bundled template. The template loads no external resources and sends no data anywhere.
- **What the server accesses.** With your authorization, Marketplace Ad Pros reads your Amazon Advertising data (campaigns, keywords, targets, reports) and, if connected, Selling Partner data (sales, traffic, orders, inventory, listings) from Amazon's APIs. Tool results you ask for are returned to Claude in your conversation.
- **Changes to your account.** Some tools make live changes on Amazon or in your Marketplace Ad Pros account. The next section lists them all. They are marked as write actions, and the skills tell Claude to show you each change and get your confirmation first.
- **How Marketplace Ad Pros handles your data.** See the [privacy policy](https://marketplaceadpros.com/privacy-policy/) and [terms](https://marketplaceadpros.com/terms-and-conditions/). You can disconnect integrations or revoke this plugin's access from your Marketplace Ad Pros account at any time.

## What the server's tools can do

Read tools only look at your data. The tools below act on your behalf. Tools that send email or review requests, publish to Amazon, delete Amazon resources or lead to Amazon charges are listed only if you grant write access when you sign in. Tools that only change your Marketplace Ad Pros workspace, such as support tickets, saved queries, dashboards, experiments and asset uploads, are always listed. In plain words:

- **Send.** Email you a notification now (`run_notification`), and save scheduled notifications that email you later (`set_notification`). Send Amazon's own "Request a Review" email to the buyer of one of your orders (`request_review`). Send a support ticket or a reply to the Marketplace Ad Pros team (`submit_ticket`, `reply_to_ticket`).
- **Publish to Amazon.** Create and update Amazon Ads campaigns, ad groups, ads, keywords, negative keywords, targets, bids and budgets (`create_resources`, `update_resources`). Create listings and offers, and update listing text and images (`create_listing`, `create_listing_offer`, `update_listing`, `update_listing_images`). Apply the keyword changes an automation rule proposed, once you approve them (`approve_automation_rule_run`).
- **Delete or remove.** Delete or archive Amazon Ads resources (`delete_resources`). Remove Marketplace Ad Pros items: automation rules, dashboard widgets, tracked search terms and their brand links (`delete_automation_rule`, `remove_query_from_dashboard`, `delete_tracked_search_term`, `remove_search_term_brand`). Cancel a draft FBA inbound shipment or a Multi-Channel Fulfillment order (`cancel_fba_inbound_plan`, `manage_mcf_order`).
- **Cost money on Amazon.** No tool charges you through Marketplace Ad Pros, changes your Marketplace Ad Pros plan or subscription, or moves money. Some Amazon changes lead to charges that Amazon bills you. Campaign budgets and bids set your ad spend. A Multi-Channel Fulfillment order (`manage_mcf_order`) carries Amazon's fulfillment fee, and if you set a maximum fee, the tool refuses the order when Amazon's quote is higher. An FBA inbound shipment (`create_fba_inbound_plan`) is created as a free draft; you choose the fee-bearing steps, such as the carrier, yourself in Seller Central. Cancelling a shipment that already has a confirmed carrier can carry an Amazon fee, and cancelling a shipment or an order requires an explicit confirmation.
- **Change access.** Attach or detach advertisers on your Amazon Marketing Cloud instance, which starts or stops AMC collecting their data (`manage_amc_instance_advertisers`). No tool grants another person access to your Marketplace Ad Pros or Amazon accounts.
- **Organize your Marketplace Ad Pros workspace.** Create brands and assign ad accounts to them, save analyst queries and dashboard widgets, create and edit automation rules and experiments, track search terms, set which ASINs lead Search Query Performance collection, and upload images, videos and PDFs to your asset library.

## Support

Email support@marketplaceadpros.com or visit [marketplaceadpros.com/support](https://marketplaceadpros.com/support/).

## License

MIT. See [LICENSE](LICENSE).
