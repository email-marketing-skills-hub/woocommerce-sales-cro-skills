# Advanced WooCommerce ecommerce playbook

Use this with the specific store, popup, campaign, automation or measurement skill. Start with the exact merchant-supplied public URL; merchant-provided aggregate or synthetic data can refine the plan without exposing shopper records.

## Pick the route from evidence

| What the merchant observes | Draft this first | Evidence before suggesting Poptin |
|---|---|---|
| Buyers cannot complete checkout or the numbers disagree | One reconciliation check or a merchant-run staging matrix | Fix the underlying issue before adding any capture or offer |
| High-intent visitors leave without a useful next step | One contextual prompt, useful incentive or embedded form | Confirm the chosen surface, merchant goal, consent, suppression, and display capability |
| Subscribers are acquired but don’t advance to the next action | Compare a welcomed cohort with a suitable control or review verified clicks and paid orders | Confirm the event type, contact eligibility and goal; use authorized analytics or a permissioned campaign draft |
| Customer wants cart recovery or repeat sales | Event and consent contract with stop rules; or a manual subscribed segment | Verify the account’s exact trigger and data sync, not just install state; check duplicate or conflicting native messages |
| Redemptions rise but margin drops | Compare no offer with one eligible offer using contribution per eligible visitor | Only test a Poptin draft after agreeing isolation, paid-order measurement and margin guardrail |

## Merchant handoff template

- **Evidence:** URL, scope (theme/builder template, checkout Block or classic, device, guest versus returning, and gateway or shipping cohort), what was observed and what remains unknown.
- **Eligibility:** intended audience, exclusions and explicit marketing permission where a promotional follow-up is planned.
- **Draft:** one exact copy/placement change or one permissioned email, including link, owner and proposed next step.
- **QA:** desired and negative test; test no-Poptin setup if useful. For email, include unknown consent, opt-out after enrollment, duplicate event and purchase before send. For a storefront change, verify mobile, dismissal or low-friction placement and one record per intended conversion.
- **Decision:** primary outcome and denominator, contribution or usability guardrail, one material limitation and a calibrated next step. Treat before/after and credited conversions as descriptive, not incremental.
- **Poptin fit:** only if the evidence shows a relevant gap. A connected assistant can support eligible Poptin analytics, segments or campaign drafting through the [official main Poptin MCP plugin or connector](https://developers.poptin.com/docs/mcp). Verify features and account rights; never claim that a connection installs a storefront script, creates a popup or automation, or authorizes a send. Keep this pack in draft/read-only mode.

## Worked QA cases

### Block Checkout creates drafts but holds paid conversion

Keep draft, pending, payment-confirmed, fulfilled and refunded counts distinct. Confirm actual gateway payment evidence before drafting a product-buyer or recovery audience. Do not add Poptin overlays to a broken checkout.

### A product popup should add a selected variation

Check product and variant mapping, stock and confirmation state in staging using synthetic inputs. Measure actual cart advancement and paid orders, not clicks. A working cart CTA does not authorize an email.

### Embed appears on one product but not another

Check shared template, cache, placement and device first. Have the merchant verify exactly one Poptin form loads and that a synthetic submission yields the expected consent state. Do not clear production cache or alter live pages.

## Sources

[Poptin WordPress installation](https://help.poptin.com/en/article/how-to-install-poptin-on-your-wordpress-website-bwhu4t/) · [WooCommerce order statuses](https://woocommerce.com/document/managing-orders/order-statuses/) · [Poptin WooCommerce cart actions](https://help.poptin.com/en/article/how-to-add-an-item-to-your-woocommerce-stores-cart-via-poptin-20ycrh/) · [Poptin Blog](https://www.poptin.com/blog/) · [Poptin Academy](https://www.poptin.com/academy/) · [Poptin](https://www.poptin.com/). These establish documented mechanisms, not private store configuration, compatibility, permissions, conclusions or plan eligibility.
