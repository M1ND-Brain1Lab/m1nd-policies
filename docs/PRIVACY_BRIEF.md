# Privacy policy brief

The facts the privacy policy (`datenschutzerklaerung.de.html` and
`datenschutzerklaerung.en.html`) has to cover, for whoever writes its text:
a generator such as Datenschutz-Generator.de, or a lawyer. It holds facts
and decisions only, no legal text. Each heading below names the policy
sections it feeds. The policy was drafted by Claude (2026-12-02) and
rewritten on 2026-12-03 with the decisions below; its
`<!-- For review: … -->` notes (`Zur Prüfung` in German) mark what the lawyer
must check.

Last checked against the product: 2026-12-03. The consents, the age
confirmation, the full Start from zero and the retention jobs are being
built in `m1nd` and `brain1lab.com` (the task of 2026-12-03); the policy
describes them as they will ship.

## Who is involved

| Part | What it is | Who uses it |
|---|---|---|
| The M1ND app | iOS and Android app for mental training in football | Players aged 16 and over, including 16- and 17-year-olds in youth teams |
| The panel | Web panel for clubs | Club admins and psychologists; Brain 1 lab's super admins |
| The website | `brain1lab.com/m1nd`, with a waiting-list form | Anyone aged 16 and over who is interested: players, parents, coaches, club staff, psychologists |

## What data is processed (Overview of processing, Recipients, the app, panel and waiting-list sections)

### The app

- **Account:** email and password, or Sign in with Apple or Google. Apple
  may give a private relay address instead of the real email. The account is
  there so the player's data comes back on a new phone.
- **Age confirmation:** before signing in, the player ticks "I am 16 or
  older"; all three sign-in buttons wait for it. It is stored as a consent
  record when the account is made. Accounts made before this were asked once.
- **Anonymous ID** (`ID-XXX-XXX`) and the **club** the player joined, with the
  club's code, QR code or link. The club sees only the anonymous ID, never
  the name, email or Apple / Google identity.
- **Consent records:** for each consent given or withdrawn in the app, its
  kind (age 16, syncing, sharing training, sharing diary notes, a report),
  the time and the version of the wording the player saw. Kept while the
  account exists; each change also writes an audit-log entry without content.
- **Synced data**, one copy per account, readable only by that account, and
  only with the player's **explicit consent to syncing**, asked during
  onboarding before the first sync: journal, check-ins (energy readings),
  routines, personal plan, game cards, Mental Movie and calm place. This
  includes **health-related data** (Art. 9 GDPR). It is not encrypted by the
  app beyond the transport and the database's own encryption. Without the
  consent the data stays on the phone only and cannot be restored on a new
  phone. Withdrawing it in the app deletes the synced copy; the data stays on
  the phone.
- **Audit log:** which account action happened and when (for example joining
  a club, giving or withdrawing a consent, deleting the account, turning
  sharing on or off, sending a report), without content. It also backs the
  rate limits.
- **Shared training (D16)**, off until the player turns it on and confirms
  a sheet that lists what is shared and who reads it:
  - The player picks one or more psychologists of their club (a solo psychologist
    the club works with counts) to share with. While it is on, the app sends:
    - **sessions:** the tool, its mode, where it was started, activation
      before and after (1–10), "Did it help?", the time and the duration;
    - **moment check-ins:** the moment, energy before and after (1–10) and
      whether a routine was used;
    - **diary ratings:** match or training, activation, how they played
      (1–5) and mood (1–5);
    - **daily check-ins:** energy (1–10), sleep (1–10), mood (1–5) and the
      time; the check-in's own words only with the notes switch below;
    - **diary notes** (the words the player wrote) only with a second
      switch, also off by default, with its own confirmation.
  - It is stored on Supabase under the anonymous ID, with when sharing
    started and when the app last sent something. This is health-related
    data (Art. 9 GDPR).
  - **Who reads it:**
    - the psychologists the player picked;
    - Brain 1 lab's super admins, who can read every player's shared rows
      (decision 6);
    - the club's admin, who sees how many players share and the club
      analysis: totals and averages built from the shared rows of the
      players who share (sessions by tool and mode, activation before and
      after, "Did it help?", diary ratings and mood, moment check-ins), for
      7, 30 or 90 days, never single rows or names (decision 7). With few
      sharing players these figures may point to one player; the policy
      says so.
  - Leaving a club removes that club's psychologists from the player's
    picks; with no one left, sharing stops.
- **Daily check-in shared with the club (D20, decided 2026-12-07)**, off
  until the player turns it on and confirms its own sheet (a separate
  consent, `share_club`, recorded with the wording version):
  - What goes: each daily check-in's energy (1–10), sleep (1–10) and mood
    (1–5) and its time, from when the player turned it on; never the
    check-in's note, never anything from before.
  - Stored on Supabase under the anonymous ID, in the same table as the
    daily check-ins shared with psychologists. Health-related data
    (Art. 9 GDPR).
  - **Who reads it:** the club's admin, player by player by anonymous ID
    (never the name or email), only while the club's license is valid,
    through a server function that logs each look in the audit log; and
    Brain 1 lab's super admins (decision 6). It works without the
    shared-training switch, and psychologists do not see it through this
    switch.
  - Turning it off, leaving the club or Start from zero deletes it, unless
    a psychologist the player shares with still receives it.
- **Reports sent to a psychologist (D17):**
  - The player ticks the sections and the period (diary notes off by
    default), reads the exact text in the app, picks one psychologist and
    sends it. A line above the send button says that sending is consent to
    send this report to this psychologist; each send stores a consent
    record. The text carries the anonymous ID and the period, never the
    name or email.
  - It is stored on Supabase: the text (up to 30,000 characters), who it
    went to and when. The psychologist can write **one reply** (up to 2,000
    characters), which the player reads in the app; when the player first
    sees it is stored too. Health-related data (Art. 9 GDPR).
  - **Who reads it:** the psychologist it was sent to and Brain 1 lab's
    super admins. The club's admin and other psychologists do not.
  - This works without the shared-training switch.
- **The report as a PDF or CSV:** the app makes the file on the phone from
  the sections the player ticked and hands it to the phone's share sheet;
  the player picks the app it goes to (email, messenger, AirDrop…). M1ND
  stores nothing and sends nothing to a server for this.
- **Report by email (later):** the player will be able to send their report
  to an address they type. It passes through and is not stored. Not live
  yet: it needs the email provider.
- **Start from zero** deletes all the player's data: on the phone, the
  synced copy, the shared training (sharing is turned off), the daily
  check-ins shared with the club (that switch is turned off) and the sent
  reports with their replies, also for the psychologist. The account, the
  club membership and the consent to syncing stay.
- **Not collected:** no analytics, no advertising, no crash reporting, no
  device ID, no location.

### The panel

- **Staff accounts:** email, password, role (super admin, solo psychologist,
  organization admin, organization psychologist) and organization.
- **Staff terms:** when a staff member accepts the terms of use for staff
  (before publishing club techniques), the panel records who accepted which
  version and when. Club techniques themselves (exercise texts and timings)
  hold no personal data; the terms forbid putting any in them.
- **Super admins** during the beta are members of the M1ND development team
  at Brain 1 lab's office in Neu-Isenburg, who need the access for support
  (decision 6). A super admin can delete a single player's account and all
  its data from the panel, for example when an account belongs to someone
  under 16.

### The website waiting list (live since 2026-11-30)

The "Sign up" buttons on `brain1lab.com/m1nd` open a form:

| Field | Required |
|---|---|
| Email | Yes |
| Role: player, parent, coach, club staff, psychologist or other | Yes |
| Name | No |
| Club or team | No |
| "I am 16 or older", unticked by default | Yes |
| Consent box, unticked by default | Yes |

Saved with each sign-up: which button was used (`nav`, `hero`, `teams`), the
age confirmation (its time), the consent wording's version and the time of
consent. Signing up again with the same email updates the entry. A hidden
field filters out bots. The sign-up itself stores no IP address; Vercel and
Supabase keep their usual request logs.

The consent line, version `2026-12-03` (the age box was added to the
`2026-11-30` wording), word for word:

> I am 16 or older.
>
> Email me about M1ND. I can unsubscribe at any time. See the privacy policy.

"privacy policy" links to `datenschutzerklaerung.en.html`. The form is in
English only, so it links to the English page, although the German one is
binding.

## Purposes and legal bases (Relevant legal bases)

The lawyer confirms each legal basis. Purposes, with the basis the policy
names:

- **App and panel:** providing the service the user signs up for (contract,
  Art. 6(1)(b)).
- **Synced data:** bringing the player's data back on a new phone. Includes
  health-related data (explicit consent, Art. 9(2)(a)).
- **Shared training and sent reports (D16, D17):** the player's own choice
  to let the psychologist they pick follow their training and answer them,
  and the club analysis built from shared training (explicit consent,
  Art. 9(2)(a), each asked separately).
- **Daily check-in shared with the club (D20):** the player's own choice to
  let their club's admin see how they check in each day (explicit consent,
  Art. 9(2)(a), asked separately from the others).
- **Waiting list:** emailing people about M1ND's launch and answering clubs
  that ask for information (consent, Art. 6(1)(a)).
- **Audit log, rate limits and technical logs:** protecting the service
  against misuse (legitimate interests, Art. 6(1)(f)).
- **Consent records:** proving the consents (Art. 7(1); legal obligation,
  Art. 6(1)(c)).

## Processors (Service providers, Providing the websites)

| Processor | For | Where |
|---|---|---|
| Supabase | Database, sign-in and server functions: accounts, synced data, consent records, shared training, reports, staff, audit log, waiting list; password-reset emails | Ireland, EU (`eu-west-1`) |
| Vercel | `brain1lab.com` and its sign-up route, the feedback endpoint, the panel | US company |
| Apple | Sign in with Apple, App Store | US company |
| Google | Google sign-in, Google Play | US company |
| GitHub | GitHub Pages, which hosts the policy pages | US company |
| Email provider | Reports, license-expiry mails, waiting-list emails | Not chosen yet; named before any email is sent |

Technical access logs, as the policy states them: Vercel 1 day (Pro without
Observability Plus), Supabase 7 days (Pro), GitHub Pages as GitHub states.
Both plans are still to be confirmed in the dashboards (see Still open).

## International transfers (International data transfers)

- Users in **India** (a launch country); data stays in the EU. China later.
- Vercel, GitHub, Apple and Google are US companies.

## Retention (Storage and deletion)

- **App data:** while the account exists; deleted with the account, with
  Start from zero, and the synced copy when the sync consent is withdrawn.
- **Consent records:** while the account exists.
- **Shared training:** until the player turns sharing off or uses Start from
  zero, which deletes everything shared; turning diary notes off deletes the
  notes. No time-based deletion while sharing stays on. Deleted with the
  account.
- **Daily check-ins shared with the club:** until the player turns it off,
  leaves the club or uses Start from zero (unless a psychologist still
  receives them). No time-based deletion while it stays on. Deleted with
  the account.
- **Sent reports and replies:** until Start from zero or the account is
  deleted. Also deleted when the psychologist it went to is removed from
  M1ND. There is no way to delete a single sent report.
- **Waiting list:** until the person unsubscribes or asks to be removed, and
  at the latest 12 months after M1ND's launch. The launch date is not fixed
  yet; a scheduled job deletes the entries once it is set.
- **Audit log:** each entry 12 months, then deleted automatically, also
  after the account is deleted (the entries lose their link to the account).
- **Technical access logs:** Vercel 1 day, Supabase 7 days.

## Your rights (Rights of data subjects)

- **App:** the account can be deleted in the app, which deletes its data.
  Start from zero deletes all the data and keeps the account.
- **Syncing:** the consent can be withdrawn in the app (You › Privacy),
  which deletes the synced copy.
- **Shared training:** the player can turn it off in the app at any time,
  which deletes what was shared, or turn off only the diary notes.
- **Sent reports:** by Start from zero or by deleting the account.
- **Waiting list:** there are no emails yet, so there is no unsubscribe link
  yet. Until there is, removal is by writing to the contact email
  (`info@brain1lab.com`); the entry is then deleted.

## Minors (Minimum age)

- M1ND is for people aged 16 and over, the app and the waiting list alike.
  Players aged 16 and 17 give the consents in the app themselves; there is
  no parental consent step.
- If Brain 1 lab learns that an account belongs to someone under 16, a
  super admin deletes it in the panel.

## Decisions

Made with the client (2026-12-03), and no longer open:

1. **Minimum age 16** for the app and the waiting list; 16- and
   17-year-olds give consent themselves.
2. **Explicit consent (Art. 9(2)(a))**, asked separately for syncing,
   sharing training, sharing diary notes and each report (tapping send is
   the consent).
3. **Waiting-list retention:** deleted at the latest 12 months after
   M1ND's launch.
4. **Age on the waiting list:** a required "I am 16 or older" box.
5. **The legal entity:** Brain 1 lab GmbH, as in its imprint on
   brain1lab.com (2026-12-02).
6. **Super admins and shared data (resolved):** during the beta, the M1ND
   development team in the Neu-Isenburg office holds super admin read access
   to every player's shared training and every sent report and reply, for
   support; the policy names it. To be reviewed after the beta, and the
   policy updated before the access changes.
7. **The club analysis (resolved):** the club's admin sees the club
   analysis (totals and averages, 7, 30 or 90 days) built from the shared
   data; the policy names it and that few sharing players may be
   identifiable.
8. **Shared training while sharing stays on:** no time-based deletion. A
   single sent report cannot be deleted; Start from zero deletes them all.
9. **Audit log:** each entry kept 12 months, then deleted automatically,
   also after the account is deleted.
10. **Start from zero** deletes all user data: on the phone, the synced
    copy, shared training (sharing turned off) and sent reports with their
    replies. The account, the club membership and the sync consent stay.
11. **Technical logs:** Vercel 1 day (Pro, no Observability Plus), Supabase
    7 days (Pro).
12. **The daily check-in shared with the club (D20, 2026-12-07):** a player
    may let their club's admin see their daily check-in (energy, sleep and
    mood, never the note) by anonymous ID, with its own switch and consent.
    The policy text for it is written by the lawyer; until then the app
    ships with it switched off.

## Still open

- The data protection officer: Dr Georg F. Schröder (legal data Schröder
  Rechtsanwaltsgesellschaft mbH) is named in the policy; it is not yet
  confirmed that his appointment covers M1ND, nor whether he has a direct
  contact address.
- Data processing agreements with Supabase, Vercel and GitHub; their and
  Apple's and Google's DPF certification; whether Apple and Google are
  processors or controllers for sign-in.
- India: whether the DPDP Act 2023 needs additional notices.
- Password resets: Supabase's built-in mail sending or a custom SMTP
  provider.
- If the development team is employed by another group company and not by
  Brain 1 lab GmbH, an intra-group data processing agreement, and the policy
  names that company.
- The Supabase and Vercel plans, checked in their dashboards, so the log
  periods above hold. If Supabase stays on Free, its logs last 1 day, and the
  policy changes.
- The email provider: needed before any waiting-list email, together with a
  confirmation email (double opt-in) and an unsubscribe link.

When a decision is made or the product changes, update this brief and the
`For review` notes and the policy text in both languages in the same commit.
