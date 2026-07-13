# Drafting Notes — short JEE submission (`commitments_short.tex`)

Live section-by-section status board for the short (<25pp) submission draft,
built from `../JED_graphical_new.tex` @ commit `ad09436` per the approved cut
plan (2026-07-13; see `../short_paper_handoff.md` for background). Same
conventions as the long draft's `../drafting_notes.md`: read a section's
notes before touching it, check off `[x]` only once the change has landed and
the build is verified, never delete notes or checked items.

## Ground rules (inherited)
- **Do not edit `../JED_graphical_new.tex`** — separate effort, stays resumable.
- Numbers must trace to `../proof_obligations.md` /
  `../notebooks/make_jee_figures.py::report()`; parameters pinned at
  β=0.4, ρ=0.6, κ=8, Y₀=(100,100,100). No new numbers were introduced —
  every figure, table entry, and in-text number is copied verbatim from the
  long draft.
- Build: `pdflatex → biber → pdflatex ×2` from inside `short_submission/`
  (reuses `../references.bib` and `../figures/JEE_Fig1–5.pdf` by relative
  path). Target: 0 errors / 0 undefined refs; **<25 pages total**.
- **No `git commit` unless Jonathan asks.**
- Signature-phrase ownership (one home each): Ulysses rope → intro ¶ +
  conclusion bookend · "little to feed on" → §3.3 · "drain(ing) the future"
  → §4.2 · "harvest"/"farmed" → §5 (+ §6 "being farmed" callback) ·
  "opposite signs" tagline → §5 + abstract variant · marketing-rhythm line
  ("heavily marketed…") → §5 closing ¶ (migrated from the long draft's cut
  §6.2 — still exactly one occurrence).

## Cut-plan decisions (Jonathan, 2026-07-13)
- Target <25pp total (JEE has no hard word limit; T&F page confirms).
- Abstract ≤125 words (JEE convention per Jonathan; T&F boilerplate says 200).
- Long draft's §6.2 (naive competition + exclusivity + welfare ranking) →
  one closing ¶ in §5 citing basuconning2021. **B1 dependency removed**:
  Table 2's naive-competition rows (29.54 / 28.48 legs) dropped.
- Teaching notes: **cut entirely** (Jonathan: not required for JEE).
- Title: placeholder = long draft's descriptive title; **decide during
  drafting** (C1 question still open, same as long draft).
- Appendix A (CRRA closed forms) → cited as "online appendix" throughout;
  submit as supplementary file (T&F publishes via Figshare). Content =
  long draft's Appendix A, unchanged (prepare at submission time).

## Status board

### Front matter
- [x] Title (placeholder), author + thanks footnote (adds "online appendix"
      sentence), keywords + JEL (A22, D15, D18, D86, G21 — **confirm with
      Jonathan**), abstract trimmed ~150 → ≤125 words (2026-07-13).
- [x] Abstract reopened after title decision (Jonathan, 2026-07-13): now
      leads with sophisticated-vs-naive present-biased consumers in plain
      language; $\beta$--$\delta$ arrives mid-abstract as the setting;
      "opposite signs" closes without the "two consumer types" gloss (the
      prior sentence supplies the referent). 124 words by script.
- [x] Title decision (USER, 2026-07-13): **"The Geometry of Commitment:
      Present Bias, Predation, and Renegotiation in Diagrams"** (Jonathan's
      twist on a brainstormed candidate). Typesetting normalizations applied
      for his veto: Chicago serial comma after "Predation", capital
      "Diagrams". Note: "Commitments under Threat" was set aside partly
      because it near-mirrors the working paper's title ("Threats to
      Commitment: Contracting with Present-Biased Consumers under
      Renegotiation Concerns").
- [ ] Anonymized variant of title footnote for submission (URL + thanks
      reveal authors) — needed only if JEE requires blinding.

### §1 Introduction — drafted 2026-07-13
- [x] Hook ¶ rebuilt demand-first (Jonathan, 2026-07-13): opens with
      households seeking smoothing contracts (long-term savings plans,
      steady installments), THEN the unraveling (raid / rollover / refi
      trio kept verbatim), then the predatory-lending question and the
      two-ingredients thesis sentence unchanged. "Households save less than
      they say they want to" dropped in the restructure. Verb "unwind"
      chosen deliberately — "tear up" stays reserved for the naive-contract
      punchline (abstract + §5).
- [x] Lender line added to hook ¶ (Jonathan, 2026-07-13): "On the other
      side of each unwinding stands a lender---collecting the
      early-withdrawal penalty, the rollover fee, the refinancing charges."
      Maps 1:1 to the raid/rollover/refi trio; deliberately factual (no
      "exploit"/"predatory" yet — the question sentence does that work).
- [x] "We develop it graphically" ¶ rebuilt (Jonathan, 2026-07-13): now
      opens with the present-bias contracting literature (surveys cited:
      koszegi2014a JEL survey + spiegler2011 OUP monograph; the
      bond2018/gottlieb2021/cetemen2023 footnote stays but its final
      sentence moved UP into text as "…a deliberately minimal model that
      makes the logic visible in a single diagram"), then the
      technical-vs-graphical motivation. Compensating trims to hold 24pp:
      intro κ-gloss shortened (full definition still in §2.2), four-results
      closer tightened, Why-CRRA footnote compressed, bibitemsep
      0.3→0.2\baselineskip. β–δ pedagogy ¶¶ merged into one;
      who-commits-the-bank ¶ kept; four-results ¶ kept (4th result now
      settled by §5's closing ¶, not a section). Lit-review subsection cut;
      surviving citations: phelps/laibson/odonoghue + frederick/angeletos
      (fn), strotz (text), ashraf/thaler/bryan (inline), laibson p.448 (fn),
      hart/bolton (text), bond2018/gottlieb2021/cetemen2023 (fn).
- [ ] A6-style cold read: no body punchline pre-delivered.

### §2 The model (2.1 selves · 2.2 banks/contracts · 2.3 separation+example · 2.4 benchmark) — drafted 2026-07-13
- [x] §2.2 direction-of-exchange sentence added (Jonathan, 2026-07-13):
      contract is a loan (c₀>y₀) or a savings plan (c₀<y₀) depending on
      income profile, preferences, and return r; placed BEFORE the
      δ(1+r)=1 normalization (r must still be alive), "analysis below
      covers both." Harmonizes with §4.2's front-loaded/raided-savings
      reading and Fig 5's net-saver naif.
- [x] 2.1–2.3 compressed; separation Remark → inline prose; "Why CRRA?" →
      footnote (per long draft's A4 intention); timing-protocol ¶ rewritten
      (A5 phrase gone); notation Table 1 kept minus $C_0^N$ row (symbol no
      longer used); benchmark folded in as §2.4 ("Two features deserve
      emphasis" → "Two features of this contract drive…", A5 fixed).
- [ ] Check: ρ=1 knife-edge now has ONE home (the Why-CRRA fn) — verify no
      duplicate crept into the running-example ¶.

### §3 The threat of renegotiation (Figs 1–3, Prop 1) — drafted 2026-07-13
- [x] Lifted from A3-polished source with light trims; "commitment
      threshold emerges in Fig 1" sentence merged into the Pκ→R sentence;
      CARA ¶ compressed (explicit CARA formula dropped — signs only,
      spin-off firewall); "little to feed on" + companion-work sentence kept.

### §4 Sophisticated consumers (Fig 4, Prop 2) — drafted 2026-07-13
- [x] Prop `secondbest` absorbed into prose ("Two welfare facts are
      immediate…"); Remark `compensated` absorbed into one text passage +
      CARA footnote (companion-work mention #2); §5.3 interpretation folded
      in as closing ¶ of §4.2; lobbying ¶ + welfare-vs-composition ¶ kept
      compressed.

### §5 Naive consumers (Fig 5, Prop 3, Table 2) — drafted 2026-07-13
- [x] §6.1 compressed: harvest equation + coincidence-of-curves logic kept;
      c₁=c₀ ¶ shortened (generality footnote dropped; closed-form cite →
      online appendix); "harvest/farmed" + "opposite signs" + classroom
      keeper kept. Table 2: naive-competition rows removed, note rewritten
      (no prop:naivecomp reference).
- [x] Long draft §6.2 → single closing ¶: non-exclusive (churn on the
      equilibrium path; marketing-rhythm line) + exclusive (131.7 vs 209.2)
      + welfare ranking deferred to basuconning2021. No B1-dependent claims.

### §6 Discussion — drafted 2026-07-13
- [x] §7.1 compressed ~⅓; Table 3 folded into the "marginal increase in κ"
      sentence; "being farmed" callback, 0.2-vs-113.6 magnitudes, lobbying
      reversal, nonprofit-governance closer all kept.

### §7 Conclusion — drafted 2026-07-13
- [x] Lifted verbatim (rope bookend).

## Verification log
- [x] Full build clean: **0 errors / 0 undefined refs / 0 overfull**
      (pdflatex → biber → pdflatex ×2, MiKTeX, 2026-07-13).
- [x] Page count **24 < 25** ✓. Levers actually used to get 43→24:
      lit-review cut; §6.2 → ¶; teaching notes cut; notation table cut;
      appendix → online; in-text figures (0.67\textwidth, Fig 5 at 0.9)
      with single-spaced footnotesize captions; 1-inch margins + lmodern +
      microtype; single-spaced \footnotesize bibliography; ~15% prose
      compression across all sections.
- [x] Abstract word count **123 ≤ 125** ✓ (by script).
- [x] Number sweep: every content number in the short tex appears verbatim
      in `../JED_graphical_new.tex` (scripted diff of all decimals +
      integers; only new numbers are formatting values and JEL codes) —
      pure reuse, provenance = `../proof_obligations.md` (numbers verified
      against code output there 2026-07-06). All 23 cited keys resolve.
- [x] American-spelling scan clean; signature phrases each in their owning
      section (rope ×2 = intended intro/conclusion pair; opposite-signs ×2 =
      abstract + §5, matching the long draft's pattern).
- [x] Visual check (Ghostscript renders of pp. 1, 9, 10, 19, 20): title
      block, math, figures, captions, footnotes all render correctly;
      figure labels legible at reduced width.
- ⚠ Page-count status (2026-07-13, end of day): Jonathan's three content
      additions (¶1 lender line; lit-survey reframe of the "graphically" ¶;
      §2.2 saving-or-borrowing sentence) cost ≈1pp net of compensating
      trims → current build **25pp** clean (≈10 lines of references on
      p. 25). Decision pending: accept 25 (JEE has no limit) vs shave
      figure widths another notch vs Jonathan picks prose to cut.
- ⚠ Discovery (2026-07-13, this machine): `make_jee_figures.py::report()`
      hard-crashes in the `ecopy` env (delay-load DLL error 0xC06D007F,
      likely matplotlib PDF backend) — imports and fsolve fine, crash inside
      fig1(). Does NOT affect this paper (numbers are pure reuse), but
      blocks the long draft's B2 sweep on this machine. Also note report()
      overwrites `../figures/JEE_Fig1–5.pdf` as a side effect when it runs.

## Still open / for Jonathan
- [x] Title (C1) — decided 2026-07-13, see Front matter above.
- [ ] Keywords + JEL codes sanity check.
- [ ] Online appendix file itself (lift long draft's Appendix A into a
      standalone supplement at submission time).
- [ ] JEE submission mechanics: blinding policy, Word-vs-PDF at the portal,
      figure files as separates (T&F wants figures saved separately).
