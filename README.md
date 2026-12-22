# @pipeworx/google-patents-family

Simple patent family for a publication number: which publications, in which countries and on which dates, share the same priority claims. From Google Patents Public Data (IFI CLAIMS Patent Services and Google, CC BY 4.0), answered from a one-time snapshot of its family columns, with no call to Google at request time.

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 5960+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

**This is the SIMPLE family. It is not the INPADOC extended family and it carries no legal status.** Every answer says so in a `not_inpadoc` field. For the INPADOC extended family and legal events use the `epo-ops` pack when its key is available; this pack is a separate tool and never a fallback inside it (one tool name, one meaning).

## Tools

- `patent_simple_family(publication_number, member_offset?, member_limit?)` — the family of one publication. Accepts common spellings (`EP1000000A1`, `EP-1000000-A1`, `US 7,654,321 B2`, `WO2020123456A1`, `US 2020/0123456 A1`). With no kind code every stored kind of the number comes back as `candidates`; the family is stated when they all share one. Returns `family_id` and every member publication with country, kind and publication date, paged (default 200, at most 1,000 per answer; `next_member_offset` carries on, `complete` is true only when the answer holds every member).
- `patent_family_coverage()` — what the snapshot holds and as of when: publication count, families, countries, newest publication date, the source table's last-modified time and the time the copy was taken.

No search tool: titles, abstracts, claims, applicants and legal status are not in the store.

## Answer fields (both tools)

`source`, `licence` (`CC BY 4.0`), `attribution` (the sentence the licence asks for), `family_definition` (`simple`), `family_definition_note` (one plain sentence), `not_inpadoc`, and `data_as_of`: `source_last_modified` (the source table's own modification time) and `extracted_at` (when the copy was taken), `served_from` (a stored snapshot, no live call).

`patent_simple_family` also returns `found`, `match_kind` (`exact`, `number_only_unique`, `ambiguous`, `other_kind_only`, `not_in_snapshot`), `query`, `publication`, `candidates`, `family`, and a `miss_note` or `family_note` when there is something to say.

## Misses and faults are different things

- `found: false`, `match_kind: "not_in_snapshot"`: the number is not in the snapshot taken on the date shown. It may be newer than the snapshot. It never claims the patent does not exist.
- A store that is not loaded, cannot be read, or fails its integrity check (shard hash or size does not match the index, a listed shard is missing, a referenced family is missing) is an error (`upstream_down: ...`), never an empty answer.
- A bad input (`user_error`) is an error.
- The source writes family id `-1` for 21,427 publications it has no family for. Those answer `found: true` with `family: null` and a note, never a 21,427-member "family".

## Auth

Keyless. No upstream account: the data is read from the shared datasets bucket (`injectR2`).

## Data sources

- IFI CLAIMS Patent Services and Google, Google Patents Public Data. Licensed under a Creative Commons Attribution 4.0 International License. The source's own definition of the column used: "Family ID (simple family). Grouping on family ID will return all publications associated with a simple patent family (all publications share the same priority claims)."
- Snapshot in the store now: source last modified 2026-09-23T17:59:58Z, copied 2026-12-22T00:29Z, 173,516,400 publications in 97,425,610 simple families (newest publication date 2026-09-24). Publication dates the source gives as 0 (old documents) come back as `null`.

## Store, and what it costs (written before the build, per the sourcing rule)

Layout in the shared datasets bucket under `patent-family/v1/`, no new binding:

| Object | Count | Size |
|---|---|---|
| `p/0000.tsv.gz` to `p/2047.tsv.gz`, publication shards (bucket = FNV-1a 32-bit of `COUNTRY-NUMBER`, kind left out, mod 2048, so a number with no kind code is still one read) | 2,048 | 1,716,728,634 bytes (about 0.84 MB each) |
| `f/0000.tsv.gz` to `f/2047.tsv.gz`, family shards (bucket = FNV-1a 32-bit of the family id, mod 2048) | 2,048 | 1,636,464,713 bytes |
| `hashes.json` (sha256, size, rows per shard) | 1 | about 0.57 MB |
| `manifest.json` (row counts, source last-modified time, extract time, sha256 of `hashes.json`) | 1 | about 4 KB |

- **Bytes stored:** 3,353,193,347 for the shards, about 3.35 GB in all.
- **Monthly storage:** about 3.35 GB at $0.015 per GB-month, roughly **$0.05 a month**.
- **Writes per refresh:** 4,098 (4,096 shards, the hash list, the manifest written last). A lookup reads at most 2 shards after the two index objects, which each isolate caches for 10 minutes.
- **Extract cost:** one BigQuery query of 7,115,636,736 bytes billed (6.63 GiB of the 1 TiB monthly free allowance), capped at 8 GiB; reading the result is free. See `scripts/patent-family-extract/`.
- **Refresh:** by hand when the source table changes (check its last-modified time first); `proposals/agent-config/.github/workflows/patent-family-refresh.yml` is the dispatch-only workflow. Nothing refreshes by itself.

## Notes for the next person

- A shard's lines are tab-separated and sorted; the pack finds a key with `indexOf`, it does not parse the shard. Country and kind are written only where they differ from the ones in the key (US design patents are `US-D…-S` with kind `S1`).
- `scripts/patent-family-extract/layout.mjs` and the pack's bucket functions must stay identical; a test compares them.
- `src/__tests__/fixtures/store.json` is a small store built from real extracted rows (836 rows, 4 families plus one no-family publication). `real-store-6627.test.ts` runs against the full local store when `PATENT_FAMILY_STORE_DIR` is set.

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "google-patents-family": {
      "url": "https://gateway.pipeworx.io/google-patents-family/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/google-patents-family/mcp` returns the tools in the table
above **plus five Pipeworx tools**: `ask_pipeworx`, `discover_tools`, `ask_pipeworx_grounded`, `company_register_search` and `company_facts`.
`ask_pipeworx` answers a question this pack does not cover by routing across the
whole catalog, without adding a second MCP server.

Add an option to the same URL:

- `https://gateway.pipeworx.io/google-patents-family/mcp?meta=1` lists this pack's tools plus **up to 49 shared Pipeworx tools** (49 when this README was
generated; a connection without an account lists fewer, and its own `tools/list` is the
exact answer on any given day).
- `https://gateway.pipeworx.io/google-patents-family/mcp?meta=0` lists this pack's tools alone.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 5960+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one (it is not listed on a `?meta=0` connection).

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/patent_simple_family \
  -H 'Content-Type: application/json' \
  -d '{"publication_number":"EP1000000A1"}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/patent_simple_family`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-google-patents-family` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/google-patents-family/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "google-patents-family": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-google-patents-family"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about Google Patents Family data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT
