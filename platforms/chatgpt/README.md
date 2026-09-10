# VOSU in ChatGPT

ChatGPT plugins are listed in the **Plugins Directory** (shared by ChatGPT and Codex).
There is a real review-and-publish pipeline, run through OpenAI's portal — not through
a file in this repo.

That is the key structural point: **you submit a server URL plus listing metadata via a
web portal.** There is no `ai-plugin.json` and no package to build here. The plugin is
the VOSU MCP server already deployed at `https://vosu.ai/mcp`.

## Where to submit

1. Portal: **`platform.openai.com/plugins`** → **Create plugin**
2. Review by OpenAI
3. **You** publish after approval — approval does not auto-publish
4. Appears in the Plugins Directory

## Prerequisites (do these first — they gate everything)

- **Permissions**: your account needs **Apps Management → Write** on the OpenAI org
  (`api.apps.write` to submit, `api.apps.read` to view status).
- **Identity verification**: every public submission requires a verified individual or
  business identity, completed in organization settings.

## What VOSU already satisfies

| Requirement | Status |
|---|---|
| Publicly accessible MCP server (no localhost/tunnels) | `https://vosu.ai/mcp` |
| MCP Apps UI on the current standard (`_meta.ui.resourceUri`) | `src/pages/api/mcp/index.ts` |
| `text/html;profile=mcp-app` resource mime type | `APP_MIME_TYPE` in `src/lib/mcp/apps.ts` |
| CSP naming exact domains for UI components | `_meta.ui.csp` per widget in `apps.ts` |
| OAuth for authenticated tools | OAuth 2.1 + PKCE + CIMD |

## What still needs building

Both live in the **`marketingphotosai`** repo, not here.

### 1. Domain verification endpoint

Serve the verification token at:

```
https://vosu.ai/.well-known/openai-apps-challenge
```

There is no `.well-known` API directory yet — the existing `/.well-known/*` routes are
rewrites in `next.config.ts` (`oauth-protected-resource`, `oauth-authorization-server`).
Add this one the same way.

### 2. A demo account for reviewers

Reviewers must be able to sign in with credentials that:

- need **no MFA, no SMS code, and no email verification**
- work from outside a corporate network
- have enough credits to run the test cases

Create a dedicated VOSU demo account and keep it funded. Expired or gated credentials
are one of the most common rejection reasons.

### 3. Cloudflare: let automated clients reach the public pages

`https://vosu.ai/` currently answers **403 with `cf-mitigated: challenge`** to
non-browser clients. The WAF skip rule covers `/mcp` and `/.well-known/*` (both return
200), but not ordinary pages — so the privacy policy and terms URLs submitted with the
listing are unreachable to any automated check.

Add at least `/policy/*` to the skip rule, and `/.well-known/openai-apps-challenge`
once it exists. "Connection failures during automated testing" is the top rejection
reason.

## Already done

- ✅ **`openWorldHint` on every tool.** All eight registered tools now declare
  `readOnlyHint`, `destructiveHint` and `openWorldHint` explicitly. The two spending
  tools are `destructiveHint: true, openWorldHint: true`; `upload_media` is
  deliberately neither read-only nor destructive.
- ✅ **Output schemas.** `McpTool` gained an optional `outputSchema`, `McpToolResult`
  gained `structured`, and the dispatcher publishes the schema in `tools/list` and
  emits `structuredContent` on results. Declared on `check_balance`, `show_images`,
  `show_videos`, `show_media`, `generate_image` and `generate_video_model`.
  `get_generation_status` and `upload_media` are intentionally left off — their result
  shapes vary per branch, and a declared schema must be satisfied on every non-error
  path.

## Also required in the submission form

- Listing: name, short and long description, logo, category, website / support /
  privacy policy / terms URLs
- **5 positive test cases** with expected behaviour
- **3 negative test cases** showing safe refusals
- Starter prompts showing realistic workflows
- Release notes
- Countries/regions where the plugin should be available

## Known rejection reasons to design against

1. Connection failures during automated testing (bad URL, expired demo credentials)
2. Test case output not matching what was declared
3. Annotations that misdescribe behaviour (e.g. a spending tool marked read-only)
4. Returning PII, internal identifiers, session ids, or secrets beyond what the user
   needs — VOSU's `scrubDeep` and the sanitize layer already target this
5. Going inactive or unstable after listing

## Note on the legacy alias

`_meta["openai/outputTemplate"]` still works for existing integrations, but OpenAI's
guidance is that it **should not be used for new implementations**. VOSU uses
`_meta.ui.resourceUri`, which is current. Do not add the alias.
