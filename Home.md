# Fleet for OpenStation wiki

Fleet for OpenStation lets one WordPress install act as a small management hub for other WordPress sites. The [project README](https://github.com/RegionallyFamous/fleet-for-openstation#readme) covers installation and everyday use. This wiki holds the deeper operational and contributor documentation.

## Start here

- [Architecture](Architecture) explains the hub, managed sites, connection flow, and WordPress Core APIs involved.
- [Security](Security) documents credentials, encryption, permissions, request validation, revocation, and uninstall behavior.
- [Troubleshooting](Troubleshooting) covers common connection, authentication, installation, and disconnection failures.
- [Current scope](Current-Scope) separates what the preview does now from what is deliberately deferred.
- [Development](Development) covers repository layout, tests, packaging, and contribution rules.

## Product boundary

Fleet is currently an experimental feature plugin. The user-facing workflow is intended to graduate into OpenStation core after it has been tested with real agencies. The plugin boundary makes activation the experiment switch and keeps rollback simple.

The feature stays WordPress-native on purpose. There is no hosted Fleet service, target-site agent, custom database table, background queue, or custom REST namespace.
