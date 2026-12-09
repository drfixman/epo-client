# Changelog

All notable changes to this crate are documented here. Format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versioning follows
[Semantic Versioning](https://semver.org/).

## [0.0.5] - 2026-12-09

- `fetch_cpc_titles` and `parse_cpc_titles`: a group's title names the
  groups above it, from its main group down, joined with " > "
  ("Carbon; Compounds thereof > Nano-sized carbon materials > Carbon
  nanotubes > After-treatment" for C01B32/168), so groups that share a
  last level ("After-treatment") no longer read the same. Section, class
  and subclass titles stay out. A title that continues its parent's title
  still reads as one level.
- A title part that ends in ";" before a comment the title leaves out
  (C01B "NON-METALLIC ELEMENTS; COMPOUNDS THEREOF;") no longer ends in
  ";".

## [0.0.4] - 2026-11-04

- `fetch_image_inquiry`: list a publication's image instances (full
  document, drawings, first-page clipping, …) with their page counts,
  formats, links and sections, so you can find the first drawing page.
  `parse_image_inquiry` reads the same XML answer.
- `fetch_image_page`: fetch one page of an image instance as raw bytes in
  a format the inquiry lists (PDF or TIFF; first-page clippings also PNG
  or JPEG), with the content type EPO sent. Only links the
  inquiry returns, formats OPS offers and pages in range are sent; bodies
  are capped at `MAX_IMAGE_BYTES` (16 MiB).
- `ThrottlingState::images_remaining` reads the `images` quota.
- Every call that takes a publication number refuses one that is not
  letters and digits (`EpoError::InvalidRequest`) before any request is
  sent, so a caller's input can never change the path or the query.
- `EpoClient` is `Clone`: clones share the token, the pacers and the
  in-flight cap.
- A transport failure on the token request is `EpoError::Network`, as on
  every other request; `Auth` now means rejected credentials only.
- `validate_cql` reports positions as char offsets for non-ASCII queries
  too; before, a term like `Wärme` before a quote shifted the quote check.

## [0.0.3] - 2026-10-18

- `fetch_cpc_titles`: CPC scheme titles for a list of codes, one
  `GET /classification/cpc/{symbol}?ancestors` per code (XML answer), with
  `parse_cpc_titles` and `normalize_cpc_symbol`. A title that continues
  its parent's title ("by heat storage or buffering, …") gets the
  parent's title in front.

## [0.0.2] - 2026-05-18

- `ClientConfig::max_concurrent` caps in-flight requests across every
  endpoint (default 8, `0` counts as 1). The per-endpoint pacers still
  apply to each request.

## [0.0.1] - 2026-05-03

Initial public release.

- Async client for EPO OPS v3.2: `fetch_biblio`, `fetch_family`,
  `fetch_citations`, `fetch_citing`, `fetch_search`, `fetch_description`,
  `fetch_claims`, plus `fetch_biblio_with_citations` and
  `enrich_family_titles` helpers.
- OAuth2 client-credentials with token caching + automatic refresh.
- Tolerant JSON parsing for EPO's nested + single-or-array shapes,
  multilingual fields, and structured CPC blocks.
- `ClientConfig` with per-endpoint pacing matching EPO's documented
  per-minute ceilings, plus exponential backoff on 403/429.
- `ThrottlingState` snapshot exposed via `EpoClient::throttling_state()`,
  parsed from EPO's `x-throttling-control` + quota headers.
- `validate_cql` syntax validator: balanced parens/quotes, known field
  codes, comparators, `within` ranges, `NEAR/n` proximity.
- Typed `EpoError`: `Auth` / `NotFound` / `RateLimit` / `Api(status, body)` /
  `Network`.

[0.0.5]: https://github.com/drfixman/epo-client/releases/tag/v0.0.5
[0.0.4]: https://github.com/drfixman/epo-client/releases/tag/v0.0.4
[0.0.3]: https://github.com/drfixman/epo-client/releases/tag/v0.0.3
[0.0.2]: https://github.com/drfixman/epo-client/releases/tag/v0.0.2
[0.0.1]: https://github.com/drfixman/epo-client/releases/tag/v0.0.1
