# Changelog

## tesouror (development version)

## tesouror 0.3.2

CRAN release: 2026-10-29

### New `tidy_rreo()` topics: `"balanco"` (Anexo 01) and `"resultado"` (Anexo 06)

- The layout table gained a `cod_conta_match` column: a rule can now
  match on SICONFI’s stable semantic account code instead of the
  free-text label. This is what makes the two new topics possible — in
  Anexo 01 the labels `TOTAL` and `SUBTOTAL COM REFINANCIAMENTO` appear
  on both sides of the statement (and `RECEITAS CORRENTES` labels both
  the main and the intra-budget rows), and in Anexo 06 the 2023+
  state/municipal labels `RESULTADO PRIMÁRIO (COM RPPS)` and
  `(SEM RPPS)` collapse to the same cleaned text, while their
  `cod_conta` values stay distinct and stable.
- `"balanco"`: revenue and expenditure subtotals (excluding
  refinancing), current/capital categories, superávit and déficit,
  2015+, every sphere — continuous across the 2020 relabeling of the
  appendix.
- `"resultado"`: primary and nominal results across the three label eras
  of Anexo 06 (2015-2017, 2018-2022, 2023+), including the 2023+ com/sem
  RPPS split for states and municipalities. The nominal series starts in
  2018 (before that it lived in the old Anexo 05 as a derived debt
  variation).
- Topics that match on `cod_conta` require the input to carry that
  column (the raw SICONFI output always does);
  [`tidy_rreo()`](https://strategicprojects.github.io/tesouror/reference/tidy_rreo.md)
  aborts with a clear message otherwise.

### New `tidy_rreo()` topic: `"rcl"` (Anexo 03)

- [`tidy_rreo()`](https://strategicprojects.github.io/tesouror/reference/tidy_rreo.md)
  and
  [`rreo_layout()`](https://strategicprojects.github.io/tesouror/reference/rreo_layout.md)
  now cover the Receita Corrente Líquida (RREO Anexo 03) for every
  sphere: regime `"total"` (2015+) plus `"ajustada_endividamento"` and
  `"ajustada_pessoal"` (states and municipalities, 2020+). The match key
  absorbs the Roman-numeral drift the adjusted accounts suffered in
  2024.
- When the input has an `anexo` column,
  [`tidy_rreo()`](https://strategicprojects.github.io/tesouror/reference/tidy_rreo.md)
  now only matches rows from the appendix each layout rule refers to.
  This prevents double counting with `RREO-Anexo 14`, which repeats the
  Anexo 03 RCL accounts under the same labels. Inputs without an `anexo`
  column behave as before.

### Other changes

- Author metadata: added Júlia Nascimento Barreto as author, ORCID
  identifiers for the authors, and accents in the maintainer’s name.

## tesouror 0.3.1

CRAN release: 2026-09-12

### Transferencias: municipal endpoints follow the new server contract

The Transferencias Constitucionais API changed on the server side:
parameter names became case-sensitive (lower case) and the municipal
endpoints became paginated (`page`/`pageSize`, 10 rows per page by
default). With the old upper-case names the server ignored every filter
and timed out (HTTP 504), which looked like an outage.

- [`get_tc_por_municipio()`](https://strategicprojects.github.io/tesouror/reference/get_tc_por_municipio.md)
  /
  [`get_tc_by_municipality()`](https://strategicprojects.github.io/tesouror/reference/get_tc_por_municipio.md)
  and the `_detalhe` / `_detail` variants now send `p_estado`,
  `p_municipio` (singular), `p_ano`, `p_mes`, `p_transferencia` and
  `p_sn_detalhar`, and fetch every page (new arguments
  `page_size = 1000` and `max_rows = Inf`). A page failing after the
  first returns the rows fetched so far with
  `attr(x, "partial") = TRUE`.
- [`get_tc_por_municipio_detalhe()`](https://strategicprojects.github.io/tesouror/reference/get_tc_por_municipio_detalhe.md)
  /
  [`get_tc_by_municipality_detail()`](https://strategicprojects.github.io/tesouror/reference/get_tc_por_municipio_detalhe.md)
  keep the original contract, which that endpoint still uses: upper-case
  names, `P_MUNICIPIOS`, no pagination. It now also documents the
  ten-day installment columns it returns.

## tesouror 0.3.0

CRAN release: 2026-08-19

### Clearer SICONFI function names

The SICONFI report getters were renamed so their scope is explicit:

- The single-entity getters gained the `_ufs` suffix:
  [`get_rreo()`](https://strategicprojects.github.io/tesouror/reference/tesouror-deprecated.md)
  →
  [`get_rreo_ufs()`](https://strategicprojects.github.io/tesouror/reference/get_rreo_ufs.md),
  [`get_dca()`](https://strategicprojects.github.io/tesouror/reference/tesouror-deprecated.md)
  →
  [`get_dca_ufs()`](https://strategicprojects.github.io/tesouror/reference/get_dca_ufs.md),
  [`get_rgf()`](https://strategicprojects.github.io/tesouror/reference/tesouror-deprecated.md)
  →
  [`get_rgf_ufs()`](https://strategicprojects.github.io/tesouror/reference/get_rgf_ufs.md)
  (and the English aliases
  [`get_budget_report_ufs()`](https://strategicprojects.github.io/tesouror/reference/get_rreo_ufs.md),
  [`get_annual_accounts_ufs()`](https://strategicprojects.github.io/tesouror/reference/get_dca_ufs.md),
  [`get_fiscal_report_ufs()`](https://strategicprojects.github.io/tesouror/reference/get_rgf_ufs.md)).
- The state-wide sweeps over all municipalities moved from `_for_state`
  to `_municipios` (PT) / `_municipalities` (EN):
  [`get_rreo_for_state()`](https://strategicprojects.github.io/tesouror/reference/tesouror-deprecated.md)
  →
  [`get_rreo_municipios()`](https://strategicprojects.github.io/tesouror/reference/get_rreo_municipios.md)
  /
  [`get_budget_report_municipalities()`](https://strategicprojects.github.io/tesouror/reference/get_rreo_municipios.md),
  and likewise for DCA and RGF.

The **old names still work** but are deprecated and emit a
[`.Deprecated()`](https://rdrr.io/r/base/Deprecated.html) warning; they
forward to the new names and will be kept for at least one release
cycle. See
[`?"tesouror-deprecated"`](https://strategicprojects.github.io/tesouror/reference/tesouror-deprecated.md).

### New SIOPE entity-type filter

- All `get_siope_*()` functions gained a `tipo` argument (`type` in the
  English aliases) that filters by entity type **on the server** via the
  `DS_TIPO` column. Pass `tipo = "estado"` (or `"uf"`) to fetch only the
  state-level row, or `tipo = "municipio"` for the municipalities,
  instead of downloading the whole UF + municipalities payload. Accepts
  PT/EN synonyms (accent- and case-insensitive) and combines with an
  existing `filter` via `and`.

## tesouror 0.2.3

CRAN release: 2026-06-09

- **`co_esfera` is now optional in
  [`get_rreo()`](https://strategicprojects.github.io/tesouror/reference/tesouror-deprecated.md)**
  (and the `sphere` argument of
  [`get_budget_report()`](https://strategicprojects.github.io/tesouror/reference/tesouror-deprecated.md)),
  defaulting to `NULL`. When `NULL` the sphere filter is omitted from
  the request. Some SICONFI entities — notably the Federal District
  constitutional fund (`id_ente = 1`) — only return data when
  `co_esfera` is *absent*; previously the argument was mandatory, making
  those records unreachable. Existing calls that pass `co_esfera` are
  unaffected.

## tesouror 0.2.2

CRAN release: 2026-05-06

CRAN auto-check fixes for the 0.2.1 submission:

- Replaced the U+2264 (≤) character in `R/rreo_tidy.R` (in
  [`tidy_rreo()`](https://strategicprojects.github.io/tesouror/reference/tidy_rreo.md)’s
  `@details`) with `"up to"`. The original character broke the LaTeX
  manual build on r-devel-windows and r-devel-linux-debian-gcc.
- Single-quoted technical acronyms (CUSTOS, DCA, FNDE, MEC, MSC, RGF,
  RREO, SADIPEM, SICONFI, SIOPE, SIORG, Tesouro, Nacional,
  Transferencias, Constitucionais) in DESCRIPTION’s Description field to
  suppress the spell-check NOTE.
- Removed the `https://www.condepefidem.pe.gov.br` link from
  `vignettes/transferencias_pernambuco.Rmd` (the agency’s site times out
  from CRAN’s checkers). The CONDEPE/FIDEM attribution stays as plain
  text.

## tesouror 0.2.1

### Robustness against upstream timeouts (CUSTOS)

- **`ords_fetch_all()` now returns partial results on mid-pagination
  failures.** When a page after the first fails (e.g., HTTP 504 after
  the retry budget is exhausted), the package no longer discards the
  rows it had already fetched. Instead it logs a warning and returns the
  partial tibble with `attr(result, "partial") = TRUE` and
  `attr(result, "last_page_error")` describing the failure. This matters
  most for CUSTOS, where the backend timeout caused users to lose
  hundreds of rows from a successful first page when page two stalled.

- **CUSTOS default `page_size` lowered to 500** (was 1000). The CUSTOS
  load balancer became more aggressive about cutting slow queries; 1000
  rows often times out on broad queries even with month and org filters.
  500 is a more robust starting point at the cost of a few extra
  round-trips.

- **More actionable HTTP 504 error message for CUSTOS** — explicitly
  suggests adding a `mes` filter and/or reducing `page_size`, and
  reminds the user that partial results are now available via
  attributes.

- README’s CUSTOS quick-start example now passes a `month` filter so
  copy-paste users do not hit the 504 ceiling.

## tesouror 0.2.0

### New features

- **Fault-tolerant batch fetchers for SICONFI**. New helpers
  [`get_rreo_for_state()`](https://strategicprojects.github.io/tesouror/reference/tesouror-deprecated.md),
  [`get_dca_for_state()`](https://strategicprojects.github.io/tesouror/reference/tesouror-deprecated.md),
  and
  [`get_rgf_for_state()`](https://strategicprojects.github.io/tesouror/reference/tesouror-deprecated.md)
  (plus English aliases
  [`get_budget_report_for_state()`](https://strategicprojects.github.io/tesouror/reference/tesouror-deprecated.md),
  [`get_annual_accounts_for_state()`](https://strategicprojects.github.io/tesouror/reference/tesouror-deprecated.md),
  [`get_fiscal_report_for_state()`](https://strategicprojects.github.io/tesouror/reference/tesouror-deprecated.md))
  fetch data for every municipality of a Brazilian state in a single
  call. They loop over the underlying SICONFI endpoint per municipality
  and tolerate per-entity failures: when an individual call cannot be
  recovered after the five-attempt retry budget, the failure is recorded
  and the loop continues. Failed calls are returned via
  `attr(result, "failed")` (a tibble with `iteration`, `id`, `error`).
  The `on_error` argument controls behaviour: `"warn"` (default),
  `"stop"`, or `"silent"`. This addresses the fault-tolerance and
  missing-municipality concerns reported in
  [rsiconfi#2](https://github.com/tchiluanda/rsiconfi/issues/2) and
  [rsiconfi#3](https://github.com/tchiluanda/rsiconfi/issues/3).

- **Distinct reporting for empty responses**. The SICONFI API replies
  HTTP 200 with zero rows when an entity has not homologated a given
  report (a common cause of “missing municipalities” complaints). The
  new batch fetchers expose these cases via `attr(result, "no_data")` (a
  tibble with `iteration`, `id`), separate from technical failures in
  `attr(result, "failed")`.

- **Layout-aware RREO tidy layer**. New functions
  [`rreo_layout()`](https://strategicprojects.github.io/tesouror/reference/rreo_layout.md),
  [`rreo_normalize_columns()`](https://strategicprojects.github.io/tesouror/reference/rreo_normalize_columns.md),
  and
  [`tidy_rreo()`](https://strategicprojects.github.io/tesouror/reference/tidy_rreo.md)
  reconcile SICONFI’s drifting column and account labels across fiscal
  years. The bundled `inst/extdata/rreo_layout.csv` knows that, for
  example, the federal RGPS appendix moved from `RREO-Anexo 04.3 - RGPS`
  (≤2022) to `RREO-Anexo 04.4 - RGPS` (2023+) and that account names
  with shifting Roman numerals (`"... (VII) = (III - VI)"`) are matched
  on a stable stem.
  [`rreo_normalize_columns()`](https://strategicprojects.github.io/tesouror/reference/rreo_normalize_columns.md)
  adds a `coluna_padrao` (year-stripped) and a `coluna_ano` (the year
  that appeared in the suffix, or `NA`), letting users distinguish a
  current-year column from a comparative previous-year column.
  `tidy_rreo(data, topic = "previdencia")` returns a year-stable
  indicator column ready for longitudinal analysis, collapsing the
  manual `paste0(... ifelse(year >= 2021, "", " / "), ...)` workarounds
  that were the workhorse for issue
  [rsiconfi#4](https://github.com/tchiluanda/rsiconfi/issues/4).
  Currently ships rules for federal previdência (RGPS, RPPS civis, FCDF,
  militares); contributions for additional topics are welcome. See the
  new vignette
  [`vignette("rreo-longitudinal")`](https://strategicprojects.github.io/tesouror/articles/rreo-longitudinal.md)
  for an end-to-end walkthrough.

- **New dependency**: `stringi (>= 1.7.0)` (for portable diacritic
  stripping; already a transitive dependency via `stringr`).

### Other

- Added a hard `Depends: R (>= 4.1.0)` to reflect the use of the native
  pipe (`|>`) inside the package.

- **UF abbreviation guard for Transferencias.**
  [`get_tc_municipios()`](https://strategicprojects.github.io/tesouror/reference/get_tc_municipios.md),
  [`get_tc_por_estados()`](https://strategicprojects.github.io/tesouror/reference/get_tc_por_estados.md),
  [`get_tc_por_estados_detalhe()`](https://strategicprojects.github.io/tesouror/reference/get_tc_por_estados_detalhe.md),
  [`get_tc_por_municipio()`](https://strategicprojects.github.io/tesouror/reference/get_tc_por_municipio.md),
  and
  [`get_tc_por_municipio_detalhe()`](https://strategicprojects.github.io/tesouror/reference/get_tc_por_municipio_detalhe.md)
  now abort with an actionable error if a two-letter Brazilian UF
  abbreviation (e.g., `"PE"`) is passed where a numeric Treasury state
  code is expected. Previously the upstream API returned HTTP 500 after
  a long retry budget; the new check fires before any network call and
  points the user to
  [`get_tc_estados()`](https://strategicprojects.github.io/tesouror/reference/get_tc_estados.md).

## tesouror 0.1.0

### New package

`tesouror` expands the former `siconfir` package into a unified
interface for all Brazilian National Treasury open data APIs.

#### APIs covered

- **SICONFI** — Fiscal reports (RREO, RGF, DCA, MSC) and entity data
  (all functions from the original `siconfir` package).
- **CUSTOS** — Federal government cost data (active/retired staff,
  pensioners, depreciation, transfers, other costs).
- **SADIPEM** — Public debt verification letters (PVL), credit
  operations, payment schedules, and debt capacity.
- **Transferências Constitucionais** — Constitutional transfers to
  states and municipalities (FPE, FPM, FUNDEB, etc.).
- **SIORG** — Federal organizational structure (organs, entities,
  departments). SIORG codes serve as dictionary values for the
  `organizacao_n1/n2/n3` parameters in the CUSTOS API.
- **SIOPE** — Education spending data from FNDE/MEC (general data,
  revenues, expenses, indicators, compensation). Uses the FNDE’s
  OData-style API.

#### Features

- Bilingual interface: every function has both Portuguese (API-native)
  and English-named versions with English parameter names.
- In-memory caching across all APIs
  ([`tesouror_clear_cache()`](https://strategicprojects.github.io/tesouror/reference/tesouror_clear_cache.md)).
- Automatic pagination for ORDS-style responses (SICONFI, CUSTOS,
  SADIPEM) and OData-style responses (SIOPE), with per-page progress
  reporting.
- `page_size` parameter to control rows per page (CUSTOS defaults to
  1000 instead of the server’s slow default of 250; SIOPE defaults to
  1000).
- `max_rows` parameter on all paginated functions to cap the number of
  rows returned. Automatically adjusts `limit`/`$top` to avoid fetching
  unnecessary data.
- Retry logic: 5 attempts with progressive backoff (3s, 6s, 9s, 12s,
  15s) on HTTP 500/502/503/504/429 and connection failures. HTTP 400/404
  are not retried and produce actionable error messages.
- `verbose` parameter on every function to print the full API URL for
  debugging or testing in a browser/curl. Can be set globally with
  `options(tesouror.verbose = TRUE)`.
- [`janitor::clean_names()`](https://sfirke.github.io/janitor/reference/clean_names.html)
  applied to all responses for consistent snake_case column names.
- CUSTOS: SIORG codes auto-padded (`244` → `"000244"`).
- SIOPE: OData `$filter`, `$orderby`, and `$select` support for
  server-side filtering, sorting, and column selection.
- Transferências: multi-value parameters accept R vectors (`c(1, 2, 3)`)
  in addition to colon-separated strings (`"1:2:3"`).
- Friendly error messages with retry logic for transient failures. HTTP
  400 errors parse server messages and suggest checking column names.
- NA validation in required parameters.
- Tidy tibble output with whitespace trimming.
