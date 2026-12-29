# Aethersys Journal design

## Purpose

Demonstrate whether an external consumer can build a moderated journal using
public Ternlo Web packages. Work with a fictional publication and an isolated
database. No existing site files, ingestion pipeline, accounts, DNS, publishing
schedule or production services participate. A site conversion would require a
separate decision and plan.

## First complete example

A guest reads an article. A verified member posts through a normal form,
receives a private pending receipt and reloads without duplicating the write.
A moderator approves it. The guest can now read the escaped text. Closing the
thread stops further submissions. This is the first end-to-end acceptance story.

| Method and path | Access | Result |
| --- | --- | --- |
| GET /articles/ | Public | Stable cursor page of visible entries |
| GET /articles/{slug}/ | Public | Published article and approved comments only |
| GET /feed.xml and /sitemap.xml | Public | Same publication rules as the archive |
| POST /login and /logout | Explicit browser policy | Begin provider login or revoke the session |
| POST /articles/{slug}/comments | Verified active member | One authorized submission and a 303 to a receipt |
| GET /moderation/ | Moderator | Private pending queue |
| POST /moderation/{id}/approve | Moderator | Conditional transition plus audit event |

## Data and lifecycle

Use typed PostgreSQL queries, explicit migrations and separate schema and app
roles. A fixture loader owns editorial input for this experiment. Avoid making
public requests responsible for schema changes or publishing.

| Proposed relations | Invariants |
| --- | --- |
| articles, article_revisions | Immutable ID, unique stable slug and GUID, dated revisions. Corrections preserve threads and add a visible note. |
| projects, article_projects, article_evidence | Preserve tag membership and dated fictional provenance. Reject dangling references. |
| users, identities, sessions, role_grants | Use the shared Ternlo Packages contracts through Web adapters and a unique issuer/subject pair. Keep privileged roles separate from community trust. |
| comments, reports | Foreign keys to permanent IDs. Unique member/submission key. Same key with different content conflicts. |
| moderation_actions, audit_events | Record actor, reason, transition and time atomically. Restrict access and approve retention before real data. |

Example fixture clock is 2030-01-10T12:00:00Z. The published entry
orchard-notes remains discoverable after a correction. A draft stays private.
A scheduled entry appears at its publication instant. A withdrawn one disappears
without erasing its history. Apply the same visibility decision to direct reads,
archives, project filters, feeds, sitemap and comment writes. Sort by publication
instant and immutable ID. Test ties, repeat import and failure rollback.

## Participation and abuse controls

Guests read. Unverified members manage their own accounts. Verified users may
submit. Trusted members may publish directly when the thread and limits permit.
Moderators approve, reject, hide, suspend and close threads. Editorial and
administrative powers require distinct explicit grants. Suspension wins over trust.
Use a local test provider first. A future local account would require verification
and reviewed recovery before posting.

Start with configurable trial values of 2,000 Unicode scalar values per comment,
three submissions per hour for new members and twenty for trusted members.
Hold the first three submissions and new-account links for review. Trust still
requires an explicit decision. Plain text only. No anonymous posts, attachments
or arbitrary HTML. Enforce bounded input bytes independently. Show accessible
error text and retry guidance.

Combine per-account limits with privacy-conscious network limits. Consider shared
networks, duplicate submissions and bounded reports. Provide separate registration
and posting switches. Avoid blanket challenges. Review accessible alternatives
if measured abuse requires more friction. Before any pilot define retention,
moderator coverage, appeals, backups and incident response.

## UI and operational evidence

Start with semantic HTML and ordinary forms. Keep errors associated with fields.
Use disclosure elements for long threads and CSS for responsive layout. Target
5–10 KiB gzip for journal CSS. Add optional region updates only after the
baseline passes. Test keyboard, zoom, screen-reader announcements and loss of
network without automatic write replay. Retain a reproducible local demo,
restore evidence and known limits. No public launch is part of this plan.
