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
- [x] basuconning2021 de-emphasized (Jonathan, 2026-07-13): "distills"
      sentence REMOVED from the title footnote (front page now mentions
      only the online appendix + interactive site). All mid-paper cites
      removed too (§4.2 proof fn now uncited proof-sketch; §5 ρ>1 fn
      uncited; §5 closing welfare-deferral sentence cut). The WP is now
      cited in exactly two permitted places: §6 policy discussion
      (governance sentence) and a new conclusion sentence carrying the
      proofs/welfare/governance provenance ("Readers who want the formal
      proofs…"). Note: §3.3 + §4.2 "companion work" mentions are the
      UNCITED spin-off (Paper #3) per firewall — unrelated, unchanged.
- [x] "Companion work" promises REMOVED (Jonathan, 2026-07-13: "not
      written yet, don't want to promise; include later when drafts are
      substantial"). §3.3 CARA ¶ now ends at "…surplus left in the
      contract." (the derivable translation-vs-scaling observation and
      κ̄ᵐ=κ̄ stay). §4.2 CARA fn softened to "neither survives in this
      form" — the universal claims (competitive smaller for every
      risk-aversion parameter; monopoly exactly invariant) were pulled
      because they lost their citation target; restore alongside the
      spin-off cite when Paper #3 has a draft.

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
- [x] Iso-cost reading-key added to §2.3 (Jonathan, 2026-07-13, for
      undergrad readers): new ¶ after eq. (oneray) spelling out that bank
      earnings live on iso-cost lines — same cost along a line, cheaper
      toward origin, slope −1 ⇒ horizontal/vertical gaps are DOLLAR
      amounts, lower line = higher profit dollar-for-dollar; zero-profit
      line defined there; closes with the mantra "consumer's stakes move
      along indifference curves and the bank's across iso-cost lines."
      (Restores + expands the "lines of equal resource cost" gloss that an
      earlier space trim had removed.) Reinforcement at first use: §3.1
      lens now says "…and, lying on a lower iso-cost line, costs the bank
      less than F does." Mantra says "in the diagrams that follow", NOT
      "every diagram" — §5's naive case deliberately subverts it (bank
      iso-profit curves coincide with One-self ICs there) and re-derives
      its own reading. Build now 26pp clean (cap relaxed).

### §3 The threat of renegotiation (Figs 1–3, Prop 1) — drafted 2026-07-13
- [x] Lifted from A3-polished source with light trims; "commitment
      threshold emerges in Fig 1" sentence merged into the Pκ→R sentence;
      CARA ¶ compressed (explicit CARA formula dropped — signs only,
      spin-off firewall); "little to feed on" + companion-work sentence kept.
- [x] §3.2 intuition ¶ added (Jonathan, 2026-07-13): (i) constraint bites
      only for κ<κ̄ — κ≥κ̄ means commitment comes free — with the
      "arguably common" case grounded in the intro's rollover/refi
      patterns; (ii) the PANDERING insight: the Zero-self cannot make
      renegotiation impossible, only unprofitable, by tilting (c₁,c₂)
      toward the One-self's preferred split; closes "Commitment is bought
      with concessions to the very self it is meant to bind." — deliberate
      structural echo of §4.1's "a concession paid to the future self";
      "pander" has ONE home (§3.2). Fig-2 ¶'s "ever-larger concessions"
      now reads as the geometric expression of the pandering point.
- [x] Fig-2 boundary intuition rewritten mechanism-first (Jonathan,
      2026-07-13): the green boundary explained as Fig 1's construction run
      from ANY contract — each point has a renegotiation gain (horizontal
      iso-cost gap to the tangency on the One-self's ray), zero on her ray,
      growing with TILT (fatter lens) and, by homotheticity, with SCALE;
      boundary = the level curve where the gap = κ. Landmarks (back-loaded
      small contracts safe; κ/ϒ crossing; bend toward her ray; κ→0
      collapse) kept, now as corollaries. Net ≈ +70 words; also pre-seeds
      §3.3's radial-scaling proof of Prop 1. Build 26pp clean.
- [x] Open-circle phrasing + ϒ interpretation (Jonathan, 2026-07-13).
      "Open circle" → "drawn as an open circle" everywhere (avoids the
      real-analysis reading); convention stated ONCE in Fig 1's caption
      ("open circles mark geometric reference points rather than
      contracts" — matches make_jee_figures.py: solid `color='k'` dots for
      contracts, `facecolors='white'` for Pκ and the κ/ϒ crossing). ϒ
      gets its interpretation after eq (kbar): pure number in (β,ρ) = cash
      the selves' disagreement puts on the table per dollar of smoothed
      consumption; ϒ·c bound; vanishes as β→1; κ̄=0.273×45.4=12.4 and
      κ̄ᵐ from 38.3 made explicit. §3.2's first ϒ mention now points to
      (\ref{eq:kbar}) with the κ/ϒ = "largest smoothed contract κ
      protects" gloss. Build 27pp clean.
- [x] ϒ derivation tied to Fig 1 (Jonathan, 2026-07-13): interpretation
      block rewritten derivation-first — eq (kbar) read "term by term" as
      Fig 1's construction: the 2 = iso-cost line through (c,c); the
      bracket = buy-out cost of R per dollar of c (homogeneity ⇒ linear in
      c); ϒ = their difference = the horizontal dashed-lines gap per
      dollar. NEW derived numbers, all arithmetic of tracked values:
      1.727 (= 2 − 0.273 = bracket) and 78.4 (= 1.727×45.4 = 64.4+14.0 =
      R's iso-cost line) — verified by script. β→1 vanishing + the
      0.273×45.4=12.4 / ×38.3=10.5 products kept. Completes the thread:
      Fig 1 construction → §3.2 pointwise (level curve) → §3.3 in algebra
      on the 45° ray.
- [x] κ̄ lead-in reframed question-first (Jonathan, 2026-07-13): before eq
      (kbar), state WHAT is being solved for — "the smallest renegotiation
      cost that can sustain perfect smoothing," the κ at which the
      equal-split contract just passes the no-renegotiation test ("at
      equality" added to the algebraic instruction). Aligns with Prop
      1(a)'s iff and the cut notation-table gloss ("minimum κ sustaining
      C₀F").
- [x] Threshold/capacity bridge sentence (Jonathan, 2026-07-13) closing
      §3.2's Fig-2 ¶: as κ rises to κ̄ the open circle slides up the ray
      onto F — crossing and threshold are the same equation ϒ·c=κ, solved
      once for the contract and once for the cost. Pairs with the κ→0
      collapse as the opposite limit; segues into §3.3.

### §4 Sophisticated consumers (Prop 2; Fig 4 CUT) — drafted 2026-07-13
- [x] Bigger-loan result DEMOTED, Figure 4 cut (Jonathan, 2026-07-13,
      overriding the original handoff's keep-Fig-4 instruction — his
      reasoning: direction robust but size ≈1% at running κ; result exists
      to set up the naive contrast, not to carry the paper).
      Changes: §4.2 retitled "From tilts to loan sizes" (no "paradox"
      branding); magnitude-honest lead BEFORE Prop 2 (176.4→178.1 at κ=8;
      →190.0 only at κ=0; "the direction still matters, because the naive
      consumer's loan will move the opposite way---and by far more");
      Fig 4's two-step mechanism folded into §4.1 prose (76.6→89.2 cost
      jump kept, s-notation dropped); mechanism ¶ now "follows from the
      geometry of §4.1 in one step"; ρ-flip discussion compressed;
      sign-not-size / regulator-misreading / draining-the-future /
      rolled-over-debt passages all kept. "Initial loan" defined at the
      question as the period-0 disbursement c₀−y₀.
      ⚠ Figure numbering: paper now prints 4 figures; artwork file
      JEE_Fig5.pdf prints as "Figure 4" — rename/renumber files at
      submission prep.
      → RESOLVED (Jonathan, 2026-07-13): short paper now has its OWN
      figure set `short_submission/figures/Fig1–Fig4.pdf` (copies of
      ../figures/JEE_Fig{1,2,3,5}.pdf; filenames match printed numbers;
      tex paths updated; zero references to shared JEE_Fig files remain).
      Shared ../figures/ untouched so the long draft still builds. NOTE:
      if the figure code ever regenerates ../figures/, re-copy here (the
      copies do not auto-update). Abstract/intro direction claims unchanged (still
      true). Prop 2 stays numbered (conclusion's proofs pointer covers it).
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
- [x] Retitled (Jonathan, 2026-07-13): "Discussion: predatory lending and
      consumer protection" → **"Discussion: consumer protection"**
      (set sentence-case to match all other headings — Jonathan wrote
      "Consumer Protection"; flag if he wants title case).
- [x] Conclusion's provenance sentence upgraded per Jonathan: proofs are
      "stated there in forms that generalize beyond CRRA" (semicolon list
      since the first item now carries an internal comma).
- [x] §7.1 compressed ~⅓; Table 3 folded into the "marginal increase in κ"
      sentence; "being farmed" callback, 0.2-vs-113.6 magnitudes, lobbying
      reversal, nonprofit-governance closer all kept.
- [x] Endogenous-consumer-protection passage added (Jonathan, 2026-07-13):
      after the basuconning2021 governance sentence, ~3 sentences on
      pre-regulation credit unions / mutual savings banks / building
      societies as commitments-not-to-exploit (\citep{hansmann1980,
      rasmusen1988}; behavioral link \citep{bubb2013} — all three keys
      pre-existing in ../references.bib). Explicitly hedged ("Though
      nothing in this paper models ownership explicitly"). Matching
      one-clause tease added to the intro's four-results closer ("an older
      institutional puzzle … acquires a natural reading"). "from
      within/without" phrasing has its single home here in §6.

### §7 Conclusion — drafted 2026-07-13
- [x] Lifted verbatim (rope bookend).

### Terminology: "full commitment" vs "full smoothing" (Jonathan, 2026-07-13)
- [x] Rule adopted: **"full commitment" = the regime/benchmark assumption**
      (survives in: "the full-commitment benchmark" §2.4 title, "under
      full commitment", "its full-commitment level", Table-2 row labels —
      which match Fig 5's bar-chart artwork); **"full smoothing" = the
      allocation/contract** (C₀F's established name — Prop 1(a) already
      used it). ~14 conversions: §3.1 title + 2 body uses + Fig 1 caption;
      §3.3 title → "When does commitment to full smoothing survive?";
      §3.3 opener + Prop 1(c) + economics ¶; Fig 2 + Fig 3 captions;
      §2.3 superscript gloss; §6 "restores full smoothing"; κ̄ lead-in
      "perfect smoothing" → "full smoothing" (standardized on "full", not
      "perfect", to match the established contract name — flag if Jonathan
      prefers "perfect"). §4 reframed per Jonathan's sophisticates point:
      opener now "dilute the smoothing it delivers"; "still commitment
      contracts…strategically weakened" → "commitment contracts in the
      fullest sense---written to be honored, and honored in equilibrium.
      What is sacrificed is not commitment but smoothing"; §4.1 title →
      "The geometry of diluted smoothing". Left deliberately: conclusion's
      "why commitment is scarce" (umbrella register). ABSTRACT resolved
      (Jonathan, 2026-07-13): "monopoly sustains full smoothing where
      competition cannot" — standardization on "full smoothing" confirmed
      ("perfect smoothing" nowhere in the paper; abstract stays 124
      words).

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
- [x] RESOLVED (Jonathan, 2026-07-13): **25pp accepted; the <25pp cap is
      relaxed** — "let's not worry too much if we exceed 25 as we add
      ideas; we can compress more later." Stop making compensating trims
      for content additions; a compression pass can run before submission.
      Build remains 25pp clean after the endogenous-protection passage.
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
