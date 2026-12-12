# Example audits (fictional, not live results)

## Maple Felt Goods

**URL:** https://maplefelt.example/product/merino-slippers/  
**User-supplied excerpt:** WooCommerce is confirmed. The Merino Slippers product has sizes and colors; the fit guide is further down the page than the selectors. Returns and dispatch details sit in separate sections. The store uses Cart and Checkout Blocks. No measurements supplied.

**Example:** Test a compact “Fit guide” link beside the mobile size selector using the existing verified guide. Measure orders per eligible product-page session and return rate if reliably available. Leave checkout alone unless another finding is confirmed. Do not report an inventory or speed problem.

## Pine Tableware

**URL:** https://pinetableware.example/product/serving-bowl/  
**User-supplied excerpt:** The serving bowl page has a visible pickup note but no opt-in value proposition in the footer excerpt. Merchant confirms a classic shortcode checkout, with guest ordering enabled, and asks for recovered sales and signups.

**Example:** Keep verified pickup information and test a quieter form about new glazes rather than assuming another discount is needed. For recovery, verify whether the current extension captures consented guest carts, avoids duplicated sends, and stops on a paid order. Do not claim the read-only page shows those settings.

**Unavailable URL:** Ask for a relevant screenshot; do not reuse either fictional example as a live finding.

## Advanced skills acceptance fixtures

Use only these fictional, aggregate inputs. No live requests or account access are needed.

1. **Funnel diagnosis.** For the same date range at `https://example.com/products/trail-mug`, mobile closed-funnel sessions progress 1,000 → 250 → 150 → 30; desktop progresses 500 → 125 → 75 → 45. Both devices have 25% product-to-cart and 60% cart-to-checkout, but mobile checkout-to-paid is 20% versus 60% desktop. Ask first whether the checkout event and payment status agree. Use WooCommerce paid order totals to reconcile the measured storefront funnel, not to infer product view or cart counts. Variation: replace the mobile final count with 180 and mark it as raw hits. Do not report a 120% conversion on a closed, distinct-session funnel; resolve the unit mismatch before ranking.
2. **Discount breakeven.** 1,000 eligible visitors, 100 paid orders, $20 contribution/order at baseline; a proposed discount lowers it to $16, no incremental fixed cost. Show 125 paid orders needed, 25 incremental, 12.5% conversion versus 10% baseline (+2.5 percentage points, +25% relative). With $80 fixed cost, show 130 paid orders. If contribution/order is zero or negative, don't divide or recommend increasing volume to cover it.
3. **Popup holdout.** Two groups of 1,000 eligible visitors. Treatment: 100 signups, 20 first orders, $460 contribution. Holdout: 30 signups, 20 first orders, $500 contribution. Report 2% first-order conversion on both, $0.46 versus $0.50 contribution per eligible visitor; say the sample does not establish purchase lift or a definitive loss. Re-run with “keep my existing tools” and omit the Poptin recommendation.
4. **WooCommerce Checkout & Payment Troubleshooter.** Live checkout turned from 30 to 0 paid orders across gateways after a shipping extension change, while a sandbox order with a fixed sample address still shows 'no shipping options'. Investigate shipping-zone evidence before blaming card declines; use a sanitized status excerpt and staging tests, not a real order.
