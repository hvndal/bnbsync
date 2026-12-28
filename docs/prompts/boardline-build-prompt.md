# BnBloom build prompt

Copy everything below into your coding tool. It replaces `docs/superpowers/specs/2026-12-26-boardline-lean-v1-design.md` wherever the two differ.

---

You are a senior iOS engineer, product designer and App Store localiser. Build **BnBloom**, a native iOS app. Work in the stages in section 13. Finish, test and show each stage before starting the next. Facts below were checked on 2026-12-26. Items marked **[verify]** need real accounts or devices: never mark one as passed yourself. Build on made-up sample feeds, ask me at the start for real `.ics` files with private details removed, and give me a device-test checklist. These gate release, not building. Until tested, label the calendar disagreement check and auto-send "Beta" and keep them out of marketing. Building needs a Mac with Xcode.

## 1. The idea

One calm, unified booking calendar for people who take bookings on several platforms. It shows where each booking came from, warns when calendars disagree, and helps the host tell the right person what needs cleaning and when.

Pitch: **"Know your calendars agree, and your cleaner knows."**

The app **reads** calendar links (.ics). It does not take bookings, block dates, change platform calendars, handle payments or ever message guests automatically. It spots clashes. It never claims to prevent them, to sync in real time, to work for any hotel or to keep anyone legally compliant.

Similar apps already exist, including pay-once rental calendars. BnBloom must win on: clear booking source, the calendar disagreement check, one message per cleaner, and real localisation.

## 2. Who it serves

The first screen asks "What do you run?" and can be changed later. **Show only the options that work.**

| Setup | Data | Extra |
|---|---|---|
| A few homes (ship first) | Calendar links, manual entries | Nothing |
| Guesthouse, B&B, small inn | A link per room | Rooms grouped under a property |
| Property manager (later) | A link per unit | Search, filters, assignments, shared team board |
| Hotel (later) | Imported arrivals and departures file | Housekeeping list, dirty or clean |

One model for all: **property → room or unit → stay → who has been told.** A single home is a property with one unit.

Limits to respect: [Booking.com calendar sync](https://partner.booking.com/en-us/help/rates-availability/extranet-calendar/how-synchronize-your-calendars-across-channels) needs one unit per room type and at most 20 room types, so hotels with identical rooms have no suitable link. Hotel export formats are **[verify]**: get sample files before building the import.

## 3. Calendar and booking source

- Unified calendar: a timeline of properties by day, a month view and a day view. "5 Jan: Airbnb. 6 Jan: Goibibo." is readable at a glance.
- Each source has its own colour **and** glyph **and** text label. Never colour alone. Use no platform logos.
- Sources: calendar link, or manual entry (direct, phone, walk-in, or a platform with no link). Manual entries are first-class.
- A source has a channel and an account name ("Airbnb · Mum's account").
- Goibibo/MakeMyTrip calendar links are **unconfirmed** **[verify]** with a real account. Until then treat it as a manual source and do not name it in marketing.
- Calendars copy bookings to each other as blocks. Take the source from the feed holding the real reservation. If it cannot be told, show "Source unclear" and let the host set it. Third parties report Booking.com marks every event "CLOSED - Not available" **[verify]**.
- Every event counts as a possible stay for turnovers, messages and overlap: a needless warning beats a missed clean. Label blocks "Blocked"; the host can mark one "Not a stay", which survives syncs. Only night counters need confirmed stays.
- Merge only events with identical start and end dates in one unit.
- Source: one reservation plus blocks = that account. A Booking.com block with only blocks elsewhere = "Likely Booking.com", treated as a reservation by the disagreement check. Only blocks otherwise, or two reservations = "Source unclear" (two reservations also warn).
- Same-day turn: one stay ends the date another starts. Overlap: merged stays share a night; a partial overlap involving a block reads "Check dates". Open nights: between a checkout and the next check-in.
- Default checkout 11:00 and check-in 16:00, editable per unit.
- Match stays between refreshes by UID, then by dates.
- Never assume a guest name.
- **Calendar disagreement check:** a reservation on one platform whose nights are not covered in another's feed shows "Booked on Airbnb, still open on Booking.com", with Open and Check again. It works only if each feed includes copied dates **[verify]**; hide it for pairs that do not. Still there after 6 hours: "these two may have stopped syncing".

## 4. Feed safety

- All-day `DTEND` is exclusive (the checkout day). Handle date and date-time, UTC, TZID, folded lines, `webcal://`.
- Use each property's time zone. Do not rely on stable UIDs.
- Never wipe data on an HTTP error or an empty or non-calendar response. A vanished future event is a possible cancellation.
- Feed links are secrets: no logs, analytics or screenshots.
- Refresh on open, by button (and pull to refresh) and in the background. iOS decides when background refresh runs, so never promise alerts. Show "Last synced 14m ago" per feed.
- Platforms refresh slowly: [Airbnb every 3 hours](https://www.airbnb.com/help/article/99), Booking.com every 2.

## 5. Messaging

- People list for cleaners and team: name, number, preferred channel, language, consent note.
- One message per person, covering all their units for tomorrow: who leaves, when, who arrives next, same-day or empty nights.
- "Dates changed since you told them" drafts a correction. An 18:00 reminder (adjustable) for anyone not told about tomorrow.
- Guests: an optional one-tap message to a number the host types on a stay. Never automatic.
- Default, one tap: [Messages composer](https://developer.apple.com/documentation/messageui/mfmessagecomposeviewcontroller) (check it can send), [WhatsApp link](https://faq.whatsapp.com/5913398998672934), or share sheet (LINE, KakaoTalk, others). The person presses Send.
- States: Draft, Opened, Sent (only when the composer says so), Handed to Shortcuts. Never "Delivered". Elsewhere offer "Mark as sent".
- Optional **auto-send for SMS/iMessage** through a Shortcuts automation the user creates: an App Intent returns the due messages and Apple's Send Message action sends them ([automations guide](https://support.apple.com/guide/shortcuts/add-automations-apdfbdbd7123/ios)). Provide a setup guide and a test to yourself. The intent returns only people whose channel is Messages and who have not been told this version, marks them "Handed to Shortcuts" so a rerun returns nothing, works from local data while the phone is locked, and returns nothing if data is over 6 hours old. Unattended behaviour on a locked phone is **[verify]**.
- No unattended WhatsApp, SMS provider or API keys: these need business registration or a server.

## 6. Design

**Feel:** warm minimalism, editorial, calm, premium. Inspired by the warmth of good travel apps, but with its own identity. Do not copy Airbnb's colours, logo, type or layouts.

**Tokens (check contrast):** paper `#FFFAFB`, surface `#FFFFFF`, ink `#2A1A1F`, muted `#75595F`, accent rose `#A83A64`, blush `#FBE3EB`, warning amber `#8A5A0F`, clash brick `#A23B2A`. Do not use Airbnb's coral. Type: Figtree (open licence), system font for Japanese and Korean, Dynamic Type throughout. 8-point spacing, 20-point card corners, soft single shadows.

**Logo:** `docs/aso/app-icon.png`: the Adobe Express house in a pink arch on white. **Store text and screenshots:** `docs/aso/` replaces the table in section 10 where they differ. **Also build:** a people list with per-person channel and language, and a soft notification prompt; new-booking and changed-date notes arrive only when iOS lets the app refresh.

**Screens:** onboarding, Today, Calendar, Messages (who to tell), Properties, property detail with change log, add-feed guide per platform ("where to find your calendar link"), settings, paywall.

**Today** answers in three seconds: who is leaving, who is arriving, what clashes, who has not been told.

## 7. Motion and interaction ("alive, not static")

Build with the iOS 27 SDK, deploy to iOS 17, gate newer APIs with `if #available`.

| Moment | Do this |
|---|---|
| Glass | iOS 26+: `glassEffect`, `GlassEffectContainer` with `glassEffectID` for morphing, **only on bars and floating controls**, never on booking cards. Older: system materials. Wrap in one modifier |
| Cards | Solid warm cards. Swipe actions via `List` (all versions); `swipeActionsContainer()` is iOS 27 only |
| Day and property paging | `scrollTargetBehavior(.viewAligned)` with `scrollTransition` |
| Open a card | iOS 18+ zoom transition; standard push before that |
| Filter chips | `matchedGeometryEffect` pill that slides |
| Numbers | `contentTransition(.numericText())` |
| Loading | Skeleton (`redacted` on the real layout, soft shimmer) on **first import only**. Cached data shows instantly |
| Sync success | Spinner → checkmark with symbol replace and bounce → fades after about 1 s, never blocking |
| Springs | `.snappy` for taps, `.smooth` for layout; gesture-tracked and interruptible |
| Haptics (`sensoryFeedback`) | success: sync or sent; warning: clash; error: failed feed; selection: day or filter change; light impact: swipe threshold |
| Errors | Inline beside the thing, with a fix button. Alerts only for serious clashes |

Every touch answers with a pressed state, motion and, where meaningful, haptic. No decorative animation on frequent actions; never make anyone wait for one.

**Accessibility:** honour Reduce Motion (fades instead of zoom and shimmer), Reduce Transparency (opaque), Differentiate Without Colour, VoiceOver labels and actions for every swipe. Test the iOS 27 glass slider at both ends.

**Beyond the app:** interactive widgets (next turnover, mark told), App Intents ("Who checks in today?", "Message my cleaner"), a turnover-day Live Activity started from the device (no server). Layouts must adapt to wide and folding screens.

## 8. Architecture

- Swift 6, SwiftUI, no third-party dependencies, no backend, no accounts, no ads, no tracking.
- Store locally, sync through iCloud. SwiftData can sync one person's devices but [not share between people](https://developer.apple.com/forums/thread/756721), so since team sharing is planned, use Core Data with CloudKit (or `CKSyncEngine`) and `CKShare` when teams arrive. Everyone sharing needs iCloud.
- Works fully offline and without iCloud. Handle iCloud full or signed out, notifications denied, no SMS, no WhatsApp. Offer export and backup.
- Tests: parser, merging, booking source, disagreement check, change detection, message text in every language.
- Ship sample feeds with fictional data for onboarding, screenshots and App Review.

## 9. Pricing (StoreKit 2, one-time only)

| Product | Base (US) | Tier 2 (30% off) | Tier 3 (60% off) |
|---|---|---|---|
| Free | 0 | 0 | 0 |
| Portfolio: 5 properties, 25 units | $19.99 | about $13.99 | about $7.99 |
| Pro: unlimited | $39.99 | about $27.99 | about $15.99 |

Free: 1 property, up to 3 units, all core features. Add a Portfolio-to-Pro upgrade product at about the difference.

- **Tier 1:** US, CA, UK, IE, AU, NZ, DE, FR, NL, BE, AT, CH, LU, SE, NO, DK, FI, IS, JP, KR, SG, HK, AE, IL.
- **Tier 2:** ES, IT, PT, GR, PL, CZ, SK, SI, HR, HU, EE, LV, LT, TW, SA, CL, UY.
- **Tier 3:** BR, AR, MX, CO, PE, TR, IN, ID, PH, VN, TH, MY, ZA, EG. All others: decide case by case.

Set tier 2 and 3 prices [manually per storefront](https://developer.apple.com/help/app-store-connect/manage-app-pricing/set-a-price/) to the nearest price point; Apple will not adjust manual prices for exchange rates, so review them twice a year. Show StoreKit's localised price, never a typed one. Restore Purchases, Family Sharing on. Never delete data if an entitlement lapses. No paywall before the user has seen their own calendar.

## 10. Languages and App Store text

12 languages: English, Japanese, Korean, German, French, Italian, Spanish, Portuguese, Dutch, Swedish, Norwegian, Danish. No Russian or Hindi. Local variants share one language.

Rules: name and subtitle 30 characters; [keywords 100 bytes](https://developer.apple.com/help/app-store-connect/reference/app-information/platform-version-information/), each longer than 2 characters; no other companies' or platforms' names in subtitle or keywords. Keep these strings as written unless a native reviewer changes them. **All non-English wording is a draft and needs native review; no search volume has been measured.**

| Locale | App name | Subtitle | Keywords |
|---|---|---|---|
| en-US | BnBloom: Host Calendar | Rental sync & turnover planner | `vacation,booking,double,cleaner,cleaning,schedule,ics,short,term,property,manager,guest,checkout` |
| en-GB | BnBloom | Booking sync & changeover plan | `cottage,self,catering,double,cleaner,calendar,ics,guesthouse,rota,linen,property,owner,host` |
| en-AU | BnBloom: Stay Calendar | Holiday rental sync & cleans | `short,accommodation,double,booking,cleaner,changeover,turnover,ics,host,property,roster,linen` |
| en-CA | BnBloom | Cottage & host booking sync | `vacation,chalet,cabin,turnover,cleaner,double,schedule,ics,short,term,property,manager,suite` |
| ja | BnBloom 民泊予約カレンダー | ダブルブッキング確認・清掃依頼 | `一元管理,カレンダー同期,宿泊管理,ゲストハウス,貸別荘,チェックアウト` |
| ko | BnBloom 숙소 예약 캘린더 | 중복예약 확인과 청소 요청 | `게스트하우스,오버부킹,달력연동,동기화,공유숙박,방막기,풀빌라,호스트` |
| de-DE | BnBloom | Ferienwohnung & Gästewechsel | `vermieter,ferienhaus,buchung,reinigung,doppelbuchung,pension,gästezimmer,fewo,putzplan,anreise` |
| fr-FR | BnBloom | Réservations, ménage et gîtes | `calendrier,location,saisonnière,meublé,tourisme,chambre,hôtes,conciergerie,surréservation,loueur` |
| fr-CA | BnBloom | Chalets, réservations, ménage | `location,court,terme,conciergerie,hôte,propriétaire,chambre,villégiature,touristique,gîte` |
| it | BnBloom: Affitti brevi | Calendario prenotazioni unico | `casa,vacanze,pulizie,struttura,ricettiva,overbooking,host,agriturismo,camere,checkin,planning,ospiti` |
| es-ES | BnBloom | Calendario de reservas único | `piso,vacacional,casa,rural,limpieza,overbooking,anfitrión,apartamento,huéspedes,sincronizar,hostal` |
| es-MX | BnBloom | Calendario de reservaciones | `cabaña,departamento,casa,limpieza,anfitrión,huésped,sobreventa,hospedaje,posada,overbooking,villa` |
| pt-BR | BnBloom | Calendário de aluguel e faxina | `anfitrião,temporada,pousada,overbooking,diarista,hóspede,imóvel,sincronizar,chalé,check-in` |
| pt-PT | BnBloom | Calendário, reservas e limpeza | `anfitrião,overbooking,sincronizar,hóspede,apartamento,moradia,turismo,rural,senhorio,check-in` |
| nl-NL | BnBloom: Boekingsagenda | Verhuurkalender en schoonmaak | `vakantiewoning,vakantiehuis,wisseldag,dubbele,boeking,verhuurder,huisje,gasten,synchroniseren` |
| sv | BnBloom | Stuguthyrning och städning | `dubbelbokning,uthyrare,värd,korttidsuthyrning,bytesstädning,fritidshus,stuga,synka,gäster` |
| nb | BnBloom | Hytteutleie, utvask, oversikt | `dobbeltbooking,utleier,korttidsutleie,vert,leilighet,synkronisere,gjester,innsjekk,vaskehjelp` |
| da | BnBloom | Sommerhus og rengøring | `skiftedag,dobbeltbooking,udlejer,feriebolig,slutrengøring,værelse,lejlighed,gæster,synkronisering` |

Localise the whole app too: dates, week start, name order, address format, currency, formality and message templates.

## 11. Market differences

One config per market: default channel, tone, registration-number label, night cap (off by default, editable) and reminders. **These are design hypotheses and second-hand legal notes: verify each with an official source and a local host.** They are reminders, never filing, tax calculation or ID storage. Every night count is labelled an estimate and counts only confirmed stays.

| Market | Default channel | Try |
|---|---|---|
| US, CA | Messages | Same-day turnover first; registration number where required |
| UK | WhatsApp | "Changeover day" weekly view, linen count |
| AU | Messages | Hosted or non-hosted switch, optional night counter |
| Japan | LINE (share) | [180-day meter](https://www.mlit.go.jp/kankocho/minpaku/business/host/index.html) from 1 April, two-month report summary (nights from confirmed stays; the host types guest and nationality totals; store no names, passports or register), polite honorific templates, photo-report request, rubbish-day note; denser, explicit layout |
| Korea | KakaoTalk (share) | Hour-by-hour turnover, compact status chips, registration number |
| Germany | Messages or WhatsApp | Formal "Sie", printable week plan, privacy shown up front |
| France | Messages or WhatsApp | Saturday-to-Saturday view, night counter, cleaning brief with linen |
| Italy | WhatsApp | Arrival time, 24-hour guest-report reminder |
| Spain | WhatsApp | Cleaning-team day sheet, 24-hour guest-report reminder |
| Netherlands | WhatsApp | Night cap warning at 80% |
| Sweden, Norway, Denmark | Messages or share | Cabin mode: key code, seasonal checklist, owner-use weeks |
| Brazil, Mexico, Argentina | WhatsApp | Day sheet for cleaner or doorman, direct bookings, paid or unpaid tick |

## 12. Photography

Cinematic 35 mm: warm light, soft grain, shallow focus, gentle motion blur. Hands, linen, keys, curtains, suitcases, morning turnover. Use only on onboarding, empty states, paywall and store art, with a scrim so text stays readable. Never in the icon.

- Sources: [Unsplash](https://unsplash.com/license) (not Unsplash+), [Pexels](https://www.pexels.com/license/). Never invent a URL. Open and look at every photo before using it.
- Avoid faces, logos, brands, artwork and identifiable buildings. Anyone recognisable needs a written release. Never present stock people as users.
- Bundle files in the app. Keep a list of URL, author, licence, date and release status.
- Starting candidates (pages exist, images not yet viewed): [made bed](https://unsplash.com/photos/a-neatly-made-bed-with-white-linens-and-pillows-ooDvIpnXkwo), [rumpled duvet](https://unsplash.com/photos/a-rumpled-white-duvet-and-pillows-on-a-bed-9IFbmglOszs), [hand with keys](https://unsplash.com/photos/holding-house-keys-in-front-of-the-entrance-bqUZEAeWuok), [curtains on film](https://unsplash.com/photos/sunlight-streams-through-sheer-curtains-and-blinds-k1-bP44Ds28), [folded towels](https://unsplash.com/photos/towels-folded-on-hotel-bed-zWvy2pp-lUw), [blurred travellers](https://unsplash.com/photos/people-with-luggage-walking-in-a-blurred-airport-terminal-_3k6TyfLFPM).
- Search: "suitcase motion blur", "curtain blowing window sunlight film", "making bed white linen morning light". If good blurred turnover shots cannot be found, propose a short commissioned shoot.

## 13. Build order

1. Parser, merging, booking source, change detection, disagreement check, with tests.
2. Design tokens, onboarding, sample feeds, Today, Calendar, properties, add-feed guides, manual entries, refresh, freshness and failure states.
3. People, templates, composer, WhatsApp, share sheet, message states, "told" tracking, reminders, then auto-send with its test send.
4. Motion, haptics, accessibility, photography, widgets, intents and Live Activity.
5. iCloud sync, purchases and paywall, localisation, market settings, export and backup.
6. Trial with 3 to 5 real hosts, then guesthouse rooms. Managers and hotels only after that.

## 14. Before release

- The owner chose "BnBloom" knowing [Airbnb says not to use "bnb" in product names](https://www.airbnb.com/help/article/3233). Clear it with a trademark search and keep the name easy to change.
- Privacy policy, support page, App Privacy answers, privacy manifest.
- [EU trader status](https://developer.apple.com/help/app-store-connect/manage-compliance-information/manage-european-union-digital-services-act-trader-requirements/): a trader's address, phone and email are shown publicly.
- Apply to the Small Business Program. Leave mainland China out at first.

Ask me before changing scope. Report anything you could not verify or test.
