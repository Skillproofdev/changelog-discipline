# curl 8.15.0

## Removed / deprecated TLS backends

- Removed support for the Secure Transport (Apple) and BearSSL TLS backends. Neither supports TLS 1.3, and both had been marked deprecated for over a year. (#16677)
- `--false-start` / `CURLOPT_SSL_FALSESTART` is now deprecated; the underlying `Curl_ssl` false-start plumbing (only used by Secure Transport) was removed along with it. (#17595, #17605, #17615)
- Documentation now correctly reflects the deprecated status of Secure Transport, BearSSL, GSKit, MesaLink and NSS related symbols/options. (#17605)
- Dropped Windows 2000 compatibility handling in the Schannel backend; curl's minimum supported Windows version remains XP. (#17447)

## Features

- Schannel: allow partial certificate chains when the user supplies their own CA certificates for manual peer verification, aligning behavior with OpenSSL/LibreSSL. Controllable via `CURLSSLOPT_NO_PARTIALCHAIN` to revert to the old, stricter behavior. (PR #17418)
- Windows: implement non-blocking `stdin` reads for the curl command-line tool, with a follow-up commit later improving its performance.
- Add `CURLINFO_TLS_SSL_PTR` support for QUIC connections (previously TCP-only), via a new connection-filter query mechanism shared between TCP and QUIC TLS filters. (Fixes #17801, closes #17809)
- wolfSSL: add support for ML-KEM post-quantum hybrid key exchange groups, for parity with OpenSSL 3.5. (#17902)
- HTTP/3: report the negotiated TLS version and cipher for QUIC handshakes the same way as for TCP/TLS connections. (#17922)
- Windows: reduce/stop loading some system DLLs dynamically at runtime by linking `secur32` and `iphlpapi` directly and using early-bound `if_nametoindex()` where available. (#17413)
- Initial (autotools) support for a `--with-ldap` configure option to specify custom LDAP include/library paths. (issue-adjacent work around #17891)
- `curl.h`: `CURLSSLOPT_*` and `CURL_IPRESOLVE_*` symbols are now explicitly defined as `long`, to help users avoid type mismatches when passing them to `curl_easy_setopt()`.

## Bug fixes

- Fix `--ftp-pasv` command-line option: it had been wired to the wrong option-parsing handler and did not work. (Fixes #17545)
- Fix the curl tool's exit code when `--retry` is configured but a retry is never actually triggered. (Fixes #17554)
- Fix a NULL-pointer dereference when a URL supplies a password but no username. (security-relevant hardening)
- Fix a NULL-pointer dereference/crash risk in the NTLM HTTP authentication code path. (#17585)
- SCP/SFTP: avoid a busy-loop after receiving `EAGAIN` from the underlying SSH library by better detecting when no more buffered data remains, instead of continuously re-polling. (#17533)
- SFTP: correctly handle home-relative paths like `/~` (without a trailing slash) via `curl_path`. (Fixes #17534)
- Fix connection lifetime checks (`--max-time`-adjacent idle/age limits) that rounded down elapsed time to whole seconds, allowing connections to be reused for up to ~999ms longer than configured. (Fixes intermittent test1542 failures)
- OpenSSL: treat `SSL_ERROR_SYSCALL` as a fatal error in all builds (previously only in debug builds), avoiding silently proceeding after a low-level TLS I/O error. (Fixes #17471)
- OpenSSL: fix incorrect handling of buffered/pending TLS data that could cause a transfer to stall or busy-loop, by tracking whether a complete TLS record is available separately from "any bytes buffered". (#17601, ref #17596)
- OpenSSL: fix OpenSSL "engine" support regression.
- OpenSSL: fix the PKCS#11 provider availability check.
- Fix `multi` interface polling not working correctly when input was already pending, and fix transfers being incorrectly expired while blocked.
- HTTP/2: do not delay sending `RST_STREAM` when a transfer is aborted.
- HTTP/2: fix a file-handle leak in server-push handling (found via clang-tidy).
- HTTP: explicitly ignore malformed/unparseable `Retry-After` header values instead of misbehaving on them.
- FTP: fix handling of pre-quote commands when the URL path refers to a directory.
- Fix a resolver/connection issue where an unclean connection could be incorrectly reused.
- SOCKS: fix a query performed when the filter context is `NULL`.
- HTTP/3: fix the reported/queried number of concurrent streams.
- rustls: apply memory-function overrides consistently, fixing a related ECH (Encrypted Client Hello) buffer free issue.
- rustls: avoid attempting to print a filename for a certificate file that was not actually provided.
- Alt-Svc: accept a `clear` directive that is not followed by a semicolon (previously only the semicolon-terminated form was recognized). (Fixes #17917, reported by Luke Wilde)
- Fix a use of `asyn-thrdd` where the previous resolved hostname was not freed before being replaced, leaking memory. (Fixes #17602)
- libssh: fix an incorrect return value from `myssh_in_AUTH_PKEY_INIT` and other libssh `readdir` handling issues.
- Fix build breakage when cookie support and HSTS are both disabled at compile time.
- Fix build breakage when digest authentication is disabled at compile time.
- `curlinfo`: fix the reported name of the "digest" feature (it was incorrectly exposed as `digest-auth`), which had caused many tests relying on the `digest` feature name to be silently skipped.

## Notes

- This range spans the 8.14.2 (unreleased "tentative" bump) through 8.15.0 development window; the version was ultimately released directly as 8.15.0.
- A very large share of the 334 commits in this range are internal: CI/GitHub Actions maintenance, build-system (autotools/cmake) unification and cleanup, test-suite refactoring (bundling libtest sources, de-duplication, dependency digest bumps), documentation typo fixes, and code tidy-ups/refactors with no functional or API-visible impact. These are omitted above as not user-facing.
