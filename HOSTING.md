# Pairlo hosting

Last updated: 2026-12-26 (Asia/Hong_Kong).

## Public Job Collector preview

[Open Job Collector](https://pairlo-job-collector.vercel.app/) for independent partner testing. The dedicated `pairlo-job-collector` Vercel project uses the Hong Kong function region. Production deployment `PRIVATE_DEPLOYMENT_ID` reached READY on 26 December Hong Kong time. The 12-file release SHA256 is `e9ecabac241584aed98337b5ab022da27688f0ebffb729d8245479d3267e7be1`. The local workspace has no Git source commit.

With Node 24 and the parent and collector dependencies installed, run `npm --prefix collector test` and `npm --prefix collector run build:public`. The latter prepares `.local/collector-public.json` without publishing. It contains only the browser assets, robots policy, two bundled functions, deployment configuration and dependency manifests. Publish that reviewed file list to the collector project only when authorized. Do not upload the full workspace, secrets, benchmark files, documents or local cache.

Anyone with the URL can search. Indexing is discouraged. Each same-origin POST accepts up to 8 KiB of query fields. Per function instance and five-minute window, each visitor address gets up to eight LinkedIn searches and four public feed searches. Concurrent calls are bounded per instance. These controls are best effort. Provider quotas also apply. Responses request private, no-store caching. Only shared public feed inputs use temporary disk caching. Search criteria for LinkedIn go to [Parallel](https://parallel.ai/mcp). Each user sees their own results. Selected bookmarks stay in browser storage on this origin.

The hosted feed view covers Open-Apply metadata, Jobicy and Hong Kong open data. The local edition retains direct employer checks, additional sources, deep searches and saved file imports. No paid fallback, scheduler, database connection or Apify token is configured for the preview. See [testing](TESTING.md).

## Public design demo

The `pairlo-design-review` Vercel project opens Roles, Candidates, Clients and Job Search without sign-in. Choose **New search** in Job Search to run a live LinkedIn search through Apify. The preview keeps searches and edits in the browser until a full reload. [Open Job Search](https://pairlo-design-review.vercel.app/preview/job-search).

Run `npm run build:demo` to generate `.local/demo-dist`. The release publishes `index.html`, `robots.txt`, `assets/`, `candidate-icons/` and `workspace/` under `public/`. Bundle `server/preview-job-search.ts` for Node as `api/preview-job-search.mjs` and use `vercel.demo.json` as `vercel.json`. The 23 December release is production deployment `PRIVATE_DEPLOYMENT_ID`.

Set `APIFY_TOKEN` and `PAIRLO_UAT_RUN_SECRET` as production-only Vercel secrets. Search starts use a same-origin POST. A separate GET uses a signed receipt to check the run across function invocations. Hosted runs use the Actor's default timeout and the results available from LinkedIn, with no Pairlo cap on listings or cost. Three- and five-day searches apply the posting window in the LinkedIn URL. Large responses stream the results with their descriptions. The results show the Apify cost and refresh the usage separately while posting charges settle. On each function instance a visitor can start five searches per five-minute window. See [verification](TESTING.md) and the [Actor input documentation](https://apify.com/curious_coder/linkedin-jobs-scraper/input-schema).

## Private workspace deployment

| Item | Verified state |
| --- | --- |
| Provider / account | Vercel / PRIVATE_VERCEL_SCOPE |
| Project | pairlo-poc · prj_GUrYXO2LtARlSgbAeJApO4q6YDAz |
| Deployment | PRIVATE_DEPLOYMENT_ID · READY · production target |
| Exact build | https://pairlo-poc.vercel.app |
| Stable provider URL | https://pairlo-poc.vercel.app |
| Source | Unversioned local application workspace; app Git is not initialized. The separate GitHub docs hub does not contain or deploy application source. |
| Build | Node 24.x, npm ci, npm run build, dist output |
| Source manifest | 82 files; SHA256 adf619921cf70ec6f9bab7650ab223461ec93c970b5494185102058a8206c966 |
| Backend | Existing SUPABASE_PROJECT_REF Supabase project, Singapore |
| Custom domain | Pending the user's exact GoDaddy-managed hostname |

The deployment API's first deployment was assigned the production target and provider aliases. The returned state is recorded above; it is not a separate staging environment. The Vercel region in the deployment metadata is static hosting/build placement, not a move of the Supabase database.

Vercel Authentication remains enabled with the existing all_except_custom_domains scope. An unauthenticated request to the exact build redirects to Vercel access. A connector-created 23-hour review link was used privately for the agent's browser check; its token is not stored in source or this document. It expires at 2026-11-06 09:16 Asia/Singapore. This grants access to the frontend, not a Supabase workspace. Pairlo still requires a separate approved account.

The source upload used an explicit frontend allowlist. .env files, .local, outputs, node_modules, database migrations and project documents were excluded. The tracked .vercelignore provides the equivalent boundary for a future CLI source upload. Only VITE_SUPABASE_URL and VITE_SUPABASE_PUBLISHABLE_KEY are browser configuration; both configured values were found in the hosted bundle. No privileged-key/private-key pattern was found in the uploaded source or hosted bundle.

## Verified hosting boundaries

- HTTPS, HSTS, CSP, frame denial, MIME protection, referrer and permissions headers are present. The CSP permits the existing Supabase origin without broadening scripts/styles.
- Root and direct company/role/placement/import paths return the SPA. The deployed JavaScript/CSS filenames match the tested local build. This HTTP check does not establish signed-in business behavior.
- All three templates return the Excel MIME type and expected byte lengths. robots.txt and X-Robots-Tag exclude indexing; access is enforced separately by Vercel/Supabase.
- Hosted public signup and anonymous Auth remain disabled. Anonymous Data API reads of company/candidate/file/placement/import data return 401. Both normal and public CV object paths reject anonymous access.
- The user privately signed into the primary-host native panel, and engineering independently verified its Companies page. The approved task [Batch 7 hosted persistence check (POC test)](https://pairlo-poc.vercel.app/tasks/f0454295-ba39-4350-b6b0-f108aadf6ae4) was created through the hosted UI and survived full reload. Its unsaved draft guard retained the entered text; it is listed exactly once.
- Hosted saved CRM/ATS/commercial/import records, canonical application links, private 701-byte PDF download, duplicate/invalid import checking, formatted-phone search, report counts and restored HK/blank-industry/HKD defaults pass. Warning/error browser logs are empty. Fresh hosted writes cover the one approved task; other write flows retain prior local/live database evidence. Final-domain Auth URLs and actual partner use remain pending.

## Connect the supplied domain

1. Confirm the exact hostname and inspect its current authoritative DNS. Prefer the user's chosen subdomain when the root already serves another site. Do not infer a domain from its availability or buy/transfer it.
2. Add that hostname to this project. Use the exact DNS/ownership records returned for it; do not assume a universal A/CNAME target or force-detach another project.
3. Inspect the existing GoDaddy zone before adding the specific records. Preserve unrelated website, MX, SPF, DKIM and verification records. The connected GoDaddy plugin exposes domain search/availability, not existing-zone management; use an authorized dashboard session or provide the exact records for the user to enter.
4. Verify authoritative resolution, Vercel ownership/configuration, issued HTTPS and the intended deployment on the hostname. A saved DNS change alone is not acceptance.
5. Set Supabase Authentication → URL Configuration → Site URL to the final HTTPS origin. Add only the exact intended return URLs if a redirect-based Auth flow is introduced, keeping required local development URLs. Do not add a wildcard covering unrelated Vercel apps. The POC uses password sign-in with detectSessionInUrl disabled; SMTP/OAuth/reset links are not configured.
6. Verify the hosted browser journey again on the final origin. Authentication is origin-specific, so the user signs in privately there once. Keep Vercel's existing protection settings; the current custom-domain exception still leaves Pairlo Auth, operator approval and owner RLS in force.

The connected Supabase tools do not expose hosted Auth user/settings management. Use an authorized dashboard session or ask the owner to make the exact configuration change; do not retrieve a privileged token/password to automate around this limit.

## Partner access and review

The user must identify the partner email before provisioning. Follow the owner-created, confirmed email/password account plus operator approval procedure in README.md. Password entry/credential delivery belongs to the owner and tester; do not send invitations or credentials through this chat. Do not grant access to an inferred person.

Each tester has isolated records. A new partner account starts empty and cannot see the owner's existing sample records. Shared agency data is outside the POC. Use PARTNER_REVIEW.md to walk through a fresh account or to review the owner's labelled fixtures with the owner present. Actual partner use and feedback are still required for final acceptance.

## Future updates and recovery

Keep source and project documentation together. Before publishing an authorized update, inspect current local changes, run npm run check and npm run format:check, inspect public configuration and use the exact project/team above. Do not upload an entire working folder or its local credentials. Reconcile an uncertain deployment by listing deployments before retrying it.

For a later release, stage and verify a production build before assigning the final domain. Record its returned deployment ID, source revision/manifest and verification. Do not promote a preview under the assumption it is the same production build: production environment variables may rebuild it.

The current release is the first deployment, so there is no earlier Vercel release to roll back to. A later rollback changes the frontend only; it does not undo Supabase records/migrations. Never reset the hosted database to recover a frontend release. No new schema migration was needed for Batch 7 hosting.

Vercel runtime logs do not monitor this static app's direct browser-to-Supabase calls. Use browser error evidence plus Supabase diagnostics for those failures. No external monitoring/drain integration has been added to the POC.
