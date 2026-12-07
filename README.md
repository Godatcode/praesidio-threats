# praesidio-threats

The signed community threat feed for [Praesidio](https://github.com/Godatcode/Praesidio),
the runtime firewall and scanner for MCP (Model Context Protocol) servers.

It lists:

- **Tool signatures**: known-malicious MCP tool definitions (tool poisoning,
  tool shadowing). They are matched by SHA-256 hashes of the description or
  input schema, and by optional normalized text patterns.
- **Server entries**: MCP server packages that are malicious, or that have
  public vulnerabilities (CVE ids, affected and fixed versions, references).

Every entry cites a public source. Nothing is added on hearsay.

## Using it

```sh
praesidio feed sync      # download, verify signature + schema + expiry, cache under ~/.praesidio/threat-feed/
praesidio feed status    # version, signer, expiry, freshness
praesidio scan           # matches become findings (works offline from the cache)
praesidio registry check postmark-mcp
```

Praesidio only accepts a feed whose detached signature verifies against a
key **built into the Praesidio binary**. If the signature is missing or
invalid, if the schema is unknown, if the feed has expired, or if its
version is older than the cached one, the feed is rejected. The previous
verified cache is then left untouched.

## Layout

| Path | Contents |
| --- | --- |
| `feed/v1/feed.json` | The feed document (schema version 1) |
| `feed/v1/feed.json.sig` | Detached ed25519 signature(s) over the exact bytes of `feed.json` |
| `schema/feed-v1.schema.json` | JSON Schema for the feed document |
| `keys/*.pub.json` | Public keys of the feed maintainers (also embedded in Praesidio) |

Clients download:

- `https://raw.githubusercontent.com/Godatcode/praesidio-threats/main/feed/v1/feed.json`
- `https://raw.githubusercontent.com/Godatcode/praesidio-threats/main/feed/v1/feed.json.sig`

## Format (v1)

```jsonc
{
  "format": "praesidio-threat-feed",
  "schema_version": 1,
  "feed_version": 2026120701,           // monotonic (YYYYMMDDNN); clients refuse to go back
  "generated_at": "2026-12-07T09:28:55Z",
  "expires_at": "2027-03-07T09:28:55Z",  // clients stop using the feed after this
  "signatures": [ /* tool signatures */ ],
  "servers": [ /* server entries */ ]
}
```

**Tool signature.** A tool matches when any hash matches. Otherwise it
matches when every listed indicator holds, at least one content indicator
is present, and `tool_name` / `server_name_pattern` agree if they are set.

| Field | Meaning |
| --- | --- |
| `id`, `type`, `severity`, `title`, `summary`, `first_seen` | Identification |
| `description_sha256[]` | SHA-256 of the exact description |
| `normalized_description_sha256[]` | SHA-256 of the normalized description (below) |
| `schema_sha256[]` | SHA-256 of the canonical `inputSchema` (JSON, keys sorted, no whitespace) |
| `indicators.description_contains[]` | All must appear in the normalized description |
| `indicators.schema_fields_contain[]` | All must be property names in the input schema |
| `indicators.hidden_unicode`, `indicators.description_length_gt` | Optional extra conditions |
| `tool_name`, `server_name_pattern` | Optional restrictions (`*` globs) |
| `owasp_mcp`, `owasp_agentic`, `advisories[]`, `references[]` (https), `reporter`, `verified` | Context |

Normalization v1:

1. Remove invisible characters (zero-width, bidi controls, tag characters, soft hyphen, BOM).
2. Lowercase.
3. Collapse every whitespace run to a single space and trim.

This makes the hash independent of how an MCP SDK indents a docstring.

**Server entry.**

| Field | Meaning |
| --- | --- |
| `id`, `name`, `summary`, `severity` | Identification |
| `status` | `malicious`, `vulnerable`, `deprecated` or `trusted` |
| `trust_score` | 0.0 (do not use) to 1.0 |
| `packages[]` | `{ecosystem: npm\|pypi\|docker, name, ranges: [{introduced?, fixed?}]}` with OSV-style ranges, where an empty `ranges` means all versions |
| `commands[]` | Optional executable names, for servers not launched through a package runner |
| `advisories[]`, `references[]` (https), `recommendation` | Context |

Praesidio reads the package from the server's launch command: `npx`, `bunx`,
`pnpm dlx`, `yarn dlx`, `uvx`, `pipx run`, `docker run` and similar. A server
whose version is not pinned is reported only when the entry has no fixed
version, because the latest release is then still affected.

## Reporting a threat

Run `praesidio feed submit --server <name> --tool <tool>`. It prints an
anonymized, **hash-only** report, with no description text, outputs or local
paths, and a prefilled issue link for this repository. Nothing is sent
automatically. You can also open an issue with the *Threat report* template.
Please include a public source (advisory, write-up or reproducible PoC).

## Maintainers: publishing an update

```sh
# edit feed/v1/feed.json: bump feed_version, update generated_at / expires_at
praesidio feed sign feed/v1/feed.json --key ~/.praesidio-signing/praesidio-threats-2026-12.key
praesidio feed verify feed/v1/feed.json
git commit -am "feed: <change>" && git push
```

- Re-sign at least monthly. The feed expires 90 days after `generated_at`.
- **Key rotation:**
  1. Generate a key with `praesidio feed keygen --key-id <new-id>`.
  2. Add the public key to `TRUSTED_KEYS` in Praesidio and to `keys/`, then release Praesidio.
  3. While old releases are in use, sign with both keys (`praesidio feed sign … --append`).
  4. Drop the old key later.
- Private keys live outside every repository (0600 files under
  `~/.praesidio-signing/`) and must never be committed. `.gitignore`
  blocks `*.key`.

## License

MIT
