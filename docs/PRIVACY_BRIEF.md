# Privacy policy brief

The facts the privacy policy (`datenschutzerklaerung.de.html` and
`datenschutzerklaerung.en.html`) has to cover, for whoever writes its text:
a generator such as Datenschutz-Generator.de, or a lawyer. It holds facts
and open decisions only, no legal text. Each heading below names the policy
sections it feeds. The policy is a draft written by Claude (2026-12-02); its
`<!-- For review: … -->` notes (`Zur Prüfung` in German) mark what the lawyer
must check, and `{{OPEN: …}}` (`{{OFFEN: …}}`) marks the open decisions below.

Last checked against the product: 2026-12-02.

## Who is involved

| Part | What it is | Who uses it |
|---|---|---|
| The M1ND app | iOS and Android app for mental training in football | Players, including minors in youth teams |
| The panel | Web panel for clubs | Club admins and psychologists |
| The website | `brain1lab.com/m1nd`, with a waiting-list form | Anyone interested: players, parents, coaches, club staff, psychologists |

## What data is processed (Overview of processing, Recipients, the app, panel and waiting-list sections)

### The app

- **Account:** email and password, or Sign in with Apple or Google. Apple
  may give a private relay address instead of the real email. The account is
  there so the player's data comes back on a new phone.
- **Anonymous ID** (`ID-XXX-XXX`) and the **club** the player joined, with the
  club's code, QR code or link. The club sees only the anonymous ID, never
  the name, email or Apple / Google identity.
- **Synced data**, one copy per account, readable only by that account:
  journal, check-ins (energy readings), routines, personal plan, game cards,
  Mental Movie and calm place. This includes **health-related data**
  (Art. 9 GDPR). It is not encrypted by the app beyond the transport and the
  database's own encryption.
- **Audit log:** which account action happened and when (for example joining
  a club, deleting the account, turning sharing on or off, sending a
  report), without content. It also backs the rate limits.
- **Shared training (D16)**, off until the player turns it on in the app:
  - The player picks one or more psychologists of their club (a solo psychologist
    the club works with counts) to share with. While it is on, the app sends:
    - **sessions:** the tool, its mode, where it was started, activation
      before and after (1–10), "Did it help?", the time and the duration;
    - **moment check-ins:** the moment, energy before and after (1–10) and
      whether a routine was used;
    - **diary ratings:** match or training, activation, how they played
      (1–5) and mood (1–5);
    - **diary notes** (the words the player wrote) only with a second
      switch, also off by default.
  - It is stored on Supabase under the anonymous ID, with when sharing
    started and when the app last sent something. This is health-related
    data (Art. 9 GDPR).
  - **Who reads it:**
    - the psychologists the player picked;
    - the platform's super admins, who can read every player's shared rows
      (see Open decisions);
    - the club's admin, who sees how many players share and the club
      analysis: totals and averages built from the shared rows of the
      players who share (sessions by tool and mode, activation before and
      after, "Did it help?", diary ratings and mood, moment check-ins), for
      7, 30 or 90 days, never single rows or names. With few sharing
      players these figures may point to one player (see Open decisions).
  - Leaving a club removes that club's psychologists from the player's
    picks; with no one left, sharing stops.
- **Reports sent to a psychologist (D17):**
  - The player ticks the sections and the period (diary notes off by
    default), reads the exact text in the app, picks one psychologist and
    sends it. The text carries the anonymous ID and the period, never the
    name or email.
  - It is stored on Supabase: the text (up to 30,000 characters), who it
    went to and when. The psychologist can write **one reply** (up to 2,000
    characters), which the player reads in the app; when the player first
    sees it is stored too. Health-related data (Art. 9 GDPR).
  - **Who reads it:** the psychologist it was sent to and the platform's
    super admins. The club's admin and other psychologists do not.
  - This works without the shared-training switch.
- **The report as a PDF or CSV:** the app makes the file on the phone from
  the sections the player ticked and hands it to the phone's share sheet;
  the player picks the app it goes to (email, messenger, AirDrop…). M1ND
  stores nothing and sends nothing to a server for this.
- **Report by email (later):** the player will be able to send their report
  to an address they type. It passes through and is not stored. Not live
  yet: it needs the email provider.
- **Not collected:** no analytics, no advertising, no crash reporting, no
  device ID, no location.

### The panel

- **Staff accounts:** email, password, role (super admin, solo psychologist,
  organization admin, organization psychologist) and organization.

### The website waiting list (live since 2026-11-30)

The "Sign up" buttons on `brain1lab.com/m1nd` open a form:

| Field | Required |
|---|---|
| Email | Yes |
| Role: player, parent, coach, club staff, psychologist or other | Yes |
| Name | No |
| Club or team | No |
| Consent box, unticked by default | Yes |

Saved with each sign-up: which button was used (`nav`, `hero`, `teams`), the
consent wording's version and the time of consent. Signing up again with the
same email updates the entry. A hidden field filters out bots. The sign-up
itself stores no IP address; Vercel and Supabase keep their usual request
logs.

The consent line, version `2026-11-30`, word for word:

> Email me about M1ND. I can unsubscribe at any time. See the privacy policy.

"privacy policy" links to `datenschutzerklaerung.en.html`. The form is in
English only, so it links to the English page, although the German one is
binding.

## Purposes and legal bases (Relevant legal bases)

The lawyer chooses each legal basis. Purposes:

- **App and panel:** providing the service the user signs up for.
- **Synced data:** bringing the player's data back on a new phone. Includes
  health-related data.
- **Shared training and sent reports (D16, D17):** the player's own choice
  to let the psychologist they pick follow their training and answer them.
  Both are off until the player acts, and include health-related data.
- **Club analysis:** giving the club's admin totals from the players who
  share.
- **Waiting list:** emailing people about M1ND's launch and answering clubs
  that ask for information. Based on the consent box.
- **Audit log and rate limits:** protecting the service against misuse.

## Processors (Service providers, Providing the websites)

| Processor | For | Where |
|---|---|---|
| Supabase | Database, sign-in and server functions: accounts, synced data, staff, audit log, waiting list | Ireland, EU (`eu-west-1`) |
| Vercel | `brain1lab.com` and its sign-up route, the feedback endpoint, the panel | US company |
| Apple | Sign in with Apple, App Store | US company |
| Google | Google sign-in, Google Play | US company |
| GitHub | GitHub Pages, which hosts the policy pages | US company |
| Email provider | Reports, license-expiry mails, waiting-list emails | Not chosen yet; named before any email is sent |

## International transfers (International data transfers)

- Users in **India** (a launch country); China later.
- Vercel, Apple and Google are US companies.

## Retention (Storage and deletion)

- **App data:** while the account exists; deleted with the account.
- **Shared training:** until the player turns sharing off, which deletes
  everything shared; turning diary notes off deletes the notes. Deleted
  with the account. **Open:** whether old rows are also deleted after a
  fixed time while sharing stays on.
- **Sent reports and replies:** kept while the account exists, deleted
  with it. A report is also deleted when the psychologist it went to is
  removed from M1ND. There is no way to delete a single sent report in v1.
- **Waiting list:** until the person unsubscribes or asks to be removed.
  **Open:** whether entries are also deleted after a fixed time (for example
  12 months after launch).
- **Audit log:** **Open:** how long it is kept.

## Your rights (Rights of data subjects)

- **App:** the account can be deleted in the app, which deletes its data.
- **Shared training:** the player can turn it off in the app at any time,
  which deletes what was shared, or turn off only the diary notes.
- **Sent reports:** in v1 only by deleting the account.
- **Waiting list:** there are no emails yet, so there is no unsubscribe link
  yet. Until there is, removal is by writing to the contact email
  (`info@brain1lab.com`); the entry is then deleted.

## Minors (Minors)

- Players include minors (youth teams). How parental consent is collected
  for the app is **pending** (Q12, with Jan and a lawyer).
- The same decision sets the wording, and any extra step, of the sharing
  switch and of sending a report for players under 18.
- **Open:** whether the waiting list asks for an age of 16 or more, or
  points under-16s to a parent. Today it asks no age; "parent" is one of the
  roles.

## Open decisions

1. Waiting-list retention: a fixed end date or not.
2. Age on the waiting list: ask for 16+ or not.
3. The email provider: needed before any waiting-list email, together with a
   confirmation email (double opt-in) and an unsubscribe link.
4. Parental consent in the app (Q12).
5. The legal entity: Brain 1 lab GmbH, as in its imprint on brain1lab.com
   (filled in 2026-12-02).
6. **Super admins and shared data:** the database lets super admins read
   every player's shared training and every sent report and reply, while
   the product decisions (D16, D17) say only the picked psychologist reads
   them. Either the policy names this access, or the access is narrowed in
   the product first.
7. **The club analysis:** the club's admin sees totals and averages built
   from the shared data, while D16 says the admin sees only how many players
   share. Decide whether that stays, and from how many sharing players
   figures are shown.
8. Retention of shared training while sharing stays on, and whether a
   player can delete a single sent report.
9. How long the audit log is kept.

When a decision is made or the product changes, update this brief and the
`For review` notes and the policy text in both languages in the same commit.
