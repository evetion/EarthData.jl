# Changelog

All notable changes to EarthData.jl are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the package follows
[semantic versioning](https://pkgdocs.julialang.org/v1/compatibility/#compat-pre-1.0):
before 1.0, a minor bump (0.2 → 0.3) is breaking and a patch bump is not.

## [0.2.1] - Unreleased

### Added

- Spatial granule searches: `bounding_box`, `point`, `line` and `circle`, beside
  `polygon`. Every spatial parameter also takes an `Extents.Extent` or any GeoInterface
  geometry, and a vector searches the union. Polygons are closed and wound
  counter-clockwise for you. ([#24], [#35])
- `Date` and `DateTime` for the date parameters (`temporal`, `revision_date`, ...), and a
  `(start, stop)` tuple for a range, with `nothing` for an open end. `updated_since` takes
  a single date, since CMR rejects a range there. ([#39], [#46])
- `system` keyword on `granules` and `collections` to search `EarthData.UAT` instead of
  the default `EarthData.PROD`. ([#41])
- `data_urls(item)` for a granule's data files only, a `type` keyword on `urls`,
  `download_url`, `write_urls` and `download` to filter on `RelatedUrls[].Type`, and
  `granule_size(granule)` for its size in bytes. ([#25])
- GeoInterface support for the UMM geometry types, `Extents.extent` for granules and
  collections, `GeoInterface.convert` to the UMM types, and records as GeoInterface
  features. ([#40], [#42], [#45])
- `==` and `hash` compare UMM records by their fields. ([#40])
- Earthdata Login bearer tokens: `EarthData.token()` reads `ENV["EARTHDATA_TOKEN"]` or
  `~/.edl_token`, and `EarthData.token_from_netrc()` obtains one. `EarthData.auth_headers()`,
  `EarthData.netrc_credentials()` and `EarthData.netrc_path()` are new too. ([#26], [#44])
- `download` tries every available credential in turn: `EARTHDATA_TOKEN`, then
  `~/.edl_token`, then `.netrc`, then none. It moves on to the next after a 401 or 403.
  Pass `auth` to use one credential only. ([#50])
- `EarthData.with_retries(f; deadline)` calls `f` again after a temporary failure (5xx,
  408, 429 or a connection fault, raised as `EarthData.TransientError`), with backoff that
  honours `Retry-After`. A 400, 401, 403 or 404 is permanent and raises an
  `ArgumentError` that says what to fix. Pass
  `requester=EarthData.classifying_requester()` to sort a search's failures the same
  way. Both are opt-in. ([#29])
- `get_s3_credentials` retries temporary failures on its own, and it and
  `create_aws_config` take a `deadline` keyword. ([#33], [#44])
- Support for HTTP.jl 2. ([#51])

### Changed

- Search keywords are checked before the request goes out. A value that CMR would reject,
  such as `cloud_cover=50` instead of a `(min, max)` range or `downloadable=1`, now raises
  an `ArgumentError` that names the keyword. Strings are still sent unchanged. A number
  for a text parameter is sent as Julia prints it, so `version=1` still finds `"1"`. A
  zero-padded version must still be a string: `version="061"`. ([#46])
- `netrc!` replaces the existing stanza for the machine instead of adding a second one,
  so correcting a password now takes effect. It also sets the file to mode `600` and
  rejects a credential that contains whitespace. On Windows it writes `~/.netrc`, unless
  `~/_netrc` already exists and `~/.netrc` does not. ([#44])
- Downloads use the default `Downloads.jl` downloader. The custom downloader for Julia 1.6
  is gone. ([#33])

### Deprecated

- `EarthData.Granules` and `EarthData.Collections` are now `EarthData.GranuleSchema` and
  `EarthData.CollectionSchema`. The old names still work, with a deprecation warning.
  ([#48])

### Fixed

- `all=true` failed on the second page, because `page_num` was sent alongside
  `CMR-Search-After`. ([#23])
- `create_aws_config` failed when reusing credentials that had not yet expired. ([#38])
- On Windows, batch downloads with `aria2c` sent no credentials: `netrc!` wrote
  `~/_netrc`, which `aria2c` does not read. It is now given the file explicitly. ([#44])

## [0.2.0] - 2026-08-18

See the [GitHub release](https://github.com/evetion/EarthData.jl/releases/tag/v0.2.0).

## [0.1.0] - 2023-08-19

See the [GitHub release](https://github.com/evetion/EarthData.jl/releases/tag/v0.1.0).

[0.2.1]: https://github.com/evetion/EarthData.jl/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/evetion/EarthData.jl/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/evetion/EarthData.jl/releases/tag/v0.1.0
[#23]: https://github.com/evetion/EarthData.jl/pull/23
[#24]: https://github.com/evetion/EarthData.jl/pull/24
[#25]: https://github.com/evetion/EarthData.jl/pull/25
[#26]: https://github.com/evetion/EarthData.jl/pull/26
[#29]: https://github.com/evetion/EarthData.jl/pull/29
[#33]: https://github.com/evetion/EarthData.jl/pull/33
[#35]: https://github.com/evetion/EarthData.jl/pull/35
[#38]: https://github.com/evetion/EarthData.jl/pull/38
[#39]: https://github.com/evetion/EarthData.jl/pull/39
[#40]: https://github.com/evetion/EarthData.jl/pull/40
[#41]: https://github.com/evetion/EarthData.jl/pull/41
[#42]: https://github.com/evetion/EarthData.jl/pull/42
[#44]: https://github.com/evetion/EarthData.jl/pull/44
[#45]: https://github.com/evetion/EarthData.jl/pull/45
[#46]: https://github.com/evetion/EarthData.jl/pull/46
[#48]: https://github.com/evetion/EarthData.jl/pull/48
[#50]: https://github.com/evetion/EarthData.jl/pull/50
[#51]: https://github.com/evetion/EarthData.jl/pull/51
