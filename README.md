# Shopify Profit Calculator

Calculates what an online store keeps per order and per month after product cost, fulfilment, payment fees, refunds, advertising and fixed costs, with the break-even ROAS.

Web version, no sign-up: https://staspirogov.pro/tools/shopify-profit-calculator/

This repository holds the same formulas as the web page, as one TypeScript function with no runtime dependencies. It reads nothing and sends nothing: you pass numbers in, you get numbers back.

## Use it

Requires Node.js 20 or newer.

```
git clone https://github.com/stanislav-2026/shopify-profit-calculator.git
cd shopify-profit-calculator
npm ci
npm test
```

`npm test` builds the code and runs 6 worked examples from `test/cases.json`.

```js
import { calculate } from './dist/index.js';

const result = calculate({
  "currency": "USD",
  "order_value": 80,
  "product_cost": 28,
  "fulfilment": 8,
  "ad_cost_per_order": 18,
  "orders_per_month": 300,
  "fixed_monthly": 150,
  "payment_pct": 2.9,
  "fixed_payment_fee": 0.3,
  "refund_pct": 5,
  "other_cost": 2
});
console.log(result);
```

Output (unrounded, shortened to the main fields):

```json
{
  "ok": true,
  "formula_version": "1.0.0",
  "currency": "USD",
  "metrics": {
    "payment_fee": 2.62,
    "refund_cost": 4,
    "gross_profit": 52,
    "gross_margin_pct": 65,
    "markup_pct": 185.71428571429,
    "contribution": 35.38,
    "profit_per_order": 17.38,
    "margin_after_ads_pct": 21.725,
    "monthly_profit": 5064,
    "break_even_ad_cost": 35.38,
    "break_even_roas": 2.2611644997174,
    "actual_roas": 4.4444444444444,
    "orders_to_cover_fixed": 9
  },
  "warnings": []
}
```

The full result also carries `warning_details` with a plain explanation of each warning and `assumptions`, the list of what the numbers take for granted. Bad input does not throw: you get `{ ok: false, error: { code, field, message } }`.

## Inputs

Percent fields end in `_pct` and use a 0 to 100 scale: 3 means 3%. Money is a plain number in one currency, with no currency sign. An empty field and a zero are different things: leave a field out if you do not know the value.

| Field | Type | Required | What it is |
|---|---|---|---|
| `currency` | string | no, default USD | ISO 4217 code for every money field, for example USD. All money values use one currency; nothing is converted. |
| `order_value` | number | yes | Average order value before sales tax. Money in major units, without a currency sign. |
| `product_cost` | number | yes | Product cost per order. Money in major units, without a currency sign. |
| `fulfilment` | number | no, default 0 | Shipping and packaging the store pays per order. Money in major units, without a currency sign. |
| `payment_pct` | number | no, default 0 | Percentage part of the payment fee, for example 2.9. Percent on a 0 to 100 scale: 3 means 3%. |
| `fixed_payment_fee` | number | no, default 0 | Fixed part of the payment fee per order, for example 0.30. Money in major units, without a currency sign. |
| `refund_pct` | number | no, default 0 | Refunds as a share of order value. Do not also subtract actual refunds elsewhere. Percent on a 0 to 100 scale: 3 means 3%. |
| `other_cost` | number | no, default 0 | Other cost per order. Money in major units, without a currency sign. |
| `ad_cost_per_order` | number | no, default 0 | Ad spend divided by all orders (a blended figure). Money in major units, without a currency sign. |
| `orders_per_month` | integer | yes | Orders per month. Whole number. |
| `fixed_monthly` | number | no, default 0 | Fixed monthly costs such as the Shopify plan, apps and salaries. Money in major units, without a currency sign. |

`inputSchema()` returns the same table as JSON Schema.

## Results

| Metric | Unit |
|---|---|
| `payment_fee` | currency per order |
| `refund_cost` | currency per order |
| `gross_profit` | currency per order |
| `gross_margin_pct` | percent of order value |
| `markup_pct` | percent of product cost |
| `contribution` | currency per order, before ads |
| `profit_per_order` | currency per order, after ads |
| `margin_after_ads_pct` | percent of order value |
| `monthly_profit` | currency per month |
| `break_even_ad_cost` | currency per order |
| `break_even_roas` | ratio |
| `actual_roas` | ratio, blended over all orders |
| `orders_to_cover_fixed` | orders per month |

A metric that cannot be calculated is `null` and comes with a warning code.

## Formulas

Percent inputs are already divided by 100 in the formulas below.

```
payment_fee  = order_value × payment + fixed_payment_fee
refund_cost  = order_value × refund
gross_profit = order_value − product_cost
gross_margin_pct = 100 × gross_profit / order_value
markup_pct       = 100 × gross_profit / product_cost          (null when product_cost = 0)
contribution     = order_value − product_cost − fulfilment − payment_fee − refund_cost − other_cost
profit_per_order = contribution − ad_cost_per_order
margin_after_ads_pct = 100 × profit_per_order / order_value
monthly_profit   = profit_per_order × orders_per_month − fixed_monthly
break_even_ad_cost = contribution                              (null when contribution ≤ 0)
break_even_roas    = order_value / contribution                (null when contribution ≤ 0)
actual_roas        = order_value / ad_cost_per_order           (null when ad cost is 0, warning ZERO_AD_SPEND)
orders_to_cover_fixed = ceil(fixed_monthly / profit_per_order) (0 when there are no fixed costs;
                                                                null with NO_FIXED_COST_COVER when profit per order ≤ 0)
```

Nothing is rounded. Round for display in your own interface.

## Limits

Ad cost per order and ROAS are blended over all orders of the store. Refunds are a share of order value and assume the product cost is not recovered. Sales tax is excluded. The calculator reads no store data.

This is arithmetic on the numbers you provide. It is not financial, tax or legal advice and it does not promise business results.

## Versioning

`formula_version` in every result is `1.0.0`. It changes whenever the same input would give a different result.

## Author

Stanislav Pirogov, performance marketing specialist. https://staspirogov.pro/about/

## License

MIT. See [LICENSE](LICENSE).
