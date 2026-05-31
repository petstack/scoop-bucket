# petstack scoop bucket

A [Scoop](https://scoop.sh) bucket for [petstack](https://github.com/petstack) tools on Windows (amd64 + arm64).

## Usage

```powershell
scoop bucket add petstack https://github.com/petstack/scoop-bucket
scoop install roxy
```

Scoop automatically selects the `64bit` (amd64) or `arm64` artifact for your machine.

Update later with:

```powershell
scoop update roxy
```

## Apps

| App | Description |
|-----|-------------|
| [roxy](https://github.com/petstack/roxy) | High-performance MCP (Model Context Protocol) proxy server bridging MCP clients to FastCGI or HTTP backends. |

> On Windows, roxy's FastCGI upstreams must use a **TCP address** (`host:port`).
> Unix-domain-socket upstreams are a Unix-only feature — use HTTP or TCP FastCGI.

## Maintenance

`bucket/roxy.json` is **auto-generated**. The `REPLACE_WITH_*` placeholders are
filled in by the `scoop` job in the [petstack/roxy](https://github.com/petstack/roxy)
release workflow (`.github/workflows/release.yml`) on every tagged release: it
substitutes the version and the SHA256 of each Windows `.zip` artifact, then commits
the result here.

Until the first Windows release of roxy lands, the manifest still contains
placeholders and `scoop install roxy` will not succeed — it becomes installable as
soon as that first tagged release publishes the Windows artifacts.

To bootstrap automatic updates, create a fine-grained Personal Access Token with
`contents: write` on this repository and add it to the `petstack/roxy` repo as the
`SCOOP_BUCKET_TOKEN` Actions secret. See
[`packaging/scoop/README.md`](https://github.com/petstack/roxy/blob/main/packaging/scoop/README.md)
in the main repo for full setup instructions.

## License

[Apache-2.0](LICENSE) — same as [roxy](https://github.com/petstack/roxy) itself.
