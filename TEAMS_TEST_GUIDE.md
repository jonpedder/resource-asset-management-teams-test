# Resource Request System Teams test

This is an isolated prototype, not a production deployment. It uses existing demo
services. Approval may automatically update a demo request when verifying it;
other authorized actions can also write. Avoid unnecessary edits and credit-consuming tools.

The test Teams app opens a persistent host that signs in once and passes the
credential in memory to Operations, Approval, and Settings. All three pages are
gated until sign-in. A tab reload, restart, expiry, or other interruption can
require sign-in again. The standalone app uses its existing ArcGIS sign-in
approach; SDK credential persistence has not been verified.

The owner approved the test privacy and terms notices and developer details.
GitHub Pages projects under the same `jonpedder.github.io` origin are not
isolated security boundaries. Test with an appropriately scoped account and do
not use sensitive data without organizational approval.

The inherited `deployment/` directory is retained for review. Some scripts have
hard-coded original ArcGIS targets and can delete or update records, change
service schemas, or modify the original OAuth registration. Do not execute them
for this test. The inherited Pages workflow uploads the repository contents;
it has been changed to manual dispatch only.

## Before deployment

1. Review every proposed file, public configuration, inherited history, and
   deployment workflow. A public repository exposes retained files regardless
   of whether they are linked from the site. Do not push source history without
   separate approval.
2. Obtain separate approval for the commit, push, Pages deployment, and Teams
   installation.
3. Confirm the dedicated ArcGIS test OAuth registration includes the test site
   root, `index.html`, `approval.html`, `oauth-callback.html`, and
   `teams-oauth-callback.html` as redirects.
4. Publish the test site and confirm the approved notice URLs and
   `teams-host.html` are reachable. Do not deploy production as part of this test.

## Create and add the custom app

1. On your computer, select the three files inside `teams-app`: `manifest.json`,
   `color.png`, and `outline.png`. Compress those files into one ZIP; the files
   must be at the ZIP root, not inside a `teams-app` folder.
2. In Teams, select **Apps**, then **Manage your apps**, then **Upload an app**.
   Choose **Upload a custom app**, select the ZIP, and confirm the test name.
   Labels may vary by Teams version. If upload is unavailable, an administrator
   must allow custom app uploads or publish the package to the organization.
3. Add the app for personal use. Open **Resource Request Test**, sign in, and
   confirm Operations opens only after authentication.
4. To add a channel tab, open a channel, select **+** at the top, choose
   **Resource Request Test**, then **Save**. Each user needs their own ArcGIS
   authorization. A Teams channel does not grant ArcGIS access.
5. Test personal and standard-channel tabs in Teams desktop and browser.
   Private/shared channel support is requested by the manifest but remains
   unverified; test those separately only where tenant policy permits.

## Validation checklist

- Navigate Operations, Approval, and Settings without an extra sign-in prompt.
- Confirm each page is gated before sign-in and that sign-out closes the app.
- Check tab refresh, expiry, restart, and standalone browser behavior; record
  any required sign-in without collecting tokens, authorization codes, or raw logs.
- Verify appropriate users can access only ArcGIS data allowed by their account.
- Record environment, scenario, result, and whether private/shared channels
  were actually tested. Automated tests do not prove live Teams or service behavior.
