# Changelog — rcvda-glossary

## 2026-12-31 — Bare "active" and "capacity" no longer auto-link; Active travel added to the rcvda lens
- **Active Organisation** (`active-organisation`): `autolink_exclude: active`. The bare word was linking wherever "active" appeared (e.g. "Active Travel" and "active development" on the Community-led Research site). The full phrase still links, and the alias stays for author-marked terms. Known effect: the State of the Sector dashboard honours the same setting, so bare "active" loses its tip there; the entry stays in its glossary panel.
- **Active travel** (`active-travel`): scope extended from `tvat` to `rcvda, tvat`, so the sites on the rcvda feed show the correct definition.
- **Mental capacity** (`mental-capacity`): `autolink_exclude: capacity`. On RCVDA pages the bare word almost always means something else ("community capacity building", "workforce capacity"). "Mental capacity" and "lacks capacity" still link.
- No definition changed. None of these terms is on the Changing Futures strand lenses, so the four approved deep-dive reports are untouched. Approved by Peter Neal, 31 December 2026.

## 2026-12-29 — Council of Europe added (rcvda, clr)
- **Council of Europe** (`council-of-europe`, `type: organisation`, scope `rcvda, clr`, `agreed: y`): added for the refuge benchmark on the domestic abuse dashboard. Sourced to the Council of Europe's key facts page. Wording approved by Peter Neal, 29 December 2026.
- Not on the Changing Futures strand lenses, so the four approved deep-dive reports are untouched. No existing term changed.
- Rebuilt via `build.py`: no validation errors; the five `clr.<strand>` feeds are unchanged.

## 2026-12-14 — Cost / alternative-provision vocabulary added; four education terms re-rooted (rcvda, clr, bof)
- Added 11 cost / alternative-provision terms for the suspensions & exclusions dashboard cost section, scope `rcvda, clr, bof`, `agreed: y` (not the Changing Futures strand lenses, so the four approved deep-dive reports are untouched): Alternative provision, Pupil referral unit, Alternative provision academy, Hospital education, Independent and out-of-area alternative provision, Section 251, Dedicated Schools Grant, High needs funding, Place funding, Top-up funding, Recoupment.
- Statutory terms rooted to legislation.gov.uk: AP / PRU / hospital education → Education Act 1996 s.19; AP academy → Academies Act 2010 s.1C; Section 251 → ASCLA 2009 s.251; DSG → Education Act 2002 s.14. The funding terms (high needs, place, top-up, recoupment, independent / out-of-area AP) sourced to the DfE High needs funding operational guide.
- Re-rooted four existing education terms to their Acts — `source` / `source_url` only, definitions unchanged, prior gov.uk links moved to `org_ref`: Early Years Foundation Stage → Childcare Act 2006 s.39; Key Stage 2 & Key Stage 4 → Education Act 2002 Part 6; Careers Leader → Education Act 1997 s.42A; Fuel poverty → Warm Homes and Energy Conservation Act 2000 s.1. These four are scoped `bof` / `rcvda` / `fpt` only — none on the Changing Futures strand lenses.
- Rebuilt via `build.py`: no validation errors; verified zero new ids leaked into the five `clr.<strand>` feeds.
- Deploy: committed + pushed; jsDelivr feeds purged (rcvda, clr, bof, fpt, estate).


## 2026-12-12 — Suspensions & exclusions terms added (rcvda, clr, bof)
- Added 8 education terms for the suspensions & exclusions dashboard, scope `rcvda, clr, bof`, `agreed: y`: Suspension, Permanent exclusion, Suspension rate, One or more suspension rate, Persistent disruptive behaviour, Special educational needs, Education, Health and Care plan, SEN support. Statutory terms sourced to legislation.gov.uk / DfE statutory guidance; the two rate measures to the DfE pupil exclusion statistics methodology.
- `special-educational-needs` (SEN, Children and Families Act 2014 s.20) kept distinct from the existing `send` (SEND, Part 3); the `SEND` alias stays on `send` and is not duplicated here.
- Existing `free-school-meals` (fpt) and `fsm-ever` (rcvda) left unchanged.
- Rebuilt via `build.py`: no validation errors.
- Deploy: commit + push so the jsDelivr feeds refresh (allow for CDN cache lag).


## 2026-11-28 — Auto-link safe-flag (`autolink` + per-alias `autolink_exclude`)
- Added an optional `autolink` field (default true) and a per-alias `autolink_exclude` list to the term schema, emitted into the per-lens feeds by `build.py` (`entry_json`). These govern only the website’s in-text glossary auto-link (rcvda-core tooltip facility); **no term or definition changed**, so the approved reports are unaffected.
- Seeded `autolink_exclude` on 13 entries whose short token is an everyday English word (ACT, ASK, BOLD, DARE, DASH, DUTY, HI, NICE, NOT, NO, CAT, MUST, WHO) so the acronym is kept out of auto-link while the long-form still links. (`NO` quoted in YAML — a bare `NO` parses as boolean false.)
- Rebuilt via `build.py`: estate master 470 entries, 12 lenses, no validation errors.
- Deploy: commit + push; the `purge-jsdelivr` workflow refreshes the feeds automatically.

## 2026-11-05 — Research-method terms added (clr): Literature Review, Desktop Review
- **Literature Review** (`literature-review`, `type: method`, scope `clr`, `agreed: y`): added — the desk-based review method restricted to academic and research evidence, using a stated search strategy and inclusion criteria, with critical appraisal and synthesis; ranges from a narrative review to a full systematic review. Sourced to Grant and Booth (2009), *A typology of reviews* (Health Information and Libraries Journal, 26(2), 91–108). Context note (clr) cross-links to `[[Desktop Review]]`.
- **Desktop Review** (`desktop-review`, `type: method`, scope `clr`, `agreed: y`): added — the broad desk-based method drawing solely on existing material (published and grey literature; policy and government documents; administrative and statistical data; organisational reports), with no new primary data from fieldwork, surveys or interviews. Aliases: Desk Review, Desk-based Research, Desk Research. Sourced to INTRAC (2017), *Secondary data sources* (M&E Universe series) — "desktop review" being the applied name for secondary / desk-based research. Context note (clr) cross-links to `[[Literature Review]]`.
- **Build re-sync (no source edit):** this rebuild also brought earlier `glossary.yml` edits into their lens outputs — SSMTRG (rcvda), and the Advocate Educator and Thrive Partnership definitions (clr.da, clr.hf) — which had not previously been rebuilt. `glossary.yml` unchanged for these; `build/` now matches source.
- Rebuilt via `build.py`: estate master 451 entries, 12 lenses, no validation errors. One pre-existing term (beach-access-mat) remains held back (`agreed: n`), unchanged.
- Deploy: commit + push so the jsDelivr feeds refresh (allow for CDN cache lag).

## 2026-10-22 — SWEP: id re-slug + source pinned
- **Severe Weather Emergency Protocol**: re-slugged `id: swep` → `severe-weather-emergency-protocol` per CONTRIBUTING (slug from the term, not the abbreviation); `abbr` and `aliases` unchanged (still SWEP). No wiki-links keyed on the old id.
- Pinned the previously-empty `source_url` and named the source: MHCLG — "Supporting vulnerable people before and during cold weather: guidance for those providing services to rough sleepers" (gov.uk).
- Rebuilt via `build.py`: estate master 442 entries, 12 lenses, no validation errors.
- Deploy: commit + push so the jsDelivr feeds refresh (allow for CDN cache lag).

## 2026-10-21 — Held-term sign-off (fpt/tvat/bw); FSM + HSF updated; Crisis and Resilience Fund added
- **Signed off 7 of the 8 held-back drafts to `agreed: y`:** Wheeling (tvat, bw), Trussell (fpt), Healthy Start (fpt), Low traffic neighbourhood (tvat — `LTN` abbreviation retained/shown), Transfer (bw), plus Free school meals and Household Support Fund below. **Beach access mat** (bw) remains held (`agreed: n`) pending confirmation the scheme's beaches use access mats.
- **Free school meals** (fpt): definition and plain updated for the September 2026 Universal Credit expansion — the earnings threshold is removed and all pupils in households on Universal Credit are now eligible, alongside universal infant free meals (Reception–Year 2). Source GOV.UK. Internal re-check note cleared; agreed.
- **Household Support Fund** (fpt): reframed as the time-limited fund that ran 2021–March 2026, with a note cross-linking to its successor; agreed. **Crisis and Resilience Fund** (fpt, new; abbr CRF): added — the DWP-funded, council-delivered scheme that replaced HSF from April 2026 and runs to 31 March 2029, sourced to the GOV.UK local-authority guidance, cross-linked to `[[Household Support Fund]]`.
- Rebuilt via `build.py`: estate master 442 entries, 12 lenses, no validation errors. One term (beach-access-mat) still held.
- Deploy: commit + push so the jsDelivr feeds refresh (allow for CDN cache lag).

## 2026-10-21 — NHS care-level terms (rcvda); LCWIP id re-slug
- **Three new `rcvda`-lens terms**, all `agreed: y`, grouped under Terms → NHS & Public Health: **Primary care** (`primary-care`), **Secondary care** (`secondary-care`), **Acute care** (`acute-care`). Each `type: substantive` with a reading-age-10 `plain` form. Sources pinned to the National Health Service Act 2006 (legislation.gov.uk): primary care → Parts 4–7 (medical, dental, ophthalmic, pharmaceutical); secondary care → s.3 ICB commissioning duty as amended by the Health and Care Act 2022; acute care → s.25 (NHS trusts). Secondary and acute carry a `note` flagging each as a descriptive category rather than a single statutory term; acute cross-links to `[[A&E]]`.
- **Re-slugged LCWIP** per CONTRIBUTING (slug from the term, never the abbreviation): `id: lcwip` → `local-cycling-and-walking-infrastructure-plan`. `abbr` and `aliases` unchanged (still LCWIP). Matching id updated in `tools/agreed_review.csv`; no wiki-links keyed on the old id.
- Rebuilt via `build.py`: estate master 441 entries, 12 lenses, no validation errors. The 8 pre-existing un-agreed drafts remain held back (unchanged).
- Deploy: commit + push so the jsDelivr feeds refresh (allow for CDN cache lag).

## 2026-10-08 — New lenses: `tvat`, `bw`, `fpt` (rcvda-core OA § 34)
- **Three new plain-register lenses** registered in `contexts.yml` (programme + context): `tvat` (Tees Valley Active Travel), `bw` (Beach Wheelchairs), `fpt` (Food Power Together). Flat A–Z, no `group_order`.
- **94 new terms drafted, all `agreed: n`** (held back from every feed until signed off): 34 active-travel terms (tvat), 25 beach-access terms (bw), 35 food-support terms (fpt), with some shared between lenses (e.g. Wheeling, Dropped kerb, Mobility scooter, Blue Badge, Tactile paving and Mobility aid in tvat + bw; Gift Aid and Volunteer in bw + fpt). Lens totals once agreed: tvat 47, bw 35, fpt 45. Each has a definition, a reading-age-10 `plain` form and, where one exists, a primary source. Sign-off sheet regenerated at `tools/agreed_review.csv` (fill `decision`, run `tools/apply_review.py`, rebuild).
- **Shared local context** scoped into all three: RCVDA, Redcar and Cleveland Borough Council, VCFSE, Tees Valley, TVCA. `tvat` also takes the other four Tees Valley councils, Sustrans, DfT and the Active Lives Survey; `fpt` takes Tees Valley Rural Action, Citizens Advice DRC and Universal Credit.
- **`plain` forms added** to 13 existing agreed terms that had none (VCFSE, Tees Valley, TVCA, the four other councils, Sustrans, DfT, Active Lives Survey, TVRA, Citizens Advice DRC, Universal Credit). These go live straight away in the new lenses only (no other plain-register lens includes them), so worth a read alongside the review sheet.
- **Context notes** added for the new lenses: RCVDA (`fpt`, `bw`), TVRA (`fpt`), plus `fpt` notes on Food partnership and Food bank voucher.
- Rebuilt via `build.py`: estate master 438 entries, 12 lenses, no validation errors. Until the drafts are agreed the new feeds carry only the shared terms (`tvat` 12, `bw` 5, `fpt` 8).
- Deploy: commit + push so jsDelivr serves `build/{tvat,bw,fpt}/glossary.json`; rcvda-core must also allow-list the three lenses.

## 2026-09-06 — Multiple-disadvantage cluster: prevalence figures + MEAM framing
- **SMD (`severe-and-multiple-disadvantage-smd`)**: added the Hard Edges (2015) prevalence estimates to the definition — 58,000 adults in England experiencing all three domains in any one year, ~164,000 two of the three, ~586,000 across all SMD categories (2010/11 data). Kept as the named Hard Edges term.
- **MD (`multiple-disadvantage-md`)**: definition left atomic (per CONTRIBUTING "definition = atomic identity"); added a `clr` **context note** carrying the MEAM systemic-not-individual framing (rooted in poverty, trauma, abuse, neglect; compounded by discrimination) and the gendered dimension (women over-represented at the sharpest end — Gender Matters 2020).
- **MEAM (`meam`)**: `source_url` pinned from the site root to the concept page `https://meam.org.uk/multiple-needs-and-exclusions/`.
- Figures verified against Hard Edges (2015) and Gender Matters (2020) primary sources. Rebuilt via `build.py`: 344 entries, no validation errors; SMD figures render in the clr.md/clr/estate feeds, the MD framing in the clr.md lens.
- Deploy: glossary content already committed (d8a7669), merged and pushed to `main` — jsDelivr feeds refresh on push. This CHANGELOG entry still needs commit + push.

## 2026-09-03 — BoF lens: careers roles made explicit (Champion / Leader / Lead)
- **Retired** the `career-champion` entry (a mentoring "Career Champion" scheme) — the "Careers Champion" headword now names the primary careers-lead role.
- **Added `careers-champion`** (substantive, bof): the member of staff who leads careers-related learning in a *primary* school; primary schools are not legally required to appoint one.
- **Added `careers-leader`** (statutory, bof): the named person who leads a *secondary* school's careers programme against the Gatsby Benchmarks; secondary schools/academies must appoint one. Sourced to DfE, *Careers guidance and access for education and training providers* (statutory guidance).
- **Reframed `careers-lead`** as the umbrella term, pointing to Careers Champion (primary) and Careers Leader (secondary).
- All three `agreed: y` with reading-age-10 `plain` forms. Rebuilt via `build.py`: `bof` lens now 46 terms, no validation errors. Statutory position verified against DfE careers guidance (secondary duty; no equivalent primary duty).
- Deploy: commit + push so the jsDelivr `build/bof/glossary.json` feed refreshes.

## 2026-09-02 — `agreed` now gates publication; MH/capacity terms signed off; BoF PSHE + KPI
- **`agreed` is now enforced by `build.py`.** An entry is emitted to a lens/site feed only when `agreed: y` (case-insensitive); any other value (`n`, blank) holds it back — it stays in `glossary.yml` and the estate master but appears on no site until agreed. Previously `agreed` was documentation only. The build now prints the held-back terms each run. Filter added in `lens_entries()`; the estate master is unchanged (still every term). Documented in CONTRIBUTING.md.
- Marked the 27 Mental Health Act / Mental Capacity Act terms (rcvda lens) `agreed: y` — signed off, so they stay published (no change to what is live).
- BoF lens: added a dedicated **PSHE** term (abbr → *Personal, Social, Health and Economic education*) and title-cased **KPI** → "Key Performance Indicator".

## 2026-09-02 — RCVDA lens: "Mental health & capacity law" subsection (31 terms)
- New Terms subsection **"Mental health & capacity law"** in the `rcvda` lens (`contexts.yml` group_order, after Safeguarding).
- Added **27 new terms** defined in our own words and sourced to the primary legislation / Codes of Practice (Mental Health Act 1983, Mental Capacity Act 2005, Care Act 2014) — not to any third-party glossary. Mental Health Act: Sectioning, Section 2, Section 3, Section 136, Section 117 aftercare, Section 17 leave, AMHP, Responsible Clinician, Community Treatment Order, Nearest Relative, Guardianship, Mental Health Tribunal, Place of safety, Mental disorder, Informal patient, Section 12 approved doctor. Mental Capacity Act: Mental capacity, Best interests, Deprivation of Liberty Safeguards (with LPS note), Lasting Power of Attorney, Court of Protection, Deputy, Advance decision, MCA Code of Practice. Advocacy: IMHA, Relevant Person's Representative, Advocate.
- Re-filed 4 existing terms (Mental Health Act, MHA Code of Practice, Mental Capacity Act, IMCA) from Safeguarding into the new subsection.
- All 27 new entries carry `agreed: n` pending Peter's editorial sign-off.
- Rebuilt via `build.py`: `rcvda` lens now 103 terms; estate master 288 entries, 8 lenses, no validation errors.
- Deploy: commit + push so the jsDelivr feed refreshes; purge CI clears `build/rcvda/glossary.json` within ~1 min.

## 2026-09-02 — BoF: PSHE entry added; KPI title-cased
- Added a dedicated **PSHE** term (`id: pshe`; abbr `PSHE` → *Personal, Social, Health and Economic education*), `type: substantive`, scoped to `bof`, grouped under "Frameworks and accreditation". PSHE is now spelt out in its own entry and in the BoF abbreviations list, so "Living in the Wider World" (which cites the PSHE Association) no longer leaves the abbreviation unexplained.
- **KPI** `full_term` corrected to Title Case — "Key Performance Indicator" (was "Key performance indicator"). Affects the `bof` and `clr.tip` lenses.
- Rebuilt via `build.py`: `bof` lens now 45 terms (was 44); estate master 261 entries, 8 lenses, no validation errors.
- Deploy: commit + push so the jsDelivr feed refreshes, then purge `https://purge.jsdelivr.net/gh/rcvda/rcvda-glossary@main/build/bof/glossary.json`. Offline fallback `rcvda-core/assets/data/glossary/bof.json` to be refreshed on the next rcvda-core release.

## 2026-08-24 — Per-lens grouping (Phase 4 groundwork)
- New per-lens `groups` field on entries (`groups: {rcvda: [Section, Subsection]}`) + `group_order` in
  `contexts.yml`, so a lens can reproduce its site's own section layout. Populated the `rcvda` lens from
  the rcvda.org.uk static page (Organisations: Locally/Tees Valley/North East/Nationally; Terms: VCSE,
  Local Authorities, Criminal Justice, DWP, NHS & Public Health, Safeguarding, Sport, Business,
  Government, Miscellaneous). All 76 rcvda terms assigned.
- Per-lens `glossary.json` is now `{meta:{lens,title,register,group_order}, entries:[…]}` with each entry
  carrying its `groups` path for that lens — the feed the WordPress glossary block will render.

## 2026-08-24 — Scoped the four cross-cutting terms
- Areas of complex need, HDRC, Lived Experience Board and NICE scoped to all five CLR strands (they sit
  across all of the deep-dive reports). Only Trauma-informed care (TIC) remains unscoped — a quoting-only
  usage note, intentionally master-only. Every term now has a lens home except that one.

## 2026-08-24 — Scoped 3 of the unscoped terms
- Gave a lens home to the clear ones: IRISi → `clr.da`, North Star → `clr.hf` (which lights up its
  Tees Valley Lettings Partnership note), South Tees Hospitals NHS FT → `clr.kw`. Five remain deliberately
  unscoped pending Peter's call: Areas of complex need, HDRC, Lived Experience Board, NICE (cross-cutting),
  and Trauma-informed care (TIC), which is a quoting-only usage note.

## 2026-08-24 — All 97 drafted entries signed off (`agreed: y`)
- Reviewed with Peter; **every entry is now `agreed: y`** (0 remaining).
- New `short_name` field + build support: a programme construct is named with its programme in the master
  (e.g. "Building our Futures Business Network") but shows its short form ("Business Network") in that
  programme's own lens. Applied to the BoF constructs — the Business / Primary / Secondary / All Schools
  Networks, Career Champion, Enrichment offer, and the Pupil Journey (+ its six steps → "Pupil Journey — …").
- Content fixes from the review: Investors in Careers (dropped the school count); SSE/Vårgrønn/Equinor
  Dogger Bank owners standardised to "one of the three owners" (no per-partner %); TNLCF & Ministry of
  Justice split (atomic definition + `clr` note, pending-sign-off notes cleared); Case study split
  (atomic + `bof` note); NEAS trimmed; Safeguarding Adults Board atomic + `rcvda` note; Employer encounters
  reworded; STEM programme → "Dogger Bank STEM Education and Careers Programme" (atomic + `bof` note).

## 2026-08-24 — Review worksheet for the 97 `agreed: n` entries
- `tools/agreed_review.csv` lists every unsigned-off entry (54 rcvda + 40 bof + 3 CF hold-overs: TNLCF,
  SafeLives, Ministry of Justice) with term/definition/plain/source/scope + a `decision` column and
  `revised_definition`/`revised_plain` for inline edits. `tools/apply_review.py` reads it back:
  y/approve → `agreed: y` (applies any revisions), `drop` → removes the entry, `n/hold` → left for later.

## 2026-08-24 — RCVDA definition tidy
- RCVDA's `full_term` already spells it out ("Redcar and Cleveland Voluntary Development Agency"); trimmed
  the redundant name-repetition from its `definition`/`plain` so it reads like every other entry (says
  what it *is*, not its name again).

## 2026-08-24 — Org-resolution CSV is now a decision worksheet
- `tools/org_resolution.csv` gains a **`decision`** column (`keep`/`blank`/`apply`/`skip`) plus
  `override_orgid`, `current_org_ref` and `note` — one row per organisation entry, pre-filled with the
  settled state (41 keep, 15 deliberate blank, 0 open). `resolve_orgs.py` now emits the full worksheet and
  **preserves human columns across re-runs**; `apply_org_ids.py` honours `decision` and references a
  `GB-COH-…` override to Companies House, other ids to Find That Charity. Docs in `tools/ORG_REF_STATUS.md`.

## 2026-08-24 — Definition cleanup: full 48-entry sweep
- Worked through all 48 entries whose definitions blended identity with context. **24 split** (the 6 from
  the first pass + 18 more), **24 left as-is** (programme constructs, already-atomic terms, or unscoped
  terms deferred to the 12-unscoped decision). Rule: a term with an identity independent of the programme
  gets that identity as its definition, with the programme's use moved to a `context_note`; a programme
  construct keeps "the programme".
- Notable fixes: **RCVDA** (was the placeholder "the publishing host of this deep-dive series" → its real
  identity as the local infrastructure charity); **VCFSE** (was self-referential → the actual sector);
  **CJS** (didn't define the term → now does). Plus the BoF national/statutory terms (SEND, KS2, EYFS,
  Gatsby, Skills Builder, ASHE, IDACI …) keep their national identity with BoF usage as a `bof` note.
- Full disposition of all 48 in `tools/DEFINITION_CLEANUP.md`. CLR-side splits join Beyond Housing in the
  Phase-4 report-render note (append `context_notes[strand]`).

## 2026-08-23 — `context_notes`: separating identity from context
- New mechanism: `definition`/`plain` now hold only a term's **atomic identity**; relational facts move
  to `context_notes`, a map keyed by **programme** (`clr`, inherited by its lenses) or **lens**
  (`clr.hf`, `bof`). `build.py` renders `definition + inherited + lens note` per lens; the master stays
  canonical; site-JSON carries the note separately. Validates note keys against `contexts.yml`.
  Distinct from `overrides` (which *replaces* a field for genuine meaning divergence).
- First-pass split of 6 conflated entries: Redcar & Cleveland / Middlesbrough / Stockton councils,
  North Star, Beyond Housing (partnership riders → context notes), and KPI (a BoF-only "five schools"
  example moved out of the shared plain field). Payoff: "South Tees" is a public-health-partnership frame,
  so it now renders only in CLR lenses, not the org-wide or schools lenses.
- Docs: contributor rule (atomic definition; augment-vs-replace) in CONTRIBUTING.md; the full method,
  the 6 applied, the judgement calls (VCFSE etc.) and the CF-report implication in
  `tools/DEFINITION_CLEANUP.md`.

## 2026-08-23 — Company org references (Companies House)
- Resolved the company entries: CFE Research `GB-COH-03345012` (via Find That Charity); and — referenced
  directly to Companies House, since FTC doesn't index them — CDPSOFT `GB-COH-02893590`, Anglo American plc
  `GB-COH-03564138`, SSE plc `GB-COH-SC117119` (SSE Renewables' parent), and Lawn Tennis Association Ltd
  `GB-COH-07459469`. (15 org references resolved in total.)
- Left blank with reasons recorded: **Equinor** and **Vårgrønn** (Norwegian, not registered in England &
  Wales) and **Dogger Bank Wind Farm** (a legal partnership, not a single registered company).

## 2026-08-23 — Org references: Sustrans resolved; ICB/NEAS/HCPC confirmed blank
- **Sustrans → GB-CHC-326550** applied (10 verified org_refs total). The charity was rebranded to
  *Walk Wheel Cycle Trust*, which is why the name-based reconcile missed it; alias + rename note added.
- **ICB, North East Ambulance Service, HCPC** confirmed to have no usable Find That Charity record and
  are left blank on purpose (ICBs not on FTC; the CCG-era NHS dataset is out of date; HCPC has no entry).
  `tools/ORG_REF_STATUS.md` updated accordingly.

## 2026-08-23 — Org references resolved (Find That Charity)
- Ran the FTC multi-type resolver (`tools/resolve_orgs.py`) over the 30 organisation entries lacking an
  `org_ref`. **Applied 9 verified matches**: CQC (GB-GOR-PB251), CPS (GB-GOR-D101), DfE (GB-GOR-D6),
  NHS England (GB-GOR-PB481), Darlington BC (GB-LAE-DAL), Hartlepool BC (GB-LAE-HPL), Tees Valley Rural
  Action (GB-CHC-1080282), VONNE (GB-CHC-1084083), NAVCA (GB-CHC-1001635).
- Held back 21 by design: NHS/LA/FT/CCG/OPCC/PCC and local boards left blank on purpose; ICB, NEAS,
  Sustrans, HCPC need by-hand `GB-NHS`/`GB-CHC`/regulator codes; the wind-farm companies need Companies
  House `GB-COH` lookups. Full breakdown + recommendations in `tools/ORG_REF_STATUS.md`; machine output
  in `tools/org_resolution.csv`. Added the resolver (`tools/resolve_orgs.py`, `apply_org_ids.py`).

## 2026-08-23 — Phase 3: Building Our Futures → `bof` lens (plain register)
- Ingested the Building Our Futures glossary (buildingourfutures.org.uk/glossary, 43 entries).
- **3 already in the master** (RCVDA, RCBC, KPI) → added `bof` to scope and gave each a `plain` form.
- **40 new entries** added with the full treatment plus a reading-age-10 `plain` field as the headline:
  the Dogger Bank funding partners, the six Pupil Journey steps, the careers frameworks (Gatsby
  Benchmarks, Skills Builder, CDI, Investors in Careers), and the education terms (EYFS, KS2, SEND,
  Mantle of the Expert), each sourced (legislation.gov.uk for SEND, gov.uk/ONS for EYFS/KS2/ASHE/IDACI,
  the body's page otherwise). All carry `agreed: n`; org_ref blank for a later resolve.
- **Register mechanism proven end-to-end:** the `bof` lens (and its site-JSON feed) renders the plain
  form, while the estate master keeps the authoritative definition for the same term — e.g. Anglo
  American, SEND. The build reports **0 plain-language fallbacks** (every bof term has a plain form).
- `bof` lens = **43 terms**. Estate master = 259 entries. `clr.*` (38/54/45/43/38) and `rcvda` (76)
  lens counts unchanged; the CF dictionary lines are unchanged since Phase 2.

## 2026-08-23 — Phase 2: RCVDA static glossary → `rcvda` lens
- Ingested the RCVDA organisation-wide static glossary (rcvda.org.uk/resources/glossary, 75 rows).
- **22 already in the master** → added `rcvda` to their scope (no duplication). Widened three entries'
  aliases so the static abbreviations resolve: DHSC←DH, Middlesbrough Council←MBC, VCFSE←VCSE.
- **54 new entries** added with full estate treatment (definition + type + authoritative source;
  legislation.gov.uk for statutory terms, gov.uk / body pages otherwise). All carry `agreed: n`
  pending review; `org_ref` left blank for a later networked Find That Charity resolve.
- **Two homonyms correctly kept separate** (the id-model working as designed): RCVDA's `THRIVE`
  (values acronym) ≠ the Thrive Partnership; RCVDA's `MSP` (Making Safeguarding Personal) ≠ My
  Sister's Place. Each is its own entry with a cross-reference note.
- `rcvda` lens now renders **76 terms**. Estate master = 219 entries. The existing 165 CF dictionary
  lines are unchanged except the three deliberate alias widenings; `clr.*` lens counts unchanged.
- **Needs a human eye** (flagged in-entry via `note`): NHS England transition status (abolition
  announced March 2025); the intended sense of `Duty to Co-operate`; the remit of the Health and
  Wellbeing Executive; and whether Care Programme Approach wording should note its replacement.

## 2026-08-23 — Phase 1: estate schema + CF migration
- New estate repo established: `glossary.yml` (source of truth) + `contexts.yml` (lens registry) +
  generalised `build.py` (estate master + per-lens markdown + site JSON, with overrides / plain /
  register handling and validation).
- Migrated the 165-entry Changing Futures Deep Dives glossary in:
  - added a stable `id` to every entry (slug from the term; `iris` / `iris-plus` disambiguated);
  - renamed `appears_in` → `scope` with context codes (`clr.da`, `clr.kw`, `clr.tip`, `clr.hf`, `clr.md`).
- **Non-disruption proven:** the estate master `glossary-dictionary.txt` is byte-identical (sha256) to
  the previous cf-deepdive-glossary output, and the human glossary reproduces the old README exactly
  under the old title. Every original field preserved across all 165 entries.
- Registered the `rcvda` and `bof` lenses (no terms yet — Phases 2/3).
- Carried forward: 12 unscoped terms and the plain-language backfill, both needing a human decision.
