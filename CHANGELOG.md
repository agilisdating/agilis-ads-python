# Changelog

All notable changes to this package are listed here. It follows [Semantic Versioning](https://semver.org/).

## 0.3.0 (2 December 2026)

### Added

- `balance.add_test_funds()`: add test funds to your Test balance (`POST /balance/test-funds`). Test keys only; nothing is charged. A Live key gets `agilis_ads.PermissionError` (HTTP 403, `E1`). New type `BalanceTestFundsResult`.

## 0.2.0 (29 November 2026)

### Added

- `offers.get(offer_id)`: reads one Offer by its id (`GET /offers/{offer_id}`), with the same fields as an item of `offers.list`. An Offer of another account or the other mode raises `NotFoundError`.
- Offer analytics: `time_zone`, `by_day` (views and clicks for each day) and `demographics` (views and clicks by age group and gender, with small groups hidden: a hidden group's `count` is `None`). New types `OfferAnalyticsDay`, `OfferDemographics`, `AudienceSplit`, `AudienceGroup`, `AudienceGenderTotal`, `AgeGroup` and `AudienceGender`.

### Changed

- README: the same sections as the other Agilis SDKs, with links to the developer hub, the SDKs and the MCP server, and the Live-mode payment wording (paid from the balance of the person who owns the API key).
- Package homepage: the SDKs page of the developer hub.

## 0.1.0 (22 November 2026)

- `events.preview` takes every field of `events.publish` (all optional), so a preview can be checked exactly as the publish would be.
- First release: the `Agilis` client with every operation of the Agilis Advertising REST API (categories, interests, Offers, Events, webhook endpoints and webhook events).
- Typed parameters and responses (`agilis_ads.types`).
- Automatic `Idempotency-Key` on Offer creation and Event publishing, kept across retries.
- Retries with `Retry-After` and exponential backoff.
- Cursor pagination helpers (`iter_all`).
- Webhook signature verification (`construct_event`).
- `events.edit` is always sent as a multipart `POST` with `X-HTTP-Method-Override: PATCH`.
