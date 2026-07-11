# Django 6.0 release notes (unofficial, derived from commit history)

Django 6.0 covers everything merged to `main` since the 5.2 branch point (2025-01-15) through the 6.0 final tag (2025-12-03), including the 5.2.x / 5.1.x / 4.2.x-backported security fixes that also landed on `main`. Below, changes are grouped by theme; large numbers of documentation typo fixes, admin CSS/accessibility polish commits, test-suite-only changes, and translation-catalog updates are summarized rather than itemized.

## Python and database support

- Dropped support for Python 3.10 and 3.11; Django 6.0 requires **Python 3.12+** (added compatibility work for Python 3.14 along the way). (#36005)
- Dropped support for **MariaDB 10.5**. (#36105)
- Dropped support for **cx_Oracle** (per the 5.x deprecation timeline; `python-oracledb` is now required), and added compatibility with `oracledb` 3.4.0.
- Confirmed/extended support for newer GIS library versions: **PostGIS 3.5**, **GDAL 3.11**, **GEOS 3.14**.
- Increased the default number of PBKDF2 password-hashing iterations.

## Backwards-incompatible changes (removed per the deprecation timeline)

The following APIs, deprecated in earlier Django versions, were removed in 6.0:

- Positional arguments to `BaseConstraint` subclasses.
- The transitional (pre-Django-4.0-compatible) form renderers.
- `DatabaseOperations.field_cast_sql()`.
- `request` is now a required argument to `ModelAdmin.lookup_allowed()`.
- Calling `format_html()` without arguments.
- `django.urls.register_converter()` silently overriding an already-registered converter.
- `get_joining_columns()` / `get_reverse_joining_columns()` on related fields.
- `ChoicesMeta`.
- `Prefetch.get_current_queryset()` and `get_prefetch_queryset()`.
- `ModelAdmin.log_deletion()` and `LogEntryManager.log_action()`.
- `django.utils.itercompat`.
- `django.contrib.gis.geoip2.GeoIP2.coords()` and `.open()`.
- Passing positional arguments to `Model.save()` / `Model.asave()`.
- `OGRGeometry.coord_dim` setter.
- `CheckConstraint.check` (superseded by `condition`).
- `FieldCacheMixin.get_cache_name()`.
- `FileSystemStorage.OS_OPEN_FLAGS`.
- `index_together` (Meta option) migration-writer support references.

Other backwards-incompatible behavior changes:

- **`URLField`'s default scheme is now `https`** (was `http`); the `FORMS_URLFIELD_ASSUME_HTTPS` transitional setting was removed since it's now always effectively on.
- **`DEFAULT_AUTO_FIELD` now defaults to `BigAutoField`** instead of `AutoField` for new projects/apps. (#36564)
- `ManyToManyField` is no longer considered a "concrete" field (`.concrete` is now `False`), affecting introspection/model-field APIs. (#35453)
- `django.utils.crypto.constant_time_compare()` was briefly deprecated in favor of `hmac.compare_digest()` and then **reverted** before release — it remains available and non-deprecated in 6.0. (#36546, reverted by #36572)

## New features

- **Content Security Policy (CSP) support** — new settings to configure CSP directives (enforce and report-only), a `django.middleware.csp.ContentSecurityPolicyMiddleware`, a context processor for CSP nonces in templates, and view decorators to override/disable the policy per view. (#15727, #36532)
- **Background Tasks framework** — a new `django.tasks` interface implementing DEP 14, including a task base API, `dummy` and `immediate` backends, signals, and system checks for configuring task backends. (#35859)
- **Template Partials** for the Django Template Language, allowing named, reusable fragments of a template to be rendered independently. (#36410)
- **Async `Paginator` interface** (`apaginate`/async page access). (#35945)
- Added `AnyValue` aggregate for SQLite, MySQL, Oracle, and PostgreSQL 16+. (#34262)
- Added `Lexeme` expression to `django.contrib.postgres.search`. (#28041)
- New GIS database functions: `GeometryType` (with the `__geom_type` lookup) and `Rotate`. (#28696, #35705)
- `{% querystring %}` template tag: now accepts positional arguments, always includes a leading `?`, and returns `?` alone when all parameters are removed.
- `{% for %}` loop now exposes a `forloop.length` variable in the template.
- `shell` management command: automatic imports of common utilities, with improved/deduplicated reporting output and a `--no-imports` flag.
- Native tuple-comparison lookups (`__in`/exact on tuples of expressions) enabled on SQLite 3.37+ and Oracle 23.4+, with fallback support on backends lacking native support; extended tuple/composite-pk lookup support across subqueries, `values()`/`values_list()`, `alias()`, `select_related()`, `select_for_update(of=...)`, `in_bulk()`, `first()`/`last()`, and `QuerySet.raw()`.
- Continued expansion of **composite primary key** (`CompositePrimaryKey`) support introduced in 5.2: migrations, `inspectdb`, admin, aggregation, and various QuerySet APIs now handle composite pks more completely.
- Forked test runner: added `forkserver` start-method support to the parallel test runner, plus improvements to how system checks and skip/expected-failure lists are respected in parallel workers.
- `CreateExtension` (PostgreSQL) and subclasses now support a `hints` argument.
- Migrations: `MigrationWriter` now supports `run_before` and marking operations as `atomic`; improved serialization of `functools.partial` objects and `ZoneInfo` instances; double-squashing of migrations is now allowed; applied/unapplied migration state is now recorded/checked recursively for replaced migrations.
- Admin: `ModelAdmin` password-change form is now customizable; `BaseUserCreationForm` supports non-required password fields; various new admin icons (Font Awesome 6.7.2); numerous accessibility improvements (search/filter controls, pagination, messages, object-tools, TabularInline, FilteredSelectMultiple).
- Added `@deprecate_posargs` decorator to standardize deprecating positional arguments.

## Deprecated features (to be removed in a future release)

- `orphans >= page_size` in `Paginator`.
- HTTP as the implicit default protocol in the `urlize` / `urlizetrunc` template filters (a scheme should now be explicit).
- `RemoteUserMiddleware` subclasses that don't implement `aprocess_request()`.
- `BaseDatabaseCreation.create_test_db(serialize=...)`.
- Most positional arguments across `django.core.mail` (which was also updated internally to use Python's modern `email` API).
- Use of `%` in column aliases (queryset annotation names).
- `contrib.postgres.aggregates.OrderableAggMixin` (superseded by generic `Aggregate.order_by` support, which was also added generically to all aggregates in 6.0). (#35444)

## Security fixes (CVEs)

- **CVE-2025-26699** — Potential denial-of-service in the `wordwrap` template filter.
- **CVE-2025-27556** — Potential denial-of-service in `url_has_allowed_host_and_scheme()` on Windows.
- **CVE-2025-32873** — Potential denial-of-service in `strip_tags()`.
- **CVE-2025-48432** — Log injection via unescaped request data in `log_response()` (used for `SuspiciousOperation` and other request logging).
- **CVE-2025-57833** — SQL injection in `FilteredRelation` via crafted column aliases.
- **CVE-2025-59681** — SQL injection in `QuerySet.annotate()`, `alias()`, `aggregate()`, and `extra()` on MySQL/MariaDB via column aliases.
- **CVE-2025-59682** — Potential partial directory traversal via `django.core.files.storage.Storage`/archive `.extract()` handling.
- **CVE-2025-64458** — Potential denial-of-service in `HttpResponseRedirect`/`HttpResponsePermanentRedirect` on Windows.
- **CVE-2025-64459** — SQL injection in `Q`/`QuerySet` via the `_connector` keyword argument.
- **CVE-2025-13372** — SQL injection in `FilteredRelation` via column aliases on PostgreSQL (follow-up to CVE-2025-57833).
- **CVE-2025-64460** — Quadratic-complexity inner-text accumulation in the XML serializer (potential DoS).

## Notable bug fixes

- ORM/queries: fixed numerous crashes and incorrect results around composite primary keys (constraint validation, prefetching, aggregation, `bulk_create()`/`bulk_update()`, `in_bulk()`, `union()`), `GenericForeignKey`/`GenericRelation` prefetching, `FilteredRelation` joins (including a `RecursionError` when stacking them), subqueries against tuple/composite lookups, `Aggregate.filter`/`order_by` using `OuterRef`, `Case`/`When` default-value casting in `ORDER BY`, and `Concat` output-field stability.
- `bulk_create()`: avoided unnecessary `DEFAULT` usage and unnecessary transactions, fixed `IntegrityError` with `order_with_respect_to`, restored the UNNEST bulk-insert strategy for PostgreSQL foreign keys (after adjusting it to opt out for sized arrays), and made it work correctly with DB-generated primary keys and nullable PostGIS geometry fields.
- Admin: fixed `list_display_links` link visibility when the field is whitespace-only, restored `pre_save`/`post_save` signal emission through `LogEntry.save()`, fixed several layout regressions (object-tools/header overlap, TabularInline delete button and width, changelist footer/pagination layout), and fixed a crash in the contenttypes `shortcut()` view for invalid `UUIDField` primary keys.
- Templates: fixed parsing of scientific notation and disallowed `+`/`-` in Django Template Language variable names, added the template name to `TemplateSyntaxError`, raised `TemplateSyntaxError` for relative template paths with an unknown origin, fixed `urlize` creating broken links from Markdown-style input and for multipart domain names, and preserved whitespace correctly in the `wordwrap` filter.
- Migrations: fixed a regression in descending `Index` local-field checks, made `MigrationAutodetector` remove generated fields before their base fields, fixed serialization crashes for models inheriting from `Generic[T]`, and reordered index/constraint removal ahead of field removal to avoid invalid SQL.
- HTTP/ASGI: fixed leading-whitespace handling in `Set-Cookie` headers, added support for multiple `Cookie` headers under HTTP/2 in `ASGIRequest`, made `ASGIHandler.read_body()` async-safe, and improved content-type negotiation (`HttpRequest.get_preferred_type()`, technical 500 error page).
- Email: fixed 8-bit `Content-Transfer-Encoding` attachment handling (`UnicodeEncodeError`), made attachments/alternatives picklable, and fixed inconsistent attachment handling.
- GeoDjango: fixed several MariaDB/PostGIS/Oracle-specific GIS function and lookup issues, refactored geometry widgets to remove inline JavaScript, and fixed geometry widget accessibility/HTML-id issues in the admin.
- Caching: `UpdateCacheMiddleware` no longer caches responses marked `Cache-Control: no-cache`/`no-store`.
- Misc: fixed `FileSystemStorage`/`file_move_safe()` truncating overwritten file content instead of fully overwriting it, fixed `startproject`/`startapp` failing to create a missing custom target directory, removed a JS `:has()`-selector polyfill workaround no longer needed, and prevented log injection in `runserver`'s NOT-FOUND handling.

## Notes on scope

A large fraction of the 759 commits in this range are not user-facing and are omitted above: standard release-management commits (stub release notes, version bumps for 5.2.x/5.1.x/4.2.x point releases and 6.0 alpha/beta/rc), documentation typo/grammar/formatting fixes, translation catalog updates, CI/GitHub Actions maintenance, and internal test-suite-only changes. A small number of in-flight changes were reverted before release and are not reflected as net changes (e.g., an admin sidebar-loading-flicker fix, an initial MariaDB 11.7 GIS-lookup patch later superseded by MariaDB 12.0.1+ support, and the `constant_time_compare()` deprecation noted above).
