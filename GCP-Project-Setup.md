# GCP Project Setup

Project `md-editor-506510`, org `flyhub.ltd`, region `europe-west1`. Console
links for this account need `&authuser=2` appended.

## APIs to enable

- Google Drive API (file read/write, revisions, permissions)
- People API (contacts and directory-people autocomplete in the share dialog)
- Cloud Run Admin API
- Cloud Build API (used implicitly by `gcloud run deploy --source`)
- Firestore API (Native mode, used for OAuth token storage)
- Secret Manager API

## Cloud Build permissions

`gcloud run deploy --source .` builds the container with Cloud Build behind
the scenes. On a newly created project, Cloud Build's default runtime
identity (the **default compute service account**,
`<PROJECT_NUMBER>-compute@developer.gserviceaccount.com`) does **not**
automatically have the roles it needs to build and push the image. Grant it:

- `roles/storage.objectViewer`
- `roles/logging.logWriter`
- `roles/artifactregistry.writer`

Without these, `gcloud run deploy --source .` fails during the build step.
This is a project bootstrap step, only relevant when recreating the project
from scratch — once granted, every subsequent deploy just works.

## Firestore

Native mode, region `europe-west1`, used by `server/tokenStore.js` to persist
OAuth tokens in an `oauth_tokens` collection. A local JSON file was not an
option: Cloud Run containers are stateless and can run multiple instances
concurrently or scale to zero, so any server-local file would not survive a
restart or be shared across instances.
