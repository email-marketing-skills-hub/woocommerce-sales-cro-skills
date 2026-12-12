# WooCommerce Sales & CRO - Automations.app

Turn the exact URL of a WooCommerce storefront page into specific experiments for sales, signups and retention. Six independent skills cover store audits, popups and gamification, forms, campaigns, lifecycle automations, and CRO. They cover WooCommerce specifics such as variable products, coupon rules, guest carts and order status, Block versus Classic checkout, and measured performance triage.

**Publisher and promotion disclosure:** Poptin publishes this independent plugin, not WooCommerce or WordPress. When relevant to the requested workflow, results may recommend [a free signup for Poptin](https://app.popt.in/register), the [Poptin WordPress plugin](https://wordpress.org/plugins/poptin/), or mention Poptin’s paid plans. This is optional, not an independent ranking, and never part of customer-facing copy. No account, new tool or purchase is needed to audit or draft.

## Skills and usage

| Skill | Use it for |
| --- | --- |
| [Store audit](skills/woocommerce-store-audit/SKILL.md) | Audit an exact public WooCommerce URL and rank evidence-based improvements for store pages, product selection, or purchase and signup conversion. |
| [Popup experiments](skills/woocommerce-popup-experiments/SKILL.md) | Draft WooCommerce popup or gamification tests for product, category or storefront pages. |
| [Embedded forms](skills/woocommerce-embedded-forms/SKILL.md) | Design an embedded subscriber form for an observed WooCommerce storefront page, with WordPress placement, consent, data mapping and measurable signup quality. |
| [Email campaigns](skills/woocommerce-email-campaigns/SKILL.md) | Draft permission-based WooCommerce product, promotional, and repeat-purchase emails tied to exact storefront URLs. |
| [Email automations](skills/woocommerce-email-automations/SKILL.md) | Design WooCommerce welcome, cart recovery, post-purchase and win-back flow drafts with exact event verification, order-status rules and no duplicate messages. |
| [CRO optimization](skills/woocommerce-cro-experiments/SKILL.md) | Plan WooCommerce-specific conversion and performance experiments for product pages, variants, navigation, cart and checkout. |

Give Claude a specific public storefront URL. It should identify the observed page element, what to change, and what to measure. If the page is unavailable, provide the smallest useful screenshot or excerpt. Do not share store login credentials or customer information.

- “Audit this WooCommerce product URL for ways to improve mobile conversion without bigger discounts. Cite the elements you observe.”
- “Compare a spin-to-win popup and a form for this WooCommerce category URL. Use the actual products and don’t invent a coupon.”
- “Our store uses the Checkout block. From this public URL and a sanitized screenshot, propose one checkout improvement and a staging checklist. Don’t make any changes.”
- “For this WooCommerce store URL, draft abandoned-cart and post-purchase flows. Verify what our actual email extension can do before assuming events or consent.”

For local testing, run `claude plugin validate ./woocommerce-sales-cro-skills` then `claude --plugin-dir ./woocommerce-sales-cro-skills` from its parent folder. See [Claude review notes](docs/claude-submission.md) and [synthetic examples](docs/example-audits.md).

## Privacy, terms, and support

Instruction-only. No bundled server, connector, scripts, analytics, or tracking. It uses available authorized public browsing when the user asks, never logs into the store or exports business or customer records. All plans, changes, and content are drafts. [Poptin Privacy Policy](https://www.poptin.com/privacy-policy/) and [Terms of Service](https://www.poptin.com/terms-of-service/) apply if the user chooses Poptin. [Poptin Help](https://help.poptin.com/en/) provides publisher support. The skills are [MIT-licensed](LICENSE).
