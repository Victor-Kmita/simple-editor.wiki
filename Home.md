# FlyHub Simple Editor — Deployment Wiki

FlyHub Simple Editor is a Google Workspace Drive UI integration for viewing and
editing plain-text files (`.md`, `.txt`, `.csv`, `.json`, `.yaml`/`.yml`)
directly on Google Drive, without converting them into Google Docs. Open
source frontend (CodeMirror 6, markdown-it), Node/Express backend, hosted
entirely on Google Cloud (Cloud Run) so data and hosting stay inside one
provider's perimeter.

This wiki documents the full process of standing the app up on Google Cloud,
and the non-obvious bugs found along the way.

## Pages

- [GCP Project Setup](GCP-Project-Setup) — project, region, APIs, Cloud Build permissions
- [OAuth and Marketplace SDK](OAuth-and-Marketplace-SDK) — consent screen, OAuth client, Drive UI integration
- [Cloud Run Deployment](Cloud-Run-Deployment) — deploy command, Dockerfile, Firestore, Secret Manager, service account
- [Custom Domain](Custom-Domain) — domain mapping and the org policy override it requires
- [Critical Bugs Found](Critical-Bugs-Found) — the auth-loop and Shared Drive issues hit after first deploying, and their real causes
- [Local Development](Local-Development) — running the app on a workstation

See the [repository README](https://github.com/Victor-Kmita/simple-editor#readme)
for the current feature set and code layout.
