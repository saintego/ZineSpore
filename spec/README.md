# First page: early spec

The definition of the first ZineSpore page ([#49](https://github.com/saintego/zinespore/issues/49)), in the kit's manifest format. **An early spec:** it is updated before building, and nothing here is published. `JAN` stands for the public key of the account that publishes it. `GROUP` for the group chat's id.

| File | What it is |
|---|---|
| `page.json` | Everything of the page in one JSON: its sections, whose posts they show, the looks, and the two review types, written inside it (`concertForm`, `albumForm`) |
| `band.json` | The band page of the kit's gigs example, with the lists "Seen live" and "Want to see" |

The gig and the band page come from the kit's gigs example, as other apps use them too. The gig itself is `gigs-gig-v1` from the kit's `examples/gigs`.

## Sections, compared with a music webzine

| A music webzine | Here |
|---|---|
| Events, add an event | Gigs (list or month), Add a gig, calendar file |
| News | News: ours, and from bands, labels and other zines |
| Articles: reviews, reports, interviews, albums of the month, other | Articles: album reviews, concert reviews, interviews, album of the month, other |
| Gallery | Photos |
| Discussion | Talk: latest comments, and our chat |
| Day and night | Look: Zine, Light, Dark |
| Festivals | not yet: here a festival could be a page of its own |
| Playlists | not yet: stufftr-org/kit#59 |
| Most read | left out: nobody counts readers on Nostr |

Usually not in a webzine: map, band pages, own lists.

## Tried on 2026-12-29

With test data in Chromium (desktop size), on the kit of stufftr-org/kit#1032. Working: gigs with filter, "Add a gig" and both review forms open, talk with comments, the looks. The page fits the manifest's schema. Not seen working: the map's pins, publishing from the forms.

**Needs from the kit**
- Gigs from lists of calendars and venues, and places by several names ("Prague", "Praha"): stufftr-org/kit#1028, stufftr-org/kit#1031
- A spam filter, before gigs found by a hashtag or a venue show: stufftr-org/kit#725
- "Ask to join": stufftr-org/kit#803
- AI fill: comes with the app after stufftr-org/kit#1032. The keys are the reader's and are set in the app, so the page needs nothing for them

**How somebody gets in (Jan, 2026-12-25):** they see the public part, press "Ask to join", Jan gets a private message, adds them to the chat, and with it they see what the group shares. Every kind of post (a gig, a review) can be public or only for the group. When Jan adds somebody, the app asks whether to follow them and put them on the public list too. The group chat is on Marmot.

**Whose gigs show (Jan, 2026-12-29):** those of the people on the list, in and around Prague. A reader can take away the people and sees everyone's gigs there, from any calendar app. Taking away the area too: stufftr-org/kit#710.

**Open**
- The menu: its entries can't be folded today, and on a phone it fills the screen (stufftr-org/kit#718).
- Articles and reviews show in full, one under another: use the kit's short entries (stufftr-org/kit#801, done)?
- How the list of friends is edited.
