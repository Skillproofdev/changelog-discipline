## [6.0] - 2025-12-03

### Removed
- **BREAKING**: Dropped support for Python 3.10 and 3.11; Python 3.12+ is now required (#36005)
- **BREAKING**: Dropped support for MariaDB 10.5 (#36105)
- **BREAKING**: Removed support for positional arguments in `BaseConstraint` per the
  deprecation timeline (#34355)
- **BREAKING**: Removed transitional form renderers per the deprecation timeline (#32339)
- **BREAKING**: Removed `DatabaseOperations.field_cast_sql()` per the deprecation timeline
  (#34547)
- **BREAKING**: `request` is now a required argument to `ModelAdmin.lookup_allowed()` per the
  deprecation timeline (#22569)
- **BREAKING**: Removed support for calling `format_html()` without arguments per the
  deprecation timeline (#34609)
- **BREAKING**: Removed support for `django.urls.register_converter()` overriding existing
  converters per the deprecation timeline (#35090)
- **BREAKING**: Changed the `URLField` default scheme to `https` and removed the
  `FORMS_URLFIELD_ASSUME_HTTPS` setting per the deprecation timeline (#34380)
- **BREAKING**: Removed `get_joining_columns()`/`get_reverse_joining_columns()` per the
  deprecation timeline (#16055)
- **BREAKING**: Removed support for cx_Oracle per the deprecation timeline (#33817)
- **BREAKING**: Removed `ChoicesMeta` per the deprecation timeline
- **BREAKING**: Removed `Prefetch.get_current_queryset()` and `get_prefetch_queryset()` per
  the deprecation timeline (#33651)
- **BREAKING**: Removed `ModelAdmin.log_deletion()` and `LogEntryManager.log_action()` per
  the deprecation timeline (#34462)
- **BREAKING**: Removed `django.utils.itercompat` per the deprecation timeline (#34983)
- **BREAKING**: Removed `django.contrib.gis.geoip2.GeoIP2.coords()` and `.open()` per the
  deprecation timeline
- **BREAKING**: Removed support for passing positional arguments to `Model.save()`/`asave()`
  per the deprecation timeline (#35060)
- **BREAKING**: Removed the `OGRGeometry.coord_dim` setter per the deprecation timeline
  (#35058)
- **BREAKING**: Removed `CheckConstraint.check` per the deprecation timeline (#35234)
- **BREAKING**: Removed `FieldCacheMixin.get_cache_name()` per the deprecation timeline
  (#35405)
- **BREAKING**: Removed `FileSystemStorage.OS_OPEN_FLAGS` per the deprecation timeline
  (#35326)

### Changed
- **BREAKING**: The `ADMINS` and `MANAGERS` settings are now lists of strings rather than
  lists of `(name, address)` tuples (the name was unused); the old tuple format is
  deprecated and setting-value validation now raises `ImproperlyConfigured` instead of
  `ValueError` (#36138)
- **BREAKING**: Renamed the `HIDE_PRODUCTION_WARNING` environment variable to
  `DJANGO_RUNSERVER_HIDE_WARNING` (#36266)
- **BREAKING**: `DEFAULT_AUTO_FIELD` now defaults to `BigAutoField` instead of `AutoField`
  for new projects/apps (#36564)
- **BREAKING**: The `{% querystring %}` template tag now always includes a leading `?` in
  its result, even when all parameters are removed (#36268/#36182)
- **BREAKING**: `GeneratedField.db_persist` is now a required keyword argument (#36262)
- **BREAKING**: Disallowed `+` and `-` characters in template variable names (#36465)
- Increased the default PBKDF2 password hasher iteration count for Django 6.0
- Renamed constraint `_check()` methods to `check()` (#35358)
- `{% templatetag %}`-adjacent: raised `TemplateSyntaxError` for a relative template path
  with an unknown origin, instead of failing less clearly (#36271)
- Raised `ValueError` when composite expressions are passed to `Case`/`When` (#36117)
- Raised `FieldError` when a `QuerySet.update()` targets a composite primary key field, or
  when the update value references composite fields incorrectly (#36120, #36122)
- Specialized the exception raised on forced-update failures (#33579)
- The center template filter now pads even/odd-length strings consistently, which may
  change its output for some inputs (#36519)
- Removed `CASCADE` from `RemoveField()` on PostgreSQL (#35487)
- Removed indexes and constraints before fields when generating migrations (#35595, #35962)
- Moved `Index` system checks from `Model` to `Index.check()`, which may affect custom
  `Index` subclasses (#36273)
- Raised an explicit exception when copying deferred model instances, instead of silently
  producing broken instances (#33312)
- `ManyToManyField.concrete` is now `False` (#35453)
- Deprecated HTTP as the assumed default protocol in `urlize`/`urlizetrunc` in favor of
  requiring an explicit scheme (#36000)
- Refactored geometry widgets to remove inline JavaScript, so they work under a strict
  Content-Security-Policy (#25706)
- Removed the JavaScript workaround for browsers lacking native `:has()` CSS support in the
  admin (#36354)
- Removed the "choose all"/"remove all" button icons in `FilteredSelectMultiple` (#35924)
- Removed the change/delete/view buttons for non-`Select` widgets in
  `RelatedFieldWidgetWrapper` (#34624)
- Reverted the admin navigation-sidebar loading-flicker prevention added in 5.2, which
  caused other issues (#36283)
- Simplified `django.core.mail` internals by moving to Python's modern `email` API
  (#35581)
- Refreshed model field values assigned expressions (e.g. `F()`/database defaults/generated
  fields) after `save()` (#27222)
- Silenced individual clashing-name warnings in `collectstatic`'s default verbosity, and
  individual deleted-file messages under `collectstatic --clear` (#26583, #36525)
- Increased the URL length limit enforced by `HttpResponseRedirectBase` (#36743)
- Migrated license metadata in `pyproject.toml` to PEP 639 format (#35961)
- Various accessibility improvements in the admin: renamed an admin action button, removed
  `role="button"` from object-tools links, improved color contrast for blockquote and
  message styles, improved keyboard navigation and search/filter/pagination accessibility,
  and underlined links in the main content area (#36255, #36528, #36230, #36437, #35507,
  #36511, #36366, #34917)

### Deprecated
- Deprecated `BaseDatabaseCreation.create_test_db(serialize)` (#35967)
- Deprecated `contrib.postgres.OrderableAggMixin` in favor of the new generic
  `Aggregate.order_by` support (#35444)
- Deprecated orphans being greater than or equal to `page_size` in `Paginator` (#35452)
- Deprecated `RemoteUserMiddleware` subclasses that don't define `aprocess_request()`
  (#36390)
- Deprecated most positional arguments in `django.core.mail` (#36163)
- Deprecated use of `"%"` in column aliases produced via `values()`/annotations (#36152)

### Added
- Added a Content Security Policy (CSP) framework, including a `ContentSecurityPolicy`
  middleware and per-view decorators to override or disable policies (#15727, #36532)
- Added a background Tasks framework interface (`django.tasks`) (#35859)
- Added support for Template Partials in the Django Template Language, along with
  `assertTemplateUsed`/`assertTemplateNotUsed` support for tracking partials (#36410,
  #36559, #36589)
- Added an async interface to `Paginator` (#35945)
- Continued composite-primary-key support: migration support for
  `ManyToManyField.through_fields` (#36061); native tuple comparison lookups on SQLite
  3.37+/Oracle 23.4+ (#36148); subquery support against tuple/composite-pk lookups (#36149,
  #36181, #36210); `QuerySet.raw()` support for `CompositePrimaryKey` (#36326); filtering
  composite pks using a tuple of expressions (#36522); and a new system check for
  multicolumn `ForeignObject` in `Meta.indexes`/`constraints`/`unique_together` (#36611)
- Added `Rotate` and `GeometryType` GIS database functions and a `__geom_type` lookup
  (#35705, #28696); added `AnyValue` support for SQLite, MySQL, Oracle, and PostgreSQL 16+
  (#34262); added a `Lexeme` expression to `contrib.postgres.search` (#28041); added
  `__coveredby`, `Collect`, `GeoHash`, and `IsValid` GIS lookup/function support on MariaDB
  12.0.1+ (#36471); added hints support to `CreateExtension` and subclasses (#36377)
- Added `forloop.length` within a template `for` loop (#36186)
- Added support for positional arguments in the `{% querystring %}` template tag (#35529)
- Added a template name to `TemplateSyntaxError` (#28050)
- Added `run_before` and `atomic` support to `MigrationWriter` (#36274); allowed double
  squashing of migrations (#24529); allowed migrating forward directly to squashed
  migrations (#36184); added serialization support for `ZoneInfo` instances in migrations
  (#36265)
- Added a system check for clashing managers and reverse related fields (#22977), and for
  `django.contrib.postgres` features used without the app installed (#32770)
- Allowed customizing the admin site password change form (#36121); supported
  `Widget.use_fieldset` in admin forms (#35892); added styles/icons for `INFO`/`DEBUG`
  admin messages (#36386)
- Added automatic imports of common utilities to the `shell` management command (#35680)
- Made email alternatives and attachments picklable (#36309)
- Accepted `str` or `bytes` for password and salt in password hashers (#36226)
- Added forkserver support to the parallel test runner (#36531), made it respect
  `django_test_skips`/`django_test_expected_failures` (#36596), and ran system checks in
  its workers (#36083)
- Added Haitian Creole (`ht`) as a supported language (#36609)

### Fixed
- Numerous crash and correctness fixes in composite-primary-key-related code: `bulk_update`
  batch sizing (#36118), `bulk_create` with DB-generated primary keys (#36260),
  `select_related()`/`prefetch_related`/`select_for_update` (#36373, #36432, #36301), the
  `in`/`raw`/`in_bulk` and other lookups (#36392, #36288, #36416, #36431, #36648),
  `refresh_from_db()` cache clearing (#36207), SQLite introspection and `inspectdb` output
  (#36358, #36357), constraint-validation crashes involving excluded fields, `ForeignKey`
  attnames, or `ForeignObject` conditions (#36222, #36433, #36580, #36730), migrations
  crashes for models inheriting from `Generic[T]` (#33174), Oracle-specific crashes
  (#36301, and via #36326), and system-check errors for proxy models with a composite pk
  (#36704)
- Fixed several ORM lookup/aggregation/expression crashes and correctness issues:
  `Aggregate.filter`/`order_by` using `OuterRef` (#36404, #36405), aggregating over a group
  mixing transforms and references (#36292), empty filtered aggregation over an annotated
  queryset (#36751), stabilized `Concat` identity with an explicit `output_field` (#36173),
  `for_save` propagation when resolving expressions (#36419, #36453), unresolved
  transform/lookup expression replacement (#36198, #34871), `TupleIn()` discarding tuples
  containing `None` (#36290), and `QuerySet.union()` returning `self` when called with no
  arguments (#36388)
- Fixed multiple prefetch/reverse-relation bugs: reverse `GenericRelation` prefetching
  (#36135), `RecursionError` when stacking `FilteredRelation` joins (#36109), non-sticky
  filtering of prefetched many-to-many (#35677), improper m2m `count()`/`exists()` for a
  non-pk `to_field` (#36197), `GenericForeignKey` prefetching pk-representation mismatches
  (#34819), and stale cached `ForeignObject` relations after `refresh_from_db()` (#36207)
- Optimized multi-column `ForwardManyToOne` prefetching (#36116) and `RoutePattern`
  matching for converter-less routes (#35518)
- Fixed several `bulk_create()`/`bulk_update()` issues: unnecessary `DEFAULT` usage
  (#36088), `IntegrityError` with `order_with_respect_to` (#36060), nullable geometry
  fields on PostGIS (#36289), and an unnecessary transaction (#36490)
- Admin fixes: link visibility when `list_display_links` is whitespace-only (#36114); delete
  button position in `TabularInline`s (#36069); object-tools/page-header overlap (#36055);
  consistent object quoting on the delete-confirmation page (#36178); duplicated-fields
  error hint (#36363); TabularInline title text size and width overflow (#36079, #36556);
  related-lookup popups not always closing (#31170, #36284); unique HTML IDs for geometry
  widget scripts (#36537); changelist footer layout with `list_editable`/`list_filter`
  (#36516); the password-reset button only shown with sufficient permissions (#35959);
  restored a missing `single_object` argument on `LogEntry.objects.log_actions()` and
  restored `pre_save`/`post_save` signal emission via `LogEntry.save()` (#36234, #36217);
  and invalid SVG size units in Safari (#36312)
- Fixed several template/mail/i18n bugs: parsing of scientific notation in the DTL
  (#35816); duplicated automatic imports and settings-not-configured errors in the `shell`
  command (#36252, #36224); `UnicodeEncodeError` attaching 8-bit-encoded files (#36119);
  inconsistent mail attachment handling (#36478); `MinimumLengthValidator` translation
  (#36314); locale-aware `intcomma` formatting of string numbers (#35852); time formats for
  `fr_CA` (#36543); `urlize` producing broken links for markdown-style input, and a
  regression handling multipart domain names (#35533, #36710); and preserved whitespace in
  the `wordwrap` filter following its earlier security fix (#36341)
- Fixed request/response handling bugs: `get_preferred_type()` now considers media-type
  parameters and quality (#36411, #36447); leading whitespace stripped from `Set-Cookie`
  header values (#36467); support for multiple `Cookie` headers over HTTP/2 in
  `ASGIRequest` (#36399); async-safe body reads in `ASGIHandler` (#36281); truncated
  overwritten content in `FileSystemStorage`/`file_move_safe()` (#36191, #36298); avoided
  truncating async streaming responses in `GZipMiddleware` (#36656); prevented
  `UpdateCacheMiddleware` from caching `no-cache`/`no-store` responses (#36560); merging of
  query strings in `RedirectView` (#36488); and consistent path ordering in
  `ManifestStaticFilesStorage` manifests, plus correct handling of multiple nested `url()`s
  (#35846, #36348)
- Fixed migration-related bugs: recursive recording/checking of applied/unapplied
  (including replaced) migrations (#36146, #36141); `MigrationAutodetector` removing
  generated fields before their base fields, and detecting references inside
  `GeneratedField.expression` (#36438); permissions renamed along with a renamed model
  (#27489); crash adding a `GeneratedField` with `db_comment` on MySQL (#35839); crash in
  `ManyToManyField.through_fields` checks with an invalid target model (#36239); avoided
  recreating constraints on fields renamed via `db_column` (#35305); and improved
  serialization of `functools.partial` objects (#36383)
- Escaped attributes in `Stylesheet.__str__()` to avoid unescaped output (#36733)
- Prevented log injection in `runserver`'s NOT FOUND handling (#36470)
- Fixed a `NameError` when inspecting functions with deferred annotations (#36696)

### Security
- Fixed CVE-2025-26699: mitigated a potential denial-of-service in the `wordwrap` template
  filter
- Fixed CVE-2025-27556: mitigated a potential denial-of-service in
  `url_has_allowed_host_and_scheme()` on Windows
- Fixed CVE-2025-32873: mitigated a potential denial-of-service in `strip_tags()`
- Fixed CVE-2025-48432: escaped formatting arguments in `log_response()` to prevent log
  injection in `SuspiciousOperation` and other response logging
- Fixed CVE-2025-57833: protected `FilteredRelation` against SQL injection in column
  aliases
- Fixed CVE-2025-59681: protected `QuerySet.annotate()`, `alias()`, `aggregate()`, and
  `extra()` against SQL injection in column aliases on MySQL/MariaDB
- Fixed CVE-2025-59682: fixed a potential partial directory-traversal via
  `archive.extract()`
- Fixed CVE-2025-64458: mitigated a potential denial-of-service in
  `HttpResponseRedirect`/`HttpResponsePermanentRedirect` on Windows
- Fixed CVE-2025-64459: prevented SQL injection in `Q`/`QuerySet` via the `_connector`
  keyword argument
- Fixed CVE-2025-13372: protected `FilteredRelation` against SQL injection in column
  aliases on PostgreSQL
- Fixed CVE-2025-64460: corrected quadratic inner-text accumulation in the XML serializer
