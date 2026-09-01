# Fleet for OpenStation wiki

Fleet for OpenStation turns one OpenStation install into a working desktop for every WordPress site an agency manages. The [project README](https://github.com/RegionallyFamous/fleet-for-openstation#readme) explains the problem Fleet solves and what the experience feels like. This wiki holds setup instructions, operating guides, technical details, and contributor documentation.

## Start here

- [Getting started](Getting-Started) walks through installing Fleet, connecting the first site, reconnecting, and disconnecting.
- [Managing sites](Managing-Sites) explains the fleet-wide Inbox, Search, client Workspaces, dedicated site windows, and Explorer.
- [Current scope](Current-Scope) documents what the preview manages today and what remains outside Fleet.
- [Security](Security) documents permissions, encrypted Application Password storage, request boundaries, and revocation.
- [Troubleshooting](Troubleshooting) covers login prompts, connection, installation, API, and disconnection failures.
- [Architecture](Architecture) explains hub and managed-site roles, Core approval, automatic OpenStation installation, and remote requests.
- [Development](Development) covers repository layout, tests, packaging, and the two-site acceptance pass.

## Product boundary

Fleet is an experimental feature plugin whose user experience may graduate into OpenStation core after real-world validation. It works today without modifying OpenStation.

The product stays WordPress-native. There is no hosted Fleet service, target-site Fleet agent, custom database table, or replacement permission system. WordPress Core supplies connection approval, credentials, HTTP safety, plugin installation, REST controllers, and capability enforcement. OpenStation supplies the hub's desktop window and is installed automatically on managed sites.
