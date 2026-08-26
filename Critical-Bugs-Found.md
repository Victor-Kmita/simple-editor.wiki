# Critical Bugs Found

Two problems surfaced only after the first real deploy, each with more than
one layered cause. Recorded here so they don't get re-diagnosed from scratch.

## The infinite authorization loop

Opening a file from Drive kept bouncing back to the consent screen instead of
landing in the editor. Three separate causes, found and fixed in this order:

**1. Deprecated Drive-initiated OAuth flow.** The Marketplace SDK App
configuration had "Automatically show OAuth 2.0 consent screen when users
open my application from Google Drive" checked. This enables an old flow
where Drive itself initiates the OAuth request using the app's **Open URL**
as the `redirect_uri`. That URL was never in the OAuth client's list of
authorised redirect URIs, so every attempt failed with
`redirect_uri_mismatch`. Fix: uncheck that box. See
[OAuth and Marketplace SDK](OAuth-and-Marketplace-SDK).

**2. In-memory session store.** After fixing (1), the loop persisted. Cause:
`express-session` was configured with its default in-memory store. Cloud Run
can run multiple instances and can scale a service to zero between requests;
an in-memory store doesn't survive either case, so the session holding the
OAuth `state` could vanish mid-flow, bouncing the user back to login. Fix:
switch to `cookie-session`, which keeps session state in a signed cookie
instead of server memory.

**3. Missing `trust proxy`.** The loop *still* persisted after (2). Cause:
Cloud Run terminates TLS at its own proxy and forwards plain HTTP to the
container, setting `X-Forwarded-Proto: https`. Express ignores that header
unless told to trust the proxy, so it judged every request insecure. With
`cookie-session`'s `secure: true` option, that meant the session cookie was
silently never set at all — no error, just no `Set-Cookie` header, so the
OAuth state never reached the browser. Fix: `app.set('trust proxy', 1)`
before the session middleware. This was the actual root cause; confirmed
empirically by comparing `Set-Cookie` presence with and without the setting,
same request, same header.

## Shared Drive files not opening

Files on a Shared Drive either failed when opened, or the app didn't appear
in "Open with" at all. Two independent causes:

**1. Missing `supportsAllDrives` in code.** Every Drive API call that touches
Shared Drive content (`files.get`, `files.update`, `permissions.*`) needs
`supportsAllDrives: true`, otherwise the API rejects Shared Drive items
outright. Fixed in `server/drive.js`.

Note: the Drive **Revisions API** (`revisions.list` / `revisions.get`) does
not accept `supportsAllDrives` at all in the current client library types —
version history for Shared Drive files is a known gap, not an oversight.

**2. Missing "Shared drives support" checkbox.** Even with (1) fixed, the app
still never appeared in "Open with" for Shared Drive files. This is a
separate, code-independent declaration in the Marketplace SDK's Drive UI
integration settings — see
[OAuth and Marketplace SDK](OAuth-and-Marketplace-SDK). Without it checked,
Drive doesn't offer the app for Shared Drive items regardless of what the
backend supports.

## Save silently changing file type

`updateFileContent` originally hardcoded `mimeType: 'text/markdown'` on every
`files.update` call, regardless of the file's actual type. This meant saving
a `.csv`, `.json`, or `.yaml` file through the editor would silently rewrite
its Drive `mimeType` to `text/markdown` on first save. Fixed by threading the
file's real `mimeType` (read from `files.get` metadata) through to
`updateFileContent`, both on normal save and on revision restore.
