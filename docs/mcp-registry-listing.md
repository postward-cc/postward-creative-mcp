# MCP Registry listing and directory disambiguation

Operational record and playbook for listing **Postward Creative MCP** in the
official MCP Registry and in public MCP directories, without being confused
with the unrelated read-later app at **postwardapp.com**.

Read-only checks in this document were made on 2027-01-01. Nothing here was
published or submitted; every external action is owner-gated (see
[Owner gates](#owner-gates)).

## The two Postwards (identity rules)

| | **Postward** (`postward.cc`) | **Postward read-later** (`postwardapp.com`) |
|---|---|---|
| What it is | Agent-first publishing platform; publishes the hosted **Postward MCP** and this **Postward Creative MCP** | Unrelated read-later app; publishes its own `Postward` MCP server for saved articles/PDFs/YouTube/notes |
| Official registry name | `cc.postward/creative-mcp` (this repo) and, separately, the hosted entry `cc.postward/...` | `com.postwardapp/postward` |
| MCP endpoint | Local stdio (this repo); hosted remote on postward.cc | `https://api.postwardapp.com/mcp` |

Listing copy rules:

- Never title an entry just "Postward MCP server". Use **Postward Creative MCP**
  for this server and **Postward MCP (postward.cc)** for the hosted one.
- Always include `postward.cc` and a capability clause ("local video/image
  editing", "offline", "publishing platform") in the description.
- State the non-relation plainly where there is room: this server is not
  affiliated with postwardapp.com, the read-later app.
- Never edit, dispute or impersonate `postwardapp.com`'s listings.

## Findings (2027-01-01, read-only)

### Official MCP Registry (`registry.modelcontextprotocol.io`)

- Only one Postward-named record exists: **`com.postwardapp/postward`**,
  title `Postward`, version `1.0.0`, remote
  `https://api.postwardapp.com/mcp`, status `active` (published 2026-12-10).
  Description: "Let your AI assistant search everything you saved to read
  later: articles, PDFs, YouTube, notes." — this is the read-later product,
  correctly published under its own `com.postwardapp` namespace.
- Postward (`postward.cc`) has **no** entry: registry searches for `postward`,
  `postward-cc`, `postward.cc`, `cc.postward`, `postward creative` and
  `creative-mcp` return none of this repo's packages or the hosted Postward
  MCP. `cc.postward/*` is unclaimed.
- Registry record for the other product:
  `https://registry.modelcontextprotocol.io/v0.1/servers/com.postwardapp%2Fpostward/versions/latest`.

### Directories

| Directory | URL | Product | Note |
|---|---|---|---|
| Glama (connector) | https://glama.ai/mcp/connectors/com.postwardapp/postward | postwardapp.com | Syndicated from the official registry; titled "Postward". |
| ConnectorCrew | https://connectorcrew.com/directory/postward | postwardapp.com | "Postward MCP server: sign-in and setup"; read-later description. |
| mcpservers.org | https://mcpservers.org/servers/postwardapp-com | postwardapp.com | Titled "Postward"; read-later description. |
| allMCPservers | https://www.allmcpservers.com/servers/postward-ae8f72a7 | postwardapp.com | "Postward MCP Server by postwardapp". |
| Glama | https://glama.ai/mcp/servers/postward-cc/postward-creative-mcp | **ours** | Official by `postward-cc`, MIT, npm 78 weekly downloads. Listing exists but metadata description is **stale**: "Enables AI assistants to generate images, videos, music, and voiceovers with your own provider keys, and edit video locally with ffmpeg…" — describes the retired generation feature, not the current edit-only offline server. Listing is unclaimed ("Claim" visible). |
| Glama | https://glama.ai/mcp/servers/postward-cc/media-mcp | other repo | Separate `postward-cc/media-mcp` project (S3 media assets); not this repo. |
| MCP Toplist | https://mcptoplist.com/server/glama%2Fpostward-cc%2Fpostward-creative-mcp | ours (mirror) | Mirrors the stale Glama description. |
| M8ven | https://m8ven.ai/mcp/postward-cc/postward-creative-mcp | ours (index) | Grade C, 24 tools; auto-indexed. |
| LobeHub | https://lobehub.com/mcp/postward-cc-postward-creative-mcp | ours (mirror) | Shows 0.1.1 and "Media Generation" category; stale. |
| npm.io | https://npm.io/package/@postward-cc/creative-mcp | ours (npm mirror) | Shows 0.5.0 at index time; follows npm. |
| mcp.so | https://mcp.so/search?q=postward | none | 0 results for both products. |
| PulseMCP | https://www.pulsemcp.com | none found | Search endpoint returned 403 to automated reads; no indexed Postward result found via web search. Verify manually before submitting. |
| Smithery | https://smithery.ai | none found | Search redirects; site notice says the Smithery MCP Proxy/managed identity shut down 2026-10-31. Verify before spending effort there. |

### Root cause of stale metadata

The GitHub repository description for `postward-cc/postward-creative-mcp` is
still the old product copy ("Local-first MCP server for AI media generation
and video editing — your machine, your files, your API keys…") and its topics
include `image-generation`. Auto-indexers (Glama, LobeHub, MCP Toplist, …)
scrape this. Update the repo description/topics (owner-gated) and claim the
Glama listing so fixes propagate.

## Listing artifacts in this repo

- `server.json` — official MCP Registry record for `cc.postward/creative-mcp`.
- `package.json` — `mcpName: "cc.postward/creative-mcp"` plus version
  `0.6.1`. Required: the Registry verifies npm package ownership by matching
  `mcpName` in the published package's `package.json` to the `server.json`
  name. `@postward-cc/creative-mcp@0.6.0` is already on npm without
  `mcpName` and cannot be changed, so a new release (0.6.1) is required.
  `0.6.1` is used because it is not on npm and not used by an existing git
  tag (tags `v0.7.0` and `v0.8.0` already exist in this repository).
- `Dockerfile` — runtime image carries the label
  `io.modelcontextprotocol.server.name="cc.postward/creative-mcp"`,
  required for the `oci` package entry's ownership verification.
- `README.md`, `llms.txt` — user-facing disambiguation from postwardapp.com.

### Registry fields

- `name`: `cc.postward/creative-mcp` (reverse-DNS of `postward.cc`)
- `title`: `Postward Creative MCP — Local Video & Image Editing`
- `description`: `Local offline video/image editing by Postward (postward.cc). Edits only, never uploads.` (87 chars; registry limit 100)
- `version`: `0.6.1`
- `websiteUrl`: `https://postward.cc`
- Packages: npm `@postward-cc/creative-mcp@0.6.1` and OCI
  `ghcr.io/postward-cc/creative-mcp:v0.6.1` (both stdio).

## English directory copy

Use these verbatim or trimmed; keep `postward.cc` and the read-later
disambiguation.

**Name:** Postward Creative MCP (postward.cc)

**Tagline:** Local, offline video and image editing by Postward (postward.cc).

**Short (≤ 160 chars):**
Edit video and images locally with ffmpeg and ImageMagick — offline, no keys, no uploads. By Postward (postward.cc), not the read-later app at postwardapp.com.

**Medium (directory summary):**
Postward Creative MCP is the local-first MCP server from Postward (postward.cc), the agent-first publishing platform. It edits video and images on your own machine with ffmpeg and ImageMagick — trim, concatenate, subtitle, watermark, crop, transcode, resize, convert — driven by natural language. It runs 100% offline with no API keys, no account, no uploads and no watermark, and it never publishes. AI generation, asset storage, team review, scheduling and social publishing live in Postward's hosted MCP at postward.cc. Not affiliated with postwardapp.com, the separate read-later app that also uses the name Postward and lists its own MCP server.

**Long (for directory submissions that ask for detail):**
Postward Creative MCP is an open-source (MIT) Model Context Protocol server for editing media on your own computer. Connect it to Claude, ChatGPT, Cursor, Codex or any MCP client and ask in plain language: trim a clip, burn subtitles, add a watermark, crop or flip, make a GIF, extract audio, change speed, overlay text, resize or convert images. All editing happens locally through ffmpeg and ImageMagick inside a Docker image; the server makes zero network calls, needs no API key or account, adds no watermark, and never uploads or publishes your media. Outputs are plain local files with SHA-256 checksums. The optional `prepare_for_postward` tool formats file metadata for a handoff to Postward (postward.cc), the publishing platform whose hosted Postward MCP handles AI generation, storage, review, approval, scheduling and publishing. This project is by Postward (postward.cc) and is unrelated to postwardapp.com, a read-later app that publishes a different "Postward" MCP server for saved articles and notes.

## Namespace proof: claiming `cc.postward`

The Registry ties the server name prefix to the authentication method:

- **Domain-based auth** (DNS TXT or HTTP well-known) grants the reverse-DNS
  namespace of the verified domain. `postward.cc` → **`cc.postward`**.
- **GitHub auth** grants only `io.github.<username>/*` for the device flow;
  the org namespace `io.github.postward-cc/*` cannot be published with the
  interactive device flow (registry issue #1468) and needs a PAT with
  `read:org` or GitHub Actions OIDC.
- `cc.postward` therefore requires **domain-based proof for `postward.cc`**
  — GitHub org membership is not sufficient, and the namespace cannot be
  claimed by anyone without control of postward.cc's DNS or web root.
- Current state of `postward.cc` (checked 2027-01-01): apex TXT records are
  `google-site-verification=…` and `v=spf1 a:mailu.postward.cc ~all`; no
  `v=MCPv1` record exists. `https://postward.cc/.well-known/mcp-registry-auth`
  returns 404.

**Required proof (owner-gated, DNS — recommended):** add one TXT record on
the **apex** `postward.cc` (not `_mcp.postward.cc`):

```
postward.cc. IN TXT "v=MCPv1; k=ed25519; p=<PUBLIC_KEY>"
```

Generate the Ed25519 keypair and the record value locally with OpenSSL 3+
(commands in [step 4](#4-namespace-proof-dns-txt-and-login)); the private key
stays with the owner (for example `~/.config/postward/mcp-registry-key.hex`,
mode 600) and is never committed, pasted into the issue, or printed in logs.
If the key is rotated, remove the previous apex `v=MCPv1` TXT record first —
a stale record is tried first and fails verification.

Alternative domain proof (HTTP): host
`https://postward.cc/.well-known/mcp-registry-auth` containing
`v=MCPv1; k=ed25519; p=<PUBLIC_KEY>` and run
`mcp-publisher login http --domain=postward.cc --private-key-file=…`. DNS is
preferred: one record, no web deploy.

The hosted **Postward MCP** (postward.cc, remote) must be listed separately
under its own name (for example `cc.postward/postward`) with a `remotes`
entry; its remote URL and auth header schema come from the hosted service's
owner, not from this repository. Same namespace proof covers it, but it needs
its own `server.json` and `mcp-publisher publish`.

## Directory phase status (2027-01-01)

| Directory | Action taken | State |
|---|---|---|
| Glama (server listing) | Claim flow with the owner's GitHub session; `glama.json` declared in PR #44 | Account connected as `@mvallebr`; maintainer access waits for `glama.json` on the default branch, then Verify/re-sync and edit the profile (description/categories). |
| Glama Connectors (registry) | None | `cc.postward/creative-mcp` not indexed yet; connector search still returns only `com.postwardapp/postward`. |
| mcpservers.org | Free submission form | Accepted: "Review within 2 weeks"; registry name, repo URL and public contact (`hello@postward.cc`) supplied. |
| allMCPservers | Registry lookup | "It isn't listed yet"; the site ingests the Official MCP Registry hourly and saved the contact email. No manual step. |
| MCP Toplist | None (avoid duplicate) | Existing auto-listing `postward-creative-mcp` (#229808, source `glama_ai`); official identity `cc.postward/creative-mcp` merges by name. Duplicate submission deliberately avoided. |
| awesome-mcp-servers (punkpeye) | PR opened | https://github.com/punkpeye/awesome-mcp-servers/pull/25880 adds the server under Multimedia Process with the Glama badge; our README carries the required backlink. |
| LobeHub | Not attempted | Listing exists but shows 0.1.1 "Media Generation". Update needs human-only `lhm login` and `lhm github connect` (the publisher docs forbid automating them), then `lhm plugin init/update` with `lhm.plugin.json`. Owner-gated. |
| PulseMCP | Blocked | Submission needs an AI catalog URL; `https://postward.cc/.well-known/ai-catalog.json` is 404. Publish the catalog in the website repo, then POST its URL to `https://www.pulsemcp.com/submit` (no account needed). |
| mcp.so | Not submitted | Free submission is gone; the form offers paid Standard Listing ($69) or Launch Boost ($99) only. Payment/owner decision. |
| ConnectorCrew | None | Directory is read weekly from public sources; only the postwardapp entry exists today. Ours should appear after the weekly refresh. |
| Smithery | Skipped | The site announces the MCP Proxy/managed identity shutdown of 2026-10-31. |
| Hosted Postward MCP | Out of scope | Needs its own `cc.postward/...` server.json with `remotes` and its own publish. |

## Submission order

### 1. Review and merge (owner) — gate

- Owner reviews and approves this commit; push/PR/merge are owner-gated.
- Files: `server.json`, `package.json` (`mcpName`, version 0.6.1),
  `Dockerfile` (OCI label), `README.md`, `llms.txt`,
  `docs/mcp-registry-listing.md`.

### 2. Release `v0.6.1` (owner) — gate

Why first: the Registry checks package ownership against **published**
artifacts; npm 0.6.0 lacks `mcpName` and the 0.6.0 image lacks the label.

- Push tag `v0.6.1` on the approved commit. The existing `Release` workflow
  publishes npm `@postward-cc/creative-mcp@0.6.1` (trusted publishing) and
  images `ghcr.io/postward-cc/creative-mcp:v0.6.1` / `:latest`.
- Verify published artifacts (no secret needed):

```bash
npm view @postward-cc/creative-mcp@0.6.1 mcpName version
# expect: cc.postward/creative-mcp and 0.6.1

docker pull ghcr.io/postward-cc/creative-mcp:v0.6.1
docker image inspect ghcr.io/postward-cc/creative-mcp:v0.6.1 \
  --format '{{json .Config.Labels}}'
# expect io.modelcontextprotocol.server.name=cc.postward/creative-mcp
```

### 3. Pre-flight validation (anyone, local, no login)

```bash
mcp-publisher validate server.json --offline
```

(`--online` checks published packages/checksums and requires a logged-in
publisher; run it after step 2 if desired.)

### 4. Namespace proof: DNS TXT and login (owner) — gate

Owner runs locally; keep the key file outside the repo:

```bash
umask 077
openssl genpkey -algorithm Ed25519 -out key.pem
PUBLIC_KEY="$(openssl pkey -in key.pem -pubout -outform DER | tail -c 32 | base64)"
echo "postward.cc. IN TXT \"v=MCPv1; k=ed25519; p=${PUBLIC_KEY}\""

KEY_FILE="$HOME/.config/postward/mcp-registry-key.hex"
mkdir -p "$(dirname "$KEY_FILE")"
openssl pkey -in key.pem -noout -text | sed -n '/priv:/,/pub:/p' | sed '1d;$d' | tr -d ' :\n' > "$KEY_FILE"
chmod 600 "$KEY_FILE"
rm key.pem   # or store securely outside the repo
```

- Add the printed TXT record at the apex of `postward.cc` (DNS provider /
  Cloudflare dashboard), wait for propagation and confirm with
  `dig +short TXT postward.cc` (or a DNS-over-HTTPS query).
- Log in (requires the TXT record to be visible):

```bash
mcp-publisher login dns --domain=postward.cc --private-key-file="$KEY_FILE"
```

Never commit `mcp-registry-key.hex`, `key.pem`, or the emitted `mcp-publisher`
token (`~/.mcp-publisher/…`).

### 5. Publish to the official Registry (owner) — gate

```bash
mcp-publisher wait-for-npm server.json --timeout=10m   # optional, avoids stale login
mcp-publisher login dns --domain=postward.cc --private-key-file="$KEY_FILE"
mcp-publisher publish server.json
```

Verify:

```bash
curl -s 'https://registry.modelcontextprotocol.io/v0/servers?search=cc.postward' | jq '.servers[] | {name: .server.name, title: .server.title, version: .server.version, packages: [.server.packages[]?.identifier]}'
curl -s 'https://registry.modelcontextprotocol.io/v0/servers?search=postward' | jq -c '.servers[] | {name: .server.name, title: .server.title, desc: .server.description}'
```

Expected: `cc.postward/creative-mcp` active alongside `com.postwardapp/postward`,
with titles/descriptions that tell the two apart. Record the redacted
evidence on issue #42.

Publish the hosted **Postward MCP** entry separately (owner): same namespace
login, its own `server.json` with `cc.postward/postward` and its `remotes`
URL/auth metadata. Do not reuse this repo's `server.json`.

### 6. Repository metadata (owner) — gate

The old GitHub description is what directories scrape:

```bash
gh repo edit postward-cc/postward-creative-mcp \
  --description="Local-first MCP server for offline video and image editing (ffmpeg/ImageMagick) by Postward (postward.cc) — edits only, never uploads or publishes." \
  --homepage="https://postward.cc" \
  --add-topic=ffmpeg --add-topic=image-processing --add-topic=video-editing \
  --add-topic=mcp --add-topic=model-context-protocol --add-topic=offline --add-topic=local-first
```

Remove stale topic `image-generation` via the GitHub UI (or `gh api` topic
replace). The authoritative short copy is also in this repo's README and
`server.json`.

### 7. Directory cleanup and submissions (owner) — gate

Do not touch postwardapp.com listings.

1. **Glama — claim the existing listing**
   (https://glama.ai/mcp/servers/postward-cc/postward-creative-mcp):
   sign in with GitHub, claim it, set description to the Medium copy above,
   category to video/image editing, refresh tools from the repo so the
   obsolete generation/provider-key tools disappear. Glama connectors
   (https://glama.ai/mcp/connectors) auto-ingest the official Registry, so
   `cc.postward/creative-mcp` should appear after step 5.
2. **Auto-index mirrors** — MCP Toplist, M8ven, LobeHub, npm.io: wait for
   re-crawl after steps 5–6; if still stale after a few days, submit the
   correction/copy via each site's contact or submit form.
3. **Directories with no Postward entry yet** — submit using the Medium/Long
   copy: PulseMCP (https://www.pulsemcp.com/submit), mcp.so, mcpservers.org,
   allMCPservers, ConnectorCrew, MCP Toplist, LobeHub. For Smithery, verify
   first whether it still accepts server listings after the 2026-10-31
   proxy shutdown. Prefer directories that ingest the official Registry or
   `server.json` (Glama, PulseMCP, Smithery historically) so future releases
   propagate automatically.
4. **postwardapp.com listings** — leave untouched; if a directory wrongly
   attributes this package to postwardapp.com or uses the bare title
   "Postward MCP server" for our product, submit a correction naming
   `Postward Creative MCP (postward.cc)`.

### 8. Post-publish verification (owner or coder)

- Official Registry: searches above show both entries; `cc.postward/creative-mcp`
  active with npm + oci packages and version 0.6.1.
- npm: `npm view @postward-cc/creative-mcp@0.6.1 mcpName` → `cc.postward/creative-mcp`.
- Docker: label present on `ghcr.io/postward-cc/creative-mcp:v0.6.1`.
- Glama connector page for `cc.postward/creative-mcp` appears; the
  `postward-cc/postward-creative-mcp` server page shows current edit-only
  description.
- Record redacted evidence (URLs, registry JSON fields) on issue #42.

## Owner gates

- Approve the artifact commit; push/PR/merge (owner executes).
- Bump/tag release `v0.6.1` and let CI publish npm + GHCR (owner).
- Add DNS TXT record on `postward.cc` apex (or host `.well-known/mcp-registry-auth`).
- `mcp-publisher login dns` / `publish` (owner runs in its own terminal;
  private key and token stay local).
- Update GitHub repo description/topics.
- Claim/update Glama listing and submit to directories.
- Provide the hosted Postward MCP remote URL/auth details for its separate
  `cc.postward/postward` entry.

## Risks and open items

- Registry is in preview; schemas/search API can change (schema pinned to
  `2025-12-11`).
- `com.postwardapp/postward` is titled "Postward" and will keep appearing for
  a bare "Postward" search; we mitigate with product-specific titles,
  postward.cc in every description, and claimed listings — we do not modify
  their record.
- Glama/LobeHub/mirrors may keep stale metadata until claimed/re-crawled;
  GitHub repo description update is the upstream fix.
- PulseMCP and Smithery could not be searched reliably from this environment
  (403 / redirects); verify in a browser before submitting.
- Hosted Postward MCP listing is not prepared here: its remote URL and header
  schema are outside this repo.
- Unrelated drift noticed: `llms.txt` referenced the retired image path
  `ghcr.io/postward-cc/postward-creative-mcp` (fixed in this commit);
  `README.md` still says "Node.js 22+" while `engines.node` is `>=26` —
  left untouched.
- Never store private keys, registry tokens, directory credentials or
  personal data in the repository, logs or issue comments.
