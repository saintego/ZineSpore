# First page: early spec

The definition of the first ZineSpore page ([#49](https://github.com/saintego/zinespore/issues/49)), in the kit's manifest format. **An early spec:** it is updated before building, and nothing here is published. `JAN` stands for the public key of the account that publishes it.

| File | What it is |
|---|---|
| `page.json` | The page: its sections, whose posts they show, the looks |
| `concertReview.json`, `albumReview.json` | Two new kinds of review |
| `band.json` | The band page of the kit's gigs example, with the lists "Seen live" and "Want to see" |

The gig itself is `gigs-gig-v1` from the kit's `examples/gigs`.

## Sections, compared with marastmusic.com (2026-12-25)

| Marast | Here |
|---|---|
| Akce, Přidat akci | Gigs (list or month), Add a gig, calendar file |
| Novinky | News: ours, and from bands, labels and other zines |
| Rozhovory, Alba měsíce, Ostatní | Articles, by topic |
| Recenze, Reporty | Reviews: albums, concerts |
| Galerie | Photos |
| Diskuze | Talk: latest comments, and our chat |
| Day and night | Look: Zine, Light, Dark |
| Podporujeme (festivals) | not yet: a festival is a topic at Marast; here it could be a page of its own |
| Spotify playlists | not yet: stufftr-org/kit#59 |
| Nejčtenější (most read) | left out: nobody counts readers on Nostr |

Not at Marast: map, band pages, own lists.

## Tried on 2026-12-25

With test data on the kit's `main` (`d442506b`), in Chromium. Working: gigs with filter and month, news, articles, both reviews (showing), bands and "Seen live", photos, comments, the three looks. Not seen working: the map's pins.

**Needs from the kit**
- Forms on a page: stufftr-org/kit#799. Until then "Add a gig" and writing reviews stay empty.
- `StrCalendarImport`: stufftr-org/kit#775
- `StrChat` (the chat exists, its part for pages doesn't): stufftr-org/kit#743
- The app shows a page's sections in its own menu: stufftr-org/kit#718
- Richer band and venue pages: stufftr-org/kit#495, with AI fill stufftr-org/kit#670

**Open**
- Articles and reviews show in full, one under another. A zine wants short entries with a picture, a title and the author.
- How the list of friends is edited.
- How somebody asks to join the chat.
