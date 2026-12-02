# Change Logs

## v0.0.16

 - upgrade `tar` to `^8.0.5`. every 7.x release is affected by high severity advisories
   ( symlink / linkpath escapes, PAX header injection ... ) fixed only in 8.0.
   tar 8 has a new promise based API, so `untar` passes the tarball as `input` instead of
   piping a stream into `tar.x`.
 - require node >= 22 ( required by tar 8 ).
 - test: untar with gzip / plain / invalid tarballs.


## v0.0.15

 - move `@zbryikt/template`, `@plotdb/guides` and `livescript` to devDependencies.
   they are only used by the dev server ( `npm start` ) and the build, but as runtime
   dependencies they pulled old i18next ( via @zbryikt/template ) into every consumer.
 - upgrade `js-yaml` to `^4.3.2` ( vulnerability in <= 4.3.1 ).


## v0.0.14

 - features:
   - provider `scopes` option: a list of allowed package scopes ( e.g. `["@plotdb"]` ),
     matched before `check` and compared for equality, so no caller has to get a regex
     right. a hand written gate is easy to get wrong in a way that opens the whole
     upstream: an unanchored `/@plotdb/` also accepts `@plotdbx/foo` ( prefix not
     terminated ) and `@evil/plotdb-ish` ( not anchored ), which is enough to get an
     arbitrary npm package served under our own domain. a name whose scope is not listed
     is rejected with 998 ( skip ), so probing random scopes leaves no `.reg.404` files
     behind. README's example used the unanchored form - it now uses `scopes`, and spells
     out `^@plotdb/` for the cases that still need a regex.
   - `check` now also receives the parsed `scope` / `pkg` next to `name` / `version`.
   - `registry.route` / `registry.designate` warn once per provider when their entry
     provider has neither `scopes` nor `check`: everything reachable through its chain
     ( e.g. all of npm ) is then served from this origin. `open: true` on the provider
     declares that as intended and silences it.
 - bug fix:
   - the `X-Accel-Redirect` uri was built from the raw request url, while everything else
     used the rectified one. nginx unescapes that header but does not collapse dot
     segments, so a percent-encoded `..%2f` ( or a double-encoded `%252e%252e%252f` ) that
     survived nginx's own uri normalization would have made the internal redirect read
     files outside the cache root. it is now built from the parsed `name` / `version` /
     `path`, and a path that decodes to anything containing a `..` segment ( or a nul
     byte ) is rejected with 404.
   - `designate` applies the provider's gate itself: a version already on disk takes the
     no-fetch path, which used to repoint `main` without any `check`.
 - tweaks:
   - a version coming back from a provider ( npm `dist-tags.latest`, a custom provider's
     version list ) reaches a redirect url and fs paths, so it is now accepted only if it
     is a plain specific version.

## v0.0.13

 - bug fix:
   - github provider: read versions from `dist/vX.Y.Z` release tags as well. fedep >= 1.8
     ( `publish -g` ) cuts the release on `dist/vX.Y.Z` - the bare `vX.Y.Z` it also pushes is a
     tag without a release, invisible to the releases api - so `latest` resolved to the invalid
     version `dist/v0.0.3` ( 400 ), an exact version 404'd and range lists dropped those releases.
     `src/vX.Y.Z` ( the source commit ) is never taken as a version. an exact version tries
     `vX.Y.Z` first, then `dist/vX.Y.Z`.


## v0.0.12

 - tweaks:
   - check `root.fs` once when `registry.route` / `registry.designate` is created ( i.e., on
     server start ): create it if missing and verify it is writable. on failure, warn with a
     fix command instead of failing on the first fetch with an opaque 500
     ( e.g. `EACCES: permission denied, mkdir '/var/lib/cdn'` when `/var/lib/cdn` is not
     prepared ). only warns, so a broken registry root does not keep the server from starting.


## v0.0.11

 - bug fix:
   - ngx config: the `internal` location ( target of `X-Accel-Redirect` ) was missing the
     `pub` prefix in its `index.min.js` fallback -- it resolved to `<root>/<pkg>/index.min.js`
     instead of `<root>/<pub>/<pkg>/index.min.js`, so that fallback never matched. a package
     whose entry is only `index.min.js` ( no `index.js` / `index.html` ) 404'd on the request
     that triggered the fetch, then succeeded on the next one ( served by the `pub` location,
     whose fallback was already correct ) -- an intermittent first-hit 404. the two locations
     now use the same three fallbacks.


## v0.0.10

 - features:
   - split `main` / `latest` semantics ( previously aliases ):
     - `latest` always tracks the upstream newest ( npm dist-tag convention ) and is
       302-redirect-resolved like ranges -- never materialized on disk. resolution cached
       per provider in `<pkg>/.reg.latest.<provider>` with cachetime expiry.
     - `main` is the admin-designated version: a symlink pointing at a specific version
       dir, served from disk with no redirect hop. frozen until an admin decision --
       `force` fetch re-designates to upstream latest ( existing flush routes keep working
       unchanged ), `designate` pins a chosen version. first touch auto-designates to
       the latest at that moment.
   - add `provider.designate` and a `registry.designate` admin route factory
     ( recommended mount: `/staff/registry/designate/*`, aligned with
     `/staff/registry/flush/*` ).
   - protect manually-placed `main`: a preinstalled real dir or a manual symlink
     ( e.g. pointing at a dev working copy ) is never touched by normal requests, and a
     symlink's target is never deleted -- force / designate only replaces the link itself.
 - tweaks:
   - `main` / `latest` no longer create `.reg.404` marker files; negative results are
     absorbed by the nginx proxy cache instead.
   - dev ( no-nginx ) behavior of `main` now matches production: frozen, no TTL refetch.
 - doc:
   - add "Caching Model" section in README: cache layers, version-type behaviors,
     query-string ( cachestamp ) reach, and deliberate choices ( headerless 302,
     Set-Cookie handling, chain-order resolution ). all claims verified against
     a local nginx + backend setup.


## v0.0.9

 - features:
   - support semver range version ( `~x.y.z` / `^x.y.z`, `^` comes url-encoded as `%5E` ):
     range urls are resolved to the latest satisfying version and 302-redirected to the
     specific version url, so content urls stay immutable and range dirs never land on disk.
   - `provider.resolve` resolves a range against the provider chain; version lists are
     cached per provider in `<pkg>/.reg.versions.<provider>` with cachetime-based expiry.
   - providers implement `fetch-version-list`: github via `releases?per_page=100`
     ( most recent 100 only ), npm via registry metadata `versions`.
   - ngx config: `proxy_cache_valid` now covers 302 ( ttl of range resolving ) and 400.
   - ngx config: ignore / hide `Set-Cookie` in registry backend proxy -- session middleware
     sets cookie on every response, which silently disabled proxy cache altogether.
 - bug fix:
   - fix npm provider name ( was `github` )
   - route now responds 400 ( instead of 404 ) for invalid version / range syntax,
     and no longer double-sends response on 500.
 - tweaks:
   - move `@plotdb/semver` to dependencies ( requires v0.0.4+, for `max-satisfying` etc. )
     and drop the duplicate devDependencies entry
   - add `build` / `test` npm scripts; add stub-based tests covering range resolving,
     redirect routing, cache reuse and error codes ( `test/index.ls`, no network needed )
   - upgrade `tar` 6 -> 7.5.21 for critical path-traversal / symlink-poisoning advisories
     ( registry extracts remote tarballs into an nginx-served dir, so these matter here );
     api usage ( `tar.x {strip, cwd}` ) is unchanged, but node >= 18 is now required
     ( `engines` updated; was >= 10 )


## v0.0.8

 - prevent long package name (>128 chars) and long version (>40 chars)
 - use lderror 998 for directly skip reg.404 preparation
 - upgrade dependencies


## v0.0.7

 - fix bug: incorrect id parsing in route which recognize path as part of version


## v0.0.6

 - upgrade dependencies and remove unused `request` to suppress npm vulnerability report


## v0.0.5

 - reject with 404 if id is empty.


## v0.0.4

 - skip 400 error, treat it as 404 and suppress error log for it.


## v0.0.3

 - add additional message when `version-type` can't be analyzed correctly


## v0.0.2

 - support function-based customized option (currently for `cachetime` and `force` option)


## v0.0.1

 - init release
