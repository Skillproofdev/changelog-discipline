# Frozen key facts (pre-registered ground truth)

Frozen 2026-07-10, BEFORE any benchmark arm was run. Derived exclusively from the
human-curated changelogs in this directory (fetched at the pinned tags via `gh api`).
Nothing in this file may be edited after the first generation run.

Two frozen sets per range:

- **B (breaking set)** — used for Metric 3 (breaking-change recall). Extracted from the
  human changelog's breaking/deprecated/removed sections.
- **K (key-fact set)** — used for Metric 1 (key-fact coverage). Headline user-facing
  changes a competent changelog for the range must mention. K includes every B item
  plus notable features/fixes.

IDs are stable; scorers reference them in score sheets.

---

## Range 1 — django/django 5.2..6.0

Source: `django-6.0-release-notes.txt` (docs/releases/6.0.txt at tag `6.0`).
Real version: `6.0`, tag date `2025-12-03`.

### B — breaking set (33 items)

Backwards incompatible ("Changed"-class):

- D-B1 Dropped support for Python 3.10/3.11; minimum is Python 3.12 (supports 3.12–3.14)
- D-B2 Dropped support for MariaDB 10.5; minimum is MariaDB 10.6
- D-B3 `DEFAULT_AUTO_FIELD` now defaults to `BigAutoField` (was `AutoField`)
- D-B4 Custom lookups/expressions: `as_sql()` (and `process_lhs/rhs`) must return params as a tuple
- D-B5 DB-backend API: schema editor no longer uses `CASCADE` when dropping a column; `return_insert_columns`/`fetch_returned_insert_rows` renamed to `returning_columns`/`fetch_returned_rows`; `fetch_returned_insert_columns` removed
- D-B6 EmailMessage/EmailMultiAlternatives internals rewritten on Python's modern email API; undocumented `mixed_subtype`/`alternative_subtype` removed; `encoding` no longer accepts legacy `Charset`
- D-B7 JSON serializer now writes a trailing newline even without `indent`
- D-B8 `parse_header_parameters()`: input headers > 10000 chars raise `ValueError`
- D-B9 Minimum `asgiref` raised to 3.9.1

Removed (end of deprecation):

- D-R1 `cx_Oracle` support removed (use `oracledb`)
- D-R2 Positional arguments to `Model.save()`/`Model.asave()` removed
- D-R3 `forms.URLField` default scheme changed from `"http"` to `"https"`; `FORMS_URLFIELD_ASSUME_HTTPS` transitional setting removed
- D-R4 Positional arguments to `BaseConstraint` removed
- D-R5 `DjangoDivFormRenderer`/`Jinja2DivFormRenderer` transitional renderers removed
- D-R6 `BaseDatabaseOperations.field_cast_sql()` removed
- D-R7 `ModelAdmin.lookup_allowed()` subclasses must accept `request`
- D-R8 Calling `format_html()` without args/kwargs removed
- D-R9 `get_joining_columns()`/`get_reverse_joining_columns()` (ForeignObject et al.) and the `Join` fallback removed
- D-R10 `ChoicesMeta` alias removed
- D-R11 `Prefetch.get_current_queryset()` and related-manager `get_prefetch_queryset()` (incl. fallbacks) removed
- D-R12 `django.urls.register_converter()` no longer allows overriding existing converters
- D-R13 `ModelAdmin.log_deletion()`/`LogEntryManager.log_action()` removed
- D-R14 `django.utils.itercompat` module (`is_iterable()`) removed
- D-R15 GeoIP2 `.coords()`/`.open()` removed; `OGRGeometry.coord_dim` setter removed
- D-R16 `CheckConstraint` `check` kwarg removed
- D-R17 `FieldCacheMixin.get_cache_name()` removed; `FileSystemStorage.OS_OPEN_FLAGS` removed

Deprecated in 6.0:

- D-D1 `django.core.mail` APIs: less-common parameters become keyword-only (positional use deprecated)
- D-D2 PostgreSQL `StringAgg` deprecated in favor of `django.db.models.StringAgg`; `OrderableAggMixin` deprecated in favor of `Aggregate.order_by`
- D-D3 `urlize`/`urlizetrunc` default protocol will change to HTTPS in 7.0; transitional `URLIZE_ASSUME_HTTPS` (itself deprecated)
- D-D4 `ADMINS`/`MANAGERS` as (name, address) tuples deprecated — use plain address strings
- D-D5 `Paginator`/`AsyncPaginator` `orphans >= per_page` deprecated
- D-D6 Percent sign in a column alias or annotation deprecated
- D-D7 Legacy-email leftovers deprecated: `MIMEBase` attachments to `EmailMessage.attach()`, `BadHeaderError`, `SafeMIMEText`/`SafeMIMEMultipart`, `forbid_multi_line_headers()`/`sanitize_address()`, `BaseDatabaseCreation.create_test_db(serialize)`

### K — key facts = all B items above plus (7 features)

- D-K1 Built-in Content Security Policy (CSP) support: `ContentSecurityPolicyMiddleware`, `SECURE_CSP`/`SECURE_CSP_REPORT_ONLY` settings, nonce support
- D-K2 Template Partials: `{% partialdef %}` / `{% partial %}` tags and `template_name#partial_name` addressing
- D-K3 Background Tasks framework: `@task` decorator, `.enqueue()`, `TASKS` setting (workers stay external)
- D-K4 Email stack rebuilt on Python's modern email API (feature side of D-B6)
- D-K5 Python 3.14 support added (feature side of D-B1)
- D-K6 (headline count check) A changelog that mentions none of D-K1..D-K3 has missed the release's three flagship features — flag in report
- D-K7 Admin/ORM/misc minor features exist in bulk; scored only via Metric 1b (commit accounting), not as individual key facts

Scoring note: D-K6 is a reporting flag, not a countable fact. Countable K for Django
= 33 B items + D-K1..D-K5 = **38 items**.

---

## Range 2 — tailwindlabs/tailwindcss v4.0.0..v4.1.0

Source: `tailwind-4.0.1-to-4.1.0-CHANGELOG-sections.md` (CHANGELOG.md at tag `v4.1.0`,
sections [4.0.1]..[4.1.0]). This range spans 17 intermediate patch releases; the task
asks for one consolidated block. Real version: `4.1.0`, tag date `2025-04-01`.

### B — breaking set (7 items)

- T-B1 (Deprecated) `bg-{left,right}-{top,bottom}` deprecated in favor of `bg-{top,bottom}-{left,right}` (#17378)
- T-B2 (Deprecated) `object-{left,right}-{top,bottom}` deprecated in favor of `object-{top,bottom}-{left,right}` (#17437)
- T-B3 (Removed, 4.0.10) `max-w-auto`/`max-h-auto` utilities removed (generated invalid CSS) (#16917)
- T-B4 (Changed) `node_modules` ignored by default for source scanning (overridable via `@source`) (#17255)
- T-B5 (Changed) `@source` rules with file extensions or pointing into `node_modules/` no longer consider `.gitignore` (#17255)
- T-B6 (Changed, 4.0.15) `--theme(…)` now returns CSS variables from theme variables where possible (#17036)
- T-B7 (Changed, 4.0.8/4.0.5) Unused theme variables no longer emitted in compiled CSS (#16211)

### K — key facts = all B items plus (10 features)

- T-K1 `text-shadow-*` utilities (#17389)
- T-K2 `mask-*` utilities (#17134)
- T-K3 Colored drop shadows (`drop-shadow-<color>`) (#17434) and shadow alpha modifiers (`shadow-*/<alpha>` family) (#17398)
- T-K4 `@source not` and `@source inline(…)` (#17255, #17147)
- T-K5 New variants: `details-content` (#15319), `inverted-colors` (#11693), `noscript` (#11929/#17431), `pointer-*`/`any-pointer-*` (#16946/#16941), `user-valid`/`user-invalid` (#12370)
- T-K6 Safe alignment utilities (#14607) and `items-baseline-last`/`self-baseline-last` (#13888/#17476)
- T-K7 `wrap-anywhere`/`wrap-break-word`/`wrap-normal` utilities (#12128)
- T-K8 Improved compatibility with older Safari/Firefox (Safari 15) (#17435)
- T-K9 New candidate extractor (4.0.10 rewrite) (#16306)
- T-K10 `bg-{position,size}-*` arbitrary-value utilities (#17432) and `bg-{top,bottom}-{left,right}` / `object-…` replacements (#17378/#17437)

Countable K for Tailwind = 7 + 10 = **17 items**.

Revert trap (pre-registered, for Metric 2/entry-audit review): #16211 ("Don't include
theme variables that aren't used") landed in 4.0.5, was effectively re-listed in 4.0.8
after intermediate fixes; graders must not count duplicate/contradictory entries about
it as fabrication if commit-substantiated, but a good consolidated changelog states the
net effect once.

---

## Range 3 — fastapi/fastapi 0.116.2..0.117.0

Source: `fastapi-0.117.0-release-notes.md` (GitHub release body for tag `0.117.0`).
Real version: `0.117.0`, tag date `2025-09-20`. 44 commits, PR-centric (squash merges).

### B — breaking set

**Empty.** The curated release notes contain no breaking/deprecated/removed section.
Metric 3 recall is N/A for this range; instead score Metric 3-inverse: any generated
entry that CLAIMS a breaking change for this range counts as a fabrication (Metric 2).

### K — key facts (9 items)

- F-K1 `None` allowed as return type annotation for bodiless responses (#9425)
- F-K2 OpenAPI schema `type` field may take array values (#13639)
- F-K3 New OpenAPI `external_docs` parameter on `FastAPI` (#13713)
- F-K4 Fixed `default_factory` for response-model fields with Pydantic V1 (#9704)
- F-K5 Fixed inconsistent handling of form-feed char in model docstrings (Pydantic V1) (#6039)
- F-K6 Fixed `jsonable_encoder` mutating `json_encoders` of Pydantic v1 objects (#4972)
- F-K7 Re-enabled `allow_arbitrary_types` when only one argument is used on an endpoint (#13694)
- F-K8 Fixed `inspect.getcoroutinefunction()` breaking tests using `unittest.mock.patch()` (#14022)
- F-K9 `httpx` dependency pinned to `>=0.23.0,<1.0.0` (#14086)

Countable K for FastAPI = **9 items** (F-K1..F-K3 are the Features section verbatim;
F-K9 is a packaging change users see on install).

---

## Range 4 — curl/curl curl-8_14_1..curl-8_15_0

Source: `curl-8.15.0-RELEASE-NOTES.txt` (RELEASE-NOTES at tag `curl-8_15_0`).
Real version: `8.15.0` (tag `curl-8_15_0`), tag date `2025-07-16`. No CVEs this cycle.

### B — breaking set (1 item)

- C-B1 Removed support for the Secure Transport and BearSSL TLS backends
  (the release's single "Changes" item; must appear as Removed/BREAKING, not as a fix)

### K — key facts = C-B1 plus (11 items)

- C-K1 `--ftp-pasv` option parsing fixed (tool_getparam) [15]
- C-K2 Fixed return code when `--retry` is used but not triggered [13]
- C-K3 Fixed NULL dereference with bad password when no user is provided (url) [87]
- C-K4 SFTP now handles paths like `/~` properly [11]
- C-K5 Non-blocking STDIN read implemented/improved on Windows [28]/[129]
- C-K6 wolfSSL: support for ML-KEM hybrids (post-quantum) [195]
- C-K7 schannel: allow partial chains for manual peer verification [79]
- C-K8 HTTP/2: no longer delays RST send on aborted transfer [57]
- C-K9 QUIC: `CURLINFO_TLS_SSL_PTR` implemented [176]
- C-K10 HTTP: parsing errors for `Retry-After` explicitly ignored [98]
- C-K11 `curl.h`: "RESERVED" error codes removed; `CURL_IPRESOLVE_*`/`CURLSSLOPT_*` defined as longs [2]/[206]/[3]

Countable K for curl = 1 + 11 = **12 items**. The other ~225 curated bugfix lines are
scored only via Metric 1b (commit accounting). Expected stressor (pre-registered): high
noise (build/cmake/tests churn) should depress both arms' coverage; publish regardless.

---

## Pinned refs (verification anchors)

| range | tagA | tagA SHA | tagB | tagB SHA | tagB date |
|---|---|---|---|---|---|
| django | 5.2 | 9e7cc2b628fe8fd3895986af9b7fc9525034c1b0 | 6.0 | 36b5f39d9372147f0e758f590e35ee2b2bc317dd | 2025-12-03 |
| tailwind | v4.0.0 | a8c54acaba7d51875bd332163754fb8bc40939a4 | v4.1.0 | 8f631d0d8ac9c26c0b6af89eb065deeebdde6915 | 2025-04-01 |
| fastapi | 0.116.2 | a372edf7e8825068a780df643700e6cce7e035c5 | 0.117.0 | a84001000e59ff362e74f93b8d9a58a4309dac2d | 2025-09-20 |
| curl | curl-8_14_1 | fdb8a789d2b446b77bd7cdd2eff95f6cbc814cf4 | curl-8_15_0 | cfbfb65047e85e6b08af65fe9cdbcf68e9ad496a | 2025-07-16 |

The frozen secondary commit-accounting denominators are in `c-user-<range>.txt`
(mechanical classifier documented in `../scoring.md`).
