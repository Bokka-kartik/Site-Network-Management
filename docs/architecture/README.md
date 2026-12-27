# Two kinds of examiner assignment

[Open the simulation](walkthrough.html) · [View the diagram](overview.svg)

Select a component to inspect its role and source. **Play** follows each transfer and **Pause** holds its position. With reduced motion enabled, follow the highlighted arrow and the sender and recipient named beneath it.

Download the raw HTML and open it locally. Choose **Study**, **Site only** or **Closed site**. Select any row, advance with **Step** or use **Play** and **Pause**. **Reset** restarts the selected path. Use Tab to reach the controls, arrow keys to change paths and Enter or Space to select a step. The simulation makes no requests and opens no database.

Source snapshot for `main` at [`dc840a5d0b333b57e2884f08ccdb28680d0cb2ac`](https://github.com/Bokka-kartik/Site-Network-Management/tree/dc840a5d0b333b57e2884f08ccdb28680d0cb2ac). Relative links follow this checkout.

## From the browser to the database

1. The [Sites page](../../Study_Frontend/src/pages/SitesPage.jsx#L251-L294) offers two admin controls. [Apollo Client](../../Study_Frontend/src/Connection/client.js) sends the [assignment mutation](../../Study_Frontend/src/Connection/Schema_Acess.js#L120-L124). The [GraphQL schema](../../Study_Backend/Schemas.js#L152-L154) requires site and examiner IDs and makes the protocol ID optional.
2. [Apollo Server](../../Study_Backend/entrypoint.js#L12-L38) builds the request context. The [resolver](../../Study_Backend/resolver.js#L402-L406) requires `assignment_manage` through a [role lookup](../../Study_Backend/auth.js). It then reads the site status. All three examples assume permission is granted.
3. The resolver uses [SQLite helpers](../../Study_Backend/Database_Operations/helpers.js) to read and write the [relationship tables](../../Study_Backend/Database_Operations/study_relations.js#L23-L67). The site membership key has two columns. The study assignment key adds a third, `protocol_id`.

## What changes with each choice

**Study.** Choose an examiner who already belongs to the site. The [site detail query](../../Study_Frontend/src/Connection/Schema_Acess.js#L48-L54) supplies assignments and certificate dates for the browser’s filter. The [server check](../../Study_Backend/resolver.js#L407-L426) independently requires a matching certificate with `expiry_date >= date('now')`. The resolver attempts the site membership with `INSERT OR IGNORE` before checking that the study belongs to the site. Only then does it insert the three-way link. It recalculates study and site status and logs activity for the study, site and examiner.

**Site only.** The [unassigned list](../../Study_Backend/resolver.js#L207-L212) excludes existing members. Without a protocol ID, [the same resolver](../../Study_Backend/resolver.js#L402-L431) skips the certificate and study steps. It adds the site membership, [recalculates site status](../../Study_Backend/resolver.js#L30-L62) and logs site and examiner activity. A new member alone does not make a site active.

**Closed site.** Try the site-only action on a closed site. The [status check](../../Study_Backend/resolver.js#L402-L406) raises an error before either assignment write. The [Sites page callbacks](../../Study_Frontend/src/pages/SitesPage.jsx#L63-L70) display the error. On success the page instead confirms the assignment, refetches the list and requests details for the expanded site with a [cache-first query](../../Study_Frontend/src/pages/SitesPage.jsx#L47-L50).
