# Pricing, tokens and billing

Customer-facing plans are on the [pricing page](https://www.greedymotion.com/pricing). Cost worksheets and margin analysis are kept outside this repository.

- The numbers the product uses are in [`packages/contracts/src/pricing.ts`](../packages/contracts/src/pricing.ts).
- [`backend/test/pricing-lock.mjs`](../backend/test/pricing-lock.mjs) checks them against expected values.
- Token spending and refunds are recorded in a ledger; see [`backend/src/tokens/`](../backend/src/tokens/).
