# Managing sites

Fleet is designed around two levels: the hub shows what is happening across the fleet, and each managed-site window is where you do the work.

## The Fleet hub

### All sites

The hub shows the connected-site manifest and network chart. Search by site, client, or notes; filter by client, tag, maintenance-plan status, or favorites; and check selected sites or install and activate OpenStation in bulk.

Each site card shows its OpenStation state, recent check time, connection type, and attention count. Select **Manage** to open or focus that site's persistent window.

### Fleet Inbox

Inbox combines work and health findings from every connected site:

- pending comments;
- draft posts;
- posts waiting for publication;
- scheduled posts;
- connection and OpenStation problems; and
- WordPress Core Site Health findings.

Fleet refreshes these counts during normal site checks and its 15-minute scheduled check. Use the site's manual check when you need a fresh reading immediately. Selecting a row opens the relevant screen in that site's window.

### Search

Search looks across existing WordPress Core content, page, media, comment, and user collections. Results are grouped by site and open in the correct remote workspace.

A live search covers up to the first 25 matching sites. On a larger fleet, assign client names and narrow the search to one client to keep the request focused.

### Client workspaces

The **Agency** screen on each managed site stores a client name, tags, maintenance-plan status, private notes, and favorite status on the hub.

Workspaces groups sites by that client name. Select **Open workspace** to open or focus every site for the client as a separate OpenStation window. Existing windows keep their current screen and are not duplicated.

### Activity

Activity keeps a private, bounded history of Fleet connection and management actions for the current hub user. It records outcomes, not credentials or authorization headers.

## Managed-site windows

The window title, remote-context badge, and context strip identify the site receiving every action. Opening a second site creates another window; reopening the first focuses the window it already owns.

Use **Fleet** at the top of a managed-site window to focus the hub without closing the site window.

Fleet shows only the screens supported by the REST routes the site currently advertises:

- **Overview** shows live site details, connection and health findings, and recent content.
- **Content** updates post and page titles and publishing status, including drafts, pending work, and scheduled posts.
- **Media** uploads supported files and updates Media Library titles, captions, alt text, and descriptions.
- **Comments** approves, holds, marks as spam, or trashes comments.
- **Plugins** installs plugins from WordPress.org and activates or deactivates installed plugins.
- **Users** creates accounts and updates names, email addresses, and roles.
- **Settings** changes common Core site identity, timezone, and date settings.
- **Agency** stores client organization details on the hub only.
- **Explorer** exposes the complete REST surface advertised by the selected site.

## The API Explorer

Explorer reads the site's live REST index, lists every Core and plugin route, shows supported HTTP methods, and accepts GET, POST, PUT, PATCH, or DELETE requests beneath that site's REST root.

It is the path for WordPress features that do not yet have a dedicated Fleet screen, including exposed taxonomies, revisions, navigation, templates, template parts, blocks, widgets, global styles, fonts, themes, and plugin APIs.

Explorer does not invent API support. Fleet cannot manage a feature that the site does not expose through REST, and every request still follows the approving WordPress account's normal capability checks.

## What Fleet deliberately does not replace

Fleet is a WordPress management workspace. It is not a backup or restore system, uptime monitor, malware scanner, vulnerability service, credential vault, or interactive remote wp-admin login.

See [Current scope](Current-Scope) for the complete preview boundary.
