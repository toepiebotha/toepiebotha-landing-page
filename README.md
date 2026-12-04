# toepiebotha-landing-page

Public landing page and private project portal.

## Production
- Cloudflare Worker `toepie-main-hub`, source `worker.mjs`.
- Root and www use Worker routes; the hub uses a Worker custom domain.
- The public landing page retains the independent Toepie 3000 staff link.
- The hub uses Cloudflare Access and validates signed Access JWTs in the Worker. Keep workers.dev and preview URLs disabled for the portal.
- The generic source is public. Never commit private project URLs, credentials, identities or production registry contents here.

## Runtime configuration
Configure the Worker bindings `ACCESS_ISSUER`, `ACCESS_AUD`, `OWNER_EMAIL` and `PROJECTS` in Cloudflare. PROJECTS is a JSON array of objects with group, name, description and HTTPS url (or status for a project not yet connected). Optional deployment/access/repository metadata may be maintained privately. Preserve bindings on code deployment. Update code in GitHub and deploy the same version to Cloudflare; automatic deployment of this Worker is not configured.

## Adding a project
1. Locate the actual production deployment and repository. Confirm data ownership and authentication.
2. Configure an individual deny-by-default Access policy before attaching or publishing its custom domain, unless it already has independently managed authentication (e.g. staff applications). Protect or disable alternate and preview addresses as appropriate.
3. Verify unauthenticated requests are challenged, authorised access works, and existing saves/data are intact. Keep the original game hostname available where browser-local saves depend on it.
4. Update PROJECTS in the private Worker settings. Never add staff to the personal hub merely to grant access to a business application.

## Verification and rollback
Check the public home and staff link, the unauthenticated hub challenge, authenticated dashboard, and a non-existent route returning 404. For code changes retain the previous Worker version. The static index.html and Netlify configuration remain as a fallback. Removing the root/www Worker routes returns traffic to the original DNS origin; verify that origin before rollback. Do not remove existing DNS or mail records as part of portal maintenance.
