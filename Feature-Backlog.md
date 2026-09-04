# Next features — Core APIs only

**Implementation update:** the four reported bugs are fixed, and the first three recommendations are implemented in `0.9.0-rc.1`: publishing review/revision recovery, per-site saved content views, and supported REST-enabled custom types. See the [release record](Release-0.9.0-rc.1) for publication status. The original product rationale below remains useful; autosave, comment-based saved views, media/taxonomy expansion, reply/bulk moderation, and configuration comparison remain proposals.

The priorities below are product judgments informed by the current implementation and official Core API documentation reviewed September 4, 2026. They need pilot feedback. None requires adding an endpoint to a managed site, an OpenStation PR, or a custom authentication server.

## 1. Publish with confidence

**Problem:** With several client windows open, a correct edit on the wrong site is still a costly mistake.

Add a review step for publishing/scheduling: destination domain, title, status, time in the site's timezone, and a concise old/new diff. Add revision browsing and recovery of supported content fields. Use normal Core post updates after a fresh conflict check; Core revision retrieval is not an atomic restore endpoint. Autosaves could provide draft recovery once a parent post exists, subject to capability/type support and testing of the connected user's autosave ownership. [Posts](https://developer.wordpress.org/rest-api/reference/posts/), [revisions and autosaves](https://developer.wordpress.org/rest-api/reference/post-revisions/)

Start with review and revision comparison; pilot recovery next. Never silently create a remote draft just because somebody opened an editor. Keep recovered text editable before applying it.

## 2. Saved work views

**Problem:** Agencies repeat the same morning checks and rebuild the same filters every day.

Save views such as “Harbor Arts pending review,” “Scheduled this week,” and “Unanswered comments.” Store only view configuration in per-user hub preferences, through the existing app action mechanism; fetch bounded Core collections or use clearly dated caches. No new remote endpoint or browser copy of private content is needed. Core supplies status/date filters and comment relationships; a view must state exactly what “unanswered” means. [Posts](https://developer.wordpress.org/rest-api/reference/posts/), [comments](https://developer.wordpress.org/rest-api/reference/comments/)

Acceptance: every row identifies its site, opening it targets the correct site window, stale data is visible, and large fleets do not trigger unbounded requests. Begin with read-only views.

## 3. Manage the content clients actually use

**Problem:** “Posts and pages” excludes many agencies' events, portfolios, and other custom content.

Discover REST-enabled post types and their advertised namespace, base route, supports, and capabilities. Present supported fields through the same site-scoped editor. Only show types already exposed by the destination; this does not make non-REST plugins remotely manageable. Treat custom schemas and registered metadata conservatively. [Core post-type discovery](https://developer.wordpress.org/rest-api/reference/post-types/)

First prove one simple REST-enabled events type and one restricted type. Keep site ID, type, and record ID together in routing and conflict protection. Do not market generic discovery as complete WooCommerce administration.

## 4. Finish a post without leaving Fleet

**Problem:** A source edit is incomplete when the author still needs another admin screen to set an image or organize the post.

Add featured-image selection, categories/tags, and a missing-alt-text review queue. Core exposes those post fields and media metadata. Empty alternative text can be intentional for decorative images; label it “review,” not an automatic accessibility failure. Binary uploads can follow after the existing transport supports them safely. [Post fields](https://developer.wordpress.org/rest-api/reference/posts/), [media fields and upload route](https://developer.wordpress.org/rest-api/reference/media/)

Keep the first increment to existing media and taxonomy assignment. Validate destination ownership, unsupported fields, pagination, and partial failures. Do not copy attachment IDs between sites.

## 5. Clear the comment inbox in one sitting

**Problem:** Agencies can see work waiting but still lose time replying and moderating one site at a time.

Add replies in context and reviewed, bounded bulk moderation. Core supports comment creation with parent/post relationships and comment status updates. [Core comments API](https://developer.wordpress.org/rest-api/reference/comments/)

Preview exact target sites and comments; preserve per-item outcomes; do not imply atomic changes across sites. A timeout after a reply is an uncertain write, not permission to blindly send the same reply again. Use batching only where the target explicitly supports it.

## 6. Spot configuration drift before a client does

**Problem:** Small settings changes across a large fleet are easy to overlook.

Let an agency approve a per-site baseline for a small allowlist of Core-exposed settings, then show a read-only difference report with observation times. Begin with site identity, timezone, and discussion defaults. [Core settings](https://developer.wordpress.org/rest-api/reference/settings/)

This is not a backup, malware scanner, or whole-site audit. Do not offer blind “make every site identical” writes. An unavailable API produces unknown/stale status, never a clean bill of health.

## Suggested sequence

1. Close the safety and truthful-status bugs; rerun the suite and hosting pilot.
2. Ship publishing review plus saved read-only work views.
3. Add revision recovery and REST-enabled custom content types.
4. Expand media/taxonomy editing and comment workflows based on observed agency work.
5. Add configuration comparison after the freshness/error model is proven.

A fleet calendar is a natural later view of scheduled posts, but it should follow verified timezone behavior rather than become another scheduling implementation. A client work summary could reuse Fleet's activity log, labeled as actions performed through Fleet—not a complete audit of everything done to WordPress.

Keep unscheduled proposals out of the consumer README and release promises. Record capability limits, failure behavior, cleanup, and tests before committing to implementation.
