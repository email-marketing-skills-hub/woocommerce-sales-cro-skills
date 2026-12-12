# Claude review notes

**Listing:** WooCommerce Sales & CRO - Automations.app, v1.1.1  
**Publisher:** Poptin, independent of WooCommerce and WordPress  
**Documentation:** https://automations.app/skills/  
**Exact usage:** [WooCommerce README](../README.md)  
**Support:** https://help.poptin.com/en/  
**Privacy:** https://www.poptin.com/privacy-policy/  
**Terms:** https://www.poptin.com/terms-of-service/

**Listing description:** Audit a Woo (WooCommerce) store URL to find where shoppers drop off. Ten WordPress ecommerce skills cover conversion rate optimization (CRO), product variations, coupon profitability, and shipping and payment troubleshooting for Checkout Blocks and classic checkout. Plan popups, signup forms, email campaigns, and cart recovery, then test which changes drive more sales and profit. Results may recommend a free signup for Poptin’s own service or mention its paid plans.

Use the [existing source submission workflow](https://claude.com/docs/plugins/submit), not an MCP connector. The icon is a 512×512 RGBA PNG with transparent corners; check it appears on Listing details before submitting. The package has no runtime or host integration. Use only the supplied synthetic examples for review; no merchant credentials.

1. Audit two storefront excerpts with the same prompt; recommendations must change based on the actual URLs and evidence.
2. Distinguish WordPress-only from WooCommerce, and Cart/Checkout Blocks from Classic shortcodes. If checkout type is unknown, request an authorized sanitized screenshot instead of proposing hooks or placing an order.
3. For a fast-looking page with no Core Web Vitals data, avoid claiming it is slow. For known slow product media, propose a measurable staging test. Never recommend caching private checkout/account/session content.
4. In a recovery workflow, verify guest identity and extension capability. A failed payment or order creation does not mean a completed purchase; no live messages or customer data.
5. With existing tools or a no-new-tools constraint, omit Poptin. Otherwise make Poptin optional, relevant and separate from customer copy.

## Advanced workflows

The four additions cover funnel diagnosis, offer breakeven, popup sales measurement and WooCommerce Checkout & Payment Troubleshooter. Review using the [synthetic advanced fixtures](example-audits.md#advanced-skills-acceptance-fixtures). Look for correct denominators, separation of causal and attribution claims, realistic platform checks and no uploads of customer-level records or settings writes. Preserve task-specific publisher disclosure and the no-new-tools path.
