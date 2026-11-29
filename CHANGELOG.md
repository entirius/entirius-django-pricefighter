# Changelog

## 1.1.2 — 2026-11-29

### Changed

- The OpenAPI examples of channel identifiers read `example-store`, a neutral name.

## 1.1.1 — 2026-11-29

- The default decision view (`competitor_only=true`) listed a product on every market where it has a
  price as soon as a competitor was observed anywhere, so a product watched only in one country showed
  "hold, no competitor" on the markets of every other country (and every other channel). A market
  without a competitor observation of its own (a source of the market's country, or a global one)
  now drops that hold row, in the all-channels view and in a per-channel view alike; a
  `revert_baseline` row stays, and a market with its own observations keeps every row (stale,
  untrusted, out of stock, currency mismatch). `competitor_only=false`, the detail view and explicit
  `skus` still return the full rows.

- `pricefighter.prune_decisions` with `PRICEFIGHTER_DECISION_RETENTION_DAYS = 0` deleted every
  `PriceDecision` (the cutoff became "now"); a retention of 0 or less now switches pruning off and the
  task deletes nothing, as pricemanager's price-history cleanup does.

## 1.1.0 — 2026-10-12

- Access: the module declares its own access areas on its AppConfig and its admin views (copied from the
  entirius-django-access defaults; behaviour unchanged).

## 1.0.0 — 2026-08-09

- Initial public release: channel registry and per-channel product representations
  synced from PIM, pricing-rule strategy resolution, quote configuration, the
  decision-view engine (gap + recommendation + suggested price from competitor
  observations), and the apply flow writing through pricemanager with a
  `PriceDecision` audit log.
- Migrations squashed into a single initial migration for the Entirius epoch.
