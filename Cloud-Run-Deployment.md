# Cloud Run Deployment

## Deploy command

```bash
gcloud run deploy md-drive-editor \
  --project=md-editor-506510 \
  --region=europe-west1 \
  --source=. \
  --service-account=md-drive-editor-run@md-editor-506510.iam.gserviceaccount.com \
  --set-env-vars="GOOGLE_CLIENT_ID=930225923455-bvn0bk8pbhdtn8dljqcan3tkq129g5ad.apps.googleusercontent.com,GOOGLE_REDIRECT_URI=https://md.flyhub.ltd/auth/callback,APP_BASE_URL=https://md.flyhub.ltd" \
  --set-secrets="GOOGLE_CLIENT_SECRET=google-client-secret:latest,SESSION_SECRET=session-secret:latest" \
  --allow-unauthenticated
```

`--source=.` triggers a Cloud Build build from the repo's `Dockerfile` and
deploys the resulting image, no manual `docker build`/`docker push` step
needed. Re-running the same command redeploys the current working tree as a
new revision.

## Service account

Runs under a dedicated service account,
`md-drive-editor-run@md-editor-506510.iam.gserviceaccount.com`, instead of the
broad default compute service account. It holds only:

- `roles/datastore.user` (Firestore read/write for OAuth tokens)
- Secret Manager accessor on the two secrets below

## Secret Manager

- `google-client-secret` — OAuth client secret
- `session-secret` — signing key for the session cookie

Both are referenced via `--set-secrets`, never stored as plain environment
variables. The OAuth client ID and the app's own base URL/redirect URI are
not secret and go through `--set-env-vars` instead.

## Firestore

OAuth tokens are stored in Firestore (`oauth_tokens` collection,
`server/tokenStore.js`), not a local file — see
[GCP Project Setup](GCP-Project-Setup) for why.

## `--allow-unauthenticated`

Required so real users hitting `/open`, `/new`, and `/auth/callback` directly
from their browser (with no Cloud Run IAM identity token) can reach the
service. This runs into an org policy restriction — see
[Custom Domain](Custom-Domain) for the required override.
