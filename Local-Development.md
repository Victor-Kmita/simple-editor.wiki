# Local Development

```bash
cp .env.example .env   # fill in GOOGLE_CLIENT_ID/SECRET, SESSION_SECRET
npm install
npm run build
npm start
```

`npm run build` bundles the frontend with esbuild (CodeMirror 6, markdown-it,
and the app's own `public/src/*.js`) into `public/dist/`, with no CDN
dependency at runtime. Re-run it after any change under `public/src/`.

Firestore access locally needs Application Default Credentials:

```bash
gcloud auth application-default login
```

The OAuth client ID/secret used locally can come from `.env`, or from
`data/oauth-client.json` (gitignored) if that's how the client set up their
credentials — see [OAuth and Marketplace SDK](OAuth-and-Marketplace-SDK) for
where those values come from.

For a full round-trip test (Drive "Open with" / "New" actually invoking the
app), the app has to be reachable at its configured public URL — Drive itself
initiates those requests, they can't be simulated purely from `localhost`.
