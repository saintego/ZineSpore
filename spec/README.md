# First page: early spec

The definition of the first ZineSpore page ([#49](https://github.com/saintego/zinespore/issues/49)), in the kit's manifest format. **An early spec:** it is updated before building, and nothing here is published. `JAN` stands for the public key of the account that publishes it.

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

## Tried on 2026-12-25

With test data on the kit's `main` (`d442506b`), in Chromium. Working: gigs with filter and month, news, articles, both reviews (showing), bands and "Seen live", photos, comments, the three looks. Not seen working: the map's pins.

**Needs from the kit**
- Forms on a page: stufftr-org/kit#799. Until then "Add a gig" and writing reviews stay empty.
- A list finds the posts of a type written inside the page only with its kind named: stufftr-org/kit#802
- "Ask to join": stufftr-org/kit#803
- `StrCalendarImport`: stufftr-org/kit#775
- `StrChat` (the chat exists, its part for pages doesn't): stufftr-org/kit#743
- The app shows a page's sections in its own menu: stufftr-org/kit#718
- Richer band and venue pages: stufftr-org/kit#495, with AI fill stufftr-org/kit#670

**How somebody gets in (Jan, 2026-12-25):** they see the public part, press "Ask to join", Jan gets a private message, adds them to the chat, and with it they see what the group shares. Every kind of post (a gig, a review) can be public or only for the group. When Jan adds somebody, the app asks whether to follow them and put them on the public list too. The group chat is on Marmot.

**Whose gigs show (Jan, 2026-12-29):** those of the people on the list, in and around Prague. A reader can take away the people and sees everyone's gigs there, from any calendar app. Taking away the area too: stufftr-org/kit#710.

**Open**
- The menu: its entries can't be folded today, and on a phone it fills the screen (stufftr-org/kit#718).
- Articles and reviews show in full, one under another: short entries are stufftr-org/kit#801.
- How the list of friends is edited.
