# Agent Instructions

Guidance for AI agents and humans working in this repo. Claude Code reads it through CLAUDE.md.

**The kit and a manifest first**, before any code (the kit's `AGENTS.md` has the whole rule):

- **Warn the user before you write code for something the [kit](https://github.com/stufftr-org/kit) or a manifest does, or is planned to do.** Look first at the kit's components, packages and open issues. Say what you would write, what exists or is planned for it, and how to do it with that, also when that way is more work. Start only after the user has chosen.
- Something the kit can't do yet is a missing component there: an issue in the kit, not code here.
- Some things do need code (e.g. a poster creator): the user decides that.
- Code by design: the PWA and the signer.

## Where things go

- **Issues are the plan.** Every feature, fix, open decision and piece of work is a GitHub issue. A new idea becomes an issue first, not a new section in IDEAS.md.
- **IDEAS.md is the concept.** It holds the vision, principles, name and research notes (what we learned about Gancio, Spotify, Last.fm and so on). It is not a task list or a build order. Every section links to its issues.
- **Issue #37 is the build order for ZineSpore (music).** The base's build order is saintego/sporestr#1. Add new issues to the checklist of the repo they belong to; don't keep an order anywhere else.
- Add to IDEAS.md only when there is new research or a new principle, and link the issues that come from it.
- When an issue is added, closed or renamed, update the links in IDEAS.md and the checklist in #37.

## Issue conventions

- One issue per deliverable. Short title. Body: what and why, then these lines where they apply:
  - `Depends on nostr-post: saintego/nostr-post#N`
  - `Related: #N`
  - `See IDEAS.md "<section>"`
- Labels: `enhancement`, `documentation`, and the area (`theme`, `venues`, `content`, `trust`, `import`, `integrations`, `i18n`, `deploy`, `lists`, `chat`, `ops`, `community`, `brand`).

## nostr-post and ZineSpore

- **nostr-post** gets what is generic and reusable: list features, mute handling, article manifests, time zone handling, translation data model.
- **ZineSpore** gets what is scene-specific: gig, album and review manifests, posters, style taxonomy, music service integrations, themes, and configuration.
- A view that could be generic but is built for the scene (the venue map, filter links) stays in ZineSpore. Move it to nostr-post only when a second app needs it; nostr-post keeps the data side (venue hub, geohash).
- **Importer / cron** is a separate repo (nostr-post #122), not part of the app.
- Before opening a nostr-post issue, search its open and closed issues for a duplicate, and show the draft to the user for approval first.
- Link both ways: the ZineSpore issue names `Depends on nostr-post: …`, and the nostr-post issue ends with `Needed by saintego/zinespore#N`.

## Two repos: community base and ZineSpore

- **Community base** (`sporestr`, shipped as a CDN build first, npm later, [#47](https://github.com/saintego/zinespore/issues/47)) is the generic platform: events, posts, chat layers, filters, themes, review pool, importers, deploy, spore config.
- **ZineSpore** is the music distribution on top: bands, albums, star reviews, posters, style taxonomy, music services, diary and stats.
- The base never imports from ZineSpore. A spore that needs music code is in the wrong place.
- The base repo exists: saintego/sporestr. Core issues were moved there; its build order is saintego/sporestr#1. New core issues go there, new music issues here.

## Principles

- Local scenes, global information: a spore decides what it shows, not what exists.
- Each spore sets its own public tone. The music spore avoids crypto and "decentralized" wording (its audience distrusts it) and explains in zine language.
- Users' API keys and listening history stay on their device (synced through evolustr), never published to Nostr.
- Third-party data is cached locally; only our own content and IDs or links go to Nostr.
- Imported content always links to its source and can be opted out of and claimed.
- Private and opt-in by default: lists and chat.

## Working in the repo

- Check facts before writing them down (NIPs, API terms, browser support). Mark anything unchecked as such.
- Keep commit messages short and in the imperative.
