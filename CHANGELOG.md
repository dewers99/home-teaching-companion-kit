# Changelog

## Unreleased

## [1.1.2] — 2026-12-28

- **Compliance re-verification.** All nine state modules and quick references re-verified 2026-12-28 (module version 1.0.2 each) and the compliance-core tables updated in the same pass: Illinois ISBE no longer collects homeschool forms and HB 2827 lapses January 2027 unless revived; Florida evaluation anniversary stated as FLDOE guidance, not statute, with Bright Futures CLT thresholds and service-hour routes by award; Ohio ORC 3313.6110 parent-granted diploma proof and ORC 3313.90 career-technical access added as current law; New York Chapter 606 stated through HESC guidance with implementing regulations still pending (no December 31, 2026 claim); California SB 848/SB 1083 added with [S] secondary-only scope hedge in the text; Texas TEC 1.010 anti-regulation and TEC 33.0832 UIL default access added, September 1 wording flagged for statute verification; Indiana HB 1266 retired (did not touch IC 20-33-2), notice method softened to the law's silence, IC 20-33-2-21(b) 15-school-day withdrawal-report duty added; Michigan Membership Report October 15 / October 31 stated plainly with an [S] bills watch; Missouri date refreshed, law stable. Hedges stay labeled in the shipped text; no invented dates.

- **README cross-links sibling kits.** A "More companion kits" section
  links the other three DRAYE Solutions companion kits (discoverability,
  w-2976).


## [1.1.1] — 2026-12-14

- **License: CC BY 4.0 (was MIT).** Per the owner's licensing
  rulings, companion kits move to CC BY 4.0 at their next release,
  with DRAYE Solutions as holder of record. The LICENSE file now
  carries a short licensor notice over the verbatim CC BY 4.0 legal
  code, and the README's license line matches, with the
  unofficial-copies note. The change is prospective only — versions
  published before 1.1.1 remain under the MIT License they shipped
  with.
- **Changelog history restored.** The 1.1.0 release truncated this
  file at the 1.1.0 entry; the entries below it are restored
  verbatim from the pre-1.1.0 tree.

## [1.1.0] — 2026-12-14

- **Three honest levels in INSTALL.md.** The install guide now opens with plain names for what each setup can actually do — *Keeps its own files*, *Remembers you; you keep the files*, and *Session by session* — with the promise stated per level: the conduct rules hold everywhere, bookkeeping is mechanical only where files are writable, and a scheduled run is a trigger, not a guarantee. Per-platform corrections ride with it (Copilot custom instructions and saved memories, the Claude classic/Cowork/Code split, the ChatGPT scheduled-task project-file limit).

- **Gemini installs skills-first.** The Gemini guide now creates a Gemini skill carrying the kit, with kit files as plain files within the documented limits; Gems appear only as a migration note. The honest limits stand: skill files are user-managed and the companion cannot write durable kit state there.

- **Pending list — the trigger floor.** AGENT.md gains a bounded follow-up floor: open items surface as one line total at a calm moment (never mid-lesson or when something is urgent), at most two follow-ups per item, then the item rests; a decline closes it.

- **Optional pending script.** `scripts/pending.py` (standalone, no account or network) scans the pending list for due items and stamps update checks; `templates/pending.template.md` defines the list. An enhancement where code can run — the procedural floor stands without it.

- **Update checks are silent, but stamped.** A check that finds no update leaves no chat note; it stamps the profile and rolls the due date forward, and an available update still surfaces.

## [1.0.3] — 2026-10-25

- **Governance correction — the write-safety principle now carries its bookkeeping exception (governance fix, surfaced explicitly).** The shared "Write safety" principle in AGENT.md now states the exception every companion kit applies in practice: kit bookkeeping — the version stamp, the last/next update-check dates, and the update-history lines recorded when an update is adopted — is written directly when an update is adopted, because those fields describe the kit, not you. Everything of yours (family profile, plans, logs, records) still requires a proposal and your confirmation first. This changes a permission in the kit's written rules, so it is named here as a correction, not folded into a feature list.
- **Structure alignment to the canonical companion-kit skeleton** (draye-global-docs ticket `companion-kit-structure-audit`, dec-003): the five governance principles are now unnumbered and byte-identical across kits; the Home Teaching annex stands as its own section after Governance, opened by the paragraph that introduced it; module titles take the standard slug form (`# ohio-compliance skill`).
- **Pre-publish amendment (owner-ruled, ticket dec-008):** the companion takes its persona title — *The Teaching Assistant* — in AGENT.md (the README title stays the plain kit name); every skill module gains a one-line `**Description:**` header distilled from its own "When to use" section; and the INSTALL guide's title no longer carries a version (the adopted rule: no kit version in an INSTALL title, as with README and template titles).
- **Module version labels corrected (dec-004):** the eleven compliance-family modules (the nine state modules, compliance-core, compliance-update-checks) version independently of the kit — their headers now say `**Module version:**` (values unchanged; the quarterly re-verification track is untouched). The five general modules carry the kit version.
- README title no longer carries a version; `## Unreleased` restored at the top of this changelog; INSTALL's Updates section now states plainly that your own data is never part of an update.

## [1.0.2] — 2026-10-12

- **Governance block in AGENT.md (governance fix — explicit surfacing).** New "Governance" section: the five shared companion-kit principles (research integrity, source fidelity, presentation vs work notes, claim retirement, write safety), plus a Home Teaching annex — developmental claims about children now get the same primary-source bar as medical claims, with one worked homeschooling example per principle. This update changes how the companion verifies information: it's a correction to operating discipline, not a feature, so it's surfaced explicitly rather than riding quietly.

## [1.0.1] — 2026-09-28

- **Removed internal build documents from the public repo.** `feedback-form-spec.md` and `state-request-form-spec.md` were the kit author's working papers for the Tally forms, not kit content — they're now kept with the kit's build notes. References in README and the skills were cleaned up to point at the live forms. No functional changes.

## [1.0.0] — 2026-09-28

Initial release of the Home Teaching Companion Kit.

- **State-ambiguous core.** The core no longer names or privileges any state, country, or territory: `templates/ohio-notification-checklist.template.md` became the state-neutral `templates/notification-checklist.template.md` (every state-specific line is filled from the active state module); AGENT.md's skill router lists state modules alphabetically with no state first; the outdated-law example and feedback-form category are state-neutral. Comparison tables (notification tiers, testing, records, compulsory ages, watch-outs index) are kept in the core as a documented deliberate design decision with a maintenance rule (module changes update the core tables in the same pass). Subject appendices keep Ohio's standards as a labeled worked example (that's what they were verified against) with a standard note in each: typical U.S. scope and sequence for planning, while the family's state module is the binding document for requirements. Ohio legal facts in the appendices (compulsory age, College Credit Plus) appear only as labeled "Example (Ohio)" illustrations that defer to the state module — never stated as general rules.
- **Calendar-quarter compliance checks.** Quarterly mode now runs on calendar quarters — January, April, July, October — instead of three months from install date. First check is due at the first quarter boundary after setup. (Law moves on legislative calendars, so this also lines up better with real-world change cycles.)
- INSTALL.md's kit description corrected (it still described the original six-skill Ohio-only layout; now sixteen skills, seven templates, nineteen appendices across nine states).
- **Transcript/log exception kept, now state-adaptable** (Daniel's call): the high-school transcript exception stays — learning logs remain grade-free, transcripts may carry grades and credits, never blurred — but the transcript must now be built against the active state module's rules, recommendations, or requirements first (scholarship paperwork, superintendent letters, diploma rules).
- **Feedback form standardization (cross-kit).** Adopted the shared standard: tenure-neutral summary ("A quick report card for your teaching assistant…"), 7 questions in the standard order, hints on every open-text question, standardized thank-you. Companion behavior (AGENT.md): the form is offered once two weeks after install and any time the user mentions feedback. Spec rewritten in the kit's fun-but-professional tone.
- **Tally forms live.** Feedback form: https://tally.so/r/D4QLKp — state/territory/country request form: https://tally.so/r/Y5824z. README, INSTALL, AGENT, and both specs updated; the companion now shares the real links instead of skipping the offers silently.
- **State/territory/country request mechanism.** New `state-request-form-spec.md` (separate Tally form from the feedback form): one required question (which place), optional email for a notification when it's added, optional open text for anything the family can share about the homeschool requirements where they live (treated as unverified leads). The companion offers it whenever the family's state, country, or territory isn't covered — at intake and on compliance questions. Wired into README, INSTALL, AGENT.md, the intake skill, and the compliance core.

The v1.0.0 draft was first assembled 2026-09-27; everything below shipped in the first published release (2026-09-28).

Initial release of the Home Teaching Companion Kit.

- New **AGENT.md**: warm, plain-spoken teaching-partner persona for the parent/teacher; faith is never assumed (explicit choice at intake, neutral default); parent/teacher-only boundaries; conversational survey pattern with education-domain examples; check-don't-apply update flow; feedback offer.
- New **skills/intake-and-family-profile/**: guided intake covering family, the faith question, per-child profiles, curriculum-neutral teaching-approach descriptions, and goals; ends with a read-back-and-confirm summary.
- New **skills/lesson-and-unit-planning/**: daily, weekly, and unit plans sized to household-realistic life; per-child planning.
- New **skills/activities-and-projects/**: hands-on, low-prep, low-cost activity and project ideas with age-appropriate safety sense.
- New **skills/progress-tracking/**: simple per-child logs; children always tracked separately.
- New **skills/ohio-compliance/**: Ohio home-education compliance support under ORC 3321.042 (effective October 3, 2023) with explicit honest limits — public legal facts plus official sources, never legal advice; includes the outdated-guide warning heuristic and an extension pattern for future states, countries, and territories.
- New **skills/curriculum-and-resource-guidance/**: curriculum-neutral recommendations matched to the family's stated approach and budget; no bundled curriculum.
- New **templates/**: family-profile, child-profile, lesson-plan, weekly-plan, progress-log, ohio-notification-checklist.
- New **reference/ohio-compliance-quick-reference.md**: verified Ohio legal facts the companion consults when asked.
- New **reference/prek-domains.md**: Pre-K (ages 3–5) developmental-domain structure — 8 domains with typical objectives, home activity guidance, a sample weekly rhythm, a kindergarten-readiness checklist, and a domain-to-subject bridge table for later years. Organized strictly by domain, never by school subject.
- New **reference/prek-supplies.md**: Pre-K supplies & materials reference — same buy-it / budget-tip / household-alternative format; minimal starter kit, art basics, manipulatives, sensory play, nature exploration; budget sourcing order and safety notes.
- New **reference/k-2-subjects.md**: K–2 (Kindergarten–2nd grade) subject reference — per-grade objectives for English language arts, math, science, history/government/social studies, handwriting, plus weekly time guidance and an Ohio note (light, consistent instruction covers the required areas at this age). Organized by subject, unlike the domain-organized Pre-K appendix.
- New **reference/k-2-supplies.md**: K–2 supplies & materials reference — same buy-it / budget-tip / household-alternative format; focused on what gets added or upgraded from Pre-K; includes a homeschool-not-classroom note (skip communal bulk items, buy per child, acquire as you go).
- New **reference/3-5-subjects.md**: 3rd–5th grade subject reference — per-grade objectives for ELA, math, science (rotating branches), history/government/social studies (communities → Ohio history → U.S. history), study skills; weekly time guidance; the learning-to-read → reading-to-learn shift.
- New **reference/3-5-supplies.md**: 3–5 supplies & materials reference — same 3-path format; organization upgrades (per-subject notebooks, planner), math tools (flashcards, geometry set), reference books; highest-leverage cheap buys noted.
- New **reference/6-8-subjects.md**: 6th–8th grade subject reference — per-grade ELA, math (through pre-algebra/Algebra I), science (discipline rotation or integrated), history arc (ancient → medieval/early modern → U.S./civics), electives, explicitly-taught study & independence skills; the teacher-to-coach shift; record-keeping note for future transcripts.
- New **reference/6-8-supplies.md**: 6–8 supplies & materials reference — same 3-path format; organization systems theme (planner, binder, per-subject notebooks); math tools (graph paper, geometry set, scientific calculator); lab notebook basics.
- New **reference/9-12-subjects.md**: 9th–12th grade reference — credit framework (22–28 credits), per-subject sequences (English, math through pre-calc, lab sciences, social studies, world language), electives & career exploration, dual enrollment/AP/CLEP, transcript & diploma guidance, college testing timeline, and non-college paths treated with equal dignity.
- New **reference/9-12-supplies.md**: 9–12 supplies & materials reference — same 3-path format; specialize-to-the-student rule; graphing calculator and laptop as the two big-ticket items; co-ops as the budget superpower.
- Progress-tracking module: added the high-school transcript exception (log stays grade-free; transcript is a separate document).
- Verification pass (2026-09-27): Ohio home-education facts re-checked against ORC 3321.042; added graduation/diploma facts to the compliance module and quick reference; Pre-K domains mapped to Ohio's Early Learning and Development Standards (9 domains, revised June 2022) with the practical-life-skills addition flagged as a home-planning category, not a standards domain; handwriting note gained Ohio House Bill 58 context (public schools: legible print by 3rd, cursive by 5th — not a homeschool mandate); dual-enrollment section corrected to Ohio College Credit Plus grades 7–12 with funding windows; K–12 math/ELA progressions checked against Ohio Learning Standards progressions. All scope-and-sequence claims remain framed as typical patterns, not mandates.
- New **INSTALL.md**: per-AI install guides (Muse, ChatGPT, Claude, Gemini, Copilot, Cursor/coding agents, generic fallback), each with honest-limits blocks and a capability matrix.
- New **feedback-form-spec.md**: anonymous Tally form spec for Daniel to build.

- New **skills/compliance-core/**: state-neutral compliance core covering notification tiers (no-notice / one-time notice / annual notice), testing-and-evaluation comparison, record-keeping comparison, compulsory-age table for all nine states, the "records anyway" principle (attendance, portfolio, copies of filings), a state watch-outs index, and universal truths (no parent credential requirement under any ordinary homeschool route; parent-directed graduation/diploma framework; the receiving school decides re-enrollment placement and credit; laws change — verify official sources; public legal information, not legal advice).
- New eight state compliance modules — **skills/michigan-compliance/**, **skills/indiana-compliance/**, **skills/texas-compliance/**, **skills/california-compliance/**, **skills/florida-compliance/**, **skills/new-york-compliance/**, **skills/missouri-compliance/**, **skills/illinois-compliance/** — each with the when-to-use trigger, a situation-first procedure, the verified core facts, honest-limits close, and watch-outs (see individual quick references for details).
- New eight state quick references — **reference/michigan-compliance-quick-reference.md**, **reference/indiana-compliance-quick-reference.md**, **reference/texas-compliance-quick-reference.md**, **reference/california-compliance-quick-reference.md**, **reference/florida-compliance-quick-reference.md**, **reference/new-york-compliance-quick-reference.md**, **reference/missouri-compliance-quick-reference.md**, **reference/illinois-compliance-quick-reference.md** — verified legal facts in the same format as the Ohio quick reference, consulted on request, never volunteered in full.
- Compliance facts verified 2026-09-27 against official sources (state statutes, state departments of education, controlling court decisions). Residual unverified items are flagged as such in the affected modules rather than presented as settled.
- Updated **AGENT.md**: compliance routing now starts at skills/compliance-core/ and routes all nine state modules.
- Updated **skills/ohio-compliance/**: points at skills/compliance-core/; stale "v1.0 is Ohio-only" note removed.
- Updated **README.md**: multi-state compliance support; skill and reference counts updated.
- New **skills/compliance-update-checks/**: recurring compliance verification for the family's active state module, independent of kit updates — parent picks quarterly or on-demand checking (stored in the family profile), the check re-verifies the state module against official sources via `templates/compliance-check-report.template.md` (Confirmed / Changed / Uncertain + proposed diff + approval prompt), and changes apply only on explicit approval. Per-platform honest limits encoded (manual trigger everywhere; companion-offered where the platform persists the profile; no promised background scheduling).
- New **templates/compliance-check-report.template.md**: the findings report template for each compliance check.
- All nine state skills and nine quick references now carry **Last verified:** 2026-09-27 under the version header. State modules now version independently of the kit: every check refreshes the date; patch (x.y.1) for corrections/clarifications, minor (x.1.0) for substantive law/deadline/procedure changes. The core kit `VERSION` never changes for a state-module update.
- Updated **skills/compliance-core/**: new "Keeping modules current" section routing to the update-checks module.
- Updated **AGENT.md**: routing for the new module; update-checking section now describes both the kit check and the compliance check.
- Updated **INSTALL.md**: new "Compliance update checks" section with per-platform run notes and honest limits.
- Updated **templates/family-profile.template.md**: new Compliance check interval and Last compliance check fields.
