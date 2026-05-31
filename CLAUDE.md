# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A [Scoop](https://scoop.sh) bucket for [petstack](https://github.com/petstack) tools on
Windows (amd64 + arm64). It currently ships one app: **roxy**, a high-performance MCP
proxy server. This repo holds only packaging *metadata* — a JSON manifest pointing at
release artifacts — not any source code.

Users consume it with:

```powershell
scoop bucket add petstack https://github.com/petstack/scoop-bucket
scoop install roxy
```

## Layout

```
.
├── bucket/
│   └── roxy.json    # the Scoop manifest (path is Scoop convention: bucket/<app>.json)
├── README.md
├── LICENSE          # Apache-2.0 (matches the roxy project)
└── CLAUDE.md
```

## How the manifest is maintained — READ THIS BEFORE EDITING `bucket/roxy.json`

`bucket/roxy.json` is **auto-generated**, not hand-maintained. The source of truth is the
template at `packaging/scoop/roxy.json` in the main
[petstack/roxy](https://github.com/petstack/roxy) repo. On every tagged release, the
`scoop` job in roxy's `.github/workflows/release.yml`:

1. copies that template over `bucket/roxy.json` here,
2. substitutes the version into the static `version` / `url` / `extract_dir` fields
   (the `REPLACE_WITH_VERSION` tokens),
3. fetches the SHA256 of each Windows `.zip` from the just-published GitHub Release and
   fills the `REPLACE_WITH_*_SHA256` placeholders,
4. commits and pushes the result here.

**Implications:**

- Do **not** hand-edit version numbers or hashes here — they are overwritten on the next
  release. If they look stale, the fix is to run/inspect the release workflow, not to
  patch this file.
- To change the manifest *structure* (a new field, a renamed asset, a new architecture),
  edit `packaging/scoop/roxy.json` in the **main roxy repo**. Editing it only here is lost
  on the next release.
- Keep the two placeholder conventions distinct when touching the template:
  - `REPLACE_WITH_VERSION` / `REPLACE_WITH_*_SHA256` — substituted by the release workflow.
  - `$version` / `$url` inside the `autoupdate` block — Scoop's own literal tokens; leave
    them untouched.

## Placeholder state

Until roxy's first tagged release *with Windows artifacts* runs, `bucket/roxy.json` still
contains `REPLACE_WITH_*` placeholders and `scoop install roxy` will fail (no published
Windows `.zip`s to hash yet). It becomes installable as soon as that release publishes the
artifacts and the `scoop` job commits real values here.

## Verifying changes

```bash
# JSON validity
python3 -c "import json; json.load(open('bucket/roxy.json'))"

# On Windows, with Scoop installed, validate a fully-substituted manifest:
#   scoop install .\bucket\roxy.json
#   scoop cat roxy
```

## Context: roxy on Windows

roxy's FastCGI upstreams must use a **TCP address** (`host:port`) on Windows — Unix-domain
sockets are a Unix-only feature (gated out via `#[cfg(unix)]` in roxy's
`src/executor/fastcgi.rs`). HTTP upstreams work everywhere. This is worth knowing when
writing the app `description` or any user-facing notes here.

## License

Apache-2.0, identical to the main roxy project. See [`LICENSE`](LICENSE).
