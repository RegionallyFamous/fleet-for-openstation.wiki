# Fleet for OpenStation

Fleet turns one OpenStation install into a desktop for every independent WordPress site you manage. The [README](https://github.com/RegionallyFamous/fleet-for-openstation#readme) explains the problem Fleet solves; this wiki covers setup, everyday operation, security, testing, and release evidence.

![Fleet showing two connected Harbor Arts sites](https://raw.githubusercontent.com/RegionallyFamous/fleet-for-openstation/main/assets/screenshots/fleet-hub.jpg)

## Start here

- [Get Fleet running](Getting-Started)
- [Manage connected sites](Managing-Sites)
- [See what Fleet can manage](Current-Scope)
- [Troubleshoot a connection or stale UI](Troubleshooting)
- [Browse the current screenshot set](Screenshots)

## Current availability

The current public download is [0.10.0](Release-0.10.0), the newest GitHub release. The source tree, documentation, and screenshots describe that same release.

The release's saved multi-window behavior passes Fleet's dedicated regression with the OpenStation change in [PR #763](https://github.com/WordPress/openstation/pull/763). That change is not yet part of a released OpenStation build. Use the exact tested build until an OpenStation release contains it. A completed 48–72-hour run, independent-hosting trials, and agency onboarding pilots remain operational-hardening work. See the [reliability milestone](Reliability-Milestone) for the exact evidence and boundaries.

## Product and operating guides

- [Security model](Security)
- [Architecture](Architecture)
- [Modern Core and publishing](Modern-Core-and-Publishing)
- [Core-only roadmap](Feature-Backlog)
- [Launch checklist](Launch-Checklist)

## Development and evidence

- [OpenStation App Framework integration](Framework-Integration)
- [Development and verification](Development)
- [Load testing](Load-Testing)
- [Reliability milestone](Reliability-Milestone)
- [September 4 bug hunt](Bug-Hunt-2026-09-04)
- [Current visual review](Taste-Review-Reliability)
- [0.10.0 release record](Release-0.10.0)
- [0.9.0-rc.1 release record](Release-0.9.0-rc.1)

Historical visual reviews remain available in [the first native review](Taste-Review) and [the publishing review](Taste-Review-Publishing).
