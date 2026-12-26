# Boardline: lean turnover version

Status: draft for approval. "My call" marks a choice the author made that the owner has not confirmed.

## Intent

Boardline is for hosts with 1 to 10 short-term rentals who arrange cleaning themselves. It answers two questions: which homes are turning over, and has the right person been told?

It is built to be sold to other hosts. It should feel calm and private: no ads, accounts, subscriptions or server.

**Success:** a host adds a home in a few minutes, sees the next turnovers, sends the cleaner a correct text in one tap plus Send, and learns when dates change after they sent it.

## Goals

- Show every home's occupancy and next turnover on one screen.
- Text the cleaner and other helpers from a turnover.
- Say honestly how fresh the data is and when a feed is broken.
- Work offline from the last good data.

## Non-goals (not in this version)

Map pins, photo or folder proof, history export, guest messaging, payments, pricing tools, a cleaner app, team sharing, iCloud sync, automatic sending, background refresh, Android, iPad-specific layouts.

## Anti-goals (failure even if it works)

- A turnover is silently missed because an event was filtered out or data was wiped.
- Old data looks current.
- The app feels like a sales funnel.

## Constraints

- Native iOS, Swift 6, SwiftUI, iOS 17 or later, iPhone.
- No third-party dependencies and no backend. The only network requests fetch the host's feed URLs.
- Building and running the app needs a Mac with Xcode. The current cloud workspace is Linux.
- Feeds are `.ics` (RFC 5545). `DTEND` is exclusive: for a date-only stay it is the checkout day.
- [Airbnb refreshes imported calendars every 3 hours](https://www.airbnb.com/help/article/99), so blocks copied from other sites can arrive late.
- [Airbnb exports do not include guest names](https://myallocator.cloudbeds.com/hc/en-us/articles/360038298514-Airbnb-iCal-Announcement-and-Next-Steps-December-2019).
- iOS lets an app [prefill a message](https://developer.apple.com/documentation/messageui/mfmessagecomposeviewcontroller); the host taps Send.
- Feeds probably give dates without times, and each site's wording for blocked nights differs. Neither is verified. Check real feeds before writing the parser rules.

## Approaches

| | What it is | Trade-off |
|---|---|---|
| **A. Lean turnover version (chosen)** | Homes, board, change detection, one-tap texts | Quickest to learn whether hosts pay; may look thin |
| B. Full original spec plus texting | A plus map pins, photo proof, export, more contact types | More complete; much more to build before learning anything |
| C. Test before building | Clickable mockup and a trial of the text wording | Cheapest; says nothing about real feeds |

The owner chose A.

## Design

### Homes

- Name (required), address (free text), default check-out and check-in times (my call: 11:00 and 16:00), time zone (defaults to the phone's).
- One or more feeds, each with a channel tag (Airbnb, Vrbo, Booking.com, Other), URL and optional lag label such as `~3h`.
- One or more people, each with a name and phone number. The first is the default cleaner.
- Feed URLs are private links. Keep them in the Keychain and out of logs.

### Stays

- Every event in a feed counts as a stay, including blocked nights (my call: a needless warning is better than a missed clean). Events that look like blocks are labelled "Blocked", and the host can mark one "Not a stay". That choice survives syncs.
- Events with the same start and end dates in two feeds of one home are one stay showing both channels. Only exact matches merge (my call). Every other stay keeps its own check-out; a partial overlap involving a "Blocked" event reads "Check dates" instead of "Overlap".
- The host can type a guest name or note onto a stay.

### Board

```
TODAY · Sat 26 Dec
● Maple St    OUT 11:00 → IN 16:00   SAME-DAY
              Airbnb · fetched 14m ago      [Text Ana]
● Lake Cabin  OUT 10:00 → 3 open nights
              Vrbo · fetched 14m ago        [Text Jo]
! Loft        Dates changed since you texted Sam
                                            [Send update]
! Barn        Feed failed · last good data 2 days ago
```

- **Today** shows check-outs, check-ins and current occupancy. **Upcoming** lists the next 14 days (my call).
- **Same-day turn:** one stay ends on the date another starts.
- **Overlap:** two stays, after merging, share a night.
- **Open nights:** nights between one check-out and the next check-in.
- A home's detail screen shows its stays and change log.

### Sync and changes

- Manual **Sync** per home and **Sync All**. Syncing automatically on opening the app is an open question for the owner.
- A failed fetch or invalid calendar keeps the last good data and shows "Feed dead / auth reset".
- A feed that suddenly returns no events while future stays exist is treated as suspect: keep the old stays and ask the host to confirm (my call).
- The change log records only new, shortened, extended, moved and vanished stays. Stays that drop off because they are over are not "vanished".
- Match stays between syncs by event UID, then by dates if the UID changed.
- With no network, show cached data and "Connect to sync".

### Texting

- The card is prefilled and editable:
  `Maple St · Airbnb · Check-out Sat 26 Dec 11:00 · Next check-in Sat 26 Dec 16:00 · Same-day turn · Fetched 14m ago`
- If the data is more than 6 hours old, offer to sync first (my call).
- Send through the iOS message composer. Also offer Copy and Share, for WhatsApp and the like.
- A sent message marks the turnover "Told Ana". For Copy or Share the app cannot know, so it offers "Mark as told".
- The app records what each person was told (my call). Only the default cleaner counts as covering the turnover; everyone told gets the update prompt.
- If the check-out or next check-in changes, or the stay vanishes, show "Dates changed since you texted" with an update or cancellation text.
- Devices that cannot send messages get Copy and Share only.

### Purchases (StoreKit 2, one-time)

| Product | Price (my call) | Allows |
|---|---|---|
| Free | $0 | 1 home, every feature |
| `unlock_portfolio_5` | $19.99 | 5 homes |
| `unlock_operator_pro` | $39.99 | Unlimited homes |
| `upgrade_portfolio_to_pro` | $20.00 or nearest price tier | Unlimited, for Portfolio owners |

- The old `unlock_solo_remove_ads` product and rewarded video are removed.
- Restore Purchases is available. The paywall appears only when adding a home beyond the limit.
- If an entitlement is lost, no data is deleted; homes over the limit still sync, show and text, but cannot be edited (my call).

### Look

Warm, minimal, editorial: strong type, generous space, colour used mainly for warnings. Warnings must not rely on colour alone. Support Dynamic Type, VoiceOver and dark mode.

## Testing

Unit tests for parsing (date and date-time, UTC and TZID, folded lines, exclusive end), merging, same-day, overlap and open nights, change detection, and the "changed since texted" rule. Use sanitised copies of real feeds as fixtures. Purchases tested with a StoreKit configuration file.

## Left to the builder

Storage format, code structure, screen navigation, visual detail and icon.

## Before release

Building can start on made-up sample feeds (my call). Real feeds and host conversations gate release, and parser rules are revised against them.

1. Get one or two real feeds from each supported site, with personal details and private links removed.
2. Show three to five hosts the board sketch and ask how they tell their cleaner today, when it last went wrong, and whether they would pay about $20 once to fix it.
