# Kids' classes and the totem — design note

Status: proposal, nothing built. Written 2026-11-24. Two stages: a **studio-page stage** that can
ship within days (the owner ticks the kids in), then the **totem** (kids tap a fob; no phone of
their own). The totem stage reuses everything from the first stage, so nothing is thrown away.

## What's true today

- Kids' classes are left out on purpose: Config `wixSkip` defaults to `Kids`, so the Wix sync
  drops any class (and any plan purchase) with "Kids" in its name. Nothing about kids is recorded.
- Every student is found by **email** (`findStudentByEmail_`); siblings sharing a parent's email
  would collapse into one person. Take attendance skips anyone without an email
  (`ownerCheckinMany_`).
- Every class open now is offered to whoever scans the sign. A kids' class simply turned on would
  be offered to an adult arriving early for their own class, and could be checked in to
  automatically. Kids' classes must never be offered from the sign.
- Money: an unpaid check-in becomes a drop-in owed. Kids are almost certainly billed differently
  (monthly tuition through a parent), and that hasn't been discussed with the owner.

## Stage 1: the owner ticks the kids in (no new hardware)

The owner teaches all the kids' classes and already uses Take attendance on the studio page, so
this is the same screen with kids in it.

**Classes**
- A class is a kids' class when Schedule → `Kids` = yes, or (from Wix) its name contains a word
  in a new Config `wixKids` (default `Kids`). `wixSkip` stops dropping them; it keeps its job for
  anything else she wants left out (e.g. Private).
- Kids' classes are **never offered from the sign** (`todaysClasses_` filters them out, for every
  path: auto, choose, later, "I'm here for a class"). They show only on the studio page: Today
  and Take attendance, for admins and teachers alike.

**Kids as students**
- A kid is a Students row with `Kind` = kid, a `Name`, and **no Email of their own**. A new
  `Guardian` column holds the parent's email (several: comma-separated, for two parents).
  Siblings share a Guardian, not an Email, so the email lookup is untouched and a parent who is
  also an adult student stays one person.
- Found and checked in by `StudentID`, not email (a small change: `ownerCheckinMany_` and
  `ownerCheckin_` take a student id; the email path stays for adults).
- Take attendance on a kids' class lists **kids only**, the class's usual ones first (the
  existing six-week "usual" logic), and its "Someone new?" becomes **Add a child**: name, plus a
  parent's email (optional, so a first visit isn't held up). Picking an existing parent's email
  links a sibling.
- Adding many at once: she can also type rows straight into the Students tab (Name, Kind = kid,
  Guardian). The studio page picks them up.

**Money: attendance only, for now**
- Kids' check-ins are recorded at **price 0** and never show as owed, on the Dashboard, the
  Monday email or the studio page. That's a placeholder until the owner says how kids are billed.
- Because the price is written into the Log row at check-in (rule 6), check-ins made before a
  pricing decision stay at 0. If she wants them charged retroactively, it's a one-off Sheet fix.

**Reports**
- Dashboard and Monday email: a separate kids' line (classes and counts) rather than mixing kids
  into the adult numbers; "Lapsed" works for kids too (useful for a parent follow-up).

**Privacy**
- privacy.html gets a short section: kids' names and attendance are entered by the studio on the
  parent's behalf; nothing is collected from the child; parents can ask to see or delete it.

**Rough size:** a day of work plus tests. Nothing changes for adults: their sign, their check-in
and their money are untouched.

### Questions for the owner (they change Stage 1 a little, not its shape)
1. How are kids billed: monthly tuition, a term fee, packages, drop-ins? Per child or per family?
2. Is it useful to see siblings together (a family view), or is a list of kids enough?
3. Do parents need to see anything (their child's attendance), or is this for her only?
4. Does anyone else ever teach or cover a kids' class (then they'd need to be on the Staff tab)?

## Stage 2: the totem

### What it is (from the original plan)
- **Waveshare ESP32-S3-Touch-LCD-3.5** (display and microcontroller) + **Adafruit ST25DV16K**
  (a *dynamic* NFC tag: a phone reads it like a sticker, but the ESP32 can rewrite it).
- The studio has **no Wi-Fi**, so the totem is never online. Phones carry everything to the
  server over cellular.
- For adults it shows a rotating code (`?t=<time step>&s=<HMAC>`) on the screen and in the tag,
  replacing the static sticker. The server checks the HMAC and tracks the totem's clock drift
  (rolling median offset; re-anchored when several students agree). `codeSource_()` in Logic.gs
  is where that goes. For adults this is low priority: checking in costs a credit, so nobody fakes
  it.

### Kids tap fobs: what's needed that isn't on the list yet
The ST25DV16K is a *tag*, not a *reader*: it can't read a kid's fob. The totem also needs a
**13.56 MHz reader**, e.g. a **PN532** board (about $10, I2C, reads MIFARE/NTAG fobs and cards).
Keep its antenna a few cm from the ST25DV's, or one will detune the other.

Fobs: cheap **NTAG213/215 or MIFARE Classic key fobs** (a few dollars for ten). Only the fob's
unique ID (UID) is used; nothing is written to the fob.

### How a kid's tap reaches the Sheet (the totem is offline)
1. A kid taps their fob. The totem shows a name if it knows the UID ("Hi Maya!") or "New fob" if
   it doesn't, beeps, and stores `{UID, time step}` in flash.
2. The **instructor's phone** collects the taps: it reads the totem's NFC tag (or scans the QR on
   its screen). The totem keeps the tag rewritten with a URL carrying the pending taps and an
   HMAC over them: `…/owner.html?taps=<packed list>&s=<HMAC>`. An ST25DV16K holds 2 KB, which
   is roughly 100+ taps in a compact form; a QR on the screen can hold a similar amount.
3. The studio page (signed in, so the server knows who carried them) posts the taps. The server
   checks the HMAC, converts time steps with the drift estimate, and checks each UID in to that
   class, `By` = the instructor. Unknown UIDs land in **To sort out** as "new fob: who is this?"
   with a pick-a-child list; once assigned (Students → `Fob`), later taps check in automatically.
4. Nothing comes back to the totem (iPhones can't write an NFC tag from a web page), so the
   totem never needs to know a carry worked: the tag always holds **all of today's taps**, and
   every carry sends them all. The server ignores ones it already has (`already`, as for any
   repeat check-in). A phone that loses signal mid-upload loses nothing; the next carry, by
   anyone, covers it. The totem keeps older days in flash for a week in case a day was never
   carried.

Why the phone and not the fob directly: Web NFC (reading a fob with the phone's browser) works
only in Android Chrome; iPhones can't do it from a web page. The totem works with any phone, and
a kid needs no phone.

### Names on the totem
With nothing coming back from the phone, the totem can't learn names by itself. First version: a
beep and a tick ("Got it!"), which is all a kid needs. If names turn out to matter, the studio
page can produce a UID → first-name list to load onto the totem over USB now and then. Not
needed for it to work.

### Security
- The HMAC key lives on the totem and in Script Properties, never in the repo (like sign codes).
- The upload needs a staff sign-in, so a copied tap URL alone can't record anything; and kids'
  check-ins cost nothing at Stage 1 prices, so there's little reason to fake them anyway.
- A lost fob: blank its Students → `Fob` cell; the next tap shows as "new fob".

### Open questions (hardware)
1. Power: USB from a wall plug (simplest; the totem has no battery-backed clock, which the drift
   tracking already handles) or a battery?
2. Where it stands: kids tap on the way in, so near the door, within the instructor's reach.
3. One totem for adults and kids, or the existing sign stays for adults? (One totem is fine: the
   adult flow just reads the rotating code.)

## Order of work

1. Stage 1 (studio page): kids' classes, kid records, Take attendance for kids, price 0,
   privacy note. Ask the owner the billing questions in parallel.
2. Totem firmware, adults first: rotating code on screen and tag, `codeSource_` verification and
   drift tracking (the plumbing kids need too).
3. Fob reader, tap storage, carry-by-phone upload, "new fob" sorting.
4. Billing for kids (once the owner has decided); names on the totem if wanted.

Parts to order now if not on hand: the Waveshare board, the ST25DV16K, a **PN532** reader, a pack
of fobs, a USB-C power supply and cable.
