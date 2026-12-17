# Pickleball Tournament System: Planning Document

_Status: draft v0.2, 17 Dec 2026. No code yet; this is the plan to agree before building._

## 0. Scope decisions (agreed with Will)

- **One organiser.** The system is built for a single tournament organiser running their own tournaments. It is not a multi-organiser platform: no organiser sign-up, no organisations, no platform fees.
- **Payments are deferred.** Players enter for free in the system for now; the organiser can collect fees outside it (e.g. bank transfer) and mark entries as paid manually. Online payments (Stripe) come in a later phase, and the data model leaves room for them (§3.5).
- **Priority is the core flow:** player account → tournament entry → draw generation → running matches and entering results with automatic advancement. Everything else is secondary.
- **Frontend visual design** (look and feel, colour scheme, mockups) is being researched separately and is not covered here.

## 1. What we're building

A mobile-first website that lets **players** find and enter pickleball tournaments, and lets **the organiser** run them on the day: build draws, start play, assign courts, record scores and advance winners automatically. It should be built so a native app can follow later without rewriting the backend.

### Core journeys

**Player**
1. Create a profile (name, gender, date of birth, skill rating, club, emergency contact).
2. Browse tournaments (date, location, categories, spaces left).
3. Enter one or more events (e.g. Men's Doubles 3.5, Mixed Doubles 50+) and choose or invite a partner.
4. Get confirmations and reminders, then on the day see "you're on court 4 next, vs X/Y".
5. View live draws, results and history.

**Organiser (Tournament Director, "TD")**
1. Create a tournament: venue, courts, dates, events/categories, caps, deadlines, format per event.
2. Watch entries come in, mark fees as paid if collected offline, manage waitlists, chase unpartnered players, close entries.
3. Seed and generate draws, then publish them.
4. Start the tournament: system assigns matches to free courts; TD overrides as needed.
5. Enter or approve scores; winners advance, pools resolve into brackets.
6. Publish results, issue medals, optionally submit to DUPR.

## 2. Key concepts (domain language)

Getting these words right early saves a lot of pain.

| Term | Meaning |
|---|---|
| **Tournament** | The whole event (e.g. "Leeds Winter Open, 14–15 Feb") at a venue with N courts. |
| **Event / Division** | A single competition inside a tournament, e.g. *Mixed Doubles, 3.5–3.99, 19+*. Defined by **discipline** (singles/doubles/mixed), **skill band**, **age band**, **gender**. |
| **Entry** | A team (1 or 2 players) registered into one event. |
| **Draw** | The structure of matches for an event: pools, bracket, or both. |
| **Stage** | A phase of a draw, e.g. "Pool stage" then "Knockout stage". |
| **Match** | Two entries playing; one or more **games**. |
| **Game** | Scored e.g. 11–7. Formats: 1 game to 11/15/21, best of 3 to 11, etc. Side-out or rally scoring. |
| **Court slot** | A court + time window that a match is assigned to. |

## 3. Features in more depth

### 3.1 Profiles & accounts
- Email + password and/or "Sign in with Google/Apple". Use a proven auth library rather than rolling our own.
- Profile fields: name, gender (needed for category eligibility, but handle sensitively, see §8), DOB (for age bands; store DOB, not age), self-declared skill level, **DUPR link** (optional), club, phone, emergency contact, photo.
- One person may need to book for someone else (parent for junior). Consider "managed profiles" later.
- Player history: past entries, results, medals.

### 3.2 Tournament listings
- Public list + search/filter by date, distance, level, price.
- Tournament page: schedule, venue map, events with spaces left, entry deadline, organiser contact, live draws once published.
- Shareable URLs and good link previews (Open Graph), since most promotion happens on WhatsApp/Facebook.

### 3.3 Entry & eligibility
- Eligibility rules per event: gender (M/F/Mixed/Open), age min/max on a reference date (e.g. age on 31 Dec of tournament year, a common convention), rating min/max (self-rated or DUPR), max entries per player per tournament.
- **Playing down is the main thing to police**: a 4.5 player entering 3.5. Options: trust + TD review, or require DUPR rating within band.
- Caps per event (e.g. 16 teams) and overall per player (e.g. max 2 events) to keep the schedule feasible.
- **Waitlist** (no payment needed): when an event is full, new entries go on a waitlist in order. If someone withdraws, the TD promotes the next entry (or the system does it automatically) and the player is told.
- **Entry statuses** the TD sees: pending partner, confirmed, waitlisted, withdrawn; plus a manual "paid" tick while payments are offline.

### 3.4 Doubles partner pairing (often underestimated)
Doubles is most of pickleball and partner handling is where tournament software gets messy.
- **Invite flow**: Player A enters, names Player B (by account search or email invite). B must accept. Entry is "pending partner" until both confirm.
- **Partner wanted list**: players without partners register as "looking"; TD or players can pair them. Optionally auto-pair by rating close to deadline.
- **Partner deadline**: if B never accepts by X date, A is moved to "looking" or withdrawn.
- **TD can create entries directly** (e.g. for players who rang up or entered on paper), including pairing two existing players.
- **Eligibility of the team**: e.g. for a skill band, is it the higher player's rating, or the team average? (Rules vary; make it configurable.)
- **Partner changes / withdrawals** after draws published: TD tool to substitute.

### 3.5 Payments (deferred; notes for a later phase)
**For now:** no online payments. Each event has an optional `fee_amount` for display, and the TD can tick an entry as "paid" (cash/bank transfer) on the admin screen. Entries are confirmed without payment. Building it this way means Stripe can be added later without reworking entries.

**When we add it later:**
- **Stripe** is the default choice: great UK support, Apple Pay/Google Pay out of the box (important for mobile), Stripe Checkout means we never touch card data (keeps PCI scope minimal).
- With one organiser, a **plain Stripe account** in the organiser's name is enough; Stripe Connect is not needed.
- Indicative UK fees: standard Stripe UK domestic card ~1.5% + 20p; international ~2.5% + 20p. Decide whether fees are absorbed or passed on as a booking fee.
- **Doubles**: decide whether each player pays their own share or one pays for the team.
- **Refunds**: per-tournament refund policy (e.g. full refund until entry close, 50% until 7 days before, none after; minus admin fee). TD can issue refunds from the admin screen. Note Stripe does not return its processing fee on refunds.
- **Waitlists with payment**: players on a waitlist shouldn't pay up front. When a space opens, the next person gets a time-limited payment link (e.g. 24h). (Without payments, the waitlist simply promotes the next entry and notifies them; see §3.3.)
- **Discount codes**, early-bird pricing, multi-event pricing (e.g. £25 first event, £15 each additional) are common.
- Use **Stripe webhooks** as the source of truth for "paid" status, never the browser redirect. Make webhook handling idempotent.
- Abandoned checkouts: hold a place for ~15 minutes during payment, then release it so popular events don't get blocked.

### 3.6 Draw generation
Formats to support (in rough priority order):

| Format | Notes |
|---|---|
| **Round robin (pools)** | Everyone in a pool plays each other. Great for guaranteed games. Pool sizes of 4–5 are typical. Use the circle method for scheduling. |
| **Pool play → single-elimination bracket** | Most popular amateur format. Top 1–2 per pool advance. Needs clear **tiebreakers**: wins, then head-to-head, then points differential, then points scored, then coin toss/TD decision. |
| **Single elimination** | Fast, brutal. Needs **byes** when entries aren't a power of 2; byes go to top seeds. |
| **Double elimination** | Winners + "back-draw"/consolation bracket. Common in US pickleball tournaments. Grand final rules (does the winners-bracket team need to lose twice?) must be configurable. Most complex to build. |
| **Consolation bracket** | First-round losers play a separate bracket; cheaper alternative to double elimination. |
| **Social formats** (later) | King of the court, rotating partners "round robin socials", ladder leagues. |

**Seeding**
- Seed by DUPR or self-rating, or manually by TD.
- Standard bracket placement keeps seeds 1 and 2 apart until the final (1 v 16, 8 v 9, etc.).
- When building pools, "snake" seeds across pools so pools are balanced, and optionally avoid putting partners from the same club together.
- TD must be able to **edit the draw before publishing** (swap teams, re-seed), and lock it once published.

**Match format per stage**: e.g. pools = 1 game to 15, knockouts = best of 3 to 11, final = best of 3 to 15. Store this per stage, not globally.

**Scoring**: support traditional side-out scoring and rally scoring (rally scoring is increasingly used, and USA Pickleball's 2026 rules adjusted how rally-scoring games can be won). Store game scores, not just winners, because tiebreakers need points.

The draw engine should be a **pure Python module** with no web/database dependencies, so it can be unit tested heavily. This is the riskiest logic in the system.

### 3.7 Scheduling & court allocation
This is the part most people underestimate.
- **Inputs**: courts available (and times), match durations by format (e.g. 1 game to 11 ≈ 20 min, best of 3 ≈ 45–60 min), player overlaps.
- **Constraints**:
  - A player in two events (e.g. Mixed and Men's Doubles) can't be on two courts at once.
  - Minimum rest between matches (e.g. 10–15 min).
  - Knockout matches can't start until their feeder matches finish.
  - Some courts may be reserved (e.g. show court for finals).
- **Two modes**, both needed:
  1. **Pre-planned schedule** published before the day ("Pool A starts 9:00 on courts 1–4"), so players know roughly when to arrive.
  2. **Live dynamic queue** on the day: when a court frees up, the system suggests the next **ready** match (both teams free and rested, dependencies done), prioritising matches holding up the schedule. TD confirms or overrides.
- Start with a simple greedy "next ready match" algorithm; don't build an optimiser up-front.
- **Estimated start times** for players ("you're ~3rd in the queue for court 2") is very valuable and easy once the queue exists.

### 3.8 Running the day (admin)
- **Check-in**: TD (or player via QR code) marks players present. No-shows → walkover/forfeit.
- **Start tournament/event** button: locks draws, begins court assignment.
- **Court board**: grid of courts showing current match, score, time elapsed, next match.
- **Result entry**: options, most to least controlled:
  1. TD/desk staff enter scores.
  2. Players enter scores on their phone; opponent confirms (or TD confirms). Fastest, but needs dispute handling.
  3. Referee/court monitor enters per court.
- **Corrections**: TD can edit a result after the fact; system must recompute advancement safely (and block edits if later matches already played, unless TD forces).
- Walkovers, retirements (injury mid-match), disqualifications.
- **Audit log** of every result change (who, when, old/new).

### 3.9 Live display
- **Big-screen view** (TV at the venue): court status, now playing, up next, latest results. Read-only, auto-refreshing, no login.
- **Player view on phone**: "my next match", live brackets, pool standings.
- **Public spectator view**: brackets and results for friends/family not on site.

### 3.10 Real-time updates
- Need: court board and brackets update within a second or two when a score is entered.
- **WebSockets** (or Server-Sent Events) from the backend; Postgres LISTEN/NOTIFY or Redis pub/sub to fan out between server instances.
- Keep it simple to start: 1 backend instance + WebSockets; a 5–10s polling fallback for flaky venue Wi-Fi. Sports halls often have poor signal, so the UI must handle reconnects gracefully and show "last updated" times.

### 3.11 Notifications
- **Email** (transactional): entry confirmation, partner invites, waitlist promotions, draw published, schedule changes, results. Use Postmark, Resend or Amazon SES.
- **On the day**: "You're on court 3 now" is the killer feature. Options: web push notifications (now supported on iPhone for sites added to home screen, but adoption is low), **SMS** via Twilio (costs per message but very reliable), or later native app push.
- Let users control preferences; separate transactional from marketing (marketing needs explicit consent).

### 3.12 Roles & permissions
| Role | Can |
|---|---|
| Guest | View public tournaments, draws, results. |
| Player | Manage own profile, entries, partner invites; enter/confirm own scores (if enabled). |
| Organiser / admin | Everything: create/manage tournaments, entries, draws, schedule, results, users. There is one organiser, so this is a site-wide admin role. |
| Tournament staff / desk (later) | Help on the day: enter scores, check-in, assign courts for a specific tournament. |
| Referee (optional, later) | Enter scores for assigned court(s). |

With a single organiser, an `is_admin` flag on users is enough for the MVP. Add a `tournament_staff(user, tournament, role)` table when helpers need limited access on the day.

### 3.13 Ratings: DUPR
- DUPR is the dominant global pickleball rating. Its **Partner API** allows: showing players' DUPR ratings (kept fresh via webhooks), linking accounts via **DUPR SSO** (manual DUPR ID entry isn't allowed), and submitting match results so tournaments become DUPR-rated.
- Process: generate a partner token, build integration, email DUPR with test credentials and compliance checklist; review takes up to ~10 business days. Only TDs/admins may submit matches. Pricing not published; needs a conversation with DUPR.
- **Recommendation**: not in MVP. Design the data model with an optional `dupr_id` and rating fields, use self-rated levels at first, add DUPR in a later phase.
- Also worth checking whether you'll sanction events with **Pickleball England** (or your national body) and whether they have ranking/results requirements.

## 4. Recommended tech stack

| Layer | Recommendation | Why |
|---|---|---|
| Frontend | **React + TypeScript**, **Vite**, **TanStack Query** for server data, **Tailwind CSS** (+ shadcn/ui components), React Router | Fast, mobile-friendly, huge ecosystem. TypeScript catches errors early. |
| PWA | Make it a **Progressive Web App** (installable, home screen icon, web push) | Gets 80% of an "app" feeling before building a real one. |
| Backend | **Python 3.12+ with FastAPI**, SQLAlchemy 2.0 + Alembic migrations, Pydantic | Async support for WebSockets, automatic OpenAPI docs, typed. The OpenAPI spec can **generate a typed TypeScript client** for React, and later the mobile app. |
| *(Alternative)* | Django + Django REST Framework (+ Channels for WebSockets) | Pick Django if you want the built-in **admin panel**, auth and batteries included, at the cost of a heavier, less API-first feel. Both are fine; FastAPI fits a React SPA + future app slightly better. |
| Database | **PostgreSQL** | Relational data with strong integrity (constraints and transactions matter for entries and draws), JSONB for flexible format config, LISTEN/NOTIFY for real-time. |
| Cache / pub-sub / jobs | **Redis** + a job queue (**ARQ**, Dramatiq or Celery) | Background jobs: emails, partner-invite deadlines, later DUPR sync. Can be skipped in the first MVP and added when emails are. |
| Auth | Own auth via a library (e.g. FastAPI-Users) **or** managed (Clerk, Auth0, Supabase Auth) | Managed auth saves time on social login, password reset, email verification. |
| Payments (later) | Stripe Checkout + webhooks on a single Stripe account | Deferred, see §3.5. |
| Email | Postmark / Resend | Reliable transactional delivery. |
| Hosting | See §9 | |
| Testing | pytest (esp. draw engine), Playwright for end-to-end | |
| Monitoring | Sentry (errors), simple uptime checks | You want to know if it breaks mid-tournament. |

**Mobile-first design rules**: big tap targets, works one-handed, works on slow connections, minimal typing (score entry with +/− buttons or number pads).

## 5. Data model sketch

```
users
  id, email, password_hash/auth_provider_id, first_name, last_name,
  gender, date_of_birth, phone, self_rating, dupr_id, dupr_rating_singles,
  dupr_rating_doubles, club, emergency_contact, is_admin, created_at, deleted_at

tournaments
  id, name, slug, venue_name, venue_address, lat, lng,
  starts_at, ends_at, entry_opens_at, entry_closes_at, partner_deadline,
  status (draft|published|entries_open|entries_closed|in_progress|completed|cancelled),
  timezone, description

tournament_staff         (later: helpers with limited access on the day)
  tournament_id, user_id, role (desk|referee)

courts
  id, tournament_id, name/number, is_available, notes

events                   (a.k.a. divisions/categories)
  id, tournament_id, name, discipline (singles|doubles|mixed),
  gender_rule (men|women|mixed|open), min_age, max_age, age_reference_date,
  min_rating, max_rating, rating_rule (higher|average),
  max_entries, fee_amount (display only for now), status, format_template (jsonb)

entries                  (a team in an event)
  id, event_id, status (pending_partner|confirmed|waitlisted|withdrawn),
  seed, waitlist_position, team_rating, paid_offline (bool), created_by, created_at

entry_players
  entry_id, user_id, role (captain|partner), invite_status (invited|accepted|declined)

-- LATER, when online payments are added:
-- payments (id, user_id, entry_id, stripe ids, amount, currency, status)
-- refunds  (id, payment_id, amount, reason, stripe_refund_id, created_by)
-- waitlist_offers (id, entry_id, offered_at, expires_at, status)

stages                   (phases of an event's draw)
  id, event_id, order, type (round_robin|single_elim|double_elim|consolation),
  config (jsonb: pool size, advancing count, match format, tiebreakers),
  status

pools
  id, stage_id, name ("Pool A")

pool_entries
  pool_id, entry_id, seed_in_pool

matches
  id, stage_id, pool_id (nullable), round, bracket_position,
  bracket_side (winners|losers|final), entry_a_id, entry_b_id (nullable = TBD/bye),
  winner_to_match_id, winner_to_slot, loser_to_match_id, loser_to_slot,
  format (jsonb: games, points_to, win_by, scoring: rally|sideout),
  status (pending|ready|called|in_progress|completed|walkover|retired),
  court_id, scheduled_at, called_at, started_at, completed_at,
  winner_entry_id, result_entered_by, result_confirmed_by

games
  match_id, game_number, score_a, score_b

check_ins
  tournament_id, user_id, checked_in_at, checked_in_by

audit_log
  id, actor_user_id, entity_type, entity_id, action, before (jsonb),
  after (jsonb), created_at

notifications
  id, user_id, type, channel (email|sms|push), payload, sent_at, status
```

Key design ideas:
- **Matches link to their next match** (`winner_to_match_id`, `loser_to_match_id`). Generating a bracket = creating all matches up front with these links; advancing = filling the slot in the next match. Byes are matches with one side empty that auto-complete.
- **Pool standings are computed**, not stored (or cached), from games, so corrections recompute automatically.
- **Money in integer pence**, never floats (relevant once payments arrive).
- **Timezones**: store UTC, display in tournament's timezone.

## 6. Architecture overview

```
 [Phone browser / PWA]  [Venue TV screen]  [Admin laptop/tablet]
            \                 |                  /
             \___ HTTPS (REST) + WebSocket ____/
                              |
                  [FastAPI app (Python)]
                   |    |          |    \
          [Postgres] [Redis]  [Job worker]  ---> Email (later: SMS, Stripe, DUPR)
```

- Backend organised by domain modules: `accounts`, `tournaments`, `entries`, `draws` (pure engine), `scheduling`, `live`, `notifications`.
- API-first: the React site and the future mobile app use the **same API**.

## 7. Things you might not have considered

1. **Venue Wi-Fi/signal**. Design for intermittent connectivity on the admin side; maybe allow offline score entry that syncs later (phase 7).
2. **Players in multiple events** cause scheduling clashes; this is the hardest scheduling constraint.
3. **Tiebreak rules** must be decided and displayed publicly before the event, or you'll have arguments.
4. **Withdrawals after draw publication**: re-draw vs walkover vs substitute.
5. **Minimum entries**: what if an event only gets 3 teams? Merge events, change format to round robin, or cancel.
6. **Ratings integrity** (sandbagging) and how disputes are resolved.
7. **Juniors**: under-18s need parental consent and extra data protection care.
8. **Liability waiver / terms acceptance** at registration (store which version each player accepted and when).
9. **Accessibility**: colour-blind-safe court boards, readable at a distance.
10. **Printing**: TDs still want printable draw sheets and score cards as a fallback.
11. **Cancellation for weather/venue issues**: a way to cancel an event and notify everyone entered.
12. **When payments arrive**: refund policy, chargebacks and possibly VAT need thinking through.
13. **Data export**: CSV of entries, results (TDs love spreadsheets).
14. **Photo/media consent** if you publish photos of players.
15. **Spam/fake accounts and double-booking**: email verification, one account per person.

## 8. GDPR & legal (UK/EU)

- **Lawful basis**: contract for registration data; consent for marketing; legitimate interest for publishing results (tell people clearly).
- **Public draws show names**. State this at sign-up. Consider letting players show only "first name + initial" publicly.
- **Special care**: DOB, gender, phone, emergency contact, any medical notes (avoid collecting medical data unless needed). Minors' data needs parental consent.
- **Data minimisation**: only collect what eligibility and safety require.
- **Rights**: let users download their data and delete their account (anonymise match history instead of deleting, so brackets stay intact).
- **Retention policy**: e.g. delete emergency contacts 30 days after event.
- **Processors** (email provider, hosting, later Stripe): need Data Processing Agreements; prefer UK/EU data regions.
- **Cookie banner** only needed if you add non-essential cookies (analytics/marketing); use privacy-friendly analytics (Plausible) to avoid it.
- **Privacy policy & terms** before launch. Register with the ICO (UK) if processing personal data as a business (small annual fee).
- Once payments arrive, never store card details: Stripe handles that.

## 9. Hosting & operations

Recommended for MVP (low cost, low ops):
- **Frontend**: Vercel, Netlify or Cloudflare Pages (static React build + CDN).
- **Backend + worker**: **Render**, **Railway** or **Fly.io** (container-based, supports WebSockets). Choose a London/EU region.
- **Database**: managed Postgres (Render/Railway/Neon/Supabase) with automated daily backups and point-in-time recovery.
- **Redis**: managed (Upstash/Render), only once background jobs or WebSockets need it.
- Rough cost at MVP scale: **~£20–60/month**.
- **Environments**: local (Docker Compose), staging, production.
- **CI/CD**: GitHub Actions running tests, linting and deploys on merge.
- **Load reality**: even a big tournament is a few hundred users and a few TV screens; a single small server is plenty. Optimise for reliability on the day, not scale.
- **Tournament-day safety**: don't deploy during live events; have a manual fallback (printed draws).

## 10. Later: migrating to a native app

- Keep **all business logic in the API**; the React site should be a "thin" client. Then the app is just another client.
- Generate typed API clients from FastAPI's OpenAPI spec so web and app share contracts.
- **React Native (Expo)** is the natural next step: reuses React and TypeScript skills, and some code (API client, types, validation, hooks) can be shared in a monorepo.
- Before that, a **PWA** covers home-screen install and web push; it might be enough for a long time.
- Native app adds: reliable push notifications, offline mode, faster score entry, wallet passes for check-in.
- App stores: payments for **physical-world services** like tournament entry can use Stripe rather than Apple/Google in-app purchase (a key reason this is viable).

## 11. Phased roadmap

The order follows the core flow: **accounts → entry → draw → results**. Each phase ends with something the organiser can actually use.

### Phase 0: Foundations (1–2 weeks)
- Repo structure (monorepo: `/frontend`, `/backend`), Docker Compose dev environment, CI, linting.
- Deploy a "hello world" to a staging site so every later step is testable on a phone.

### Phase 1: Accounts & tournament setup (2–3 weeks)
- Player sign-up, log-in, password reset, email verification, profile (name, gender, DOB, self-rating, club, emergency contact).
- Admin (organiser) role.
- Admin creates a tournament, its events/categories (discipline, gender, age band, rating band, cap, format) and courts.
- Public tournament list and tournament pages.

### Phase 2: Entries (2–3 weeks)
- Players enter singles and doubles events, with eligibility checks (gender/age/self-rating) and per-player limits.
- Doubles partner invite and accept, partner deadline, "looking for a partner" list.
- Waitlist when an event is full, with promotion when someone withdraws.
- Admin entries screen: view/filter entries, add or edit entries manually, pair players, withdraw, tick "paid" for offline payments, export CSV.
- Email: entry confirmation and partner invites.

### Phase 3: Draws (2–4 weeks)
- Pure Python draw engine, heavily unit-tested.
- Formats: **round robin pools**, **single elimination** (with byes), **pools → knockout**.
- Seeding by self-rating with manual edit; snake seeding into pools.
- Admin reviews, edits and then publishes the draw; public draw pages.
- Per-stage match format (games, points to, win by, rally/side-out).

### Phase 4: Running the day & results (3–4 weeks)
- Admin "start event", check-in and no-shows/walkovers.
- Court board: simple "next ready match" assignment, with admin override.
- Admin/desk score entry; automatic advancement; pool standings with published tiebreakers; corrections with recalculation and an audit log.
- Live public view of draws, results and courts on a phone, plus a big-screen court display (refresh by polling to start).
- Printable draw sheets as a fallback.
- **Goal**: run a small real tournament (e.g. 30–60 players, 4–8 courts) end to end.

### Phase 5: Smoother tournament days
- Real-time updates over WebSockets.
- Players enter their own scores with opponent confirmation; QR check-in.
- "You're on court X" notifications and estimated start times.
- Double elimination and consolation brackets; pre-planned schedule generation.
- Helper/desk staff accounts with limited access.

### Phase 6: Payments & ratings
- Stripe Checkout on the organiser's Stripe account, webhooks, refunds and refund policy, paid waitlist offers, early-bird/multi-event pricing.
- DUPR SSO, rating display and result submission (needs DUPR approval).
- Player history and stats.

### Phase 7: App & extras
- React Native app (Expo), offline-capable score entry.
- Leagues, ladders, social round-robin sessions.

The week estimates assume one developer working part-time-ish with Claude's help; treat them as rough.

## 12. Open questions for Will

1. **Where?** UK only (I've assumed UK: GDPR, Pickleball England), or wider?
2. **Typical size** of tournament: players, courts, days? And how many tournaments a year?
3. **Ratings**: self-rated, DUPR, or another national rating? Should a DUPR rating be required for skill-banded events?
4. **Formats** the organiser uses most: pools → knockout? Double elimination? Game format (to 11, to 15, rally scoring)?
5. **Doubles skill bands**: is a team's level judged by the higher-rated player or the average?
6. **Tiebreak rules** the organiser already uses for pools.
7. **Score entry on the day**: organiser/desk only to start, or players on their phones?
8. **Juniors**: will under-18s enter?
9. **Entry fees while payments are offline**: is a manual "paid" tick for the organiser enough?
10. **Timeline**: is there a target tournament date to build towards?
11. **Backend preference**: FastAPI (recommended) vs Django (more built-in admin)? Any existing experience to lean on?
12. **Auth**: own accounts vs managed service (Clerk/Auth0), and is Google/Apple sign-in wanted at launch?
13. **Branding/name** and domain?

## 13. Existing products worth looking at

For inspiration and to see what players already expect: PickleballBrackets / PickleballTournaments.com (US market leaders, now part of Pickleball.com, DUPR-integrated), R2 Sports, CourtReserve (club management), Playtomic (booking, popular in UK/EU). Worth registering for a tournament on one to experience the player flow.

## Sources
- DUPR Partner API docs: https://dupr.gitbook.io/dupr-raas
- DUPR & PickleballBrackets alignment: https://www.dupr.com/post/pickleballbrackets-pickleball-com-and-pickleball-tournaments-align-with-dupr-marking-a-major-step-forward-for-the-growth-of-the-game
- Stripe Connect for UK event organisers (fees, refunds): https://tickts.co.uk/blog/stripe-connect-event-organisers
- 2026 USA Pickleball rule changes (rally scoring): https://www.playpickleball.com/2026-usa-pickleball-rule-changes-whats-changing-this-year/
- Pickleball software overview: https://pickleball.com/blogs/pickleball-software-for-every-need-1
