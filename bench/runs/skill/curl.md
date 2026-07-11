## [8.15.0] - 2025-07-16

### Removed
- **BREAKING**: Removed support for the Secure Transport and BearSSL TLS backends. Neither
  supports TLS 1.3. Users who build libcurl with `--with-secure-transport` or
  `--with-bearssl` must switch to a supported TLS library (OpenSSL, LibreSSL, GnuTLS,
  mbedTLS, wolfSSL, rustls, or Schannel) (#16677)

### Changed
- Windows Schannel: manual peer certificate verification (used when the caller supplies
  its own CA certificates via `--cacert`/`CURLOPT_CAINFO`) now accepts partial chains by
  default, aligning with the existing OpenSSL and LibreSSL behavior — a certificate chain
  that terminates at an intermediate is now accepted without requiring the root CA to be
  provided too. This is a default-behavior change for Schannel builds; it can be reverted
  with `CURLSSLOPT_NO_PARTIALCHAIN`. Flagged as potentially behavior-affecting for anyone
  relying on the old, stricter default (PR #17418)
- `CURLSSLOPT_*` symbols in `curl.h` are now defined as `long`, as `curl_easy_setopt()`
  expects (#17535)
- `CURL_IPRESOLVE_*` symbols in `curl.h` are now defined as `long`, as `curl_easy_setopt()`
  expects; related casting workarounds were removed (#17790)
- openssl: enabled TLS read-ahead, improving TLS transfer throughput (per the commit's own
  benchmark; actual gains depend on workload) (#17548)
- Removed a stale socket-readability check (`data_pending()`) from the connection filters;
  this also fixes an HTTP/1 proxy code path that was skipping receive attempts when the
  check returned false, and improves general transfer performance (magnitude depends on
  parallelism and response size, per the commit) (#17785)
- HTTP/3 connections now report the negotiated TLS version and cipher the same way TCP
  connections do (#17922)
- rustls: verbose/debug TLS messages now say "ciphersuite" instead of "cipher" (#17906)
- os400: updated the ILE/RPG bindings to the latest definitions (#17822)
- cmake: soversion is now enabled by default when building for OpenHarmony OS (#17743)

### Deprecated
- `--false-start` / `CURLOPT_SSL_FALSESTART` no longer has any effect and is deprecated;
  the only backend that implemented it (Secure Transport) has been removed (#17595)

### Added
- curl (tool): implemented non-blocking STDIN reads on Windows when uploading with
  `-T`/`--upload-file`, later refined to use `select()` for lower-latency reads (#17572,
  #17566)
- QUIC: implemented `CURLINFO_TLS_SSL_PTR` for HTTP/3 connections, which previously
  returned no pointer (#17809)
- wolfssl: added support for ML-KEM post-quantum hybrid key exchanges, for parity with
  OpenSSL 3.5 (#17902)
- rustls: log the negotiated key-exchange group name in verbose output (#17906)
- Added a `--with-ldap` configure option to specify a custom LDAP include/library path
  (autotools)

### Fixed
- SCP/SFTP: avoid a busy loop after receiving `EAGAIN` on receive (#17533)
- Fixed the `--ftp-pasv` command-line option, which had been routed to the wrong option
  handler and stopped working (#17545/#17547)
- Fixed the exit code returned by the `curl` tool when `--retry` is configured but never
  triggered (#17554)
- ftp/imap/pop3/smtp: avoid sending an unflushed "logout" command on disconnect, fixing a
  debug assert hit by fuzzing (#17555)
- SFTP: fixed handling of a path like `/~` without a trailing slash (#17534/#17542)
- Fixed connection-lifetime ("too old"/"too long idle") checks that rounded down elapsed
  time, letting connections be reused up to 999ms longer than the configured limits (#17571)
- http_ntlm: fixed a NULL pointer dereference (#17585)
- openssl: `SSL_ERROR_SYSCALL` is now treated as a fatal error in all builds, not only
  debug builds, so it can no longer be silently ignored (#17471/#17531)
- openssl: fixed engine loading incorrectly reporting "engine not found" even when the
  engine loaded successfully; a regression predating 8.14.0 (curl/curl#17617)
- Avoid reusing an unclean/dirty connection after `curl_easy_cleanup()` detaches a handle
  from a multi handle before removal (curl/curl#17578/#17607)
- multi: fixed sporadic stalls (missed polling) when input data was already buffered in a
  connection filter, notably with OpenSSL's read-ahead (event-based multi interface)
  (#17636); a follow-up also stopped a blocked transfer from being incorrectly expired
  (#17639)
- http2: no longer delays sending `RST_STREAM` on an aborted transfer, which could leave it
  unsent due to send buffering (#17611/#17638)
- http: malformed `Retry-After` header values are now explicitly ignored instead of causing
  a parsing error (#17682)
- Fixed a NULL pointer dereference when a bad/missing password is supplied without a
  username (#17659)
- ftp: fixed prequote commands not being sent for a directory listing URL after curl had
  changed the working directory (long-standing issue, #8602/#17616)
- libssh: fixed an incorrect return value in `myssh_in_AUTH_PKEY_INIT` when no SSH auth
  methods are supported (#17691)
- libssh: fixed `readdir` issues affecting SFTP directory listings (#17856)
- curl_get_line: config/netrc-style file reads now guarantee lines end with a newline,
  fixing parsing of files whose last line lacked one (#17697)
- rustls: avoid passing a NULL filename to a `%s` format string, which could crash on some
  platforms/libc implementations (#17704)
- rustls: fixed an invalid `free()` of ECH-related memory (flagged by valgrind) by routing
  it through curl's own memory allocator overrides (#17827/#17830)
- asyn-thrdd: fixed a memory leak of the previous resolved hostname (#17602/#17604)
- openssl: fixed handling of buffered TLS data that could cause a stall or busy loop
  depending on whether `SSL_pending()`/`SSL_has_pending()` reported data (#17596/#17601)
- openssl: fixed PKCS#11 provider availability detection when the provider is loaded via
  an OpenSSL configuration file (#17804)
- socks: fixed a query that could run into a NULL connection-filter context (#17885)
- HTTP/3: fixed queries of concurrent-stream counts that returned wrong values or hit NULL
  pointers before the connection filter was fully initialized (#17886)
- altsvc: accept an Alt-Svc `clear` value without a trailing semicolon (#17917/#17918)
- autotools: fixed detection/linking of `brotlicommon` when linking brotli statically,
  e.g. on Alpine Linux (#17678/#17723)
- Fixed a build failure when both cookie and HSTS support are disabled at compile time
  (`CURL_DISABLE_COOKIES` and `CURL_DISABLE_HSTS`) (PR #17753)
- cmake: fixed `FindGSS` mishandling multiple `-I` header-path options and duplicating C
  flags when processing `krb5-config --cflags` (#17805)
- Fixed a build failure with `--disable-digest-auth` (#17612/#17614)
