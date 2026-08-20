# Bohemian Dogs Pet Grooming — demo site

Wave 59 (first Polk wave) demo build for **Bohemian Dogs Pet Grooming**, Davenport, FL.
Single-page Tier 1 "Clean Slate" build per `DESIGN.md`.

- **Slug:** `bohemian-dogs-grooming`
- **Live:** https://wilsoninnovations.net/bohemian-dogs-grooming/
- **Repo:** https://github.com/wilsonramstead/bohemian-dogs-grooming
- **Status:** DEMO — `<meta name="robots" content="noindex">` is in place. Remove it when the site goes live.

## Business facts (all from the Google Business Profile — nothing invented)

| Field | Value |
|---|---|
| Name | Bohemian Dogs Pet Grooming |
| Phone | (863) 547-6840 (GBP-matched; used in all display text, `tel:`, `sms:` and JSON-LD) |
| Address | 100 W Bay St, Davenport, FL 33837 (Polk County) |
| Rating | 4.7 from 150 Google reviews (shown — ≥ 4.4 threshold met) |
| Hours | Mon Closed · Tue–Sat 8:15 AM – 4:00 PM · Sun Closed |
| Existing website | None |
| GBP primaryType | `pet_care` |

**Jessica** is referenced factually as part of the team ("Jessica and the team…") because a customer
review names her — she is **not** claimed as the owner anywhere, since no source confirms that role.
**Stephanie** appears only inside the verbatim review that names her.

**Hours anomaly** (closed Sunday *and* Monday) is presented plainly in a full weekly table plus a
short, friendly explanatory note — no softening into a vague "call for hours".

## Design system

- **Tier:** 1 — Clean Slate.
- **Fonts:** Suranna (display) + Anek Devanagari (body) — per manifest. No grooming sibling uses this pair.
- **Palette (distinct claim):** terracotta rust `#ab4f2a` / `#8e3f1e` / `#6f3018` + khaki olive
  `#6b7340` / `#545c2e` + oatmeal `#f7f1e6` / `#ede2cf`, warm-brown ink `#33291f`, gold `#c8973a`.
  Deliberately separated from every shipped/in-flight grooming sibling: petwatchers (bright tangerine
  `#ef8a3c` + sage-moss), country-dog (barn-red + forest green), dog-patch (light peach + teal),
  continental (taupe/blush + sage), beautifying (berry + sage), lake-gibson (lakeside blue), groom-room
  (lavender), the-paw-spa (sky/shell pink), oh-puppy (yellow/coral), harbor (seafoam/coral),
  suds-and-scissors (mint/pink), danis (lilac-grey/apple-green), posh-paw (champagne/plum).
- **Boho signature:** arch-topped photo frames (hero + about) — a shape no grooming sibling uses.
- Scroll reveals, Ken Burns hero settle and hover motion are all gated behind `prefers-reduced-motion`.
- No fixed/sticky bottom mobile call bar. The header call CTA is the persistent contact affordance
  (icon-only ≤ 600px, flush right).

## Images — 100% the business's own Google Business Profile photos

**No stock photography was used. Zero Unsplash images.** All 8 images were pulled from the Bohemian
Dogs Pet Grooming GBP via the Places API, cropped and re-encoded with PIL (all ≤ 350 KB), and each was
visually inspected against its `alt` text.

| File | Source | Subject |
|---|---|---|
| `hero.jpg` | GBP photo 0 (uploaded by the business) | Cream/white small dog in a red bow on the grooming table |
| `about.jpg` | GBP photo 3 (uploaded by the business) | Groomer cradling a golden doodle's chin inside the salon |
| `gal-shihtzu.jpg` | GBP photo 1 (uploaded by the business) | Shih Tzu in a patterned bandana on the table |
| `gal-schnauzer.jpg` | GBP photo 2 (uploaded by the business) | Freshly clipped Miniature Schnauzer |
| `gal-shepherd.jpg` | GBP photo 9 (customer) | Smiling shepherd mix with a clean coat |
| `gal-dachshund.jpg` | GBP photo 5 (customer) | Dachshund mix in a navy polka-dot bow tie |
| `gal-yorkie.jpg` | GBP photo 7 (customer) | Terrier mix in a green bow tie at home |
| `gal-doodle.jpg` | GBP photo 8 (customer) | Cream doodle with a fresh trim, riding home |

### Photos deliberately rejected

- **GBP photos 4 and 6** (both uploaded by the same third party) were rejected: photo 4 shows a
  letterboard reading **"JOYS GROOM ROOM"** — another business's branding — and photo 6 was shot in the
  same pink-walled room, so both were treated as belonging to a different shop.

### Edits made for safety

- `gal-doodle.jpg` was re-cropped to push a **RaceTrac** storefront sign out of frame (no third-party
  branding on the page).
- `gal-shepherd.jpg` has a small gaussian blur over an engraved **personal phone number** on the dog's
  collar buckle. The only phone number anywhere on this site is the GBP number, (863) 547-6840.

## Reviews

Five real Google reviews, quoted verbatim with only light normalization (spacing, an apostrophe in
"dont", emoji removed, one elision marked with "…"), attributed first name + last initial:
Morgan M., Karen L., Bianca M., Camille S., Sam P. No review card is fabricated.

## Facts deliberately left out

- No owner claim, no surname for Jessica, no founding year, no years-in-business number.
- No email address, no license numbers, no service pricing (the "$10 package" mentioned inside Sam P.'s
  review is left inside the quote and is not presented as a current price anywhere in our own copy).
- No contact form (demo rule).

## Verification

Rendered with puppeteer-core + Edge at true 390 px, 1366 px and 1440 px.
Zero horizontal overflow at every width (`scrollWidth === innerWidth`).
Fold shots at **1440×900** and **1366×768** confirm the full hero stack — eyebrow → headline → sub →
CTA pair → glass trust chip — is visible with no scrolling.

---

Website by [Wilson Innovations](https://wilsoninnovations.net).
