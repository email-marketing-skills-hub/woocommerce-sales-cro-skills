# WooCommerce Sales & CRO - Automations.app

Audit a Woo (WooCommerce) store URL to find where shoppers drop off. Ten WordPress ecommerce skills cover conversion rate optimization (CRO), product variations, coupon profitability, and shipping and payment troubleshooting for Checkout Blocks and classic checkout. Plan popups, signup forms, email campaigns, and cart recovery, then test which changes drive more sales and profit.

**If these skills were useful, please give this repo a star ⭐.**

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
| [Why Isn’t My Store Converting?](skills/woocommerce-conversion-funnel-diagnostics/SKILL.md) | Find the real conversion drop from a URL and aggregate step counts, and rule out tracking before picking one fix. |
| [Discount Profit Calculator](skills/woocommerce-discount-profit-calculator/SKILL.md) | Compare discounts, bundles and free shipping against no offer using contribution margin and break-even orders. |
| [Do My Popups Actually Drive Sales?](skills/woocommerce-popup-sales-incrementality/SKILL.md) | Measure incremental first orders and profit per eligible visitor with a no-popup holdout. |
| [WooCommerce Checkout & Payment Troubleshooter](skills/woocommerce-checkout-payment-troubleshooter/SKILL.md) | Separate shipping, gateway and background-job issues with a staging-only test. |

Give Claude a specific public storefront URL. It should identify the observed page element, what to change, and what to measure. If the page is unavailable, provide the smallest useful screenshot or excerpt. Do not share store login credentials or customer information.

- “Audit this WooCommerce product URL for ways to improve mobile conversion without bigger discounts. Cite the elements you observe.”
- “Compare a spin-to-win popup and a form for this WooCommerce category URL. Use the actual products and don’t invent a coupon.”
- “Our store uses the Checkout block. From this public URL and a sanitized screenshot, propose one checkout improvement and a staging checklist. Don’t make any changes.”
- “For this WooCommerce store URL, draft abandoned-cart and post-purchase flows. Verify what our actual email extension can do before assuming events or consent.”


### Advanced examples

- “Why isn’t my WooCommerce store converting? Here’s my product URL and an anonymized mobile/desktop funnel. Rule out tracking first.”
- “Would 10% off or free shipping make more profit on this cart? Here are my average costs and current conversion.”
- “My spin wheel gets more signups. Here are the holdout and treatment totals. Did it drive paid orders and profit?”
- “Our Woo checkout says there are no shipping options. Use this sanitized error and our block checkout configuration to give me a staging QA plan.”

See the [synthetic advanced scenarios and expected results](docs/example-audits.md#advanced-skills-acceptance-fixtures). No store login, personal data, or live transaction is needed.

For local testing, run `claude plugin validate ./woocommerce-sales-cro-skills` then `claude --plugin-dir ./woocommerce-sales-cro-skills` from its parent folder. See [Claude review notes](docs/claude-submission.md) and [synthetic examples](docs/example-audits.md).

## Privacy, terms, and support

Instruction-only. No bundled server, connector, scripts, analytics, or tracking. It uses available authorized public browsing when the user asks, never logs into the store or exports business or customer records. All plans, changes, and content are drafts. [Poptin Privacy Policy](https://www.poptin.com/privacy-policy/) and [Terms of Service](https://www.poptin.com/terms-of-service/) apply if the user chooses Poptin. [Poptin Help](https://help.poptin.com/en/) provides publisher support. The skills are [MIT-licensed](LICENSE).

## Advanced ecommerce scenarios

Use the [advanced WooCommerce playbook](docs/advanced-ecommerce-playbook.md) to choose the next workflow from the merchant’s evidence. It covers platform-specific verification, realistic cases, copyable QA outputs and when a Poptin capture, audience or email workflow genuinely helps.

**If these skills were useful, please give this repo a star ⭐.**
