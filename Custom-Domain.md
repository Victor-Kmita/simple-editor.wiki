# Custom Domain

The Cloud Run service's default URL
(`https://md-drive-editor-930225923455.europe-west1.run.app`) is mapped to
`https://md.flyhub.ltd` via a Cloud Run **domain mapping**.

DNS: a `CNAME` record for the `md` subdomain pointing to
`ghs.googlehosted.com.`, set at the DNS host (CityHost.ua for this domain).
Google issues and manages the TLS certificate for the mapped domain
automatically once the CNAME is verified and propagated.

The OAuth redirect URI, the Marketplace SDK Open/Create URLs, and
`APP_BASE_URL` all point at `https://md.flyhub.ltd`, not the raw
`run.app` URL — see [OAuth and Marketplace SDK](OAuth-and-Marketplace-SDK)
and [Cloud Run Deployment](Cloud-Run-Deployment).

## Org policy override (read before touching IAM here)

`flyhub.ltd`'s default Google Workspace org policy
(`constraints/iam.allowedPolicyMemberDomains`, Domain Restricted Sharing)
blocks granting `allUsers`/`allAuthenticatedUsers` IAM access anywhere in the
organisation. Cloud Run's `run.invoker` needs `allUsers` for the Drive "Open
with" flow and the OAuth callback to work: real users hit these URLs straight
from their browser, with no Cloud Run IAM identity token, so the service must
accept unauthenticated invocations at the Cloud Run layer (app-level auth is
still enforced by `requireAuth` in `server/index.js`).

This override is scoped to **this project only**:

```
gcloud org-policies set-policy <policy-yaml with allowAll:true> --project=md-editor-506510
```

The rest of the organisation keeps the default protection. Inside this
project, though, the guardrail is gone: if another resource gets added here
later, nothing stops it from being made public by accident the same way.
Keep this project scoped to just this app, and think twice before adding
anything else to it.
