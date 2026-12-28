# Pillow & Toast: lean turnover version

Status: draft for approval. "My call" marks a choice the author made that the owner has not confirmed.

## Intent

Pillow & Toast is for hosts with 1 to 10 short-term rentals who arrange cleaning themselves. Many take bookings through several platforms and accounts. It answers three questions: which platform and account did each booking come from, which homes are turning over, and has the right person been told?

It is built to be sold to other hosts. It should feel calm and private: no ads, accounts, subscriptions or server.

**Success:** a host adds a home in a few minutes, sees the next turnovers, sends each cleaner a correct message in one tap plus Send, and learns when dates change after they sent it.

## Goals

- Show which platform and account each booking came from, and say when that is uncertain.
- Warn when one platform has a booking that another has not blocked.
- Show every home's occupancy and next turnover on one screen.
- Message the cleaner and other helpers by the route they prefer.
- Say honestly how fresh the data is and when a feed is broken.
- Work offline from the last good data.

## Non-goals (not in this version)

Map pins, photo or folder proof, history export, guest messaging, payments, pricing tools, a cleaner app, a board shared between different people, automatic sending, Android, iPad-specific layouts.

## Anti-goals (failure even if it works)

- A turnover is silently missed because an event was filtered out or data was wiped.
- Old data looks current.
- The app feels like a sales funnel.

## Constraints

- Native iOS, Swift 6, SwiftUI, iOS 17 or later, iPhone.
- No third-party dependencies and no backend of our own. The app talks only to the host's feed URLs, the host's iCloud and the App Store. Sending a message hands it to another app.
- Building and running the app needs a Mac with Xcode. The current cloud workspace is Linux.
- Feeds are `.ics` (RFC 5545). `DTEND` is exclusive: for a date-only stay it is the checkout day.
- [Airbnb refreshes imported calendars every 3 hours](https://www.airbnb.com/help/article/99), so blocks copied from other sites can arrive late.
- [Airbnb exports do not include guest names](https://myallocator.cloudbeds.com/hc/en-us/articles/360038298514-Airbnb-iCal-Announcement-and-Next-Steps-December-2019).
- iOS lets an app [prefill a message](https://developer.apple.com/documentation/messageui/mfmessagecomposeviewcontroller); the host taps Send.
- Feeds probably give dates without times, and each site's wording for blocked nights differs. Neither is verified. Check real feeds before writing the parser rules.

## Approaches

| | What it is | Trade-off |
|---|---|---|
| **A. Lean turnover version (chosen)** | Homes, board, change detection, messaging; iCloud sync and background refresh added later by the owner | Quickest to learn whether hosts pay; may look thin |
| B. Full original spec plus texting | A plus map pins, photo proof, export, more contact types | More complete; much more to build before learning anything |
| C. Test before building | Clickable mockup and a trial of the text wording | Cheapest; says nothing about real feeds |

The owner chose A.

## Design

### Homes

- Name (required), address (free text), default check-out and check-in times (my call: 11:00 and 16:00), time zone (defaults to the phone's).
- One or more feeds, each with a channel tag (Airbnb, Vrbo, Booking.com, Other), an account name such as "Airbnb · Mum's account", URL and optional lag label such as `~3h`.
- One or more people, each with a name, phone number (with country code) and preferred way to send: Messages, WhatsApp or Share. The first is the default cleaner. The same person can serve several homes.
- Feed URLs are private links. Keep them out of logs and store them securely, including in iCloud.

### Stays

- Every event in a feed counts as a stay, including blocked nights (my call: a needless warning is better than a missed clean). Events that look like blocks are labelled "Blocked", and the host can mark one "Not a stay". That choice survives syncs.
- Events with the same start and end dates in two feeds of one home are one stay, with one booking source (below). Only exact matches merge (my call). Every other stay keeps its own check-out; a partial overlap involving a "Blocked" event reads "Check dates" instead of "Overlap".
- The host can type a guest name or note onto a stay.

### Booking source

Every stay shows where it was booked. Calendars copy bookings to each other as blocked nights, so a feed containing a stay does not prove it was booked there.

| What the feeds show for the same dates | Label |
|---|---|
| A reservation in one feed, blocks in others | That platform and account |
| A Booking.com block, with only non-reservation blocks elsewhere | "Likely Booking.com" (my call) |
| Only blocks otherwise, or reservations in two feeds | "Source unclear" (two reservations also warn of a double booking) |

- The host can set the source by hand, including "Direct". That choice survives syncs.
- A [third-party guide reports](https://hostport.co/booking-com-calendar-sync) that every Booking.com event reads "CLOSED - Not available", so a paid stay looks like a closed date. Airbnb [labels reservations "Reserved"](https://www.ownerrez.com/forums/general-help/airbnb-ical-change). Check both, and Vrbo, against real feeds.
- Platform is shown as a name and icon, not colour alone. Today and Upcoming can be filtered by platform or account.

### Double-booking check

- For each home with two or more feeds, compare them. If a reservation's nights are not covered in another feed, show "Booked on Airbnb, still open on Booking.com", with **Open** (that platform) and **Check again**.
- Run it after every refresh. If the gap is still there after 6 hours (my call), say the connection between the two sites may be broken. A feed that failed to load is never counted as "open".
- The app only reads feeds. The host fixes the gap on the platform, and the app never claims to prevent double bookings.
- **Unverified:** this works only if each platform's feed includes dates it copied from the others. Test with real feeds before building it; if a platform's feed does not, hide the check for that pair.

### Board

```
TODAY · Sat 26 Dec
● Maple St    OUT 11:00 → IN 16:00   SAME-DAY
              Airbnb (main) → Booking.com   [Text Ana]
              fetched 14m ago
● Lake Cabin  OUT 10:00 → 3 open nights
              Vrbo · fetched 14m ago        [Text Jo]
! Loft        Dates changed since you told Sam
                                            [Send update]
! Barn        Feed failed · last good data 2 days ago
```

- **Today** shows check-outs, check-ins and current occupancy. **Upcoming** lists the next 14 days (my call).
- **Same-day turn:** one stay ends on the date another starts.
- **Overlap:** two stays, after merging, share a night.
- **Open nights:** nights between one check-out and the next check-in.
- A home's detail screen shows its stays and change log.

### Sync and changes

- Feeds refresh when the app opens, when the host taps **Refresh** (one home or all), and in the background.
- [iOS does not guarantee when background refresh runs](https://developer.apple.com/documentation/backgroundtasks/bgtaskrequest/earliestbegindate), so every view shows when data was last fetched. The stamp is what the host trusts.
- When a background refresh finds changed dates, notify the host.
- A failed fetch or invalid calendar keeps the last good data and shows "Feed dead / auth reset".
- A feed that suddenly returns no events while future stays exist is treated as suspect: keep the old stays and ask the host to confirm (my call).
- The change log records only new, shortened, extended, moved and vanished stays. Stays that drop off because they are over are not "vanished".
- Match stays between syncs by event UID, then by dates if the UID changed.
- With no network, show cached data and "Connect to sync".

### iCloud sync

- Keeps one host's own devices matched: homes, people, stays, notes, "Not a stay" choices and what each person was told.
- Uses the host's private iCloud database, which [counts against their iCloud storage](https://developer.apple.com/documentation/cloudkit/ckcontainer/privateclouddatabase).
- The app works fully without iCloud. Design the data model for sync from the start, even though it is switched on last.

### Messaging

- The Today screen counts turnovers and people not yet told, with the last-synced stamp.
- One message per person covers all their homes for that day:

```
TOMORROW · 3 checkouts · 2 people not told
Last synced 14m ago                [Refresh]

Ana · 2 homes                      [Send]
"Hi Ana, 2 checkouts Saturday:
 Maple St out 11:00, next guest 16:00 (same day).
 Lake Cabin out 10:00, empty until Tuesday."

Jo · 1 home                        Told
```

- Templates are editable, with placeholders for person, home, date, check-out, next check-in and empty nights. A single-turnover card is also available from a home.
- Send through the [iOS message composer](https://developer.apple.com/documentation/messageui/mfmessagecomposeviewcontroller), a [WhatsApp link with prefilled text](https://faq.whatsapp.com/425247423114725), or Share for other apps and group chats. Copy is always available. The host taps Send.
- If the data is more than 6 hours old, offer to refresh first (my call).
- A message sent through the composer marks its turnovers "Told". WhatsApp, Copy and Share cannot confirm sending, so the app offers "Mark as told".
- The app records what each person was told (my call). Only the default cleaner counts as covering a turnover; everyone told gets the update prompt.
- If a check-out or next check-in changes, or a stay vanishes, show "Dates changed since you told them" and draft a correction.
- An evening reminder flags anyone not told about tomorrow (my call: 18:00, adjustable, can be turned off).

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

Unit tests for parsing (date and date-time, UTC and TZID, folded lines, exclusive end), merging, booking source, the double-booking check, same-day, overlap and open nights, change detection, and the "changed since told" rule and message templates. Use sanitised copies of real feeds as fixtures. iCloud sync and background refresh are checked on real devices. Purchases tested with a StoreKit configuration file.

## Left to the builder

Storage format, code structure, screen navigation, visual detail and icon.

## Build order

1. Read real feeds, merge duplicates, detect changes and run the double-booking check.
2. Board, refresh and the freshness stamp.
3. People, templates, "told" tracking and reminders.
4. iCloud sync and purchases, then a trial with 3 to 5 hosts.

## Before release

Building can start on made-up sample feeds (my call). Real feeds and host conversations gate release, and parser rules are revised against them.

1. Get one or two real feeds from each supported site, with personal details and private links removed.
2. Show three to five hosts the board sketch and ask how they tell their cleaner today, when it last went wrong, and whether they would pay about $20 once to fix it.
