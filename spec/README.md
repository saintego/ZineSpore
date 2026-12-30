# First page: early spec

The definition of the first ZineSpore page ([#49](https://github.com/saintego/zinespore/issues/49)), in the kit's manifest format. **An early spec:** nothing here is published.

**Try it as a draft:** copy [page.json](page.json), in [app.stufftr.org](https://app.stufftr.org) press "New", then "From JSON or a file", or drop the file on the app, and save the draft. Only you have it. No account is written into it: "us", the lists and the admin are whoever opens the page. **Before it is published,** each `${/host/user/pubkey}` and `/host/user/pubkey` in it becomes the public key of the zine's account, else every reader would see a page of their own.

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
| Discussion | Talk: latest comments, and "Ask to join" our chat |
| Day and night | Look: Zine, Light, Dark |
| Festivals | not yet: here a festival could be a page of its own |
| Playlists | not yet: stufftr-org/kit#59 |
| Most read | left out: nobody counts readers on Nostr |

Usually not in a webzine: map, band pages, own lists.

## Whose posts show

| Section | Shows |
|---|---|
| Gigs | Everyone's around Prague, by coordinates or by "Prague" or "Praha" in the location; and those on the calendars and at the venues of the lists, wherever they are |
| News, articles, bands, photos | Ours, and those of the people on the list "Zine people" |
| News from bands, labels and other zines | Of the people on the list "Zine press" |
| Talk | Comments by anybody on what we wrote |

The lists are made and changed in the section Lists. A list can hold other lists. A reader can take away or add filters.

## Tried on 2026-12-30

As a draft in the app, with test data in Chromium (desktop and phone size), on stufftr-org/kit#1060, **which it needs**: gigs, articles by kind, a band's page, comments on ours and not our own elsewhere, lists made on the page whose posts show at once, the forms open. **Not tried:** real relays, publishing from the forms, the map's pins, "Ask to join" with a second person.

**Left out until something is published:** the gig form is the kit's calendar event, as `gigs-gig-v1` (with bands and venue pages) has no published address yet. The review forms look for `gigs-musician-v1`, which may find no bands for the same reason.

**Needs from the kit**
- Our chat on the page for its members: stufftr-org/kit#1058
- The zine's look as a choice inside an app: stufftr-org/kit#924
- A spam filter, as anyone's gig near Prague shows: stufftr-org/kit#725
- Reviews in the kind other apps read: stufftr-org/kit#1004

**How somebody gets in (Jan, 2026-12-25):** they see the public part, press "Ask to join", Jan gets a private message, adds them to the chat, and with it they see what the group shares. Every kind of post (a gig, a review) can be public or only for the group. When Jan adds somebody, the app asks whether to follow them and put them on the public list too. The group chat is on Marmot.

**Whose gigs show (Jan, 2026-12-29):** those of the people on the list, in and around Prague; a reader can take away the people. The draft starts without that filter, as the list is still empty and nothing would show. To decide before publishing.

**Open**
- The menu: its entries can't be folded today, and on a phone it fills the screen (stufftr-org/kit#718).
- Articles and reviews show in full, one under another: use the kit's short entries (stufftr-org/kit#801, done)?
