# nutis

nutis is a Python utility that inspects URLs for relative count issues and returns a precise exit code.

nutis - relative count for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/nutis/releases) and [wiki](https://github.com/gomyx/nutis/wiki)

## Running it

```sh
python -m nutis sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: default ports (80, 443) are usually dropped in canonical form, while a path of /a/../b normalizes to /b, which some proxies skip.

## Getting it

```sh
pip install git+https://github.com/gomyx/nutis
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Query parameter order is not significant to most servers but breaks naive caching.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Internationalized domain names are compared in punycode form.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed URLs are flagged, not repaired.

## Questions

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Default ports (80, 443) are usually dropped in canonical form. A path of /a/../b normalizes to /b, which some proxies skip. Query parameter order is not significant to most servers but breaks naive caching. The WHATWG URL standard and RFC 3986 parse some inputs differently. Internationalized domain names are compared in punycode form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
nutis [repair] URL #1: default ports (80, 443) are usually dropped in canonical for
nutis [note] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
nutis [note] URL #3: query parameter order is not significant to most servers but
nutis [repair] URL #4: the WHATWG URL standard and RFC 3986 parse some inputs diffe
nutis [repair] URL #5: internationalized domain names are compared in punycode form
nutis [repair] URL #6: percent-encoding is case-insensitive in hex digits but many 
nutis [repair] URL #7: default ports (80, 443) are usually dropped in canonical for
nutis [note] URL #8: a path of /a/../b normalizes to /b, which some proxies skip
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
