# OAuth and Marketplace SDK

## OAuth consent screen

Type: **Internal** (single-org, `flyhub.ltd`).

Scopes:

- `openid`, `email` — identify the signed-in user
- `https://www.googleapis.com/auth/drive.file` — per-file access, granted only
  for files the user explicitly opens through this app, never blanket Drive
  access
- `https://www.googleapis.com/auth/contacts.readonly` — personal contacts, for
  share-dialog autocomplete (People API `searchContacts`)
- `https://www.googleapis.com/auth/directory.readonly` — domain directory, for
  share-dialog autocomplete (People API `searchDirectoryPeople`)

The last two were added after the app already existed, to support
autocomplete suggestions in the share dialog. Adding a scope to an already
configured consent screen is done from **Google Auth Platform → Data access →
Add or remove scopes**; that specific screen renders inside a closed shadow
DOM in some Console builds, which blocks scripted automation of it — expect
to add scopes there by hand.

## OAuth client

Web application client `FlyHub-MD-editor`. Authorised redirect URI:

```
https://md.flyhub.ltd/auth/callback
```

Client ID and secret are also kept locally in `data/oauth-client.json`
(gitignored) for local development; in production they're injected via env
var (client ID) and Secret Manager (client secret) — see
[Cloud Run Deployment](Cloud-Run-Deployment).

## Marketplace SDK → App configuration

This is what makes the app appear in Drive's "Open with" and "New" menus.

- **Open URL**: `https://md.flyhub.ltd/open`
- **Create URL**: `https://md.flyhub.ltd/new`
- **MIME types**: `text/markdown`, `text/plain` (and the other editable types
  the backend accepts — see the repo README for the full list)
- **Extensions**: `md`, `txt`
- **Application icon**: uploaded PNG, shown next to the app in Drive's Open
  with menu

Saved as **draft**. App visibility is **Private + Unlisted**, which Google
locks in permanently after the first save — it cannot be changed later.
Marketplace *Store listing* (category, card banner, screenshots) was
deliberately skipped: that's only needed for browsing/installing from the
Marketplace catalog UI, and a Private+Unlisted app installs via direct
Drive integration without it.

### Two checkboxes that matter, both easy to miss

**"Shared drives support"** — a separate declaration from anything in code.
Without it checked, Drive never offers this app in "Open with" for files that
live on a Shared Drive, no matter what the backend does with
`supportsAllDrives: true` on its API calls. See
[enable-sdk](https://developers.google.com/workspace/drive/api/guides/enable-sdk)
and
[enable-shareddrives](https://developers.google.com/workspace/drive/api/guides/enable-shareddrives).

**"Automatically show OAuth 2.0 consent screen when users open my application
from Google Drive"** — leave this **unchecked**. It is a deprecated,
Drive-initiated OAuth flow where Drive itself makes the authorization request
using the app's Open URL as the `redirect_uri`. That URL is not in the OAuth
client's list of authorised redirect URIs, so checking this box produces a
`redirect_uri_mismatch` error on every "Open with" attempt. Google's own docs
say plainly: don't check this box. See
[Critical Bugs Found](Critical-Bugs-Found) for how this manifested here.

Console UI note: the Store listing form in particular did not reliably
persist changes made via scripted form-filling (it showed `ng-dirty ng-valid`
but reverted on a real page reload) — real, manual clicks were needed for
that page. App configuration, by contrast, saved reliably either way.
