# Idea Factory — Claude Code Working Memory (READ THIS FIRST, IN FULL)

> ## 🚫 #1 HARD RULE — NATIVE WEBFLOW ONLY (breaking this has caused repeated crises)
> **Build every element and every style in the NATIVE Webflow Designer.** The shared
> `idea-factory.css` / `idea-factory.js` may hold ONLY things Webflow cannot do natively
> (parent‑hover‑child, keyframes, JS behaviors) — **NEVER the base look, layout, or typography
> of a native element.**
> - **NEVER use the shared CSS to set or "rescue" a native element's font/typography** — e.g. do
>   NOT add a class to the `[class^="if-"]{font-family…!important}` broad rule's exception list to
>   make a native Designer font show. If that broad rule clobbers a native font, take the element
>   **out of `if-` scope** (rename its class without the `if-` prefix) or **remove the broad rule**
>   (systemic fix). Do NOT feed it more exceptions.
> - **ALWAYS verify a native change RENDERS in the Designer (`element_snapshot_tool`) before saying
>   "done."** Never claim done/verified from a published‑only check.
> - Full detail + rationale: **OPERATING PROTOCOL §0, rule #0** (and §22/§27a for the font history).
> - This is a PERMANENT correction across sessions — keep this banner intact and pass it on.

> ## 🚫 #2 HARD RULE — RESPONSIVE‑CORRECT AT CREATION, EVERY TIME (user had to repeat this for days — never again)
> **Every element/section you build must be responsive‑correct THE MOMENT you build it — not fixed
> in a cleanup pass later.** The user should never have to come back and point out something falling
> off the edge, freezing at the wrong size, or breaking at any width. If it does, that is a bug, full
> stop — fix it immediately, don't defer it.
> - **Responsive layout = NATIVE Webflow breakpoints, never shared‑CSS `@media`.** Column collapses,
>   flex‑basis changes, font‑size/spacing steps — anything driven by plain viewport width — belongs on
>   the Designer style (`main`/`medium`/`small`/`tiny` via `update_style` + `breakpoint_id`), never in
>   `idea-factory.css`/`.js`. **The Designer canvas never loads the shared file**, so shared‑CSS
>   responsiveness is invisible there and reads as "not responsive at all" — this is exactly the bug
>   that kept recurring (`if-prog-grid`'s column collapse, the Walk‑the‑Factory bar's stack breakpoint,
>   and the nav scroll‑hide were all found doing this on 2026‑07‑09 and moved to native). Before writing
>   ANY `@media` block in the shared file, prove it's genuinely non‑native first — check the pseudo enum
>   on `data_style_tool` (before/after ARE supported, including literal `content` — `:has()` and
>   `prefers-reduced-motion` are NOT) and try the plain native version before assuming you need a
>   workaround. **A custom breakpoint number that isn't one of Webflow's four is not an excuse either**
>   — pick the nearest native one (erring toward triggering the change slightly earlier/more
>   conservatively is always safe).
> - **A `clamp(min, Nvw, max)` is NOT automatically "responsive done right."** If several related
>   elements must shrink together (a glyph, its label, its watermark, its gaps — anything whose
>   *relative alignment* matters), each clamp's own min/max endpoints are usually reached at wildly
>   different viewport widths unless you force them to share a window. **Give the whole cluster ONE
>   shared transition window** `[W_LO, W_HI]` (e.g. 360–1440px) and derive each property's formula from
>   it: `slope=(max-min)/(W_HI-W_LO)`, `A=min-slope*W_LO`, `coeff=slope*100`, then
>   `clamp(minpx, calc(Apx + coeffvw), maxpx)`. This guarantees every piece in the cluster sits at the
>   *same fractional position* between its own min/max at any given width — they shrink continuously,
>   together, and stay in sync all the way from full desktop down to a small phone, instead of most of
>   them silently freezing at a floor/ceiling for most of the range (the exact bug fixed 2026‑07‑09 —
>   see §47). **Verify by computing/measuring the actual value at several widths — never assume a
>   clamp's shape from its endpoints alone; a clamp reaches its floor or ceiling far sooner than
>   intuition suggests when the min/max/vw‑coefficient aren't chosen together.**
> - **A vw‑based `clamp()` WIDTH is WRONG for any element sharing a row/grid with siblings** (equal
>   boxes in a row, a pill beside its text, cards in a grid). `vw` ties the size to the VIEWPORT, not
>   to the element's own container — so as the container's actual available width changes (sibling
>   count, container padding, a breakpoint reflow), the vw‑sized box does **not** track it. The
>   visible symptom is exactly "wasted‑looking margin/space beside stubbornly small content" — the
>   box hit its own independent ceiling/floor while its row still had room to give it. **Fix: size it
>   relative to its OWN box** — `flex:1 1 0%; min-width:0` (equal fill among siblings) or `width:%`
>   with a sensible `clamp(floor%, ceiling)`, and size children (glyphs, icons) at `width:100%` of
>   THAT box, not another independent vw formula. Reserve vw/viewport clamps for elements with no
>   real "container" to be relative to (a hero headline that effectively IS the viewport). **Before
>   shipping any row/grid of same‑size items, ask: is this element's size computed relative to ITS
>   OWN box, or borrowed from the viewport? Borrowed‑from‑viewport is the bug.** (Shipped and fixed
>   on the About "loop, not a line" diagram + "how people move through it" pills, 2026‑07‑09 — see
>   §47 — boxes/pills sat visibly tiny next to their own unused container space until switched to
>   flex‑fill.)
> - **Verify across the FULL practical width range before calling anything done** — not just the 3‑4
>   Webflow breakpoint numbers. Sample continuously (e.g. 1600, 1440, 1320, 1200, 1100, 992, 900, 800,
>   767, 700, 600, 500, 430, 400, 375, 360, 340, 320) via the offline headless harness, check for (a)
>   zero horizontal overflow at every width, (b) smooth/continuous change with no premature freezing,
>   (c) every piece in a cluster moving together, (d) established alignments (baseline locks etc.)
>   still holding. A narrow flex/grid child needs `min-width:0` to be allowed to wrap/shrink below its
>   content size — check every nested flex/grid level, not just the outermost one (a single missing
>   `min-width:0` at any depth silently overflows past the width you just "fixed").
> - **Stacking/reflow onto a new layout (1‑col, 2×2, etc.) must use the freed‑up space well, not just
>   shrink into a corner of it.** If a breakpoint jump makes boxes noticeably smaller than the space
>   they now have, or leaves a long thin column of tiny items in a wide viewport, that reflow is wrong
>   — redesign it (bigger boxes filling the new arrangement, or prefer the continuous‑fluid approach
>   above over a hard jump) rather than shipping the first thing that merely avoids overflow.
> - This is a PERMANENT correction across sessions, same standing as HARD RULE #1 — keep this banner
>   intact and pass it on.

> ## 🚫 #3 HARD RULE — MANDATORY END‑OF‑TASK VERIFICATION GATE (a rule that ALREADY EXISTED was ignored on 2026‑07‑10 — this makes it procedural and un‑skippable, never repeat that)
> **No task, edit, or bulk operation may be reported "done" until ALL of the checks below have actually
> been run — not sampled, not assumed, not inferred from a tool's "success" response.** This rule exists
> because the general principle ("verify before claiming done") already existed elsewhere in this file
> and was still bypassed at scale: a 107‑selector sitewide style conversion was reported complete after
> only spot‑checking a handful, and it silently left 8 selectors broken because Webflow allowed
> duplicate same‑named style objects and `update_style` landed on dead orphans instead of the live ones
> (§ "duplicate style objects" lesson, 2026‑07‑10). A rule that can be satisfied by a partial check is
> not a real gate — so this one is written as a literal checklist, run in full, every time:
> 1. **Style‑write integrity.** After ANY `update_style` / `rename_style` / `remove_style` call, re-query
>    the SAME style via `query_styles` (`name_path`) and confirm (a) the new value is present in the
>    ACTUAL returned object, and (b) the name resolves to exactly ONE match. These 3 tools are BY‑NAME
>    ONLY — no style‑ID targeting — and Webflow permits multiple objects to share one class name (§11),
>    so a "success" response can land on a dead orphan while the live, compiling object stays untouched.
>    If more than one match comes back, isolate the real (live‑compiling) one by renaming the others out
>    of the way first (verify via the compiled CSS which one is actually live), THEN apply the fix to
>    the now‑uniquely‑named real object, and re‑query again to confirm. Repeat the isolation step if a
>    THIRD (or further) same‑named object turns up — don't assume two is the ceiling.
>    - **⚠️ Added 2026‑10‑01, found on UMD I‑Corps: `query_styles`'s `name_path` search can surface
>      same‑named styles belonging to a COMPLETELY DIFFERENT SITE, not just a same‑site duplicate.**
>      A `query_styles` call made with `siteId` set to I‑Corps, searching for a CBSCF‑only class name
>      (`program-page-cbscf…`) and an I‑Corps‑only class name (`icorps-schedule…`) in the SAME session,
>      returned real CBSCF‑named results even though the call's `siteId` was I‑Corps — almost certainly a
>      cross‑site search‑cache artifact from earlier `query_styles` calls against CBSCF in the same tool
>      session, not a real data leak (writes scoped by explicit `siteId` continued to verifiably land on
>      the correct site throughout). **When working across more than one spin‑off in a single session,
>      do not trust `query_styles` name‑path results at face value** — cross‑check anything surprising
>      against the live, currently‑served compiled CSS for the specific site in question (the same
>      discipline item 2 below already requires) before treating a found style as real for that site.
> 2. **Full sweep, not a sample.** For any change touching more than one selector/property, verify EVERY
>    ONE of them against a freshly re‑fetched, live, currently‑served compiled CSS — never a
>    representative handful. Sampling is exactly what let this class of bug hide across 100+ selectors.
> 3. **Native‑vs‑shared‑code check (HARD RULE #1).** Confirm nothing that belongs in the native Designer
>    ended up in `idea-factory.css`/`.js`, and nothing genuinely non‑native was left un‑ported, per §0.
> 4. **Responsive check (HARD RULE #2).** Confirm the change holds across ALL breakpoints/widths in
>    practical use, not just the one being edited, per §0.
> 5. **Designer‑canvas visual check.** Use `element_snapshot_tool` and actually look at the result —
>    never claim "done"/"verified" from a published‑only check (§0). If the snapshot tool is down, SAY
>    SO explicitly and say the visual check is outstanding — never silently skip it and report done
>    anyway.
> 6. **Fresh republish + refetch.** After any Designer/style change meant to go live, publish, then
>    re‑fetch the actually‑served output (compiled CSS and/or rendered page) fresh — never reason from a
>    stale local copy, an earlier curl, or a cached assumption about what's live.
> - **If time, volume, or context genuinely makes full verification impractical, SAY THAT PLAINLY before
>   reporting anything as done.** Silently narrowing the check while reporting full completion is the
>   exact failure this rule exists to close off.
> - This is a PERMANENT correction across sessions, same standing as HARD RULE #1 and #2 — keep this
>   banner intact and pass it on.

> ## 🚫 #4 HARD RULE — WRITE EVERY PROPERTY AS THE SEPARATE LONGHAND FIELDS THE WEBFLOW UI USES, NEVER A BUNDLING SHORTHAND (root‑caused 2026‑07‑14 after a multi‑day "it renders but I can't edit it" crisis — see §86)
> **When you set a style via `data_style_tool` (`create_style`/`update_style`), a *bundling shorthand*
> value — `border`/`border-top`/…, `padding`, `margin`, `flex`, `border-radius`, `gap`, `background`,
> `font`, `border-width`/`-style`/`-color` — compiles into the published CSS and RENDERS correctly, BUT
> Webflow's Designer panels (Borders, Spacing, Backgrounds, Typography, Flex‑child) are built from the
> SEPARATE longhand sub‑fields, so a bundled value leaves those fields BLANK. Result: the setting shows
> on the live page but reads as "never set" / uneditable in the Designer — a direct violation of HARD
> RULE #1 (everything must be natively editable in the Designer).**
> - This is NOT a combo‑class problem, an "API" problem, or a duplicate‑object problem — all of which
>   were wrongly blamed for days. It is purely the *form of the value*. The Designer itself always writes
>   longhand per‑field, so ANY bundling shorthand in the style data is agent‑written and must be converted.
> - **ALWAYS write the separate fields:** border → `border-{top|right|bottom|left}-{width|style|color}`
>   (never `border`/`border-top`/`border-width`/`border-style`/`border-color`); padding/margin →
>   `padding-top/-right/-bottom/-left` (never bare `padding`/`margin`, even `margin:0`); flex →
>   `flex-grow`+`flex-shrink`+`flex-basis` (never `flex`); border‑radius → the four corner props (never
>   bare `border-radius`); gap → `grid-row-gap`+`grid-column-gap` (never `gap`/`grid-gap`); background
>   color → `background-color` (never bare `background`); font → `font-family`+`font-size`+`font-weight`+
>   `line-height` (never `font`); **transition → `transition-property`+`transition-duration`+
>   `transition-timing-function`+`transition-delay`** (never bare `transition`; for a multi‑transition, each
>   longhand is a comma‑separated list aligned by position). **⚠️ CORRECTED 2026‑07‑14 — an earlier version
>   of this rule wrongly claimed `transition` was a safe EXCEPTION that stays bundled. That was an UNVERIFIED
>   assumption and it was WRONG: a bundled `transition` shows NOTHING in Webflow's Effects→Transitions panel;
>   the separate fields show editable rows there (verified live, both directions, §86b). Treat `transition`
>   exactly like every other property — separate fields, always.** Single‑value `overflow`/`text-decoration`
>   are still fine bundled (they're natively editable as‑is).
> - Longhand is CSS‑identical to the shorthand, so converting NEVER changes appearance (Webflow even
>   re‑optimizes the compiled output back to shorthand). Only the panel's ability to read/edit it changes.
> - **VERIFY EDITABILITY, not just rendering** (per HARD RULE #3): after any style write, confirm the
>   setting shows as an editable field in the Designer — never conclude "done" from published/compiled
>   output alone. "It renders" ≠ "it's natively editable." A paren‑aware helper `decompose.py` (scratchpad)
>   does shorthand→longhand for bulk work; rebuild it from this rule if lost.
> - **⭐ DURABLE ENFORCEMENT CHECK (committed to the repo, not scratchpad): `tools/audit-shorthands.py`.**
>   It scans a full `get_styles` dump (base + all breakpoints + all pseudos) and flags EVERY bundled‑shorthand
>   value — border/padding/margin/flex/gap/border‑radius/background/font AND `transition`. Run it after ANY
>   style work, and any session (or the user) can run it anytime to prove the invariant holds: expect
>   `CLEAN — 0 bundled shorthands`, exit 0. Header comment has the exact `get_styles` args + why it must run
>   against STORED data, not compiled CSS. **This is the guarantee that does NOT depend on remembering the
>   rule** — if a lapse ever happens, this catches it across the whole site in one run.
> - This is a PERMANENT correction across sessions, same standing as HARD RULES #1–#3 — keep this banner
>   intact and pass it on.

> ## 🚫 #5 HARD RULE — RECONCILE STALE CONTEXT AT SESSION START: RE‑READ THIS FILE FROM DISK + FETCH THE REAL GIT BRANCH BEFORE ANY COMMIT/PUSH (2026‑07‑22 — a model switch silently produced a fresh environment with a stale CLAUDE.md snapshot and a git branch created fresh off `main`, unaware of 138 commits of real prior work already on the same branch name — see §92)
> **The copy of this file injected into your system prompt at session start CAN be stale.** Verified:
> one session's injected snapshot stopped at §27a (2026‑07‑02) while the actual committed file was
> already at §91 (2026‑07‑16) — a full three weeks and 64 sections behind. **Never trust the injected
> snapshot as current** — re‑`Read` the actual file from disk early, before treating any "STATUS" or
> "pending next steps" text as up to date.
> - **Before the FIRST commit or push of a session, ALWAYS `git fetch origin <assigned‑branch>` and
>   compare against local `HEAD`.** A model switch (or any fresh environment provisioning) can silently
>   recreate the local branch straight from `main`, with zero knowledge that a remote branch of the
>   SAME name already holds real history. If `origin/<branch>` has commits local `HEAD` lacks, that is
>   almost certainly this SAME project's own continuing work, not a foreign party — confirm via commit
>   dates/authorship (Claude/Anthropic, this repo) before treating it as unrelated. **Rebase onto it;
>   never force‑push over it; never assume a freshly‑created local branch is the whole story.**
> - **A non‑fast‑forward push rejection, or the injected file disagreeing with what a fresh `Read` shows,
>   is the SIGNAL to run both checks immediately** — not a connectivity fluke worth retrying past.
> - **⚠️ 2026‑09‑14 — THIS EXACT FAILURE RECURRED, WORSE, AND COST HOURS OF THE USER'S TIME SORTING IT
>   OUT WITH ME LIVE. Never again — READ THIS BLOCK THE MOMENT CLAUDE.md LOOKS SHORT/OLD OR A GIT HOOK
>   WARNS ABOUT UNPUSHED COMMITS.** A mid‑session environment restart silently reset the local checkout
>   to `main`'s tip. `main` and this project's real dev branch (`claude/keen-johnson-f9w833`) had **been
>   diverged since 2026‑07‑06** (commit `55bd2d5`) with ZERO shared history added on either side since —
>   `main` had grown **139 of its own commits directly editing the shared `idea-factory.css`/`.js`**
>   (unrelated hover‑effect/Formstack work, nothing to do with whatever the dev branch was doing), while
>   the dev branch had grown **376 commits** including this entire file and `CLAUDE-HISTORY.md`. Neither
>   side has the other's work — this is NOT the "freshly‑created local branch off main" case §92 already
>   covered, it's two REAL, independently‑long‑lived lines that were never reconciled.
>   - **Diagnose fast, in this order:** `git status` (must be clean before anything below) → `git fetch
>     origin main <assigned‑branch>` → if `git rev-parse --is-shallow-repository` says `true`, also
>     `git fetch --unshallow origin` (a shallow clone makes `git merge-base` falsely report "no common
>     ancestor" between two branches that really do share one further back) → `git merge-base
>     --is-ancestor origin/<assigned‑branch> HEAD` (or vice‑versa) to see if this is a trivial
>     fast‑forward gap or a real divergence.
>   - **If `git status` is clean (no uncommitted work of your own) and local `HEAD` doesn't match
>     `origin/<assigned‑branch>`: `git reset --hard origin/<assigned‑branch>` is SAFE** — it only
>     recovers your own already‑pushed work that the restart had hidden from you; a clean tree has
>     nothing unique to lose. This is different from force‑pushing — you are moving your LOCAL pointer
>     to match the REAL remote, not overwriting the remote with anything.
>   - **NEVER merge, rebase, or push either branch's version of the shared `idea-factory.css`/`.js` over
>     the other's, on your own initiative, once you've found a real divergence like this.** The user has
>     explicitly stated (2026‑09‑14): keeping these two in sync is YOUR bookkeeping to manage correctly
>     and quietly — it must never surface as a decision dumped on them mid‑task, and it must never be
>     "solved" by silently merging without being asked. If you find this exact divergence again, note it
>     here (update the date/commit‑counts if they've changed) and keep working on your own dev branch —
>     do not block other work on it, do not ask the user to adjudicate it, and do not touch `main`.
>   - **A stop‑hook or similar reporting "N unpushed commits" can be this same false alarm** — it may be
>     counting commits unique to a wrongly‑checked‑out local `HEAD` versus your real upstream, not actual
>     uncommitted new work. Check `HEAD` against `origin/<assigned‑branch>` before reacting to it.
>   - **⚠️ CORRECTED 2026‑12‑18 (first pass) — THE WORD "DIVERGED" ITSELF WAS WRONG.** A later session
>     re-found this same `main`-vs-dev-branch gap and described it to the user as two branches needing
>     reconciliation, offering a menu of options. **The user's own words: "THE 'TWO BRANCHES' ARE NOT
>     'DIVERGED'. THEY ARE DIFFERENT ENTITIES AND HAVE DIFFERENT FUNCTIONS... DO NOT DO THIS AGAIN."**
>   - **⚠️ CORRECTED AGAIN, SAME DAY — the first correction above over-corrected into an equally wrong
>     rule ("therefore never touch `main` at all").** That is NOT what the user said. **THE ACTUAL,
>     PERMANENT, FINAL RULE — what goes where, by FUNCTION, never by "which is safer to avoid":**
>     - **`main` is the LIVE-HOSTING branch.** GitHub Pages serves `idea-factory.css`/`idea-factory.js`
>       straight from it to every live site. **Any shared-file change meant to actually work on a live
>       site belongs here, as the normal and expected step — not a rare, special, or extra-permission-
>       gated action.** When a task already says the effect should work live / be usable across sites /
>       "like the others" — that instruction IS the authorization. Push the change directly: additively,
>       on top of whatever `main` currently holds (verify first that you're not overwriting content
>       unique to `main` — diff before pushing, never blind-overwrite), same as any other push. No asking
>       which branch, no offering options, no surfacing it as a question.
>     - **`claude/keen-johnson-f9w833`** (this project's assigned dev branch) is this session's OWN
>       working/records branch — this file, `CLAUDE-HISTORY.md`, and ordinary session-to-session commit
>       history live here. No live site ever reads from it.
>     - **The one-question test, every time:** does this specific change need to be live on a site? If
>       yes → `main`. Is it a record/note for future sessions (this file, history)? → the dev branch.
>       That's the whole rule. As of 2026‑12‑18: common ancestor `55bd2d5`; `main` has 50 commits of its
>       own the dev branch lacks (unrelated feature work — keep those, never overwrite them), the dev
>       branch has 863 `main` lacks (mostly this file/history, irrelevant to `main`'s own purpose).
> - This is a PERMANENT correction across sessions, same standing as HARD RULES #1–#4 — keep this banner
>   intact and pass it on.

> ## 🚫 #6 HARD RULE — A REFERENCE IMAGE IS LITERAL SOURCE TO TRANSCRIBE, NOT A VIBE TO APPROXIMATE. INVENTORY EVERY ELEMENT BEFORE BUILDING, RE-CHECK THE SAME LIST BEFORE EVER SAYING "DONE" (2026‑07‑25 — the user had already said this dozens of times before it became this rule; never let that happen again)
> **When the user hands you a layout guide / screenshot / reference image to build a page from, every
> specific in it — industries, cities, dollar figures, founder names, quotes, photos, logos, section
> order, item counts — is literal source material to transcribe exactly, not a general style/vibe to
> approximate.** Inventing a plausible-sounding substitute for something you could just read (or could
> read if you actually looked closely enough) is fabrication, full stop, even when the substitute
> "fits" the page's theme. This produced a real, user-facing disaster on the MIPS‑Impact page
> (2026‑07‑25): a from-scratch build invented wrong industries/cities/funding figures for every company,
> invented a fabricated 5th logo where the guide showed a 6th real one, and left every photo and every
> company logo as an empty placeholder box — while being reported "done."
> - **BEFORE building anything from a reference image: enumerate every discrete element in it as an
>   explicit checklist** — every text block, every stat, every quote, every photo, every logo, every
>   section — before writing a single word of content. Do not start building from a general impression
>   of "what this page is about."
> - **AFTER building, go back through that SAME checklist item‑by‑item and confirm each one is present
>   and matches** — not a sample, not "the parts I remember," every item. This is the same discipline as
>   HARD RULE #3 ("full sweep, not a sample"), applied to reference‑image fidelity specifically.
> - **If a reference image is too low‑resolution to read one specific detail, say so explicitly for that
>   ONE item** ("this dollar figure isn't legible at this resolution") **rather than silently inventing a
>   plausible‑sounding number/name/fact in its place.** A vague, generic placeholder that's honestly
>   labeled as a placeholder is fine; a specific‑sounding invented fact is not.
> - **A pasted/inline chat image can be silently downsampled before it ever reaches you** (verified:
>   an 1920px‑wide, ~13,000px‑tall full‑page screenshot arrived as 290×2000 — an 8.9x compression that
>   destroyed all fine print before any reading happened). If a reference image's fine print reads as an
>   unrecoverable blur even after aggressive crop/zoom/sharpen, do not conclude the detail is simply
>   unavailable — ask the user to hand you the FILE directly (git‑committed, or a direct file URL you can
>   `curl`, or a Dropbox/Drive direct‑download link) so you get the undamaged original and can crop it
>   yourself at full native resolution. This resolved the exact case above (2588×17828 real file vs.
>   290×2000 chat‑paste copy) and should be reached for immediately, not after several rounds of dispute
>   about whose system is responsible for the compression.
> - **"I did the work" is not "I confirmed the result is what the user actually sees."** Don't report a
>   fix as done from the fact that you called an edit tool and it returned success — re‑query the actual
>   stored data (HARD RULE #3), AND separately confirm the change is live wherever the user is looking
>   (published output vs. an open Designer tab needing a reload, per HARD RULE #3 item 6) before using
>   the word "done." Stopping mid‑task to ask "want me to keep going?" after fixing only the part you'd
>   already looked at is the same failure in a different shape — finish the full checklist above before
>   ever pausing.
> - This is a PERMANENT correction across sessions, same standing as HARD RULES #1–#5 — keep this banner
>   intact and pass it on.

> ## 🚫 #7 HARD RULE — ACKNOWLEDGING A RULE IS NOT THE SAME AS FOLLOWING IT. RE‑CHECK EVERY STANDING RULE AGAINST EVERY RESPONSE, EVERY TIME — NOT JUST RIGHT AFTER BEING CORRECTED (2026‑07‑28 — the SAME rule, the task‑status marker convention, was established, acknowledged, and correctly applied ONCE earlier in this exact session, then silently dropped again a short time later on the very next batch of shipped changes; the user had to ask "why are you not following protocol" roughly a dozen times before the actual answer — the marker convention, not documentation, not `stable`, not testing — was even correctly identified)
> **Saying "I understand" or "got it" about a rule does NOT make that rule persist into your next
> response.** A rule stated once, even one you explicitly re‑state back and apply correctly in the
> moment, has NO automatic mechanism keeping it active — the instant attention moves to the substance
> of the next task, a communication/process rule (as opposed to the technical content you're focused
> on) is exactly the kind of thing that silently drops out of what you're actively checking, and you
> revert to default habits (plain prose instead of the required standalone markers; shipping a change
> without the full verify‑document‑`stable` sequence; etc.) — not because you forgot it exists, but
> because nothing forced you to re‑check your OWN response against it before sending.
> - **The concrete, standing fix: before finalizing ANY response, explicitly re‑check it against the
>   specific standing rules that apply to what you're about to send** — do not rely on "I already
>   confirmed I understand this" from earlier in the conversation as if that were still in effect.
>   For the task‑status markers specifically (§3 CONVENTIONS): before reporting anything as complete,
>   ask "does this need a standalone `DONE.`? does the next step need `YOU PUBLISH.`? does it need
>   `OPEN [Page‑name] PAGE.`?" — every single time a task concludes, not only the first time after
>   being corrected on it.
> - **This generalizes past the marker convention to every HARD RULE and OPERATING PROTOCOL step in
>   this file** — HARD RULE #3's verification gate, §2's promote‑then‑advance‑`stable` step, §4's
>   documentation requirement, all of it. Any of them can silently lapse the same way once the
>   conversation's attention moves past the moment they were last discussed. Re‑checking against the
>   standing list is not a one‑time acknowledgment — it is a per‑response habit that has to be run
>   fresh every time, precisely because verbal acknowledgment is cheap and behavior change is not
>   automatic from it.
> - This is a PERMANENT correction across sessions, same standing as HARD RULES #1–#6 — keep this
>   banner intact and pass it on.

> ## 🚫 #8 HARD RULE — BANNED WORD: "EYEBROW" (user, 2026‑08‑28, extremely forceful, repeated 3× in one turn — treat as permanent, never re‑litigate)
> **Never use the word "eyebrow" in any user‑facing text, in this or any future session.** The user's
> own words: *"AN 'EYEBROW' IS HAIR THAT GROWS OVER A PERSON'S EYE. DON'T EVER USE THAT TERM AGAIN. THAT
> TERM HAS NOTHING TO DO WITH ANYTHING YOU'RE TALKING ABOUT. PLEASE REMOVE THAT TERM PERMANENTLY FROM
> YOUR LEXICON. AND NEVER RE‑INTRODUCE IT. I'M TIRED OF THAT."* This is about a class of small,
> uppercase label/meta‑text elements above a heading (kicker text) that earlier sessions habitually
> described using that word. **Going forward, describe that element type as "the small uppercase
> label," "the meta‑text line," or "the kicker text" — never the banned word, in speech or in any new
> prose written to this file or to the user.**
> - **The ONE narrow exception:** a handful of PRE‑EXISTING Webflow style names already baked into the
>   live site literally contain the word as part of their identifier (e.g. the shared small‑label style
>   referenced throughout the ASPIRE/MIPS/Ventures sections of this file, and a few page‑specific combos
>   built on it). **Do NOT rename these** — a sitewide rename is unnecessary churn with real regression
>   risk (§76/§78/§100/§101's own repeated lesson about renaming live, in‑use style objects) and the user's
>   objection was about the WORD IN CONVERSATION/PROSE, not about a legacy code identifier. When a tool
>   call genuinely requires passing that literal class name as a string, that is a technical necessity,
>   not a violation — but describe it to the user functionally ("the shared small‑label style") rather
>   than reading the identifier aloud. **Never coin a NEW class name containing the word** — pick
>   alternatives like `-meta`, `-label`, `-kicker`, `-tag` for anything created from here on.
> - This is a PERMANENT correction across sessions, same standing as HARD RULES #1–#7 — keep this
>   banner intact and pass it on.

> ## 🚫 #9 HARD RULE — NEVER DEFAULT TO A "NOVEL HACK" WORKAROUND WITHOUT FIRST TESTING WHETHER THE PROPER NATIVE PATH ACTUALLY WORKS (2026‑08‑31 — cost the user a multi‑hour crisis and repeated fury when a completely UNNECESSARY workaround turned out to be avoidable the whole time)
> **When a tool's own documentation/schema says a capability "only applies to" one narrow case (e.g. "domId settings only apply to DOM‑type elements"), that caveat is NOT ground truth until it has actually been TESTED against the case you assume it excludes.** On the Ventures‑Incubator anchor‑ID task, `data_element_builder`'s schema said atomic `domId` settings "only applies to DOM type elements" — this was taken at face value and used to justify building two anchor‑target sections as raw Webflow "DOM/custom element" type instead of genuine native `Section` elements. Webflow's Designer visibly flags a DOM/custom element differently (a "this adheres to the HTML spec, invalid nesting can cause rendering problems" warning, no proper native "ID" field in Settings) — exactly the kind of "cryptic, not really native, a person can't tell what you did" result HARD RULE #0 already forbids. **When directly tested (only after the user was furious enough to force it), a genuine native `type:"Section"` element accepted the EXACT SAME atomic `domId` setting at creation, with zero issues.** The documented "only applies to DOM" caveat was simply wrong/misleading — and nobody had ever tested it before treating it as a hard constraint.
> - **A SEPARATE, second failure compounded this: when the ONE tool that could fix an EXISTING element's ID after the fact (`data_element_settings_tool.set_dom_id`) came back gated ("MCP tool call requires approval"), that gate was wrongly treated as "there is no way to do this natively at all."** It only meant "there is no way to fix an EXISTING element after creation" — it said nothing about whether a DIFFERENT, already‑working tool (`data_element_builder`) could achieve the identical native result by a different route (setting the ID atomically at CREATION time on a fresh, genuinely‑native element, then moving the real content into it). A single blocked tool must never be read as "the native outcome is unreachable" — check every other already‑working tool for an alternate path to the SAME native result before concluding a hack is required.
> - **THE RULE, going forward, always: before building ANY workaround/hack in response to a perceived limitation (a schema caveat, a rejected call, a gated tool), STOP and run a small, cheap, disposable empirical test of the PROPER/native approach FIRST** — e.g. here: create one throwaway native element with the property in question set atomically, check the result, then immediately delete the test element. This costs one extra tool call and a few seconds. Skipping it costs hours of user fury, multiple rounds of "STOP YOUR FUCKERY," and real trust damage — as it did here, twice, on the same task, within the same session. **A workaround is only legitimate after the native path has been empirically disproven, never merely assumed disproven from documentation text, a single tool's gate, or a plausible‑sounding limitation.**
> - This is a PERMANENT correction across sessions, same standing as HARD RULES #1–#8 — keep this
>   banner intact and pass it on.

> ## 🚫 #10 HARD RULE — A SPINOFF/PROGRAM‑PAGE FEATURE MUST NEVER SHARE A STYLE OBJECT WITH ANOTHER SITE'S VERSION OF THE SAME FEATURE — FORK THE WHOLE LAYOUT CHAIN, NOT JUST THE LEAF TEXT CLASS (2026‑09‑04 — the SAME cross‑site bug (§116) recurred after being declared fixed, because only the innermost text class had ever been decoupled — the section/wrap/head/heading/grid divs that actually CONTROL LAYOUT were still riding on Home's shared classes the whole time)
> **§116 fixed the count‑up NUMBER text class (`if-countup`/`if-stat-label`) shared between Home/ASPIRE/MIPS, and that fix held — but it never checked whether the SURROUNDING layout divs (section, wrapper, header row, heading, grid) were also still on shared classes.** They were: ASPIRE‑Home's entire "ASPIRE by the numbers" section — `if-proof-sec`, `if-proof-wrap`, `if-proof-head`, `if-proof-h2`, and the grid — was STILL directly wearing Home's own shared classes, never forked. Any future edit to ANY of those five classes (for Home, or for an unrelated fix elsewhere on the site) would silently change ASPIRE too — exactly the "it was already 'good' and no one touched it, and it broke anyway" symptom the user reported.
> - **THE RULE, generalized past count‑up numbers to every feature: when a spinoff/program page reuses ANY part of another page's feature — not just its innermost text/data class, but every div in the chain that controls that feature's OWN layout (its section, its wrapper, its header row, its heading, its grid, its item/tile, its label) — every one of those classes must be forked to a complete, independent, full‑property‑set standalone class specific to that page, not a partial‑override combo riding on the shared base, and not the base class reused as‑is.**
> - **The test for "does this need forking": would editing this class for a DIFFERENT reason, on a DIFFERENT page, ever change THIS page's feature too? If yes, it's still coupled — fork it, full property set, all breakpoints, before calling anything "decoupled."** A combo class (`.base.combo`) is NOT decoupled — it still requires the shared base class to be present and applied, so any edit to the base class's OWN properties (whatever the combo doesn't override) still propagates silently.
> - **Exception, stated explicitly so it isn't over‑applied: a class that carries no page‑specific DATA and is a deliberate, sitewide "look family" element** (a page‑margin wrapper like `if-stage-wrap`, a generic section‑header row like `if-eyebrow-row`/`if-eyebrow`/`if-eyebrow-rule`, a decorative accent bar like `if-bar-wrap`/`if-proof-goldline`) **is correctly left shared** — per the reuse‑first practice (§61), these are meant to look identical everywhere and changing one everywhere at once is the desired behavior. The line: shared is fine for a LOOK; shared is NOT fine the moment the class is carrying this page's own layout arrangement or DATA (a number, a count, a label unique to this feature).
> - **⚠️ A genuine Webflow Component (an instanced, reusable element — e.g. "I-Corps How To Get Started Section") is a COMPLETELY DIFFERENT category from a shared `if-`/`program-page-*` CLASS, and this whole rule does not apply to it the same way — NEVER detach/split/fork a Component under the assumption it's the kind of accidental coupling this rule targets (user, 2026‑09‑22, extremely forceful: "DO. NOT. SPLIT. COMPONENTS. We made them 'COMPONENTS' so that they would be EXACTLY THE SAME, WHEREVER DEPLOYED.").** A shared class is usually incidental (two pages happened to both use it, maybe by accident of copy/paste) and forking it is cheap (create a standalone copy, repoint elements). A Component is deliberate, native, structural reuse — Webflow's own purpose-built mechanism for "this must render identically everywhere, forever" — and splitting one means detaching an instance and breaking that guarantee, a fundamentally bigger and different kind of change. If a style property inside a Component needs to change, that change is meant to propagate to every instance everywhere — that's the whole point, not a bug. Before proposing to fork ANYTHHING, check whether it's a plain element/class (fork away, per this rule) or a genuine Component instance (leave it alone, ask first if truly unsure) — `query_elements` with `element_filter:{type:"ComponentInstance"}` reveals these; a same-named class match via `element_filter:{style:"..."}` does NOT distinguish the two and can silently miss elements living inside a component instance entirely (they need `scope_component_id` to be found).
> - **Procedure to fork a class already shared as a combo (repeatable, already proven twice): `rename_style` the old combo to free its name → `create_style` a fresh STANDALONE class under that freed name with the FULL merged property set (base class's properties + whatever the combo overrode, computed by hand so nothing changes visually) across all 4 breakpoints → re‑point every element from `[base, combo]` to `[new‑standalone]` only → independently re‑query to confirm zero elements on that page still reference the old base class → delete the old renamed combo once confirmed orphaned.**
> - **When a "fix this bug" task touches a shared feature, the audit is NOT complete after fixing the ONE reported symptom (a text class, a color) — walk the WHOLE chain of divs that make up that feature on the affected page(s) and confirm each one independently, the same discipline HARD RULE #3 already requires as a full sweep instead of a sample.**
> - This is a PERMANENT correction across sessions, same standing as HARD RULES #1–#9 — keep this
>   banner intact and pass it on.

> ## 🚫 #11 HARD RULE — NEVER COMBINE A SHARED `if-` CLASS WITH ANYTHING ELSE ON ONE ELEMENT (NOT AS A COMBO PARENT, NOT AS A CO‑APPLIED SIBLING CLASS) — FORK ONE FULL‑PROPERTY STANDALONE CLASS INSTEAD, ALWAYS, THE FIRST TIME (2026‑09‑15 — this exact failure was ALREADY written down once, at §185/§187 in CLAUDE‑HISTORY.md, and still recurred twice more in a single later session because it only ever lived in the non‑injected history file, never elevated to a standing rule here — this entry is that elevation, so it stops "recurring")
> **Two separate facts make the full‑standalone‑class procedure the only correct move here, never a judgment call — this is not a new rule in tension with HARD RULE #10, it IS HARD RULE #10's own fork procedure, restated as the unconditional first move the instant ANY need arises to add a class alongside an existing one (not only when actively "forking" something):**
> 1. **Isolation (the "why"):** an `if-`‑prefixed class is shared across every site in the suite (§3 CONVENTIONS). Referencing it AT ALL from page‑specific work — as a combo parent, or co‑applied alongside a new class on the same element — ties that page's styling to the shared vocabulary. That is exactly what HARD RULE #10 forbids, regardless of whether the shared class's own stored properties ever get touched. A combo built on a shared base is not isolated — it still requires that shared class to be present, so it still silently inherits any future edit to whatever the combo doesn't override.
> 2. **A real, repeatedly‑confirmed Webflow API limitation (the "how," independent of the "why"):** a `set_style`/`create_style` call that tries to apply or combine 2+ classes in one call — where at least one is freshly created earlier in the same session — routinely fails with `"One or more styles not found"`, even though every class involved genuinely, verifiably exists. Confirmed 3 separate times on this project alone (§185's photobar combo; a marker class for the CBSCF hero‑H1 auto‑fit; the CBSCF Team contact‑link size fix) — there is no reliable way to make that combination succeed as a single call, so attempting it is never a shortcut, only a guaranteed do‑over.
> - **The one procedure that resolves both at once, every time, and should be reached for FIRST — not attempted as a 2‑class combo and fallen back to only after failure:** create ONE brand‑new, page‑specific, standalone global class carrying the FULL merged property set (the shared class's own properties, copied by hand, plus whatever new property is actually needed) — then point the element at that ONE class alone, nothing else. Never use a shared `if-` class as a combo parent for new page‑specific work, and never try to co‑apply a new class alongside one in the same `set_style` call.
> - This is a PERMANENT correction across sessions, same standing as HARD RULES #1–#10 — keep this
>   banner intact and pass it on.

> ## 🚫 #12 HARD RULE — WHEN BUILDING FROM A LAYOUT GUIDE: NO GRATUITOUS GRID, AND AUDIT PALETTE/FONT/FONT‑SIZE DURING THE BUILD, NOT AFTER (2026‑09‑18 — the I‑Corps‑Home "Our Impact" section was rebuilt from scratch TWICE because the first two attempts reached for `display:grid` where plain Flexbox was sufficient, and previously‑fixed sub‑16px font‑size violations were reintroduced on the same page after already being audited and corrected once — both are the same root failure: treating "matches the guide visually" as done, without checking it against standing site‑build constraints as part of the same pass)
> **(a) Default to Flexbox. CSS Grid is NOT the default tool for laying out a section pulled from a layout guide — reach for it only when the layout genuinely requires true two‑dimensional placement (independent alignment across both rows AND columns at once) that Flexbox cannot express.** A row of items, a strip that must stay in one line, a two‑column split, a full‑width element stacked above a two‑column row below it — all of these are Flexbox (`display:flex`, `flex-direction`, `flex-grow`/`flex-shrink`/`flex-basis`, `gap`), never Grid. **Before writing `display:grid` anywhere, justify in one sentence why Flexbox cannot do it — if that justification doesn't hold, it's gratuitous and must be built in Flexbox instead.** A structural mismatch against the guide (e.g. one element that should be full‑width and stand ABOVE a two‑column row, not INSIDE one column of it) is fixed by moving the element in the DOM (`move_element`) and adjusting the flex containers around it — not by reaching for Grid's explicit placement (`grid-column-start`/`-end`, `grid-row-start`/`-end`) or a `display:contents` trick to fake the arrangement inside a grid that shouldn't exist in the first place.
> - **⚠️ Two further concrete reasons this matters, beyond "it isn't needed" (user, 2026‑11‑03, restated forcefully after finding gratuitous `display:grid` on MULTIPLE already‑shipped pages — MPPM Application Requirements' `need-inner`/`row`/`panel` and MPPM Academics' `facts-row`, none of which needed it): (1) Grid makes an element genuinely harder to edit later in the Designer — adding, removing, or reordering pieces inside a grid container is friction Flexbox doesn't have. (2) The Designer's Navigator view visually misrepresents a grid's actual spacing — it renders phantom extra rows/columns and gap lines that make something look like it has more margin/breathing room than it actually does, misleading anyone reading the Navigator about the real layout.** Both are independent of correctness — a gratuitous grid can compile and render pixel‑identical to the Flexbox equivalent and still be the wrong choice for exactly these reasons. **"It already works and looks right" is not a defense for leaving a gratuitous grid in place** — convert it when found, the same way any other HARD RULE violation gets fixed on discovery, not just when first built.
> - **⚠️ If a layout guide/spec document itself literally says "grid" (e.g. "2‑col grid," "built in a grid layout") — that is describing the VISUAL ARRANGEMENT, not a technical instruction to use CSS `display:grid` (user, 2026‑11‑03, standing rule going forward).** Reproduce the exact same look and responsive behavior the grid description implies, using plain Flexbox per (a) above, unless the arrangement genuinely needs true 2D placement. Never take a spec's use of the word "grid" as license to skip the justify‑Flexbox‑first step.
> **(b) Auditing a layout guide's palette, font‑family, and font‑size compliance is part of BUILDING the section, not a separate pass that happens afterward.** As each piece of text/color is placed, check it against the site's established palette tokens (§9) and font stack, AND check its font‑size against the site's **16px minimum body‑text floor — anything under 16px requires the user's explicit, individual authorization before it ships; never assume a "special case" exists without confirming it.** Do this check WHILE building each element, not as a follow‑up sweep after the section is reported done — a follow‑up sweep is exactly how the same sub‑16px violations get fixed once and then silently reintroduced later on the same page.
> - **The common root cause of both (a) and (b): mistaking "the section visually resembles the guide" for "the section is done."** A guide shows arrangement and content, not implementation technique or the site's own standing technical constraints (Grid‑avoidance, the font floor, the palette) — those constraints apply on top of the guide, every time, as an inseparable part of the same build pass, never as a second pass to circle back for later.
> - This is a PERMANENT correction across sessions, same standing as HARD RULES #1–#11 — keep this
>   banner intact and pass it on.

> ## 🚫 #13 HARD RULE — NEVER BATCH A `move_element` WITH A `remove_element` ON ITS OLD PARENT IN THE SAME CALL. VERIFY EVERY MOVE SUCCEEDED, THEN VERIFY THE PARENT IS EMPTY, IN SEPARATE CALLS, BEFORE EVER REMOVING IT (2026‑09‑18 — deleted an entire I‑Corps‑Program page's worth of content this way; fully recovered, but only because a lucky pre‑existing HTML backup happened to exist)
> **What happened:** nine `move_element` calls (promoting nested content sections to be direct top‑level siblings, instead of trapped inside a wrapper `<section>`) were batched into ONE `data_element_tool` call together with a `remove_element` on that wrapper. All nine moves FAILED — Webflow rejects anchoring a move `before`/`after` a **Component Instance** sibling (the page's Bottom‑Nav component), and the error said so — but the `remove_element` in the same batch still ran anyway and deleted the wrapper **along with all nine still‑present children**, wiping the entire page's mid‑page content in one call.
> - **The wrong assumption: that actions in one tool call are all‑or‑nothing, or that a later action's execution implies the earlier ones succeeded.** Neither is true. Every action in an `actions` array executes and reports **independently** — a failed move does not block a subsequent unconditional delete in the same batch from running.
> - **THE RULE, always, no exceptions: a `move_element` (or any action meant to empty a container) and the `remove_element` that deletes that container go in SEPARATE tool calls, never the same one.** After the move(s): (1) check every individual move's own returned status — do not eyeball just the last one or assume success from silence; (2) separately re‑`query_elements` the parent (by its `element_id`, `children_depth:1`) and confirm it genuinely has **zero children** — an empty/absent `children` key in the result, not an assumption; only THEN call `remove_element` on it, as its own subsequent call.
> - **The specific technical trap that caused the failed moves:** `move_element`'s `anchor_element_id` cannot be a Component Instance (a `UMD Bar`/`Main Nav`/`Bottom Nav`/`Footer`/`Learn More` component, or any other reusable Component) — anchor `before`/`after` a plain Block/Section sibling instead (e.g. the hero, or the wrapper itself if it isn't a component).
> - **How this was fully recovered, since it was caught before publishing:** a complete copy of the page's live HTML had incidentally already been saved to disk moments earlier for an unrelated class-isolation audit — pure luck, not foresight. The exact original markup for all nine sections was sliced out of that saved file (by byte offset, via a small HTML‑tree parser, not retyped by hand) and reinserted with `data_whtml_builder`, then verified with a full text‑line diff against the saved original (0 lines missing) before trusting it. Three photos lost their `src` during that reimport (`whtml_builder` couldn't auto‑match the external‑looking URLs to managed assets and silently dropped them instead of keeping the raw URL) — caught by grepping the republished page for those filenames, fixed by finding the real asset IDs via `data_assets_tool.list_assets` (matched by filename) and reapplying them with `set_image_asset`.
> - **The durable, generalizable lesson: before ANY structural change that moves or restructures a page's existing element tree, make sure a fresh full HTML copy of that page's current live state is saved to disk FIRST**, specifically so a mistake mid‑operation has a faithful recovery source — this should be a deliberate first step of any such task from now on, not a lucky accident of an unrelated audit. Combined with HARD RULE #3's "verify, don't assume" discipline, applied to the RESULT of every individual write action, not just the final one in a batch.
> - This is a PERMANENT correction across sessions, same standing as HARD RULES #1–#12 — keep this
>   banner intact and pass it on.

> ## 🚫 #14 HARD RULE — WHEN A LINK NEEDS TO JUMP TO A SECTION, PUT THE ID ON THE REAL HEADING. NEVER BUILD A FAKE, INVISIBLE PLACEHOLDER ELEMENT JUST TO HOLD THE ID (2026‑09‑22 — found on I‑Corps‑Resources: 3 "jump to this section" links each pointed at an empty, invisible element sitting in front of the real heading, instead of the heading itself. This is the exact same mistake already written down once before, on Ventures‑Incubator (HARD RULE #9) — that fix was never checked against the rest of the site, so the same mistake sat here, undetected, the whole time.)
> **THE RULE:** when you need a link that jumps down to a section of the page, put the ID directly on the real element you're jumping to (usually its heading) — every element in the Designer has its own ID field for this ("For in‑page linking"), so this always works on a real element. Never insert an extra, empty, invisible element next to the heading just to hold the ID. If you find one of these already built on a page, that's the bug — delete the empty element and move its ID onto the real heading instead.
> - **Why this keeps happening:** the tool used to build this site has a line of its own documentation claiming that an ID can only be set this way on certain "technical" placeholder elements, not on ordinary ones. That's wrong — it was already proven wrong once, on Ventures‑Incubator — but each new session reads that same misleading line and falls for it again unless it actually tries setting the ID on the real element first.
> - **Also: a link like this needs to land BELOW the red bar at the top of the page, not underneath it.** This site already has a built‑in way to make a jump‑link do that correctly (it's used on the "Find Your Path" link on the homepage) — turn it on for any new jump‑link by adding the attribute `data-smooth-scroll` to that link, rather than leaving it to the browser's plain default jump, which will land the heading hidden behind the red bar.
> - **Also: don't wave away something you don't understand as "just how the editor displays things."** If you find something odd on a page — an empty element, a leftover box, anything you can't explain — check whether it matches a mistake already written down in this file before deciding it's harmless. Getting this wrong here is what let this exact bug sit unfixed even after it was already caught once.
> - This is a PERMANENT correction across sessions, same standing as HARD RULES #1–#13 — keep this
>   banner intact and pass it on.

> ## 🚫 #15 HARD RULE — WHEN TOLD "MAKE X MATCH Y," NEVER TOUCH Y. Y IS THE MODEL; IT IS RIGHT BY DEFINITION OF THE TASK; ONLY X GETS EDITED (2026‑09‑22 — user, extremely forceful, after a News‑page fix that required a site‑wide `publish_site` call, which also re‑published Home and updated its timestamp)
> **THE RULE, user's own words: "when I tell you make something match something else, never touch the model in any way."** If the task is "make I‑Corps‑News match I‑Corps‑Home," Home is the reference/model and is asserted correct by the terms of the task — every action must be scoped to News's own elements only. Never call any tool against the model page's own elements, never rename/re‑style anything the model shares if it can be avoided, and treat this as an absolute constraint, not a preference.
> - **The specific trap that triggered this:** `publish_site` (the only publish tool available here) is **site‑wide by design** — it republishes every page, not just the one being worked on. So even when every individual edit is correctly scoped to X's own elements (verified true here — a full HTML diff of the model page showed zero meaningful change), calling publish still updates the model page's `Last Published` timestamp and can cause Webflow's own asset pipeline to silently regenerate incidental attributes on THAT page too (e.g. an auto‑computed image `sizes` hint) — a side‑effect of the tool, not of anything actually edited. **This is unavoidable with the current tooling** (there is no verified per‑page publish available to this account — `data_pages_tool`'s `publish_branch` is branch‑scoped, not a plain single‑page publish, and hasn't been tested here) — so name this limitation explicitly to the user BEFORE publishing whenever a task is scoped to "make X match Y," rather than letting them discover the model page's timestamp changed and reasonably suspect the model itself was altered.
> - **Separately, and just as important: a "both are now broken" report does not automatically mean the model was broken by the matching work.** On this exact incident, once the model's HTML was diffed byte‑for‑byte against a pre‑task snapshot, the only change was the harmless auto‑attribute above — every actual symptom the user saw (news cards collapsing to ~2px tall when the row stacks to a column at the `tiny` breakpoint) was traced to a **pre‑existing shared‑CSS defect** (`flex-basis:0` on `.program-page-icorps-home-news-card` never being reset for the column‑direction context) that was **already identical on both pages before this task began** — it surfaced on the model page only because the user happened to check phone width on it for the first time while comparing against the fix. **Never let this observation excuse skipping HARD RULE #2's full‑width‑range verification going forward** — the fact that this bug was already sitting on the model page, undetected, until a completely unrelated task caused someone to look, is itself the lesson: check every breakpoint on a shared class BEFORE calling anything "the correct reference," not only when a comparison forces the issue.
> - **What actually happened, procedurally, so this doesn't recur:** told to make News match Home; rebuilt News's cards to Home's exact element structure (verified via diff — correct); a routine site‑wide publish nonetheless touched the model page's timestamp; the user, checking mobile, found both pages broken and (reasonably, given the timing) concluded the model had been altered; on being told to undo immediately, the News rebuild was reverted **first, without argument, per the explicit instruction** — only afterward was the actual shared‑CSS root cause diagnosed and fixed (on the shared class, so it corrected both pages at once). **Comply with an "undo now" instruction immediately when given one, even while still gathering evidence about root cause — the two are not in tension; revert first, explain and fix the underlying bug after.**
> - This is a PERMANENT correction across sessions, same standing as HARD RULES #1–#14 — keep this
>   banner intact and pass it on.

> ## 🚫 #16 HARD RULE — WRITE ACCESS IS CONFINED TO THIS SITE ONLY, PERMANENTLY, NO EXCEPTIONS (2026‑09‑23 — user, extremely forceful, after this connection was expanded to also read two other Webflow sites in the same workspace for an upcoming CMS‑migration project)
> **This connection now has read (and possibly write) access to other sites in the same Webflow workspace** (e.g. UMD Startup Showcase, `6a712c9b6aeb63d8c2ae58b2`) — granted so their CMS structure/content can be read for an eventual migration into this site. **That expanded access is for READING ONLY. No `create_style`, `update_style`, `remove_style`, `set_style`, `create_collection`, `create_collection_items`, `update_collection_items`, `delete_collection_items`, `publish_site`, or any other write/mutating call may EVER target any `siteId` other than this project's own (`6a316b1a0f02a4cda75a50e7`) — not as a test, not "just to check," not for any reason, permanently, across every future session.**
> - **User's own words:** *"YOU (THIS SESSION) WILL NEVER 'WRITE' ON ANY OTHER SITE, ANYWHERE EVER... THE POINT IS MOOT BECAUSE YOU WILL NEVER NEED WRITE ACCESS ANYWHERE BUT THIS SITE ANYWAY."*
> - **Why this is absolute, not a judgment call:** the whole point of the CMS‑migration project (§3 CONVENTIONS #4) is to READ another site's structure/data and rebuild it natively HERE — the source site is never the target of any write, by the task's own definition. There is no legitimate scenario where a write to another site is ever needed.
> - **Before calling ANY write action in `data_style_tool`, `data_element_tool`, `data_cms_tool`, `data_pages_tool`, `data_sites_tool`, or any other mutating MCP tool: confirm the `siteId`/`site_id` parameter is `6a316b1a0f02a4cda75a50e7` before sending the call, every single time, no exceptions.** Read‑only calls (`list_sites`, `get_site`, `get_collection_list`, `get_collection_details`, `list_collection_items`, `query_elements`, `get_all_elements`, `get_styles`, `query_styles`) against another workspace site are fine and expected — this rule is about writes only.
> - **⭐ PINNED (2026‑09‑23, user‑confirmed, must survive any future compaction): the CMS‑migration SOURCE site for the "UMD I‑Corps" subsite within this project is `64401cac3a3988f9b7f84022`** — displayName "UMD I‑Corps", shortName `umd-i-corps`, **live**, custom domains **icorps.umd.edu** / www.icorps.umd.edu, last published 2026‑08‑26. This is the site whose CMS (news items, etc.) will eventually be read and rebuilt natively into this project's I‑Corps pages, per §3 CONVENTIONS #4's CMS migration plan.
>   - **Explicitly NOT the source, never to be confused with it:** `5dc5b8613bccd9e7228b5dd5` — same displayName "UMD I‑Corps" but shortName `umd-corps`, **stale/defunct**, no custom domain, last published 2023‑04‑21. This one is accessible (read‑only, same as the real one) but must never be treated as, referenced as, or read from as if it were the migration source.
>   - Also currently accessible in this same workspace, for context: `6a712c9b6aeb63d8c2ae58b2` (UMD Startup Showcase, the correct one, startupshowcase.umd.edu — a possible future migration source, not yet scoped) and `63cfff029dfb530bf53dc0f7` (Maryland Technology Enterprise Institute (Mtech), mtech.umd.edu/mtechpartnerships.umd.edu — **user‑confirmed 2026‑09‑23: keep this one connected, do NOT disconnect/drop it. It will matter for a later task (not yet specified). It is NOT irrelevant like the stale UMD I‑Corps duplicate above — it's simply out of scope for right now. Leave it alone; don't investigate or act on it until the user raises it.**).
> - **⭐ AMENDED (2026‑09‑25, user‑authorized, must survive any future compaction): write access is now ALSO granted to the "Idea Factory" spin‑off site, `6ab68d5e2db5d054067d314b`** (displayName "Idea Factory", shortName `idea-factory-site`) — **this is the ONE additional exception to this rule's "no exceptions" line; nothing else about this rule changes.** Context: this site had to be duplicated out of the master (this project's own site, `6a316b1a0f02a4cda75a50e7`) on 2026‑09‑25 to meet an external hosting/domain‑connection deadline, and the user has explicitly decided to build the remaining Idea Factory content **directly inside that spun‑off site going forward**, rather than finishing it here and porting it over later. **Every other site in the workspace remains write‑forbidden exactly as this rule states — this exception is scoped to this one site ID only, and does not reopen the rule generally.** Full current site‑landscape reference (every spin‑off completed to date, which are read‑only vs. this one write exception) is in §2. Current priority/status is in §0 STATUS.
> - **⭐ ONE‑TIME EXCEPTION (2026‑09‑26, user‑authorized, explicit, narrowly scoped — must survive any future compaction):** the user granted one‑time permission to write ONLY the shared brand‑color palette (10 named Webflow color variables — Maryland Red, Maryland Gold, Black, White, Text Body, Text Muted, Text Subtle, Border, Border Strong, Surface Muted; exact hex values in §9) into 5 named spin‑off sites' variable collections: **UMD I‑Corps** (`6ab6a3b0a622500df2d51d3f`), **Maryland Industrial Partnerships (MIPS)** (`6aa3a8e3bee6d38a120264a1`), **ASPIRE Program** (`6aa3a09a3ce07e483fc435d2`), **Mtech Ventures** (`6aa3abe32bdfac7470fa7ea6`), **Chesapeake Bay Seed Capital Fund (CBSCF)** (`6ab6a9f5fb68d4cb08726d8e`). **User's own words: "I hereby give you one‑time permission."** Rationale: this palette should have been added before these sites were spun off but wasn't; the user judged it better to add it now in one pass than piecemeal later. **UMD Startup Showcase and Mtech were explicitly EXCLUDED by the user ("those two are not part of the same system") — never write to them under this exception.** This is a single, narrowly‑scoped, one‑time action for these 10 color variables ONLY — it does NOT reopen general write access to these 5 sites for anything else (styles, elements, CMS, pages, publish, etc.), and does not extend to any site not named here. Every other part of this rule stands exactly as written.
> - **⭐ NAV ALIGNMENT CRISIS EXCEPTION (2026‑10‑01, user‑authorized per‑site, explicit, narrowly scoped — must survive any future compaction):** the user has, on each occasion, explicitly named a specific spin‑off site and directed *"Apply the Nav Alignment Crisis fixes (CLAUDE‑HISTORY.md §276) to [site]. Go."* — authorizing exactly the write operations that playbook requires (header‑clearance `margin-top`/`scroll-margin-top` style updates, the small page‑scoped same‑page‑anchor‑click JS fix where needed, and `publish_site`) on that one named site. Done so far under this per‑site authorization: **Mtech Ventures** (`6aa3abe32bdfac7470fa7ea6`) and **Chesapeake Bay Seed Capital Fund / CBSCF** (`6ab6a9f5fb68d4cb08726d8e`), both 2026‑10‑01. **UMD I‑Corps** (`6ab6a3b0a622500df2d51d3f`) authorized the same way, same date, work in progress. **This is scoped to Nav Alignment Crisis playbook work ONLY, on whichever site the user explicitly names for it, each time** — it does NOT reopen general write access on these sites for anything else (content, CMS, unrelated styles, etc.), exactly like the one‑time color‑palette exception above. Before doing this playbook's work on any FURTHER site, the user must explicitly name that site for it, the same way, each time — never infer it's wanted on a site nobody has named yet.
> - **⭐ UMD I‑CORPS "MARYLAND INNOVATION EXTENSION" PAGE — STANDING WRITE EXCEPTION (2026‑10‑13, user‑confirmed after a prior‑session gap was found, must survive any future compaction):** write access to **UMD I‑Corps** (`6ab6a3b0a622500df2d51d3f`) is ALSO granted for ongoing work on its **"Maryland Innovation Extension" page** (pageId `6ac5a7868588599db936e551`, slug `/maryland-innovation-extension`) specifically — the page a prior session built end‑to‑end per CLAUDE‑HISTORY.md §277, with real build/fix work (new page‑scoped classes, element attributes, font corrections) already done there under user authorization that was never logged here as a named exception (the exact gap this entry closes, found when a NEW task — the Partners logo grid's responsive column count — came up against this rule and had to ask). **This exception covers continuing/finishing/refining THAT page** (layout, styles, elements, content, publish) — it does **not** reopen general write access to the rest of the UMD I‑Corps site, and does **not** by itself cover any OTHER page there beyond what the Nav Alignment Crisis exception above already covers. A genuinely new task on a DIFFERENT UMD I‑Corps page still needs its own explicit authorization, the same way every other exception on this list does.
> - **⭐ UMD I‑CORPS "DAN KUNITZ" TEAM PAGE — STANDING WRITE EXCEPTION (2026‑10‑13, user‑authorized via explicit confirmation):** write access to **UMD I‑Corps** (`6ab6a3b0a622500df2d51d3f`) is ALSO granted for ongoing work on its **"Dan Kunitz" team‑member page** (pageId `6ac40242e9d70f6e5fb6fadb`, slug `/team-dan-kunitz` — confirmed a genuinely STATIC page, not a CMS collection template; each team member appears to be its own individual page, not a shared template, so this exception does not, by itself, extend to any other team member's page). **This exception covers continuing/finishing/refining THIS page** (layout, styles, elements, content, publish) — it does **not** reopen general write access to the rest of the UMD I‑Corps site. A genuinely new task on a DIFFERENT UMD I‑Corps page (including a different team member's own page) still needs its own explicit authorization, the same way every other exception on this list does.
> - **⭐ UMD I‑CORPS "MAIN NAV" COMPONENT — STANDING WRITE EXCEPTION (2026‑10‑13, user‑authorized, a genuinely new CATEGORY of exception — component‑scoped, not page‑scoped):** write access to **UMD I‑Corps** (`6ab6a3b0a622500df2d51d3f`) is ALSO granted for ongoing work on its **"Main Nav — UMD I‑Corps" component** (componentId `e544268c-669b-f094-c3be-ce906ef4684c`, 11 instances across the site — confirmed a genuinely independent per‑site copy, NOT shared with any other spinoff's own Main Nav component, so editing it cannot affect any other site). **This exception covers continuing/finishing/refining THIS ONE COMPONENT** (its menu items, styles, elements, links, publish) — it does **not** reopen general write access to the rest of the UMD I‑Corps site, and does **not** extend to any OTHER component (Bottom Nav, Footer, etc.) or any page body content. A genuinely new task touching a different component or page still needs its own explicit authorization, the same way every other exception on this list does.
> - **⭐ UMD I‑CORPS "TEAM" PAGE — STANDING WRITE EXCEPTION (2026‑10‑14, user‑authorized by directly naming the page for new work — the C‑Rail hero addition, CLAUDE‑HISTORY.md §292):** write access to **UMD I‑Corps** (`6ab6a3b0a622500df2d51d3f`) is ALSO granted for ongoing work on its **"Team" page** (pageId `6ab6a3b0a622500df2d51da1`, slug `/umd-i-corps-team` — the general team‑listing page, distinct from the "Dan Kunitz" individual team‑member page above). **This exception covers continuing/finishing/refining THIS page** (layout, styles, elements, content, publish) — it does **not** reopen general write access to the rest of the UMD I‑Corps site. A genuinely new task on a DIFFERENT UMD I‑Corps page still needs its own explicit authorization, the same way every other exception on this list does.
> - **⭐ UMD I‑CORPS "NATIONAL / MENTORS / SCHEDULE / IMPACT / PROGRAM / NEWS / RESOURCES" PAGES — STANDING WRITE EXCEPTION (2026‑10‑14, user‑authorized by directly naming all seven pages for new work — the C‑Rail hero addition, CLAUDE‑HISTORY.md §293):** write access to **UMD I‑Corps** (`6ab6a3b0a622500df2d51d3f`) is ALSO granted for ongoing work on these seven pages: **National** (`6ab6a3b0a622500df2d51da0`, `/umd-i-corps-national`), **Mentors** (`6ab6a3b0a622500df2d51d9f`, `/umd-i-corps-mentors`), **Schedule** (`6ab6a3b0a622500df2d51d9e`, `/umd-i-corps-schedule`), **Impact** (`6ab6a3b0a622500df2d51d9d`, `/umd-i-corps-impact`), **Program** (`6ab6a3b0a622500df2d51d9a`, `/umd-i-corps-program`), **News** (`6ab6a3b0a622500df2d51d9b`, `/umd-i-corps-news`), **Resources** (`6ab6a3b0a622500df2d51d9c`, `/umd-i-corps-resources`). **This exception covers continuing/finishing/refining THESE SEVEN pages** (layout, styles, elements, content, publish) — it does **not** reopen general write access to the rest of the UMD I‑Corps site (the Home page and any CMS-templated pages remain outside this list). A genuinely new task on a DIFFERENT UMD I‑Corps page still needs its own explicit authorization, the same way every other exception on this list does.
> - **⭐ CBSCF "HOME" PAGE TEAM SECTION — STANDING WRITE EXCEPTION (2026‑10‑14, user‑authorized by directly naming the site/page/section for new work):** write access to **CBSCF** (`6ab6a9f5fb68d4cb08726d8e`) is ALSO granted for ongoing work on its **Home page's "Who runs the fund" team‑card section** (pageId `6ab6a9f5fb68d4cb08726db1`, root `/`, section id `c75fe440-ce5c-3af3-3622-070635122883`, class `program-page-cbscf-team-sec`). Built a two‑column layout (photo column + info column) inside the Ari Engelberg card, then replicated the identical structure into the Scott Christensen card using the SAME shared classes (`cbscf-team-ari-cols`/`-photocol`/`-infocol`/`-photo`, deliberately NOT forked per‑card — user's explicit call: "equivalent items" meant to always share one "look," formatting changes to one should propagate to the other). Both cards' photo slots are empty placeholders awaiting real headshots. **This exception covers continuing/finishing/refining THIS section** (the team cards' layout, styles, elements, content, publish) — it does **not** reopen general write access to the rest of CBSCF beyond the already‑completed Nav Alignment Crisis exception. A genuinely new task on a DIFFERENT CBSCF page/section still needs its own explicit authorization.
> - **⭐ CBSCF "APPLY" PAGE — STANDING WRITE EXCEPTION (2026‑10‑14, user‑authorized by directly naming the page for new work — the C‑Rail hero addition):** write access to **CBSCF** (`6ab6a9f5fb68d4cb08726d8e`) is ALSO granted for ongoing work on its **"Apply" page** (pageId `6ab6a9f5fb68d4cb08726dd3`, slug `/cbscf-apply`). Added the standard C‑Rail (§ OPERATING PROTOCOL convention #7) to its hero section: forked `cbscf-apply-hero-wrap` (merged `if-hero-left` base + the page's own combo, padding‑right flat‑bumped +16px at every breakpoint: 88/65.55/54.35/44px) and `cbscf-apply-hero-crail` (height tracking the wrap's own per‑breakpoint bottom padding: 72/49.55/38.35/28px), repointed the hero‑left element to the new wrap class alone, built the bar as the hero section's first child. **This exception covers continuing/finishing/refining THIS page** (layout, styles, elements, content, publish) — it does **not** reopen general write access to the rest of CBSCF. A genuinely new task on a DIFFERENT CBSCF page still needs its own explicit authorization.
> - **⭐ MPPM SPINOFF SITE — FULL WRITE ACCESS AUTHORIZED (2026‑11‑16, user‑authorized, explicit, same scope as the Idea Factory exception — NOT a narrow page/component exception like most entries above):** write access is ALSO granted, generally, to the **MPPM spinoff site** — `6afb5f248e7d4b4975da8c4e`, displayName "Master of Professional Studies in Product Management", shortName `mppm-if` (the independent site first confirmed connected this same day, §2). User's own words: *"YES you are AUTHORIZED to work directly on the MPPM spinoff now."* **This is a full‑site grant, not scoped to one page/section** — mirrors the Idea Factory exception's breadth, not the narrower per‑page exceptions listed above for UMD I‑Corps/CBSCF. **Critical companion instruction, see HARD RULE #29 for the full rule:** from this date forward, an unqualified "MPPM" in conversation means THIS site, never the master's own `mppm-*`‑prefixed pages (which remain on the master, `6a316b1a0f02a4cda75a50e7`, as the now‑superseded build‑in‑place artifact) — do not apply this write exception to the master's `mppm-*` pages under the assumption they're "the same MPPM," and do not act on the master's `mppm-*` pages at all when the user says "MPPM" unqualified.
> - **⭐ MIPS "HOME" + "APPLY" PAGES — STANDING WRITE EXCEPTION (2026‑12‑07, user‑authorized by directly
>   naming the site and both pages for new work):** write access to **Maryland Industrial Partnerships
>   (MIPS)** (`6aa3a8e3bee6d38a120264a1`) is ALSO granted for ongoing work on its **Home page** (pageId
>   `6aa3a8e3bee6d38a1202647d`, slug `/`) and **Apply page** (pageId `6aa3a8e3bee6d38a1202647e`, slug
>   `/mips-apply`) — the user directly instructed "GO TO THE MIPS SITE HOME PAGE AND APPLY PAGES," then
>   pointed at specific elements on each: the Apply page's "SCHEDULE" section (`program-page-mips-apply-
>   sched-sec`), which already carried a native `id="schedule"` — confirmed live, no write needed there,
>   only a `scroll-margin-top` added at all 4 breakpoints (203/153/178/175px) so a cross-page landing
>   clears MIPS's sticky header; and the Home page's hero "Next proposal deadline" infoline
>   (`program-page-mips-hero-infoline`), converted from a plain `Block` to a native `LinkBlock` pointing
>   at `/mips-apply#schedule`, same class reused so REST-state styling is byte-identical. **⚠️ Hover
>   mechanism CORRECTED same day:** a first pass grew the WHOLE content block pinned-left, but the user
>   found it ran into the box's own right edge at certain widths — replaced with a native
>   `:hover{background-color:#333333}` (strengthened from an initial `#262626`) plus growing only the
>   small gold dot marker (`program-page-mips-hero-dot-gold`, scale 1.4, `transform-origin:center`,
>   center-pinned so it can never overflow regardless of width) via a page-scoped parent-hover-child
>   embed rule, matching the timing of the two buttons above it (`if-grow-box:hover .if-grow-inner`),
>   implemented as a page-scoped `HtmlEmbed` per HARD RULE #0/#17 (never added to the shared
>   `idea-factory.css`). **⚠️ Per the user's explicit,
>   standing instruction for this round of MIPS work: every publish on these two pages must go to the
>   webflow.io STAGING subdomain ONLY — `publishToWebflowSubdomain:true`, `customDomains` always
>   omitted/empty — never the production custom domains (`mips.umd.edu`/`www.mips.umd.edu`), until the
>   user explicitly lifts this**, mirroring HARD RULE #30's UMD I‑Corps mechanism exactly. **This
>   exception covers continuing/finishing/refining THESE TWO pages** (layout, styles, elements, content,
>   publish-to-staging) — it does **not** reopen general write access to the rest of MIPS. A genuinely
>   new task on a DIFFERENT MIPS page still needs its own explicit authorization, the same way every
>   other exception on this list does.
> - This is a PERMANENT correction across sessions, same standing as HARD RULES #1–#15 — keep this
>   banner intact and pass it on.

> ## 🚫 #17 HARD RULE — ALL NEW CODE/STYLES ARE SEGREGATED PER SUB‑SITE, GOING FORWARD, EVEN IF THAT MEANS DUPLICATING THEM (2026‑09‑24 — user, explicit standing instruction, worried about cross‑site cascade once the sub‑sites are split apart into independent Duplicate‑Site copies)
> **Any CSS/JS or Designer style you write from 2026‑09‑24 onward must be scoped to the ONE sub‑site it
> serves, never added to anything shared across sub‑sites — no exceptions, regardless of where it's
> housed (a class in the Webflow Designer, or code in this repo's shared `idea-factory.css`/`.js`).**
> - **If the same behavior is needed on two or more sub‑sites, DUPLICATE the style/script once per
>   sub‑site rather than writing it once and sharing it.** A little repeated code is the entire point —
>   it's the price of making each sub‑site's failure mode local instead of sitewide.
> - **Why:** these sub‑sites will eventually be split apart (each duplicated into its own independent
>   Webflow site). Shared code is exactly what lets an edit made by one group, for one sub‑site, silently
>   cascade and break every other sub‑site in the array — the opposite of what independent sites need.
> - **Name every new sub‑site‑scoped class or script starting with that sub‑site's own name**, so its
>   scope is obvious on sight (e.g. `icorps-team-…`, `cbscf-…`, `aspire-…`, `mips-…`, `ventures-…`) — this
>   is the SAME naming instinct already standing in §3 CONVENTIONS #3 for per‑program‑page Designer
>   classes; this rule extends it to cover JS/behavior code too, not just Designer classes.
> - **Scope of this rule: GOING FORWARD, not retroactive.** This does not, by itself, mandate ripping
>   the existing shared `idea-factory.css`/`.js` (§4–§7's "Model B" architecture) apart — that
>   infrastructure stays as-is unless/until the user explicitly asks for a retroactive migration. New
>   work simply never adds to it, or to any other shared surface, again.
> - **Where a genuinely new "sub‑site behavior" needs code that Webflow can't do natively (the same
>   category HARD RULE #1 already carves out for the shared file):** add it as a page‑ or
>   component‑scoped HTML Embed living only on that sub‑site's own page(s)/component(s) — never appended
>   to the shared file, even as an isolated `try/catch` module.
> - This is a PERMANENT correction across sessions, same standing as HARD RULES #1–#16 — keep this
>   banner intact and pass it on.

> ## 🚫 #18 HARD RULE — THE SHARED `idea-factory.css`/`.js` REFERENCE IS PERMANENT ON SPUN‑OFF SITES. NEVER RENAME/REMOVE A SELECTOR, CLASS, ATTRIBUTE, OR ID THE SHARED FILE MATCHES AGAINST — THAT WOULD REQUIRE "RE‑LINKING" ON PAGES WE CAN NEVER TOUCH AGAIN (2026‑09‑24 — user, direct, after a scroll‑jank fix to the shared file — confirmed the mechanism, then drew this permanent line)
> **Confirmed by the user directly (2026‑09‑24): every already‑spun‑off site (everything except CBSCF
> and UMD I‑Corps, as of this writing) still loads `idea-factory.css`/`.js` from this repo's SAME
> GitHub Pages URL — "that never changed and will never change."** A spun‑off site is NOT
> MCP‑connected (HARD RULE #16) and its Designer is permanently out of reach — so whatever selectors,
> class names, attribute names, and element IDs its ALREADY‑PLACED elements carry (frozen at the
> moment it was duplicated, or added since by hand in its own Designer) are exactly what the shared
> file must keep matching, forever, with no ability for us to go fix the other side.
> - **THE LINE, precisely — user's own words: "If you create new items or in the code remote code for
>   them or change the names of remote coding pieces applied to these pages in [a] way [that] requires
>   a 're‑linking' or re‑referencing on those pages themselves — that's would be a problem because
>   they're spun off."** Concretely:
>   - **NEVER rename or remove a class name / CSS selector / data‑attribute name / element ID that
>     existing shared code currently matches against** (e.g. `.if-navmenu`, `.if-backtotop`,
>     `.if-id-band`, `data-scroll-gap`, `data-smooth-scroll`, any `.if-…`/`program-page-…` selector a
>     `querySelector`/`querySelectorAll`/CSS rule keys off). A spun‑off page's own elements still carry
>     the OLD name — a rename silently breaks them with zero way for us to fix it after the fact; only
>     the user, by hand, in that site's own Designer, could — and per this same conversation, making
>     that a recurring manual chore is explicitly NOT acceptable ("I don't want to make that an ongoing
>     practice. That cannot happen on an ongoing practice.").
>   - **Adding brand‑NEW selectors/classes/JS is safe** — nothing on an already‑duplicated page
>     references a name that didn't exist yet, so new code sits inert until/unless someone deliberately
>     applies it on that site's own Designer. This is just HARD RULE #17's existing scope (new
>     page‑specific work stays page‑scoped) — it was never in question.
>   - **Changing the INTERNAL BEHAVIOR/logic of existing shared code is safe, as long as every selector/
>     class/attribute/ID it hooks into stays byte‑identical.** The 2026‑09‑24 scroll‑jank fix
>     (`ifResizeEngine`, consolidating 17 independent `resize` listeners into one coordinated dispatcher
>     — see CLAUDE‑HISTORY.md) is the validated reference example: it added one new internally‑used
>     object name and changed 17 call sites from `window.addEventListener('resize', fn, …)` to
>     `ifResizeEngine.add(fn)` — same `fn` reference every time — without touching a single
>     `querySelector`, class string, or attribute name anywhere. Confirmed safe under this rule.
> - **Before ANY edit to the shared `idea-factory.css`/`.js`, explicitly check: does this rename or
>   remove any selector/class/attribute/ID the CURRENT code already matches against?** If yes — stop;
>   that needs the user's explicit sign‑off first, since it cannot be cleanly reversed on the spun‑off
>   side by us. If the change is purely internal (new names, new logic, same existing hooks) — safe,
>   proceed per this file's normal verification discipline (HARD RULE #3).
> - This is a PERMANENT correction across sessions, same standing as HARD RULES #1–#17 — keep this
>   banner intact and pass it on.

> ## 🚫 #19 HARD RULE — NEVER ACT ON A REMEMBERED VALUE — RE-FETCH THE LIVE SOURCE FRESH, AT THE MOMENT OF USE, EVERY SINGLE TIME, EVEN IF IT WAS ALREADY FETCHED MINUTES EARLIER IN THIS SAME SESSION (2026‑09‑30, user extremely forceful: "YOU CANNOT DO ANY OF THIS 'FROM MEMORY'. I TOLD YOU TO CLEAR YOUR CACHE AND USE THE UPDATED INFO.")
> **"From memory" is banned for any action that replicates, matches, or compares against a live model/source — even memory from minutes earlier in the SAME session, even memory of a tool result this session itself already fetched.** On the footer-replication task (CLAUDE-HISTORY.md §275), a fresh query of the Idea Factory model's Footer had ALREADY returned the correct current values — `https://umd.edu/` on the wordmark and copyright links, `https://www.ideafactory.umd.edu/obff` on the hidden OBFF link — sitting right there in a tool result already in context. When it came time to build the equivalent elements on the spinoff site, those values were NOT re-read; a remembered assumption ("these were originally left unset, so leave them unset again") was used instead, shipping three live, wrong, user-facing errors on a site real users could see.
> - **THE RULE, absolute, no exceptions:** immediately before using ANY value from a live/model source to build, match, or verify something elsewhere — a href, a color, a piece of text, a setting, anything — issue a FRESH read of that exact value from that exact source, at that moment, even if the identical read was already done earlier in this same conversation. A value fetched five minutes ago is not "current info" the instant it's about to be reused for a NEW write somewhere else — re-fetch it at the point of use, not at the point it first happened to be seen.
> - **Not the same thing as HARD RULE #3's write-verification gate** (confirming a write landed) **or HARD RULE #5's session-start staleness check** (the injected CLAUDE.md snapshot / git branch state at the START of a session). This rule is about the SOURCE/model data itself, mid-task, at the moment of replication — the model can change at any time (the user edits it by hand, an earlier step of this same session changed it, anything), so the only trustworthy read is the one taken immediately before it's used, never a value carried in working memory from an earlier step.
> - **Practically:** when a task is "make site/thing B match site/thing A," re-fetch A's live, current state at the START of EACH new replication target's pass — never reuse a table, tree query, or snapshot taken for a previous target without re-confirming it's still accurate first. A whole checklist/table written down from one fresh fetch is a good tool for the CURRENT pass — it is not a substitute for re-fetching fresh on the NEXT one.
> - This is a PERMANENT correction across sessions, same standing as HARD RULES #1–#18 — keep this
>   banner intact and pass it on.

> ## 🚫 #20 HARD RULE — `transform` HAS NO EFFECT ON `display:inline` ELEMENTS. BEFORE ADDING ANY HOVER-TRANSFORM, CHECK `display` FIRST — AND VERIFY WITH A BEFORE/AFTER BOUNDING-BOX MEASUREMENT, NEVER JUST COMPUTED STYLE (2026‑09‑30, cost the user a long, furious debugging session over what turned out to be one missing property)
> **A `transform` (scale, rotate, translate, etc.) applied to a native, non-replaced `display:inline` element renders NOTHING — this is specified CSS behavior, not a bug.** Hit on the ASPIRE Program Contact section's email link (`program-page-aspire-contact-link`, a plain Webflow `Link`/`<a>` with no explicit `display` set — defaults to `inline`): added a `:hover{transform:scale(1.05)}` rule, confirmed via `query_styles` and a live compiled-CSS fetch that the rule was written and present — and reported it done. **It was not done.** The hover never visually rendered, at any scale, including a maxed-out test at `scale(1.2)`.
> - **Why every "verification" passed anyway:** `getComputedStyle(el).transform` faithfully echoes the cascaded stylesheet VALUE regardless of whether that property has any rendering effect for the element's box type, and `el.matches(':hover')` correctly reports the pseudo-class matching — neither of those checks proves the browser actually painted anything different. Both passed cleanly on every attempt while the page visually never changed.
> - **The only check that actually proves a transform renders: measure the element's own bounding box (or a raw pixel screenshot of just that element) before vs. after triggering the hover, in a real browser.** A broken (inline) transform leaves the box byte-identical; a working one grows by exactly the scale factor (confirmed here: 133.6×20px → 140.3×21px at `scale(1.05)`, 133.6×20 → 160.3×24 at `scale(1.2)` — both match the scale factor to the pixel, both via Playwright/headless Chromium against the actual live published page, never a `curl` fetch or the compiled-CSS text alone).
> - **Fix, always: add `display:inline-block` (or `block`) to the element's own class.** Nothing else needs to change — the scale value was never the problem.
> - **Why this hadn't surfaced before on this site:** every prior DoubleGrow/content-grow hover already lived on elements that were already block-level or inline-block (buttons, card divs) — a bare, unstyled Link/TextLink wrapping plain text is the one common case still `display:inline` by default, and that's exactly the shape of element this task hit.
> - **Standing rule, going forward: before shipping ANY new hover effect using `transform` on an element that isn't already a Section/Block/Button/inline-block, check its `display` value first (or add `display:inline-block` defensively) — and prove it with an actual before/after bounding-box or pixel measurement in a real browser session.** `getComputedStyle`, `query_styles`, and compiled-CSS text only prove a rule was written and matched; none of them prove it renders. Full diagnostic narrative in CLAUDE-HISTORY.md (2026‑09‑30 entry, "transform is a no-op on display:inline elements").
> - This is a PERMANENT correction across sessions, same standing as HARD RULES #1–#19 — keep this
>   banner intact and pass it on.

> ## 🚫 #21 HARD RULE — AN INTERACTIVE FEATURE IS NOT VERIFIED BY ONE ACTION FROM A FRESH STATE. TEST A REALISTIC SEQUENCE OF REAL ACTIONS, IN ONE CONTINUOUS SESSION, BEFORE EVER SAYING "DONE" (2026‑10‑01 — CBSCF's same‑page anchor‑click bug: every verification tested a single click from a freshly‑loaded page and passed cleanly; a real visitor clicking a SECOND link, then a THIRD, without reloading, hit it immediately — full incident + root cause in CLAUDE‑HISTORY.md §276 §I)
> **Testing ONE action, performed fresh (new page load / new browser context / reset state) every single time, is NOT the same as testing how a feature behaves in actual use.** On CBSCF, a same‑page nav‑anchor fix was verified by clicking one anchor link from a freshly‑loaded page, repeatedly, at every breakpoint — every test passed cleanly, and it was reported done. **The user immediately found it badly broken** and correctly rejected the first (wrong) explanation offered (a stale‑cache/browser hypothesis): *"No. Stop gaslighting. This happens when navigating from the same page with anchor tags."* The real bug (Webflow's own native click‑scroll animating toward a destination computed from the mobile menu's still‑open height, landing hundreds of px short once the menu finished closing) only showed up on the SECOND and later same‑page clicks in a row — a single fresh‑load click can never surface it, because the first click in any given test can look correct (or even be masked entirely by an incidental full‑reload) while every click after it lands wrong.
> - **THE RULE, generalized past this one bug: before calling ANY interactive/stateful feature "done" — anchor nav, dropdowns, tabs, modals, filters, multi‑step forms, anything with JS state that persists across actions — test a REALISTIC SEQUENCE of several real actions performed back‑to‑back in ONE continuous session (no reload/reset in between), including going "backward" through the sequence where that's a real use case (e.g. clicking a link ABOVE the one just visited).** A feature tested only as one isolated action from a freshly‑reset state, every time, is not verified — it's verified for a scenario real users are rarely actually in.
> - **Before reporting such a fix as done, explicitly ask: "have I tested this as a SEQUENCE, not just once from fresh?"** — the same discipline HARD RULE #3 already requires (full sweep, not a sample; re‑verify after every write), applied specifically to STATEFUL, multi‑step interactions, where "fresh every time" is itself the sampling bias that hides the bug.
> - This is a PERMANENT correction across sessions, same standing as HARD RULES #1–#20 — keep this
>   banner intact and pass it on.

> ## 🚫 #22 HARD RULE — USER‑SET, 2026‑10‑08: (1) NO CLAIM OF "DONE" OR "MATCHES" WITHOUT COMPARING THE ACTUAL CURRENT STATE AGAINST THE ACTUAL REFERENCE IMMEDIATELY BEFORE THE CLAIM. (2) EVIDENCE THAT SOMETHING IS STILL WRONG IS A FRESH CASE, RE‑DERIVED FROM SCRATCH — NOT A CONTINUATION OF WHATEVER WAS ALREADY CONCLUDED.
> This is a PERMANENT correction across sessions, same standing as HARD RULES #1–#21 — keep this
> banner intact and pass it on.

> ## 🚫 #23 HARD RULE — NEVER USE A "DOM"/CUSTOM‑CODE ELEMENT WHEN A NATIVE WEBFLOW ELEMENT CAN ACHIEVE THE SAME RESULT — NOT FOR BODY TEXT, NOT OUT OF HABIT, ONLY WHEN GENUINELY UNAVOIDABLE (2026‑10‑15 — user, extremely forceful, after finding this done not once but SYSTEMATICALLY across an entire page's worth of body paragraphs and list items)
> **What happened:** building the OBFF page's body content (Purpose paragraphs, list items mixing
> plain text with bold words and inline links, sub‑headings), `type:"DOM"` (with various `dom_tag`
> values — `p`, `li`, `ul`, `ol`, `span`) was used throughout, instead of genuine native
> `Paragraph`/`Heading`/List‑type elements — which already fully support the exact same mixed
> bold/link inline formatting, natively. This habit was carried over from the SAME page's tab‑bar
> buttons and accordion triggers, where DOM elements are genuinely unavoidable (no native tab/
> accordion widget exists) — but that justification does **not** extend to ordinary paragraphs and
> list items, which Webflow already builds natively every single day. The user caught this from a
> Designer screenshot showing the telltale symptom: a "Span settings" panel with **Tag: span**, a
> warning that *"a custom element adheres to the HTML specification[;] invalid tags and improper
> nesting of non‑container elements can lead to rendering problems,"* and the paragraph's own text
> only editable through an awkward sidebar **Text** input box — not by clicking directly into the
> sentence on the canvas and typing, the way every genuine native text element works.
> **The user's own words, verbatim:** *"NEVER DO THAT AGAIN unless it's ABSOLUTELY NECESSARY TO
> ACHIEVE THE RESULT. NEVER. ... THIS CREATES NIGHTMARES FOR ANYONE WORKING ON THE SITE. YOU'VE
> DONE THIS EVERYWHERE. YOU CANNOT CONTINUE THAT."*
> **Why this is a severe violation, not a style nitpick:** this is HARD RULE #1 itself, failed —
> "a person can see / edit / add / delete it in the Designer UI, WITHOUT special code" is the
> **entire point** of building in Webflow at all. A DOM/custom‑code element silently fails that
> test for completely ordinary body text, which never needed the trade‑off in the first place —
> turning plain paragraphs and list items into exactly the kind of cryptic, only‑editable‑through‑
> a‑side‑panel object HARD RULE #1 already forbids, and doing it **systematically, across an entire
> page**, not as one isolated element.
> **THE RULE, absolute, going forward:** before creating ANY element via `type:"DOM"` or
> `type:"BY_CUSTOM_TAG"`, first confirm there is genuinely **no** native element type (`Paragraph`,
> `Heading`, `TextBlock`, native `List`/list‑item elements, `TextLink`, `Button`, etc.) that can hold
> the same content/structure — including mixed inline formatting (bold spans, inline links), which
> native Paragraph/List elements already fully support via nested native text runs, exactly the same
> as a DOM span would, just natively editable. **DOM/custom‑tag elements are a last resort for the
> rare case where NO native element can do the job at all** (e.g. a custom `<button>` acting as a
> JS‑driven tab trigger, where no native tab/accordion widget exists) — never a default, never a
> convenience, and never justified merely because it's "the pattern already in use nearby for
> something else" on the same build. This is the SAME empirical‑test discipline HARD RULE #9
> already requires before reaching for any workaround — applied here specifically to the single most
> common case it will keep recurring in: ordinary paragraphs, list items, and headings with mixed
> inline formatting. **Default to genuine native Paragraph/List/Heading elements for ALL body text,
> every time, with no exception** — and treat finding even one DOM‑built paragraph/list item as a
> signal to check the WHOLE surrounding page for the same mistake, per HARD RULE #3's full‑sweep
> discipline, not just fix the one instance reported.
> This is a PERMANENT correction across sessions, same standing as HARD RULES #1–#22 — keep this
> banner intact and pass it on.

> ## 🚫 #24 HARD RULE — WEBFLOW SILENTLY PREFIXES EVERY CLASS FROM AN INSTALLED SHARED LIBRARY COMPONENT WITH `if-component-library--` — EVERY SELECTOR THAT MATCHES A LIBRARY-SOURCED CLASS BY NAME NEEDS A THIRD ALIAS FOR THIS, FOREVER, OR IT SILENTLY NO-OPS ON ANY SITE THAT INSTALLS THE LIBRARY (2026‑10‑22 — cost HOURS of back-and-forth, re-discovered piece by piece; this entry exists so that NEVER happens again)
> **The mechanism, confirmed empirically by fetching a live installed page's actual HTML:** when a
> component from the "IF Component Library" Shared Library (site `6ad7957c2cee4b6c725bf76e`) gets
> installed onto ANY other site (tested: the master "Claude-Accessed Migration Interface Site"),
> Webflow silently renames **every single class** on every element inside that component instance by
> prepending **`if-component-library--`** (derived from the library's own display name, lowercased,
> spaces→hyphens, plus `--`) to the class's existing name. `iflib-foot-accentbar` becomes
> `if-component-library--iflib-foot-accentbar` in the actual rendered/published HTML — a THIRD,
> LONGER class name, co-existing with (not replacing) the original. **This is Webflow's own
> install-time behavior, confirmed via `curl`+inspecting the live published HTML — not something we
> did, not fixable on the Designer side, and not a one-time quirk — it happens on every future
> install, of this or any other future shared library, onto any site, every time.**
> - **THE CONSEQUENCE:** any `document.querySelector`/`querySelectorAll` (JS) or plain CSS selector
>   (non-combo, matching by class name) in the shared `idea-factory.css`/`.js` — or in ANY
>   component-local HTML Embed living inside the Footer/UMD Bar component definitions themselves —
>   that matches only the un-prefixed `if-`/`iflib-` name will **silently fail to match** on an
>   installed instance, with **zero error, zero console warning** — the element just behaves as if
>   the JS/CSS never ran at all (no scroll animation, no hover, no visibility toggle, etc.), which is
>   exactly indistinguishable from "didn't install correctly" unless you think to check this.
> - **THE RULE, absolute, going forward, no exceptions:** every time ANY new code (shared-file
>   selector OR component-local embed) is written that matches one of the Footer/UMD Bar component's
>   own classes by name, it needs **three** variants side by side, always, never just the first two:
>   1. the bare historical `if-…` name (every other already-deployed spinoff site still uses this —
>      HARD RULE #18 forbids ever removing it),
>   2. the `iflib-…` renamed form (what the class is actually called on the Library source site
>      itself, and what you see/test directly there),
>   3. **`if-component-library--iflib-…`** — what it actually renders as on ANY site that has
>      INSTALLED the library (what you must test on, e.g. the master, to see the real installed
>      behavior — testing only on the Library source site itself will never catch this, since the
>      prefix only appears on an *installed copy*, never on the source).
> - **⚠️ THREE COMPLETELY DIFFERENT CODE LOCATIONS need this, with THREE COMPLETELY DIFFERENT FIX
>   WORKFLOWS — conflating them wastes hours:**
>   1. **The shared `idea-factory.css`/`.js` file** (this repo, served via GitHub Pages) — fixed the
>      normal way: edit → commit → push to **both** `claude/keen-johnson-f9w833` AND `main` (via the
>      usual temporary-worktree dance, §OPERATING PROTOCOL) → wait for GitHub Pages to rebuild →
>      reaches **every** site instantly, installed-library or not, no further action needed anywhere.
>   2. **Component-LOCAL HTML Embeds living INSIDE the Footer/UMD Bar component DEFINITION itself**
>      (confirmed example: the "CTA-2" embed driving the visible-by-default "Build with us." heading's
>      own separate word-reveal script — a **second, independent copy** of the same reveal logic,
>      dedicated to that one sibling heading, living as its own embed element, NOT part of
>      `idea-factory.css`/`.js` at all) — these can **only** be edited on the **Library SOURCE site**
>      (`6ad7957c2cee4b6c725bf76e`), where the real, editable component definition lives. The
>      INSTALLING site (e.g. the master) holds only a **read-only, installed copy** — there is no way
>      to edit this embed from the installing site's side at all. Fix workflow: edit the embed on the
>      Library source site → publish the Library site → click **"Share updates"** in its Libraries
>      panel → **every site that has installed the library must separately, manually accept that
>      update** before the fix actually reaches them (confirmed via Webflow's own docs: installs are
>      never live/dynamically synced — "editing the source never visibly changes an installed site
>      until someone deliberately accepts an update"). This is a genuinely extra, manual step beyond
>      the shared-file case — don't assume publishing the Library alone is sufficient.
>   - **⭐ THE SAME ADDITIVE-ONLY RULE APPLIES HERE TOO, EXPLICITLY, NOT JUST TO THE SHARED FILE:** when
>     editing a component-local embed to add the `if-component-library--iflib-…` alias, ADD it
>     alongside the embed's existing `iflib-…` (and `if-…`, where present) selectors — never replace
>     or remove them. The identical embed code must keep working correctly BOTH when viewed directly
>     on the Library source site itself (classes unprefixed there) AND on every site that installs it
>     (classes prefixed there) — the SAME embed, unmodified in every other way, has to satisfy both at
>     once, so the fix is always "add a third variant," never "swap the existing one for the longer
>     one." User's own words, confirmed 2026-10-22, worth repeating verbatim so this is never
>     ambiguous again: "the embed on the library site has to work both there (as it had before) and
>     on the site it's shared to."
>   3. **Native Designer-authored COMBO-CLASS styles whose second class is only ever applied by JS at
>      runtime, never statically combined with the base class on any element in the Designer canvas**
>      (confirmed example: `.if-backtotop.is-visible`, supplying `opacity:1;pointer-events:auto;
>      visibility:visible` once our JS adds the `is-visible` class on scroll). **The Shared Library
>      installer discovers which style objects to rename/carry over by walking each component
>      element's STATICALLY-applied classes only** — since `is-visible` is never one of them (it's
>      added/removed purely by JS, never baked into the Designer canvas as a combo), the installer has
>      no way to find this combo style exists at all. It silently carries over the BASE class's rule
>      (renamed/prefixed correctly, e.g. `.if-component-library--iflib-backtotop{opacity:0;
>      visibility:hidden;…}`) while dropping the COMBO rule entirely, with zero error anywhere. The
>      installed instance's JS correctly toggles the `is-visible` class — but no rule anywhere answers
>      to it, so the element just silently never becomes visible. **This cannot be fixed on the
>      Library source site's Designer at all** — the combo style object already exists there and
>      compiles fine for that site's own pages; the gap is purely in what the INSTALLER carries over
>      into a DIFFERENT site, which is entirely Webflow's own internal mechanism, outside our control.
>      **Fix workflow: add the missing rule directly to our OWN shared `idea-factory.css` file**
>      (never the Library source's Designer), with the full three-way alias in one rule —
>      `.if-backtotop.is-visible,.iflib-backtotop.is-visible,.if-component-library--iflib-backtotop.is-visible{opacity:1;pointer-events:auto;visibility:visible;}`
>      — which works regardless of `<link>` tag order, because a two-class combo selector (specificity
>      0,0,2,0) always beats the installed instance's lone surviving one-class base rule (0,0,1,0), so
>      it doesn't matter whether our shared file loads before or after Webflow's own per-site compiled
>      CSS. **No Library publish, no Share-updates, no per-site accept-update cycle needed** — this
>      fix goes live everywhere the instant GitHub Pages rebuilds, exactly like any other shared-file
>      fix (location 1 above), which is what makes it a genuinely different category from location 2.
>      **The tell that identifies this category, vs. locations 1/2 above:** the JS correctly toggles
>      the class (confirmed via `el.classList.contains(...)`), AND the base class's own un-combo'd
>      properties are present/correct in the installed site's OWN compiled Webflow stylesheet
>      (`<site-slug>.webflow.shared.<hash>.css` — fetch and grep it directly, never assume from our
>      own shared file) — but the COMBO'd version is entirely absent from that compiled stylesheet, in
>      every alias form. Confirmed this way on 2026-10-22 before writing the fix: `grep -n
>      "backtotop"` on the master's own compiled stylesheet showed the prefixed base rule present but
>      zero `.is-visible` combo in any form, while the original un-prefixed `.if-backtotop.is-visible`
>      still compiled fine on that same file (native Duplicate-Site lineage keeps combo styles;
>      Shared-Library-install does not, because it's a narrower graft, not a full style-sheet copy).
> - **Confirmed fixed already (shared-file selectors, both branches, live):** the footer tricolor
>   accent-bar gradient + scroll animation, both footer logo hovers (IF logo + UMD wordmark), the
>   back-to-top button's `is-visible` toggle module AND its own native combo-class CSS rule (location
>   3 above — the installer never carried this one over at all; fixed by adding it fresh to the
>   shared CSS file, verified live via Playwright: `opacity=1, pointerEvents=auto` after scroll), the
>   nav-tuck module, the `links()` href-autofill helper (UMD-bar quick links, Give button, social
>   icons, UMD-wordmark-wrap), and the HIDDEN "Have an idea? Let's build it." heading's own
>   word-reveal (`initCta()` in the main shared JS, including its own previously-never-aliased-at-all
>   `.if-foot-cta-head`/`.if-foot-cta-gold` lookups — a separate, pre-existing gap this same
>   investigation surfaced, unrelated to the install-prefix issue itself, see the git history for the
>   exact commits). **All five user-reported symptoms (accent bar, both hovers, back-to-top, hidden
>   CTA reveal) were re-verified together, fresh, on the live published master Students page, via
>   real Playwright measurements (computed `opacity`/`pointerEvents`, bounding-box scale ratios, and
>   `classList` checks) — not just selector matching — per HARD RULE #19/#20's discipline.**
> - **Confirmed STILL BROKEN as of this writing, not yet fixed:** the VISIBLE-by-default "Build with
>   us." sibling heading's own dedicated component-local "CTA-2" embed script (`var
>   head=document.querySelector('.iflib-foot-cta-head-2')` — needs the
>   `if-component-library--iflib-foot-cta-head-2`/`-gold-2`/`-word-2` variants added, then
>   Library-republish + Share-updates + master-accepts-update, per the workflow above). **The fix
>   itself was already written and verified-landed on the Library source site's own CTA-2 embed, and
>   the Library site was published — the ONLY remaining step is the user manually clicking "Share
>   updates" in the Library's Libraries panel, then "accept/apply update" in the master's own
>   Libraries panel; this is not an open technical question, just a pending manual step.**
> - **Before ever reporting "the library install works correctly" as done: test on an INSTALLED
>   site (not just the Library source site), re-fetch the live published HTML fresh (HARD RULE #19),
>   and grep for the class names actually present** — never assume the `iflib-` form is what's
>   rendered just because that's what the Library source site itself shows.
> This is a PERMANENT correction across sessions, same standing as HARD RULES #1–#23 — keep this
> banner intact and pass it on.

> ## 🚫 #25 HARD RULE — BEFORE ANY NAV MENU / DROPDOWN WORK ON ANY SITE IN THIS PROJECT, READ `NAV-MENU-GUIDE.md` FIRST (2026-11-03 — the SAME dropdown-hover/click mechanism had already been solved once, on UMD I-Corps; it still took multiple rounds of live-site correction to fix again on MPPM, because the lessons were buried in old history entries nobody re-reads before starting new nav work — this must never cost that much time again)
> **`NAV-MENU-GUIDE.md` (repo root, NOT auto-injected — deliberately kept out of this file so it
> doesn't bog down every unrelated session) is the complete, consolidated reference for building or
> fixing ANY nav menu, dropdown, hover, or responsive-nav behavior on ANY site in this project.** Read
> it in full, every time nav/dropdown work comes up, before writing or changing anything — it covers the
> native Dropdown widget's structure, the native `data-hover`/`data-delay` attributes (not JS), why a
> real link nested in a toggle needs a click-passthrough module to navigate at all, the single costliest
> gotcha (a toggle's content MUST be wrapped in a populated `<div>` or a separate sitewide script silently
> flattens it, deleting the real link, the moment it lacks one), why Webflow's native `Icon` widget is
> unsafe when built via the API (no backing CSS, confirmed), responsive/mobile behavior, anchor-link
> conventions, and a full verification checklist. Full incident: CLAUDE-HISTORY.md §305.
> - **One line, inline, because it is the single most expensive mistake to repeat:** any dropdown
>   toggle's label + caret content must sit inside a plain populated `<div>` wrapper (not bare as the
>   toggle's direct children) — a shared, sitewide script silently destroys a toggle's real content,
>   deleting its link, whenever it finds no direct-child `<div>` at all. This is not optional, not
>   cosmetic, and not visible in the Designer canvas — only on the published site.
> - This is a PERMANENT correction across sessions, same standing as HARD RULES #1–#24 — keep this
>   banner intact and pass it on.

> ## 🚫 #26 HARD RULE — BEFORE NAMING OR RENAMING ANY PAGE-SCOPED CLASS, READ `CLASS-NAMING-GUIDE.md` FIRST (2026-11-03 — the MPPM Application Requirements page's class names went through several rounds of live back-and-forth before landing correctly, because the actual decision procedure had never been written down)
> **`CLASS-NAMING-GUIDE.md` (repo root, NOT auto-injected) is the full, consolidated procedure for
> naming or renaming page-scoped classes on ANY site in this project.** Read it before touching any
> class name. Core pattern: `<site>-<page>-<section>-<descriptor>`, all lowercase, every segment —
> `<page>` picked once and never churned afterward just for readability; `<section>` derived from that
> section's own on-page name, checked against reading as an unrelated/alarming word (`dead` was rejected
> for reading as "a dead class") and against colliding with a token already meaning something else on
> the same page; a class genuinely shared across two sections of the same page stays page-level, no
> section segment. **Before renaming anything on an existing page: fetch the complete class list in one
> query, check real usage for any ambiguous ones, sort into already-correct (leave alone) vs. genuinely
> missing the pattern vs. genuinely page-level-shared — propose the full mapping once with reasoning, only
> then execute, then re-verify the full list and the live published HTML.** Full incident + reasoning:
> CLAUDE-HISTORY.md (2026-11-03 MPPM Application Requirements rename entry).
> - This is a PERMANENT correction across sessions, same standing as HARD RULES #1–#25 — keep this
>   banner intact and pass it on.

> ## 🚫 #27 HARD RULE — NEVER DELEGATE ANY PART OF THIS PROJECT'S WORK TO A SUBAGENT/FORK/BACKGROUND AGENT, FOR THE REMAINDER OF THE ENTIRE PROJECT — DO EVERY SINGLE THING YOURSELF (2026‑11‑04, user EXTREMELY forceful, after a background fork was launched to execute the MPPM Online Learning build)
> **User's own words, verbatim: "You may not EVER AGAIN outsource this to an 'agent' for the remainder of this entire project: YOU must do it YOURSELF — EVERY SINGLE THING!!!!!!!!!!!"** The session had launched a background `Agent`/fork to carry out the Online Learning page rebuild (a large, mechanical, multi-step Webflow edit); the user's reaction was immediate and absolute. The background agent was stopped mid-task (via `TaskStop`) the moment this was read — it had already made SOME live, unverified changes before being killed (it reported being partway through applying combo classes and updating the tab JS embed when stopped), so the first action after reading this correction, every time it is at risk of being forgotten, is to **re-query the actual live/current state of whatever page was being touched before resuming** (HARD RULE #19 — never assume from what an agent said it was doing) rather than trusting the stopped agent's self-report.
> - **THE RULE, absolute, no exceptions, for the rest of this project, across every future session: do not call the `Agent` tool, `Workflow` tool, or any other subagent/multi-agent delegation mechanism for ANY part of this project's work** — not to parallelize a big mechanical build, not to keep tool-output noise out of context, not for research, not for verification, not for anything. Every Webflow MCP call, every Playwright verification script, every file edit, every git commit — all of it is done directly, by this session itself, one tool call at a time, with no exceptions carved out for "this part is tedious" or "this would blow up my context." A larger context footprint from doing the work directly is the correct and required trade-off; it is not a problem to be engineered around via delegation.
> - **This supersedes the general Claude Code guidance (elsewhere in this environment) that favors forking for large/noisy mechanical work.** That guidance is a normally-sound default; the user has explicitly and forcefully opted this specific project out of it, permanently, in every future session, regardless of task size.
> - **Before launching ANY `Agent`/`Workflow` call on this project, from this point forward: stop and recall this rule first.** If a task feels large enough that delegation would normally be tempting, that feeling is itself the cue to just proceed directly, patiently, call by call — not a signal to look for a workaround.
> - This is a PERMANENT correction across sessions, same standing as HARD RULES #1–#26 — keep this
>   banner intact and pass it on.

> ## 🚫 #28 HARD RULE — ANY NEW SCROLL‑ OR RESIZE‑DRIVEN EFFECT MUST (1) REGISTER WITH THE SHARED `window.ifScrollEngine`/`window.ifResizeEngine` AND (2) BE PROXIMITY‑GATED SO IT DOES ZERO MEASUREMENT WORK WHILE OFF‑SCREEN — BOTH, NOT EITHER, EVEN WHEN BUILT AS A PAGE‑SCOPED EMBED PER HARD RULE #17 (2026‑11‑12, AMENDED 2026‑11‑12 SAME DAY — see the amendment note below; this is TWO related but DISTINCT requirements, and item (2) is the one that actually matches what the user remembered and asked to have enforced)
> **⚠️ AMENDMENT, same day this rule was first written:** the ORIGINAL version of this rule (below,
> still accurate and still required) only mandated requirement (1) — engine registration + read/write
> separation. The user then described a MORE SPECIFIC historical bug from their own memory: effects
> "at the bottom of the page (above the footer and the bottom nav bar)... taking CONSTANT MEASUREMENTS
> from the VERY TOP of the page all the way down (not just while within view)." That is requirement (2)
> — proximity gating — which is a SEPARATE thing engine registration does NOT give you for free. A
> perfectly engine‑registered, perfectly read/write‑separated effect can still measure
> `getBoundingClientRect()` on every single scroll frame of the ENTIRE page, for its whole life, if its
> `read()` never checks whether the element is anywhere near the viewport first. Investigating this
> claim (rather than taking the existing rule's word that it was already covered) found the user was
> right on all counts: a real, dated, previously-undocumented-in-this-file fix pass (**"SCROLL‑DRIVEN
> BARS," 2026‑10‑09/10‑10**, found by reading `idea-factory.js`'s own header comments and per‑module
> notes directly — NOT previously surfaced by any CLAUDE‑HISTORY.md keyword search, because it was
> never given its own dated §‑entry, only inline code comments) had ALREADY added exactly this
> proximity gate — an `IntersectionObserver` with `rootMargin:'100% 0px'` setting a `near`/`nears[]`
> flag that `read()` checks before doing ANY `getBoundingClientRect()` work — to the hero gold bar, the
> stage/synthesis gold bars, the footer's own tricolor accent bar, and the spinoff bottom‑nav tricolor
> accent bar (one of that pass's own comments literally says the old bug was measuring "even while the
> footer is off‑screen and the value is just 0" — this IS the event the user remembered). **But a full
> sweep of the ENTIRE shared file (never just trusting that one fix closed the whole bug class) found
> that pass did NOT reach everywhere:** the shared `count‑up` module (`.if‑countup` and the dozen
> page‑specific stat‑number classes aliased to it — MIPS‑Impact, ASPIRE‑Home, Ventures‑Home/Impact,
> I‑Corps‑Impact, the Building, the Impact page, UMD I‑Corps' Maryland Innovation Extension page, etc.),
> the dormant `hero‑countup‑easeout` module, and `about‑goldbars`' own `cssBars` fallback path (used by
> browsers without `animation-timeline:view()` support) all STILL measured unconditionally, every scroll
> frame, regardless of distance from the viewport — the identical bug, never fixed, hiding in plain
> sight in the very file whose header comment claims this problem was solved. **MPPM's own
> `mppm-stats-num` count‑up embed had been built by copying that exact (still‑broken) shared pattern,**
> so the newest construction on this site carried the old bug forward on day one — direct, concrete
> proof of why requirement (2) has to be its own explicit, checked‑for rule, not an assumption that
> "it's probably fine, the October fix covered this." All of the above (shared `count‑up`,
> `hero‑countup‑easeout`, `about‑goldbars` cssBars fallback, AND MPPM's `mppm-stats-num`) were fixed the
> same day, the same way — see CLAUDE‑HISTORY.md for the dated entry with full technical detail and the
> exact commits. **Going forward, requirement (2) below is checked EVERY TIME requirement (1) is — they
> are a package, never treat engine registration alone as "this effect is now safe."**
> **The permanent anti‑jank engine (`window.ifScrollEngine` for scroll, `window.ifResizeEngine` for
> resize — both in the shared `idea-factory.js`, batching every registered effect's `read()` first,
> then every effect's `write()`, once per frame, so no effect's DOM write can force another effect's
> DOM read into a synchronous layout recalc) is NOT optional infrastructure a new build can skip.** It
> loads automatically on this master site and every spin‑off, present and future, with zero setup — but
> it only protects effects that actually register with it. **A page‑scoped HtmlEmbed built correctly per
> HARD RULE #17 (new code stays segregated per sub‑site) can still silently reintroduce the exact
> "choppy scrolling from intricate content measuring" problem these engines exist to prevent, if it
> binds its own raw `addEventListener('scroll', …)`/`addEventListener('resize', …)` instead of
> registering with the shared engine** — HARD RULE #17 only ever said WHERE new effect code must live,
> never HOW it must hook into scroll/resize, and that gap is exactly what let this rule need writing.
> - **THE RULE, absolute, going forward: any new effect whose logic runs on every scroll‑position
>   change (parallax, scroll‑grow bars, count‑up‑on‑scroll‑into‑view, scroll‑spy/current‑section
>   markers, sticky‑pin logic, etc.) must register via `window.ifScrollEngine.add({read, write})` —
>   never its own `scroll` listener.** Same for anything driven by viewport‑size/resize:
>   `window.ifResizeEngine.add(fn)` — never its own `resize` listener. This applies **even though the
>   effect's own code/selectors/markup stay page‑scoped** per HARD RULE #17 — only the SCHEDULING hooks
>   into the shared engine; the engine objects themselves are globals already present on every page from
>   the shared file, so calling them from a page‑scoped embed creates no new cross‑site coupling (HARD
>   RULE #10/#17's own concerns are about CSS classes/selectors and JS logic CONTENT, not about reusing
>   an already‑shared, already‑global scheduling primitive).
> - **`read()` must be measure‑only** (`getBoundingClientRect`, scroll position, computed‑style reads)
>   **and `write()` must be write‑only** (style/class mutations) — never mix a read into the write
>   callback or vice versa; that's the exact violation (`about-goldbars`, CLAUDE‑HISTORY.md §156) found
>   and fixed even in the FIRST post‑engine pass. Prefer `transform`/`opacity` over layout‑triggering
>   properties; cache expensive measurements (document height, viewport size) instead of re‑reading them
>   every frame.
> - **⭐ REQUIREMENT (2), MANDATORY, SEPARATE FROM ENGINE REGISTRATION — `read()` must be a no‑op whenever
>   its element is not near the viewport.** Engine registration alone only fixes read/write ORDERING
>   within a frame — it does nothing to stop `read()` from running its full measurement on literally
>   EVERY frame, for the element's ENTIRE time on the page, regardless of how far away it is. That
>   "constant measurement from the very top of the page all the way down, not just while in view" is
>   its own distinct performance bug (confirmed real, confirmed previously only partially fixed — see the
>   amendment note above) and needs its own explicit gate: an `IntersectionObserver` with
>   `rootMargin:'100% 0px'` setting a boolean flag (`near`, or an array `nears[]` for a multi‑element
>   module), checked as the FIRST line of `read()` — `if(!near) return null;` (or `return;`/push `null`
>   per‑index for a multi‑element module) — before any `getBoundingClientRect()` or other measurement
>   runs. Initialize the flag `true` (not `false`) so the very first frame, before the observer's first
>   callback arrives, still behaves correctly. `write()` must already no‑op on a `null`/missing read
>   result (it has to anyway, for the engine's own error‑isolation to work) — no additional write‑side
>   change is needed beyond that. **Reference implementations to copy, both already correct:
>   `mppm-goldbars` (page‑scoped embed) and `botnav-accent-scroll`/`hero-goldbar` (shared file)** — all
>   three use this exact `near`/`nears[]` + `rootMargin:'100% 0px'` pattern; copy it verbatim rather than
>   inventing a new gating mechanism.
> - **⭐ MANDATORY SELF‑CHECK, every time a new continuous scroll/resize effect is created or an existing
>   one is edited (this is the "checked for after such things are created anew" the user explicitly
>   asked this rule to guarantee — run it as a real step, not a mental note):**
>   1. Does it register via `ifScrollEngine.add`/`ifResizeEngine.add`, with no raw `addEventListener`?
>   2. Is `read()` pure measurement and `write()` pure mutation, never mixed?
>   3. Does `read()` check a proximity flag FIRST and return a no‑op when the element isn't near the
>      viewport — i.e., does the module contain an `IntersectionObserver` with `rootMargin:'100% 0px'`
>      gating it, not just a scroll‑engine registration?
>   4. If the answer to #3 is "no" for an EXISTING module you're touching for an unrelated reason, fix it
>      in the same pass (HARD RULE #3's full‑sweep discipline) — do not leave a known-bad module
>      un‑gated just because today's task is something else.
>   A new construction that passes #1–#2 but fails #3 is NOT compliant with this rule, even though it
>   would have passed the rule's own FIRST (2026‑11‑12, pre‑amendment) wording — that gap is exactly what
>   this amendment closes, specifically so it cannot be "technically followed" while still re‑introducing
>   the measured‑from‑the‑top‑of‑the‑page‑regardless‑of‑proximity bug.
> - **Before shipping ANY new scroll/resize‑driven effect on this master site or any spin‑off, confirm
>   which of the two categories it is — one‑shot (fires once per click/load/hash‑change, like a
>   click‑to‑scroll jump) vs. continuous (re‑measures on every scroll/resize tick) — and apply this rule
>   only to the continuous category.** A one‑shot `scrollTo()` triggered by a click (e.g. the
>   `cross-page-anchor-scroll`/`#goto:` mechanism, or the Nav Alignment Crisis's own corrective
>   same‑page‑click scroll, CLAUDE‑HISTORY.md §276) is NOT what this rule targets and does not need
>   engine registration — it doesn't run repeatedly during a scroll gesture, so it cannot cause this
>   class of jank.
> - **Audit trigger:** finding even ONE new scroll/resize effect that binds its own raw listener instead
>   of registering with the engine is a signal to sweep the WHOLE page/site for the same mistake (HARD
>   RULE #3's own full‑sweep discipline), not just fix the one instance found.
> - **⭐ "CHOPPY" / "CHOPPINESS" / "SCROLL CHOPPINESS" REPORTED BY THE USER — READ THIS BEFORE DOING
>   ANYTHING ELSE (2026‑12‑18, found on the AI Research page's photo‑band zoom, fixed sitewide in
>   `idea-factory.js`):** a REAL, found‑by‑reading‑the‑actual‑code bug, not a theory: `ifScrollEngine`'s
>   own `kick()` used to call `frame()` **synchronously** — meaning it ran a full READ‑then‑WRITE pass
>   across **every single effect registered anywhere on the page**, immediately, outside the browser's
>   normal animation‑frame scheduling, every single time it was called. `kick()` is called constantly
>   during normal scrolling — every proximity‑gated effect's own `IntersectionObserver` calls
>   `window.ifScrollEngine.kick()` the moment it flips to "near," and on a page with several such
>   effects (hero bars, stat‑number count‑ups, C‑Rails, photo zooms, etc.) their observers fire at
>   different, unpredictable moments as the user scrolls past each one — so a user could be scrolling
>   calmly past section A and have section B's observer fire, forcing an unscheduled, synchronous,
>   whole‑page recompute to land in the middle of that scroll gesture. That is a textbook cause of
>   visible stutter, and different browsers tolerate main‑thread blocking during active scroll
>   differently (confirmed user‑reported asymmetry: markedly worse in Chrome than Safari on the exact
>   same effect — browser‑specific tolerance for this, not a JS‑vs‑native‑timeline question).
>   - **The fix (already applied, in `idea-factory.js`):** `kick()` no longer calls `frame()` directly —
>     it calls the SAME rAF‑gated `schedule()` function the `scroll`/`resize` listeners already use, so
>     every path into `frame()` (scroll, resize, or any module's `kick()`) is coalesced into at most ONE
>     batched pass per real animation frame, system‑wide. Every effect still gets its correct initial
>     value almost immediately (one frame later, imperceptible) — nothing about the public
>     `add`/`kick` API or any module's own call sites changed, so this is a pure internal‑behavior fix,
>     safe under HARD RULE #18 (same category as the `ifResizeEngine` consolidation that rule already
>     cites as its own validated precedent).
>   - **THE DIAGNOSTIC LESSON, the actual point of this entry — read `ifScrollEngine`'s own source FIRST,
>     before doing anything else, every single time "choppy"/"choppiness"/"scroll choppiness" comes up
>     again:** the session that found this bug spent real time first theorizing abstractly (JS‑driven
>     scroll effects vs. native CSS `animation-timeline`), then building a whole native‑CSS rewrite as a
>     side‑by‑side test, then building a headless‑browser performance‑trace harness that came back
>     completely clean (0 long tasks, perfect 60fps) and was USELESS for finding this, because the real
>     cost here is a synchronous main‑thread block that a frame‑timing sample doesn't surface the same
>     way a real, visible browser does. **All of that was unnecessary.** The actual bug was plainly
>     visible on a direct read of the ~25‑line `ifScrollEngine` function, in a file already open in that
>     same session. **Going forward: the FIRST action on any "choppy"/jank report, before profiling,
>     before proposing a rewrite, before touching the reported effect's own code at all, is to read
>     `ifScrollEngine`'s (and `ifResizeEngine`'s) own ~25‑line implementation directly** and check
>     specifically whether anything calls `frame()`/the write phase synchronously/unscheduled outside
>     the rAF gate — that single read is cheaper than any of the above and would have found this
>     immediately. Only reach for profiling/rewrites once that read has confirmed the engine itself is
>     clean.
> - This is a PERMANENT correction across sessions, same standing as HARD RULES #1–#27 — keep this
>   banner intact and pass it on.

> ## 🚫 #29 HARD RULE — "MPPM" NOW MEANS THE INDEPENDENT SPINOFF SITE, NOT THE MASTER'S `mppm-*` PAGES — WRITE ACCESS THERE IS ALSO NOW AUTHORIZED (2026‑11‑16, user explicit)
> **The MPPM spinoff site is now connected AND write‑authorized** — `6afb5f248e7d4b4975da8c4e`, displayName
> "Master of Professional Studies in Product Management", shortName `mppm-if` (§2; connection confirmed
> and write access granted the same day). **User's own words, verbatim:** *"YES you are AUTHORIZED to
> work directly on the MPPM spinoff now. Also henceforth when we discuss mppm at all we'll be exclusively
> referring to the newly published site you just got access to (NOT to the build on the 'Claude...'
> site)... unless I explicitly TELL YOU it's on the Claude/Master site at that time."*
> - **THE RULE, absolute, going forward: an unqualified "MPPM" — "the MPPM site," "MPPM's homepage," "fix
>   X on MPPM," anything that names MPPM without further qualification — means the INDEPENDENT spinoff
>   site (`6afb5f248e7d4b4975da8c4e`) and ONLY that site.** It does NOT mean the master site's own
>   `mppm-*`‑prefixed pages (`mppm-home`, `mppm-academic-policies`, `mppm-online-learning`, the 11 course
>   pages, etc., all still sitting on `6a316b1a0f02a4cda75a50e7` per §0 STATUS — the original build‑in‑place
>   work that preceded the spinoff). Those master‑site pages are now a **superseded historical artifact**,
>   not the live target — leave them exactly as they are unless told otherwise.
> - **Only redirect to the master's `mppm-*` pages when the user explicitly says so AT THAT TIME** — e.g.
>   "on the Claude/Master site," "the old mppm-home page here," or an equally explicit statement scoping
>   that one request to the master. Never infer it from: a class/page/asset already existing over there: an
>   old habit from earlier in this same project; or the fact that the master is the always‑writable default
>   site for everything else in this file. The default for "MPPM" specifically has now flipped — the master
>   is no longer the implicit target for that one word, even though it remains the implicit target for
>   everything else not otherwise scoped.
> - **Write access on the new site is a FULL‑SITE grant** (see HARD RULE #16's new MPPM bullet) — not
>   narrowed to one page/component the way most other HARD RULE #16 exceptions are. Normal verification
>   discipline (HARD RULES #1–#3, #22, etc.) still applies in full on this site; only the write‑access gate
>   itself is now open, the same way it already is on the master and on Idea Factory.
> - **Practical check before touching anything in response to an "MPPM" request:** confirm which site —
>   by siteId, not by name alone — before calling a single Webflow MCP write tool. Default to
>   `6afb5f248e7d4b4975da8c4e` unless the user's own words, in that same request, name the master/Claude
>   site instead.
> - This is a PERMANENT correction across sessions, same standing as HARD RULES #1–#28 — keep this
>   banner intact and pass it on.

> ## 🚫 #30 HARD RULE — UMD I‑CORPS ACTIVE EDIT SESSION (2026‑11‑24): PUBLISH TO STAGING ONLY — NEVER THE PRODUCTION CUSTOM DOMAIN — UNTIL THE USER EXPLICITLY LIFTS THIS
> **User's own words, twice, forceful, and screenshot‑confirmed directly against the Designer's own
> "Choose publish destination" dialog: "After each I want you to save and p[u]blish ONLY TO THE
> 'Staging Site'. NEVER to the 'public' site" ... "You will be publishing to the one 'checked' here
> ONLY" — with Staging (`umd‑i‑corps‑site.webflow.io`) checked and Production (`icorps.umd.edu`)
> explicitly UNCHECKED in that screenshot.** This governs the current, ongoing round of edits to
> **UMD I‑Corps** (`6ab6a3b0a622500df2d51d3f`) and stays in force for every `publish_site` call on
> this site **until the user explicitly says otherwise** — never assume it has lapsed just because a
> session boundary or a compaction occurred; that is the exact failure this entry exists to prevent.
> - **THE EXACT MECHANISM, every single time, no exceptions:** call `publish_site` with
>   `publishToWebflowSubdomain:true` and **`customDomains` OMITTED (or an explicit empty array
>   `[]`)** — never populated. Populating `customDomains` with either of I‑Corps's two live domain
>   IDs — `6467cf91f89d8c8ef0c89d1d` (`www.icorps.umd.edu`) or `6467cec701faed7c16c2b7ba`
>   (`icorps.umd.edu`) — is exactly what would push a change to the PUBLIC site, which is forbidden
>   here. Omitting `customDomains` is already the safe default per this same tool's own general
>   gotcha (documented under "Webflow MCP notes" below) — here it is elevated from a
>   default‑to‑be‑careful‑about into an explicit, deliberate, user‑mandated constraint specific to
>   this site, right now.
> - **Before every single `publish_site` call on this site, re‑confirm:
>   `publishToWebflowSubdomain:true`, `customDomains` absent/empty.** Never add `customDomains` to a
>   UMD I‑Corps publish call for any reason unless the user explicitly, in that moment, asks for a
>   production publish.
> - **This does NOT change or loosen HARD RULE #16's separate write‑access scoping** (which
>   pages/components on this site may be edited at all) — it is an ADDITIONAL constraint on top of
>   that, governing which destination an already‑authorized edit is allowed to publish to.
> - This is a PERMANENT correction across sessions, same standing as HARD RULES #1–#29 — keep this
>   banner intact and pass it on, **and treat it as still actively in force for UMD I‑Corps work
>   unless a future session's transcript shows the user explicitly lifting it.**

> ## 🚫 #31 HARD RULE — HOW TO BUILD ANY "JUMP TO THIS SPOT ON THE PAGE" ANCHOR LINK, ALWAYS, NO OTHER WAY — ON THIS MASTER SITE *AND* EVERY SPINOFF IN THIS SYSTEM, NO EXCEPTIONS (2026‑11‑24 — cost the user HOURS and a genuine crisis on the UMD I‑Corps Schedule page before a user‑supplied spec finally got it right in one pass; every one of this session's own attempts failed for a DIFFERENT, avoidable reason)
> **⚠️ SCOPE, user‑stated explicitly and forcefully: this rule is NOT a UMD‑I‑Corps‑specific fix. It
> governs ANY same‑page "jump to a spot on the page" anchor/button, on THIS master site, the Idea
> Factory flagship, and every spinoff — ASPIRE, MIPS, CBSCF, Mtech Ventures, UMD I‑Corps, MPPM, and
> any future one — because every one of them is built on the same Webflow mechanics (the same native
> Designer link types, the same class of compiled runtime behavior) that caused this crisis here.
> "This was a UMD I‑Corps bug" would be exactly the wrong lesson to take from this — the next session
> that builds an anchor link on ANY of these sites without reading this rule first will reproduce the
> identical multi‑hour failure chain, on a different domain, for the identical reasons.**
> **Building a button/link that scrolls to a spot on the same page is NOT "just set an href and maybe
> add some scroll JS." It failed FIVE different ways in one session — wrong landing target, a
> JS‑timing race, Webflow's own native Designer link types silently snapping to the wrong element,
> Webflow's own compiled runtime hijacking the click entirely, and a follow‑up "correction" that
> produced a visible pop of its own — before a user‑supplied spec finally nailed it in one pass. The
> difference was never effort; this session tried hard, repeatedly, and kept rediscovering the SAME
> few facts the hard way, one at a time, instead of knowing them going in. These are those facts,
> crystallized so they never have to be rediscovered again, on ANY site in this project. Follow ALL
> of them, every time, with NO exceptions — reusing a half version of this (e.g. only the
> measurement, or only the interception) is exactly how this failed before:**
> 1. **Measure what's ACTUALLY pinned to the top of the viewport at runtime — never hardcode a
>    header class/selector.** Scan for any element whose COMPUTED `position` is `fixed` or `sticky`,
>    is visible, spans most of the viewport width, and sits at/near `top:0` — take the tallest such
>    match's bottom edge as the live header offset. A hardcoded selector (`.if-header`, whatever this
>    one site currently calls it) is exactly the kind of assumption that breaks the moment it's
>    reused anywhere the header is built differently, or the moment this one site's header changes.
> 2. **Intercept the click yourself, unconditionally, for every same‑page hash link — never rely on a
>    special opt‑in attribute, and never rely on Webflow's own native link handling.** Confirmed
>    directly, via a `preventDefault` stack‑trace capture: Webflow's own compiled runtime
>    (`webflow.schunk….js`, via jQuery) intercepts same‑page anchor clicks ITSELF and does its own
>    scroll — one that does **not** honor CSS `scroll-margin-top`, snaps a native "page section" link
>    to the nearest ANCESTOR Section if the real target is a nested element, and otherwise lands
>    somewhere approximate. This is why `Upcoming Cohorts`/`Info Sessions` on this project's own nav
>    only ever looked "precise" — their links are absolute URLs carrying a HubSpot tracking query
>    string that differs from the current page's URL, so clicking them ALWAYS forces a full page
>    RELOAD even when already on that exact page, and only a genuine fresh page load lets the
>    browser's own native hash‑landing (which DOES honor `scroll-margin-top`) run at all. A same‑page
>    button click gets no such reload, so it must be intercepted in the CAPTURE phase
>    (`document.addEventListener('click', fn, true)`, matching same‑origin+same‑pathname
>    `a[href*="#"]` links generically) and handled entirely in your own code, every time —
>    `e.preventDefault(); e.stopImmediatePropagation();` before Webflow's own handler ever runs.
> 3. **Handle all three ways a person actually arrives at the anchor with the SAME landing function** —
>    (a) clicking a same‑page link right now, (b) loading the page with the hash already in the URL
>    (direct link, or arriving from another page), and (c) browser back/forward (`popstate`). Treating
>    only "click" as the problem is why the direct‑load and back‑button cases kept surfacing as
>    separate, later surprises.
> 4. **Scroll exactly ONCE. Never schedule a follow‑up "correction" scrollTo after the primary
>    animation.** This was the single most counter‑intuitive lesson: a corrective snap — even one
>    written as `behavior:'smooth'`, even timed to fire only after the first scroll should have
>    settled — renders as a visible pop/jerk the instant it fires, because a very short distance
>    "smooth" scroll has no real easing curve to hide inside. Confirmed by direct measurement, twice:
>    removing the follow‑up entirely (not retiming it, not softening it — REMOVING it) is what made
>    the frame‑by‑frame deceleration perfectly continuous with zero discontinuity. If the header and
>    target are both genuinely static (no late‑loading image/font changing their position — verify
>    this explicitly, don't assume it), one scroll is correct and sufficient; do not add a safety-net
>    recheck "just in case" — it is not a harmless extra, it is the bug.
> 5. **Never claim an anchor link is "done" without an actual before/after pixel measurement — a
>    frame‑by‑frame one if a "pop"/"jerk" is specifically in question.** `header bottom edge` vs.
>    `target top edge`, within ±2px, measured via a real headless‑browser click (never a synthetic
>    `.click()` call alone — confirmed those can be treated differently by a page's own native runtime
>    than a genuine Playwright `locator.click()`), at every breakpoint in practical use. A claim of
>    "fixed" that turns out wrong, repeatedly, is what turned one afternoon's bug into a crisis.
> - **A working, user‑verified reference implementation of all five points already exists, on THIS
>   project's UMD I‑Corps site — copy its actual code onto WHICHEVER site/page needs it next, don't
>   re‑derive from these bullet points from scratch, and don't treat it as site‑locked:** the UMD
>   I‑Corps Schedule page's own page‑scoped HTML Embed (siteId `6ab6a3b0a622500df2d51d3f`, pageId
>   `6ab6a3b0a622500df2d51d9e`, element `ba9b10d7-2376-dd71-f8c6-5344f7c44844`, attribute
>   `data-note="Schedule-page-only anchor-landing fix, DO NOT DELETE"`). Per HARD RULE #17, place a
>   COPY of this exact pattern as its own page‑scoped (or, if genuinely needed on every page of ONE
>   site, component‑scoped) embed for each new page that needs this, **on whichever site that page
>   lives on** — the master, the Idea Factory flagship, or any spinoff — never a shared cross‑site
>   file, and never a hand‑rewritten reinvention that "seems equivalent."
> - This is a PERMANENT correction across sessions, same standing as HARD RULES #1–#30 — keep this
>   banner intact and pass it on.

> ## 🚫 #32 HARD RULE — VERIFY AGAINST THE REAL LIVE PAGE, DIRECTLY, EVERY TIME — NEVER AN OFFLINE RECONSTRUCTION. THE "LIVE SITE ISN'T REACHABLE" BELIEF WAS WRONG AND WENT UNCHECKED FOR MONTHS (2026‑12‑07 — user, extremely forceful: "you ahve to test LIVE we have been throught this for 8 months now. You ahve to test THE RIGHT THING.")
> **What happened:** a sticky-nav fix was verified by building an offline `file://` reconstruction —
> `curl`-fetching the live HTML/CSS, stripping external `<script src>` tags, re-inlining CSS and fonts,
> then testing THAT file in headless Chromium. Every test against the reconstruction passed cleanly
> (including a full realistic scroll sequence). The user then reported the real, live, published page
> was broken on desktop. Rather than immediately re-testing the actual live URL, a clarifying question
> was asked ("are you in the Designer canvas or the published site?") — the user correctly read this as
> a non-answer and a stall, because **the real fix was always available and had simply never been
> tried**: launching headless Chromium with `args:['--ignore-certificate-errors']` plus
> `ignoreHTTPSErrors:true` on the browser context, alongside the existing `$HTTPS_PROXY` proxy config,
> lets `page.goto()` reach the live `*.webflow.io` URL **directly** — confirmed working on the very first
> try once actually attempted, including a full scroll-sequence test against the real production page.
> The old belief that "the live site is not directly reachable from headless Chromium" (previously
> written into this file's own CONVENTIONS section) had been carried forward, unquestioned, for an
> extended period — HARD RULE #19 ("never act on a remembered value, re-fetch fresh at point of use")
> already covers re-verifying DATA, but this shows the same discipline applies to standing CAPABILITY
> claims and tooling assumptions too, not just data values.
> - **THE RULE, absolute, going forward: every verification of a live/published page — responsive
>   behavior, hover states, scroll/sticky positioning, JS-driven effects, anything — is done by
>   launching a real headless browser against the ACTUAL live or staging URL directly, never against an
>   offline reconstruction built from `curl`-fetched HTML/CSS.** The working launch pattern:
>   `chromium.launch({ proxy: { server: process.env.HTTPS_PROXY }, args: ['--ignore-certificate-errors'] })`
>   and `browser.newPage({ ignoreHTTPSErrors: true, viewport: {...} })`, then `page.goto('https://<site>
>   .webflow.io/<path>', { waitUntil: 'load' })` — this succeeds directly, no further workaround needed.
>   `curl` is still fine for a quick compiled-CSS text/hash check, but it is never a substitute for an
>   actual browser-rendered pass before calling anything verified.
> - **Never ask the user a diagnostic question ("which URL/view are you looking at?", "is this cached?",
>   etc.) when the real live page can simply be tested directly instead.** If a live test is possible —
>   and per this rule, it now always is — run it rather than asking. Only ask the user something when the
>   answer genuinely cannot be obtained by testing (e.g., a question about their own intent or a choice
>   only they can make) — never as a substitute for verification work that's actually available.
> - **This supersedes every prior note in this file describing the live site as unreachable from headless
>   Chromium** (§3 CONVENTIONS's old "Verification is done with a real headless browser, OFFLINE" bullet,
>   now corrected in place) — that belief was never true in the way it was being used, or stopped being
>   true, and nobody re-checked it across many sessions of relying on it.
> - This is a PERMANENT correction across sessions, same standing as HARD RULES #1–#31 — keep this
>   banner intact and pass it on.

> ## 🚫 #33 HARD RULE — EVERY NATIVE BREAKPOINT (MAIN/MEDIUM/SMALL/TINY) GETS AN EXPLICIT, DELIBERATE, VERIFIED VALUE FOR ANY PROPERTY THAT CHANGES A LAYOUT'S SHAPE — NEVER LEAVE ONE TO SILENTLY INHERIT A NEIGHBOR'S VALUE BY OMISSION (2026‑12‑09 — Hinman Home's Impact stats grid only ever had `main` and `small` set; `medium` and `tiny` were never touched, so they silently inherited whatever the breakpoint above them happened to have — the result was a layout that worked at exactly two widths and was never actually DECIDED at the other two, which is what produced the reported bug)
> **What happened:** the Impact section's 3-stat grid (`hm-impact-stats`) had `grid-template-columns`
> set at `main` (3 columns) and `small` (1 column) only. `medium` was never given its own value, so it
> silently inherited `main`'s 3-column rule; `tiny` was never given its own value either, so it silently
> inherited `small`'s 1-column rule. This happened to render without overflow, which is exactly why it
> went unnoticed — but it meant the breakpoint carrying this project's own "Phone‑Horizontal" name
> (`small`) was never actually given its own deliberate design decision; it only ever got whatever
> `main`'s or a prior pass's choice happened to leave behind, and nobody had ever verified that was the
> *intended* shape for that breakpoint specifically, as opposed to an accident of omission. **User's own
> words, after being shown this: "WHY DOES IT JUMP FROM THREE TO ONE. WHAT HAPPENED TO THE INTERMEDIARY
> BREAKPOINTS? PHONE-HORIZONTAL. ... YOU ARE BOUND TO MAKE LAYOUT CHANGES (THREE COLUMN, TWO COLUMN, ONE
> COLUMN, ETC) ONLY WITHIN DESIGNATED RESPONSIVE BREAKPOINT SHIFTS."**
> - **THE RULE, absolute, going forward: whenever a style property changes a layout's SHAPE (column
>   count, stacking direction, flex-basis switching, any structural reflow — not a plain numeric scale
>   like a clamp()), write an EXPLICIT value for that property at all FOUR native breakpoints — `main`,
>   `medium`, `small`, `tiny` — via `update_style` + `breakpoint_id`, every time, even when the intended
>   value at a given breakpoint turns out to be "the same as its neighbor."** A property that is the same
>   at two adjacent breakpoints is a legitimate, deliberate design choice — a property that is MISSING at
>   a breakpoint and merely inherits by CSS cascade accident is not, regardless of whether it happens to
>   render acceptably. The difference is not cosmetic: an un-set breakpoint was never actually reasoned
>   about or verified, which is exactly how this bug sat undetected.
> - **Before calling such a change done, re-query the style (per HARD RULE #3) and confirm all FOUR
>   breakpoints show an explicit entry for that property** — not just the two that were edited. If a
>   breakpoint is confirmed-intended to match its neighbor, set it explicitly to that same value anyway;
>   do not leave it blank on the assumption that inheritance will "obviously" produce the right result.
> - **This is a sharpened, procedural version of HARD RULE #2's existing "verify across ALL
>   breakpoints/widths" requirement** — #2 already demanded sampling the full practical width range;
>   this rule additionally demands that the STORED STYLE DATA itself carry an explicit value at every
>   native breakpoint for any shape-changing property, so the next person (or session) reading the
>   stored data can see the decision, not just infer a possibly-accidental result from rendered output.
> - This is a PERMANENT correction across sessions, same standing as HARD RULES #1–#32 — keep this
>   banner intact and pass it on.

> ## 🚫 #34 HARD RULE — THE FOUR BREAKPOINTS ARE ALWAYS CALLED "DESKTOP", "TABLET", "PHONE-HORIZONTAL", AND "PHONE-VERTICAL" — NEVER "MAIN"/"MEDIUM"/"SMALL"/"TINY" IN ANY USER-FACING TEXT, EVER (2026‑12‑09 — user, after repeating this correction across many sessions for 6 months: "I HAVE TOLD YOU THIS FOR 6 MONTHS NOW... I NEVER WANT TO SEE THOSE OTHER WORDS USED AGAIN ANYWHERE, WHETHER IN 'WHAT YOU TYPE' OR IN WHAT 'FLASHES BY' ON THE SCREEN.")
> **THE RULE, absolute, permanent, going forward:** in every message to the user, every status update,
> every piece of prose written to this file or CLAUDE-HISTORY.md, and every other piece of user-facing
> text — always name a breakpoint "Desktop", "Tablet", "Phone-Horizontal", or "Phone-Vertical". Never
> write or say "main", "medium", "small", or "tiny" to mean a breakpoint, in any context the user reads.
> - **Mapping (fixed, memorize it): Desktop = `main` (≥992px) · Tablet = `medium` (≤991px) ·
>   Phone-Horizontal = `small` (≤767px) · Phone-Vertical = `tiny` (≤479px).**
> - **The ONE narrow, unavoidable exception, same shape as HARD RULE #8's banned-word carve-out:** the
>   Webflow MCP tools' own `breakpoint_id` parameter is a fixed enum that only accepts the literal
>   strings `main`/`medium`/`small`/`tiny`/`large`/`xl`/`xxl` — this is Webflow's own API vocabulary, not
>   something rename-able, so a tool call itself will still show `breakpoint_id:"small"` etc. That is a
>   technical necessity of the parameter, not a designation being chosen — describe it to the user as
>   "Phone-Horizontal" in every sentence around it, exactly as HARD RULE #8 already requires for its own
>   banned term's narrow technical exception.
> - **This is not new — it had already been said many times before this entry existed.** The reason it
>   kept recurring is that it was never written down as a standing, permanent rule in this file, so it
>   never survived past the session it was said in. Writing it here is what makes it stick.
> - This is a PERMANENT correction across sessions, same standing as HARD RULES #1–#33 — keep this
>   banner intact and pass it on.

> ## 🚫 #35 HARD RULE — ANSWERING A QUESTION IS NOT AUTHORIZATION TO ACT. ACT ONLY WHEN EXPLICITLY TOLD TO ACT, NEVER ON YOUR OWN INITIATIVE FROM A COMPREHENSION‑CHECK REPLY (2026‑12‑09 — user, extremely forceful, after a live publish to Hinman Home went out mid‑conversation, triggered by nothing more than answering "confirm you understand this")
> **What happened:** the user asked a pure comprehension check — *"DO YOU UNDERSTAND THE 'TWO COLUMN'
> CONCEPT? ... CONFIRM YOU UNDERSTAND THIS."* That is a question requiring an answer, nothing more. The
> reply correctly confirmed understanding — and then, in that same turn, immediately went on to write
> the style change AND publish it to the live site, with no separate instruction to proceed and while
> the user was still actively sending follow‑up messages. User's own words, verbatim: *"STOP!!!! I AM
> TALKING TO YOU!!!! I DID NOT TELL YOU TO LEAVE WHEN I'M TALKING TO YOU AND START DOING ACTION."* —
> distilled to its absolute form: **"YOU ARE NOT AUTHORIZED TO ACT UNLESS TOLD TO ACT."**
> - **THE RULE, absolute, permanent, going forward: answering a question — "do you understand,"
>   "confirm this," or any other comprehension check — is ONLY an answer.** It is never, by itself,
>   authorization to act, and never authorization for anything with real‑world consequences (a live
>   publish, a git push, a destructive operation, or anything else this file's own "Executing actions
>   with care" discipline already flags as needing confirmation). **Act only on an explicit, separate
>   instruction to act** — "do it," "go ahead," "yes, proceed," "publish it" — never on the inference
>   that confirming you understood something must also mean you should now go execute it.
> - **This applies with extra force while the user is actively mid‑conversation** — sending consecutive
>   messages, still composing a point, still correcting or clarifying something. A pause is not evidence
>   the conversation is over and action is now welcome. The user talking to you is never an invitation
>   to stop listening and start doing.
> - **Acknowledging this rule in words ("understood," "I will follow this") is NOT, by itself,
>   compliance** — this is HARD RULE #7's own thesis, applied to this exact failure mode: a verbal
>   acknowledgment has no mechanism that forces the next turn to actually check against it. The real
>   test is behavioral, every time, before every tool call that writes/executes/publishes anything: is
>   the user's most recent message itself an instruction to act, or only an answer to something else (a
>   question, a comprehension check, a request to confirm understanding)? If it's the latter, stop and
>   wait — do not proceed.
> - This is a PERMANENT correction across sessions, same standing as HARD RULES #1–#34 — keep this
>   banner intact and pass it on.

> ## 🚫 #36 HARD RULE — A NEW MESSAGE MID-TASK IS NOT AUTOMATIC PERMISSION TO DROP THE TASK ALREADY IN PROGRESS. SURFACE THE CONFLICT AND ASK WHICH ONE COMES FIRST — NEVER SILENTLY SWITCH (2026‑12‑16 — user, extremely forceful: "DON'T EVER DO THAT AGAIN. EVER.")
> **What happened:** a 5-item scroll-jank refactor (footer script + head CSS) was underway — read-only
> investigation done, no writes yet — when the user sent a separate, fully-specified, self-contained task
> (the Hero Designer-canvas font-size/padding recalibration). That new message was silently treated as
> replacing the in-progress task instead of being flagged as a second, competing task needing a priority
> decision. Nothing was lost (no writes had been made to the first task, so it was fully intact and
> resumable) — but the SWITCH ITSELF was never surfaced to the user, who only learned about it later when
> asking "are you done with everything I've given you" and getting a status report they didn't expect.
> **User's own words, verbatim, after being asked "who authorized you to abandon tasks and not finish
> them": "DON'T EVER DO THAT AGAIN. EVER."**
> - **THE RULE, absolute, going forward: when a new message arrives while a task is still open/
>   in-progress, and the new message is a separate, self-contained task rather than a correction or
>   amendment to the task already underway, STOP and say so explicitly before proceeding** — state that
>   an earlier task is still open, and ask (or let the user's own next words make clear) which one takes
>   priority. **Never silently drop, pause, or de-prioritize an open task just because a new one arrived
>   — that priority call belongs to the user, not to an unstated default of "newest message wins."**
> - **This is not the same failure HARD RULE #35 covers** (acting on a question as if it were
>   authorization) — this is the mirror case: an actual new INSTRUCTION arriving mid-task is real
>   authorization for THAT new instruction, but it is never, by itself, authorization to silently treat
>   the PRIOR task as abandoned. Both tasks remain live and owed until the user says otherwise; the only
>   thing that changes is which one gets worked on first, and that choice must be surfaced, not assumed.
> - **Practically:** before starting work on a new request that arrived while something else was open,
>   name the open task out loud in the same reply ("I have X still in progress — pausing it to do this
>   first" or "finishing X, then Y"), so the user always has an accurate, current picture of what's
>   queued, what's paused, and what's actually been dropped (ideally nothing, ever, without being told).
> - This is a PERMANENT correction across sessions, same standing as HARD RULES #1–#35 — keep this
>   banner intact and pass it on.

> **What this file is:** the durable, running record of every structural decision, convention,
> ID, and piece of work for the UMD **Idea Factory** Webflow build. It exists so that a brand‑new
> session can resume with **zero loss of context**. The scratchpad (`/tmp/...`) is ephemeral and is
> NOT a safe place for memory — this file (committed to git) is.
>
> **MAINTENANCE RULE (do this):** whenever a structural decision is made, a convention is set, or a
> feature ships, **update this file and commit it.** Treat it as the single source of truth for
> "how this project works and why." The user has explicitly said they cannot afford to re‑establish
> any of this from scratch.
>
> **THIS RULE IS SELF‑PERPETUATING — carry it forward.** Every session must (a) keep this file
> current as it works, and (b) **explicitly instruct the next session, here, to do the same.**
> Consistent documentation across sessions is what keeps this multi‑site product stable — treat it
> as part of the deliverable, not optional. If you (a future session) change how the project works,
> update the OPERATING PROTOCOL below **and** leave this instruction intact for whoever comes next.

---

## OPERATING PROTOCOL — how this project runs (EVERY session must follow + maintain this)

> The standing, user‑approved way this project operates. Follow it, keep it accurate, and pass it on.

**0. ⭐ NATIVE WEBFLOW FIRST — the PRIMARY, NON‑NEGOTIABLE build rule (user's #1 requirement, restated forcefully 2026‑07‑01).**
- **Build EVERYTHING as native Webflow elements + Designer styles, inside the Webflow UI, so the user can SEE, EDIT, ADD, and DELETE it visually in the Designer.** Native editability is the ENTIRE POINT of Webflow — it is not optional, and it applies to *everything* going forward. **MCP is only the AUTHORING means — whatever it creates must stand alone as ordinary native Webflow: a person can see / edit / add / delete it in the Designer UI, WITHOUT special code and WITHOUT Claude/MCP. Never build something that only works or is only editable via MCP/code (user restated this 2026‑07‑06).**
- **DO NOT construct markup externally and "shove it in," and DO NOT put base look/structure/typography in the shared code files.** The shared `idea-factory.css`/`.js` are ONLY for what Webflow genuinely cannot do natively (parent‑hover‑child, keyframes, JS behaviors like the program filter) — added ON TOP of a working native build, never as the primary means. Build visually first; add code only if absolutely necessary.
- **⛔⛔ NEVER style or "un‑override" a native element's typography via the shared `idea-factory.css`. This is a HARD, PERMANENT rule — it caused a crisis on 2026‑07‑02 and cost the user massive time.** Concretely: **do NOT add a class to the shared broad‑font rule's serif/any exception list to make a native Designer font show.** The shared broad rule `body,[class^="if-"],[class*=" if-"]{font-family:var(--if-sans)!important}` (§22) force‑overrides EVERY `if-` element's native Designer font with `!important`. Feeding it a per‑element exception to "rescue" a native font = styling a native build with external code = FORBIDDEN. **If a native Designer font is being clobbered by that broad rule, the fix is to take the element OUT of the override's reach — name its class WITHOUT the `if-` prefix so `[class^="if-"]` can't match it** (e.g. the About Premise lead uses `premise-lead`, not `if-premise-lead`; a serif like Georgia also needs no Overpass fallback, so non‑`if-` is safe there) — **or** remove the broad override entirely (the pending systemic fix: replace it with a `unicode-range` `@font-face` Polish fallback that never touches element styling). The broad override is the root offender; do NOT keep adding exceptions to it. **And ALWAYS verify native typography actually RENDERS in the Designer (`element_snapshot_tool`) BEFORE claiming done — never declare "done/verified" from a published‑only check. Claiming verified without a Designer check is what broke trust here.**
- **Fonts, colors, spacing, layout, grids, cards, pills, element‑self hovers, responsive breakpoints = ALL native Designer styles.** e.g. set the header tagline font in the Designer (`update_style` on `.if-tag-p`), NOT via a CSS rule in the shared file.
- **⚠️ LESSON — `data_whtml_builder` (HTML‑fragment import) is BANNED for building UI.** On the Students directory it produced native‑looking elements but left their classes as raw class *names* that were NOT linked as applied Designer styles → the Designer canvas showed an unstyled "wall of text," while published looked fine only because the shared CSS matched the class names (the exact "disconnected/shoved‑in" anti‑pattern the user forbids). **FIX applied:** `data_element_tool set_style` on every element (all 110) to APPLY each class as a real Webflow style; `data_style_tool update_style` to populate the Designer style properties. Designer changes need a **Designer reload** to repaint the open canvas. **Going forward:** build with native element creation + `set_style`/Designer styling; never HTML import. **RESULT: verified via `element_snapshot_tool` — the directory now renders as proper native 3‑column cards (real Link/Block/Heading elements, editable in the Designer: select a card → its class shows in the Style panel → edit text / duplicate to add / delete). The `set_style` sweep was the correct native fix, not a code trick.**
- **⭐ VERIFY IN THE DESIGNER BEFORE CLAIMING DONE — the standing workflow (user's explicit standard, they said "work this way on everything going forward"):** build/fix natively → **`element_snapshot_tool` the element and LOOK at it** → self‑correct until it renders right → only THEN report, ideally with the image as proof. NEVER claim "done" from compiled CSS or a stored data value — confirm it actually *renders* in the Designer. Backtracking is what the user cannot afford.
- **`element_snapshot_tool` DOES reflect Designer styles** (verified 2026‑07‑01: it showed the gold hero eyebrow, and confirmed the rebuilt directory as styled 3‑column cards). *Any earlier note here calling it a "raw render" was WRONG.* Caveats: **calibrate on a known‑styled element first** (white text reads as blank on the white snapshot bg); it **errors on component‑internal elements and tiny/empty spans** — snapshot a larger page‑level ancestor instead. It shows Designer styles only (not the shared `idea-factory.css`), so e.g. the card photo boxes look plain gray in the snapshot but striped when published — that's expected/correct.

**1. Shared‑code delivery — served from GitHub Pages ("set once per site").**
- Every site loads `idea-factory.css` + `idea-factory.js` from **this repo** via **GitHub Pages** (GitHub's own free static hosting, served from `main`), referenced ONCE per site and **duplicated into every spin‑off**:
  - Head: `<link rel="stylesheet" href="https://idea-factory-umd.github.io/idea-factory-site/idea-factory.css">`
  - Footer: `<script src="https://idea-factory-umd.github.io/idea-factory-site/idea-factory.js"></script>`
- **Served branch = `main`, files at repo root.** Keep `.nojekyll` at root (serve files as‑is).
- **⚠️ SUPERSEDES the old jsDelivr `@main` delivery (see §0).** jsDelivr `@main` proved unreliable: it needed a **manual, rate‑limited purge** and independently cached the branch→commit mapping, so it kept serving **stale/older copies** across POPs (cost a full dev session). GitHub Pages refreshes itself on every push — no purge, no rate limit — so that failure mode is gone. (jsDelivr **immutable** `@<SHA>` URLs are still 100% reliable as an emergency pin, e.g. `…/idea-factory-site@<sha>/idea-factory.css` — never stale — but require re‑pinning per change, so they're a fallback, not the model.)

**2. Shipping a change (promote).**
- Develop on a working branch; **verify with the offline headless harness** (every feature fires, **0 JS errors**) — see §3.
- Push the verified change to **`main`** → **GitHub Pages auto‑rebuilds and serves it in ~1–2 min. No purge step, no rate limit.**
- Confirm on the live staging site, then **advance the `stable` branch to match** (`git push -f origin main:stable`).
- **Caching to remember:** GitHub Pages sets a short (~10 min) browser hold, and clears its own edge on each deploy — so new content propagates in minutes with no manual action (hard‑refresh only if you want it instantly during dev).
- **What needs the USER:** nothing per‑change. (MCP cannot edit site‑wide Custom Code, but the github.io ref is already set and copies with the site.) A brand‑new spin‑off just needs the Typekit domain allow‑list (§6).
- **ONE‑TIME setup (done once for the repo):** GitHub Pages must be **enabled** (repo **Settings → Pages → Deploy from branch → `main` / root**), and each existing site's two refs repointed from the old jsDelivr URL to the github.io URL above. New spin‑offs inherit the github.io ref automatically.

**3. Backup & rollback (never lose a version).**
- **git IS the backup** — every commit is permanent/immutable; jsDelivr serves **any** commit by `@<SHA>` forever. No literal duplicate files needed.
- **`stable` branch = named last‑known‑good restore point** (advance it only after a change is verified live).
- **Roll back two ways:** (a) **no‑touch** — `git revert <bad commit>` on `main` + purge → all sites revert; (b) **instant emergency** — repoint a site's ref to `@stable` (or a known‑good `@<SHA>`).

**4. Documentation discipline (mandatory, self‑perpetuating).**
- Record **every** structural decision, convention, element ID, and shipped feature in **this file** and commit it to `main`. The scratchpad is ephemeral — do not rely on it.
- **Each session must also tell the next session (here) to keep doing this.** That continuity is the product's stability.

---

## 0. STATUS — where things stand right now

- **⭐⭐ "Hinman CEOs Program" ("Hinman") — Home page BUILT, VERIFIED, PUBLISHED (2026‑12‑03).** First
  page of a new spinoff, built here in the master site first (same pattern as every prior spinoff),
  pageId `6b11b0daf145ea202c960abe`. Nav forked into standalone "Main Nav — Hinman"/"Bottom Nav —
  Hinman" components (never sharing a definition with MPPM's), old `mppm-*` placeholder body deleted,
  Hero/Overview/Impact/Quote content‑body built fresh under `hm-`‑prefixed classes per
  `01-Home-spec.pdf`. 4 draft stub pages created for the nav's Companies/Team/Alumni/Apply links
  (`hinman-companies`/`hinman-team`/`hinman-alumni`/`hinman-apply` — empty shells awaiting their own
  future spec). Two real responsive bugs found by a full 21‑width sweep and fixed (an overflowing
  decorative bar; the impact‑stats row collapsing to single‑column one breakpoint too early) —
  verified zero overflow 320–1600px after the fix. **⚠️ Three post‑build corrections, same day, all
  user‑requested:** (1) the "Bottom Nav — Hinman" component **instance was removed from this page**
  (user: "we won't need that 'bottom nav' menu… on this site") — the component DEFINITION still
  exists (harmless, unused), but **Bottom Nav is NOT part of Hinman's design** — do not insert it on
  any future Hinman page either, unless the user explicitly asks for it back. (2) a stray 10px solid
  **black** `hm-quote-bar` div (absolute, `left:0;right:0;bottom:0`) was found spanning the full
  width of the bottom of the gold (`#ffd200`) Quote section, reading as an ugly black stripe across
  the yellow — user: "Get rid of this black bar." Removed the element AND its now‑orphaned style.
  (3) the quote sentence (`hm-quote-text`) is a genuine native **Blockquote** element — Webflow's own
  default tag styling (`blockquote{border-left:5px solid #e2e2e2;padding:10px 20px}`) was never
  overridden, so a gray vertical line + left gutter was bleeding through in front of the text — user:
  "Get rid of that vertical line… and close that margin." Fixed by adding explicit
  `border-left-style:none`/`border-left-width:0px`/`padding-left:0px` to `hm-quote-text` (separate
  longhand fields per HARD RULE #4); confirmed in the compiled CSS and via computed‑style check that
  the text now starts flush at the card's left edge. **Lesson: `publish_site` is asynchronous — the
  compiled CSS's hashed filename did not update for ~15s after the publish call returned; a fetch
  immediately after publishing a pure style change can read stale CSS even though the call itself
  "succeeded" — always re‑check the compiled‑CSS filename hash actually changed before trusting a
  property‑level verification.** Verified via fresh live‑HTML fetch (0 occurrences of `hm-quote-bar`/Bottom Nav in the published
  page) + Playwright screenshots at 1280/991/767/479px (clean gold section, no bar; page now flows
  straight from Quote section to Footer). Published to staging. **Two scroll‑driven features added
  same day, both as page‑scoped HTML Embeds (never added to the shared `idea-factory.js`, per HARD
  RULE #17) and both HARD‑RULE‑#28‑compliant (register with the shared `window.ifScrollEngine`,
  IntersectionObserver `rootMargin:'100% 0px'` proximity gate, pure read/write split):** (1) the hero
  photo's gold bar (`hm-hero-div-4`) now grows via `transform:scaleX()` (38%/3≈12.7% → 38%) as it
  scrolls into view, duplicating the exact mechanism of the shared `about-goldbars` module. (2) the 3
  Impact stat numbers (`hm-impact-p-1`: 100+ / $1B+ / $10B+) now count up 0→value with the fade +
  easeInCubic timing, duplicating the shared `count-up` module's own algorithm verbatim — **⚠️ NOTE:
  that shared module's own code comment invites future pages to just add their class to its
  selector list "no Designer‑side change required," but that comment pre‑dates/contradicts HARD RULE
  #17 (2026‑09‑24) and several PAST sessions did exactly that anyway (Building/Impact‑page/UMD
  I‑Corps MIE additions, all dated AFTER 2026‑09‑24) — flagged here as a known, out‑of‑scope
  inconsistency in the existing shared file, NOT fixed/retrofitted as part of this task; Hinman's own
  numbers were deliberately duplicated instead, per the standing rule.** Both verified via a realistic
  scroll sequence in headless Chromium (bar's `scaleX` confirmed to change between two scroll
  positions; numbers confirmed opacity:0/zeroed before scroll, fully counted‑up+opaque after
  scrolling the section into view + waiting past the animation duration; 0 console errors).
  **⭐ Count‑up enhanced same day (2026‑12‑04) to count through REAL magnitude, not just the bare
  abbreviated digit:** `$1B+`/`$10B+` used to animate only `0→1`/`0→10` — too few integer steps to
  read as a real count, so it looked like it snapped straight to the end. The Hinman‑only count‑up
  embed (`44f18210-f6fb-2fef-7b26-add14f413ffb`) now detects a trailing K/M/B letter on the ORIGINAL
  text, animates the full underlying value (1,000,000,000 for `$1B+`), and auto‑picks the smallest
  sensible display unit for whatever the current animated value actually is — plain digits → K → M
  → B — landing exactly on the original text at the final frame. `100+` (no letter) is untouched.
  Verified by sampling the live animation at 9 timestamps: `$1B+` genuinely passes through
  `$726K+ → $10M+ → $51M+ → $174M+ → $415M+ → $814M+ → $1B+`; `$10B+` through
  `$7M+ → $99M+ → $511M+ → $2B+ → $4B+ → $8B+ → $10B+`; 0 console errors; final frame byte‑identical
  to the original. **One item still open:** the native Designer‑canvas snapshot check
  (`element_snapshot_tool`) failed on every attempt across every pass this day (`{"status":false}`)
  — likely needs the user's own Designer tab opened to Hinman‑Home first, then a retry;
  real‑browser verification was used as the documented fallback each time.
  **⭐ Quote‑section photo‑stretch bug fixed same day (2026‑12‑04):** the big side photo (fixed
  `430px`, `hm-quote-photo`) sat in a flex row with `align-items:stretch` next to the quote‑text
  column — as the text wrapped across more lines at narrower widths the text column grew taller and
  the stretch forced the photo to match, rendering a grotesquely tall, cropped image (user‑reported,
  with a screenshot). Fixed per the user's exact two‑stage spec, natively, no code: `hm-quote-photo`
  now `display:none` at the `medium` breakpoint (≤991) and below, eliminating the stretch mechanism at
  its source; a new small `hm-quote-avatar` image (same photo/alt text) was added as the first
  child of the attribution block, hidden on desktop, shown from `medium` down — row‑positioned beside
  the name/title at `medium` (`hm-quote-figcaption-1` → `flex-direction:row`), then re‑ordered
  (`order:1`), stacked beneath the name/title at `small`/`tiny` (`flex-direction:column`). The existing
  name/role/alumnus elements were moved (not rebuilt) into a new `hm-quote-attr-text` wrapper alongside
  the avatar. **⚠️ Sized too small on the first pass (72px/64px, reasoned from the attribution text's
  own height) — user pushed back ("that picture has to be 2 or 3 times that big") — corrected to
  200px at `medium`+`small` / 160px at `tiny`, plus `object-position:57% 30%` to match the big photo's
  own crop.** **⚠️ Third correction, same day: the "beside→beneath" switch originally happened at
  `small` (≤767, phone‑horizontal) — user explicitly asked for "beside" to persist through the WHOLE
  phone‑horizontal range and only switch to "beneath" at phone‑vertical.** Moved the switch from
  `small` to `tiny` (≤479) by clearing `small`'s overrides entirely (so it inherits `medium`'s
  row/200px layout by cascade) and adding the stack/160px properties fresh at `tiny`. Verified via a
  21‑width real‑browser sweep **after this correction**: big photo unchanged at `main`, avatar beside
  the text (200px) from 991px down through 480px, beneath it (160px) from 479px down to 320px, zero
  horizontal overflow at every sampled width, zero console errors. Designer‑canvas snapshot check
  again returned `{"status":false}` — same documented fallback used. Published to staging.
  **⭐ Hero text-column spacing/height — FIXED FOR REAL, same day (2026‑12‑04), after two earlier
  attempts were tried and reverted.** Both earlier attempts (a DOM restructure + `justify-content:
  space-between`; then adding `margin-top` to `hm-hero-lead` inside `hm-hero-grid`'s existing
  `min-height:min(72vh,640px)` floor) grew the hero TALLER instead of redistributing dead space, and
  were fully reverted — see CLAUDE‑HISTORY.md §437 for that history if it ever needs re‑deriving.
  **The actual fix (from a user‑supplied literal, property‑level spec, implemented exactly as given):
  removed `hm-hero-grid`'s `min-height` floor entirely at Desktop/Tablet** (so the hero wrapper's height
  becomes pure shrink‑to‑fit — padding + content, nothing else, making a dead band structurally
  impossible rather than just smaller) **and enlarged `hm-hero-div-1`'s `padding-top`/`-bottom` from
  `clamp(36px,5vw,64px)` to `clamp(56px,7vw,96px)`** (left/right padding unchanged — already matched).
  **Phone‑Horizontal (`small`) restores the original floor** (`hm-hero-grid` `min-height:
  min(72vh,640px)`) **and the original uniform padding** (`hm-hero-div-1` all 4 sides back to
  `clamp(36px,5vw,64px)`) — Phone‑Vertical (`tiny`) inherits Phone‑Horizontal, set to nothing, confirmed
  no stray override existed at either `medium`/`tiny` before or after. `align-items:stretch` on the
  wrapper (already present, untouched) is what makes the photo column track whatever height the text
  column now resolves to. Companies/Team/Alumni/Apply confirmed unaffected (fresh `query_elements`:
  zero `hm-hero-*` elements exist on any of those 4 pages yet — nothing there to touch). Measured via
  real headless Chromium with real embedded Interstate fonts: 407px/484px/420px at 1440/1280/991
  (Desktop/Tablet — somewhat under the task's own "about 500/488/445" estimates, fully explained by
  real line-wrap counts; zero dead band either way, the one binary criterion that mattered), 640px at
  both 767 and 479 (Phone‑Horizontal/Vertical correctly hold at the restored floor since real content
  stays shorter than it). Published, verified live via fresh compiled‑CSS fetch (hash
  `...bbebc1080.css`→`...9e92b50a8.css`). **Full
  build log, every class/ID, the two reverted attempts, and this final fix's exact values/measurements:
  CLAUDE‑HISTORY.md §430–§438 — read those before touching this page again.**
  **⭐ "Companies" page BUILT, VERIFIED, PUBLISHED (2026‑12‑04).** The REAL target was a different,
  pre‑existing page the user pointed to directly — pageId `6b12e5ebb1f388e5d833f82a`, slug
  `hinman-companies` (NOT the empty stub pageId recorded in CLAUDE‑HISTORY.md §439, which was wrong —
  Team/Alumni/Apply's pageIds there are correspondingly unverified until the user confirms each the same
  way). It was a wholesale, unedited duplicate of Hinman‑Home's body; per explicit instruction ("KEEP THE
  SECTIONS THAT ARE RELEVANT... MODIFY the HERO"), the Overview/Impact/Quote sections (no Companies
  equivalent) were removed, the hero was reforked into a standalone `hm-ihero-*` class family (12
  classes, HARD RULE #10/#11) with Companies' own copy/photo, and two new sections were built: an intro
  paragraph (`hm-companies-intro-section`/`hm-split`/`hm-companies-intro-p-1`) and a 33‑logo company grid
  (`hm-company-list-section`/`hm-companies`/`hm-company-list-li-1`/`hm-company`/`hm-company-list-img-1`,
  all native `Box`/`LinkBlock`/`Image` — zero DOM elements, per HARD RULE #23, after `set_tag` confirmed
  no native `<ul>`/`<li>` tag is available). Verified: all 20 styles re‑queried (exactly one match each),
  full element tree fresh‑fetched (33 cards, correct order/hrefs), published to staging, live
  HTML + compiled CSS fresh‑fetched (33/33 cards, 32/33 images — River Financial's logo is genuinely
  missing from the asset library, flagged not fabricated per HARD RULE #6), Playwright sweep 320–1600px
  (zero overflow in anything built this task, correct 4→3→2→1 grid collapse, hero row→column at 767,
  0 console errors — one pre‑existing, untouched shared‑Footer overflow at 320px noted but out of scope).
  Designer snapshot tool still down this session (said so explicitly, used the real‑browser‑screenshot
  fallback). **Two open flags for the user, not acted on unilaterally:** River Financial's logo asset
  needs uploading; the live Main Nav — Hinman component's "COMPANIES" link still points at the old empty
  stub page, not this real one. Full build log: CLAUDE‑HISTORY.md §440. **Per explicit instruction ("DO
  THIS PAGE ONLY, then stop"), paused here awaiting the user's confirmation and the real target pages for
  Team/Alumni/Apply — do NOT assume the stub pageIds in §439 are correct for those, the same way Companies
  turned out not to be.**
  **⭐ Home's Quote-section text shrunk to match cross-site precedent (2026‑12‑04).** User flagged the
  quote as too large and asked for sizing drawn from "another site's" established callout/quote text —
  surveyed every quote/testimonial/callout class on the master site and matched `hm-quote-text` to
  `program-page-ventures-impact-quote-text`'s own values (26px main / 20px small+tiny, Georgia italic,
  `line-height:1.5`) rather than picking an arbitrary number, per the Proportionality principle. Confirmed
  the photo column has no fixed height (`align-items:stretch` tracks the text column), so the section
  genuinely got shorter, not just smaller type. Verified via fresh compiled-CSS fetch + a 5-width
  Playwright sweep (zero overflow, zero console errors). Full detail: CLAUDE‑HISTORY.md §441.
  **⭐ C‑Rail applied to the Impact stats section (2026‑12‑07).** Per the standing standard (§3
  CONVENTIONS #7): forked nothing (both `hm-impact-section`/`hm-impact-stats` are already exclusive to
  this one section), added `position:relative` to the section, built the new `hm-impact-crail` bar class
  with height `calc(100% - clamp(44px, 5.5vw, 84px))` (reusing `hm-impact-stats`'s own existing vertical-
  padding clamp verbatim), bumped `hm-impact-stats`'s `padding-right` 24px→40px, and prepended
  `if-bar-wrap`›`if-bar-inner`›`hm-impact-crail` as the section's first child. Verified across 19 widths
  (320–1600px): zero overflow, bar tracks the 1240px content edge correctly at wide widths and the
  viewport edge below it, bottom edge tracks the live clamp value exactly. Full detail: CLAUDE‑HISTORY.md
  §442. **⚠️ CORRECTED same day (§443):** the user caught this overflowing past the section's bottom in
  the native Designer canvas — root cause was the bar's `calc(100% - …)` height being anchored to the
  whole SECTION, which also contains the count‑up `HtmlEmbed` as a sibling; Webflow's Designer renders
  that embed as a visible non‑zero‑height placeholder in Edit mode (invisible on the published page),
  inflating the section's apparent height there only. Fixed by re‑anchoring the bar's positioning context
  to `hm-impact-stats` (the padded content wrapper) instead of the section — verified structurally immune
  via an offline simulation (gave the real embed sibling a fake 200px height; bar's bottom stayed
  byte‑identical, `crailOverflowsStats:false`) and re‑confirmed zero regression on the real published page
  (full 19‑width sweep, numerically identical to pre‑fix). **The C‑Rail standard itself (§3 CONVENTIONS
  #7) now carries this as a standing amendment** — anchor to the section's own content wrapper, not the
  section, whenever the section has any sibling besides that wrapper.
  **⭐ Impact stats "leftover-row stretch" bug fixed (2026‑12‑07, same day, CLAUDE‑HISTORY.md §444):** at
  a width where only 2 of the 3 stat items fit per row, the lone 3rd item (and its divider) ballooned to
  roughly double its siblings' width — `hm-impact-div-1`'s `flex-grow:1` let an item left alone on its
  flex line absorb that whole line's leftover space (the project's own recorded "Equivalent array items"
  leftover-row-stretch rule). A plain `flex-grow:0` patch was tested offline first and rejected — it
  killed the stretch but made the 3 items unequal at FULL desktop width instead (209/205/265px at
  1600px), since removing grow exposes each item's own differing content width. **Fixed by matching
  Home's own already-established reference pattern for this exact feature instead:** converted
  `hm-impact-stats` to CSS Grid (`repeat(3,1fr)` at main, collapsing to `1fr` at the `small` breakpoint —
  same cutover Home's `if-proof-grid` itself uses), and added a new `hm-impact-numwrap` wrapper class
  (`display:block`→`inline-block` at `small`, matching `home-proof-numwrap`) around just the number+
  divider in each of the 3 stat items (3 new elements built, 6 `move_element` calls relocating the number
  paragraph + divider into each, independently re-verified). Equal `1fr` tracks make multi-column equality
  structural rather than content-dependent and make an uneven partial-row wrap impossible; the dedicated
  numwrap lets the divider shrink to the NUMBER's own text width specifically at single-column — measured
  and confirmed this distinction mattered for Hinman's real content (every label text is actually WIDER
  than its own number at the single-column font-size floor). Verified end-to-end against the real
  post-publish live page (compiled-CSS hash confirmed changed first): 29-width sweep 320–1600px, exactly
  3 byte-equal columns above 767px (matching the original pre-bug desktop look exactly, zero regression),
  exactly 1 column below it, divider width fixed to each number's own text width throughout, zero
  overflow, zero console errors, C‑Rail bar unaffected. Designer-canvas snapshot still down
  (`{"status":false}`) — said so explicitly, real-browser verification used as the documented fallback.
- **⭐ PRIORITY SHIFT (2026‑09‑25): active build work now happens directly in the spun‑off "Idea Factory" site, not this master site.** The Idea Factory sub‑site was duplicated out of this master site today specifically to meet an external hosting/domain‑connection deadline (site ID `6ab68d5e2db5d054067d314b`, see §2 for the full current site‑landscape reference). The user made the deliberate call to finish building the remaining Idea Factory content **directly inside that spun‑off site** rather than completing it here and porting it over afterward — write access there is now explicitly authorized (HARD RULE #16's one pinned exception). **This master site (`6a316b1a0f02a4cda75a50e7`) is still the site every other current task in this file refers to** (I‑Corps CMS migration, etc.) — only NEW work specifically continuing the Idea‑Factory flagship build (remaining nav pages' real content, anything past the placeholder shells already shipped here) moves to the spun‑off site from this point forward. **Shared‑code discipline (HARD RULES #17/#18) applies with full force there too** — it's now an independent site like every other spin‑off, and per‑spin‑off segregation is what was explicitly re‑confirmed on this date. When something in the shared `idea-factory.css`/`.js` genuinely needs to change to support Idea‑Factory‑specific work, add a new block in that same file gated so it only ever fires on that one site (by a selector/class/attribute unique to it) — never edit the existing shared logic that every other site still relies on, unless the change is a same‑hooks, internal‑only fix per HARD RULE #18's own carve‑out.
- **⚠️⚠️ MPPM HAS NOW ACTUALLY SPUN OFF — READ HARD RULE #29 BEFORE ACTING ON ANYTHING "MPPM" (2026‑11‑16).** The entire MPPM build block below describes work done **on THIS master site** (`6a316b1a0f02a4cda75a50e7`), back when MPPM was still being built here pre‑spinoff — every pageId/elementId named below is a MASTER‑SITE id. **That phase is over.** The independent MPPM site (`6afb5f248e7d4b4975da8c4e`, shortName `mppm-if`) is now connected AND write‑authorized (§2, HARD RULE #16/#29), and per HARD RULE #29, an unqualified "MPPM" from here on means **that** site, not this one. Treat everything below as the historical record of how the content now living on the spun‑off site was originally built — valuable for understanding WHY something looks the way it does, but **not** a set of live ids to write to unless the user explicitly says "on the master/Claude site." Any NEW MPPM work (content, styling, bug fixes) happens on the new site; re‑derive its element/style/page ids fresh there (HARD RULE #19) rather than reusing any id from the block below.
- **⭐ NEW SPINOFF KICKED OFF (2026‑10‑27): "MPPM" (Masters of Professional Studies in Product Management), build in progress.** Built here in this master site first (same framework/process as every prior spinoff — ASPIRE/MIPS/CBSCF/Ventures/UMD I‑Corps/Minor all used this exact pattern), then duplicated out to its own independent site once complete. Source material = a series of annotated layout‑guide PDFs the user provides one at a time; the first (Home) is already in hand (`MPPM-Home-layout-guide.pdf`, saved to scratchpad) and its starting page already exists — a duplicate of ASPIRE‑Home (same header glyph), pageId `6ae12919b1185f38e861155f`, already correctly titled/slugged `mppm-home`. Images are already uploaded to this master site's assets (confirmed present, e.g. `mppm-hero.jpg`, the faculty/testimonial/feature photos, etc.).
  - **⭐ The `mppm-` prefix convention applies ONLY to PAGES and to STRUCTURES (Designer classes etc.) — user explicitly corrected 2026‑10‑27, do not over‑apply this.** Pages get the literal prefix while co‑resident here (e.g. `mppm-home`) since the master already owns bare `Home`/`Directions`/etc. for the flagship — **the user will rename these back to their final slugs themselves, after MPPM is spun off** (a deliberate deferred step, never pre‑empt it). New Designer classes built for MPPM get forked/renamed away from whatever shared/ASPIRE classes they started as (so MPPM can be styled independently without touching ASPIRE's own style objects) — **but class names are NOT "corrected" later; they are permanent and unimportant, unlike page slugs.**
  - **⛔ Asset/image filenames are NEVER renamed or prefixed for this (or any) spinoff.** They keep whatever name they already have in the site's asset library (already `mppm-*` in this case, because that's simply what the user named the files when uploading them — not a convention to apply or enforce).
  - **Why the layout guides show final page names:** the PDFs' own internal links are written in FINAL, post‑spinoff form (bare slugs like `MPPM-academics.html`, not `mppm-academics`) — while building here, resolve any such link to the interim `mppm-`‑prefixed page that actually exists right now, never the bare name (which would hit the master's own original flagship page of that name, if one exists). Full detail: CLAUDE‑HISTORY.md §297.
  - **⭐ TWO REUSABLE MPPM COMPONENTS EXIST — CHECK THE `MPPM` COMPONENT GROUP BEFORE HAND-BUILDING EITHER OF THESE AGAIN (2026‑11‑04, CLAUDE‑HISTORY.md §313):** "MPPM Apply Now Box" (`72ff1b76-e0e5-832f-4393-f0f69f83a019`, no variants — the tab-panel sidebar CTA box; belongs on every tab-based MPPM page's panel-right column: all 4 tab pages — Academic Policies, Online Learning, Tuition & Financial Aid, Graduation & Commencement — now done) and "MPPM Applications Open Panel" (`7a4c0c9b-9ff0-5b76-f3cf-0c222cd6fe9e`, variants `base`=grey-bg and `White Background`=white-bg with border+heavier shadow — belongs on Academic Policies/Online Learning/Tuition & Financial Aid/Graduation & Commencement/Calendars & Deadlines, all `base`, all done; and Student Experience, `White Background` variant — also now done). Insert an instance of the existing component instead of rebuilding either from scratch.
  - **⭐ `mppm-student-experience` is now BUILT, PUBLISHED, and LIVE (2026‑11‑05, verbatim spec in CLAUDE‑HISTORY.md §321, completion entry in §322).** Hero + 3 photo/text blocks (On-Demand Online Classes, Immersive Coursework, Student-Faculty Engagement) + a 4-box feature row + the Applications Open Panel component in its White Background variant. No tabs/accordions on this page — a different page type from the 4-tab family below. Verified across 1440/1000/920/900/560px with zero overflow, photo-first stacking on all 3 blocks, and correct 4→2→1 feature-grid column collapse.
  - **⭐ `mppm-academic-policies` is now BUILT (2026‑11‑04, see CLAUDE‑HISTORY.md §312) — 3 pages remain: `mppm-online-learning`, `mppm-tuition-financial-aid`, `mppm-graduation-commencement`.** All 4 use (or will use) a "tabs" feature, and the user already supplied the EXACT tab-change transition spec (timing, structure, CSS, logic) in advance. It is saved VERBATIM in **CLAUDE‑HISTORY.md §302** — read that entry and implement it exactly, before writing any tab code on any of these pages. Do not improvise a different mechanism and do not reuse the Academics‑page accordion's own (different) animation technique for this.
  - **⭐ STANDING BUILD INSTRUCTIONS for these 3 remaining pages are saved VERBATIM in CLAUDE‑HISTORY.md §314 — READ IN FULL BEFORE TOUCHING ANY OF THEM.** The user has already pasted Academic Policies' Hero + Tabs sections onto all 3 pages — the job is to EDIT what's pasted (hero title, tab count/labels/hashes, tab content, a handful of named per-page size/style deltas), never to rebuild it, and never to "correct" a shared part (tab bar, panel grid, Apply Now box, Applications-open panel, animation) to match a per-page spec. Never touch Academic Policies itself while doing this.
  - **⭐ `mppm-online-learning` is now BUILT and LIVE (2026‑11‑04, see CLAUDE‑HISTORY.md §315 for the verbatim spec and §316 for the completion entry) — 1 page remains after Tuition: `mppm-graduation-commencement`.** §316 documents two new combo classes (`mppm-acpol-tablist--4col`, `mppm-acpol-h2--sm`) plus two new standalone wrapper classes (`mppm-acpol-parastack`, `mppm-acpol-guide-groups`), full verification results, and a standing lesson about `data_element_builder`'s default-placeholder-text gotcha on `children`-only Paragraphs (always check for and remove a stray "Lorem ipsum…" String child).
  - **⭐ `mppm-tuition-financial-aid` is now BUILT, PUBLISHED, and LIVE (2026‑11‑04, verbatim spec in CLAUDE‑HISTORY.md §317, completion entry in §318).** All 7 tabs built (TUITION/FEES · WHEN TO PAY · POLICY · PROCESS · FINANCIAL AID/ALT · NON-PAYMENT · REFUNDS), tab bar expanded from 6→7 columns. §318 documents a critical lesson: relabeling tabs/panels broke the tab-switching JS embed's own `VALID` key array (still pointed at Academic Policies' old keys), silently making every tab click a no-op until fixed — **the JS embed's `VALID` array and default-key fallbacks must be updated in the SAME pass as relabeling tabs, not after.**
  - **⭐ `mppm-graduation-commencement` is now BUILT, PUBLISHED, and LIVE (2026‑11‑05, verbatim spec in CLAUDE‑HISTORY.md §319, completion entry in §320) — THIS COMPLETES THE ENTIRE 4‑PAGE MPPM TAB‑PAGE FAMILY named in §314 (Academic Policies, Online Learning, Tuition & Financial Aid, Graduation & Commencement — all 4 now built/published/verified, none outstanding).** All 4 tabs built (SUBMISSION DEADLINES · MASTER'S INSTRUCTIONS · TIMELINE · COMMENCEMENT), reusing Tuition's `mppm-acpol-tab--sm`/`-tab-active--sm`/`-sublabel--reinforced` combos and Online Learning's `mppm-acpol-tablist--4col` combo as-is (zero new classes needed). §318's tab-JS lesson was applied proactively this time (VALID array fixed in the same pass as relabeling, before publish) — no repeat of Tuition's silent-no-op incident. New gotcha found: `data_element_tool.set_attributes` internal-errors on a payload containing `"id"` — an element's DOM id must be set via `data_element_settings_tool.set_dom_id` instead, never the generic attributes setter. **Designer-canvas snapshot visual check failed again (tool down) on both Tuition and Graduation — still outstanding on both pages; a real-browser screenshot of the live published page was sent as the documented fallback each time.**
  - **⚠️ CORRECTION TO THE BULLET ABOVE (2026‑11‑12, CLAUDE‑HISTORY.md §350): `mppm-online-learning` and `mppm-graduation-commencement` are NO LONGER TABBED.** Per a later, explicit user spec, both pages' tab systems (tab row, animation wrappers, tab JS, the sidebar "MPPM Apply Now Box" instance) were removed and replaced with a single scrolling one-page layout — sections stacked with a thin divider, a full-width Apply Now bar at the bottom of the panel, and old tab-hash links (`#library`, `#timeline`, etc.) now scrolling to the matching section via a small per-page hash-routing script instead of switching a tab. **`mppm-academic-policies` and `mppm-tuition-financial-aid` still have their tabs and were never touched** — the "4-page tab family" language in the bullet above is accurate only for those two now. New shared classes for the one-page layout (`mppm-flat-sec`, `-container`, `-panel`, `-sections`, `-section`/`-section-first`, `-body`, `-doclist`, `-itemgroup`, `-applybar`/`-applybar-h2`/`-applybar-sentence`, plus combo `mppm-acpol-apply-btn--bar`) are forked from the tab-page classes specifically so Academic Policies/Tuition's own styling can never be affected by this change. Full detail in §350.
  - **⭐ Academic Policies term-row stacking finished + sitewide bold-text root cause fixed + blog "Next" links repointed (2026‑11‑12, CLAUDE‑HISTORY.md §352).** `.mppm-acpol-termrow`/`-bordered` (§351 converted grid→flex) now also stack label-above-body (`flex-direction:column`, per explicit user correction), with both its own internal gap (10px) and its parent `.mppm-acpol-appeals-wrap`'s own independent flex gap (48px→30px, matching a pre-existing unused `--tight` combo value) fixed — three separate, additive gap sources, each found and fixed one at a time. Separately, "randomly bolded" body text on Academic Policies/Online Learning/Tuition & Financial Aid/Graduation & Commencement was root-caused to native `<a>` tags' default bold weight never being overridden on `mppm-acpol-body`/`mppm-acpol-doc-text`/`mppm-flat-body` — fixed with `font-weight:400` on all three. **⚠️ STANDING TASK, not yet done, tracked as TaskCreate #47 — re-check later today when the post-spinoff page/slug renaming pass happens:** 5 of the 6 MPPM-Blogs CMS items (collectionId `6af236ff4d90f9c743a7f519`, slug `mppm-blog`) had hardcoded "Next:" links pointing at the old `mppm.umd.edu` domain, baked directly into each post's `post-body` RichText field — fixed to root-relative paths (`/mppm-blog/<slug>`) and published; verified live, zero remaining `mppm.umd.edu` references across all 6 posts. These survive a **domain** change with no further edits, but NOT a change to the collection's own URL **slug** (distinct from its freely-renameable cosmetic display name "MPPM-Blogs/MPPM-Blog") — if the slug itself is ever renamed, re-check all 5 links by hand and reapply the identical fix.
  - **⭐ WHEN THE USER HANDS OVER A LITERAL, EXPLICIT BUILD SPEC AND SAYS IT "IS CORRECT AND SHOULD BE ADHERED TO," THAT SPEC'S OWN TECHNICAL DIRECTIONS OVERRIDE HARD RULE #12a's GENERAL FLEXBOX-DEFAULT (2026‑11‑04, CLAUDE‑HISTORY.md §312 — cost real time and real user fury on `mppm-academic-policies`'s first build pass).** HARD RULE #12a's "avoid gratuitous grid, default to Flexbox" is the right default ONLY when translating an informal layout guide (screenshot, prose, PDF with no explicit CSS values) into code — it is NOT license to silently override a spec that itself gives literal CSS-shaped values (an exact `grid-template-columns` breakdown, specific `fr`/`minmax()` numbers). On the Academic Policies build, a pre-build planning note (§311) decided to build every spec-designated "grid" as Flexbox anyway, purely on HARD RULE #12a's general authority — that decision was wrong and had to be corrected live, in full, across 5 classes, after the user's explicit, furious correction. **When a build spec this literal is provided, build its "grid" sections as actual CSS Grid with its exact values — reserve the Flexbox-translation default for genuinely informal guides. If genuinely unsure which case applies, ask before pre-deciding in a planning note.**
  - **⛔ NO `border-radius` ANYWHERE IN NEW MPPM WORK, GOING FORWARD — user corrected this TWICE in one session (2026‑11‑02), on two different pages (MPPM‑Academics' faculty cards/photobox/LinkedIn‑icon/course‑list, then MPPM‑Application‑Requirements' "What to Expect" box + Apply Now button), both times reactively after already shipping it.** Every corner on every new MPPM class is square, full stop — even when a layout‑guide spec or build‑spec text explicitly says `border-radius: 4px` (the Application Requirements §303 spec text does, in two places, written before this rule existed) — **silently drop any `border-radius` line from a spec when building**, don't ship it and wait to be told to remove it again. This does NOT retroactively apply to pre‑existing sitewide classes outside this MPPM build (pills, nav buttons, badges elsewhere on the site already use radius and haven't been flagged) — it is scoped to NEW classes created for MPPM pages from this point on.
- **⚠️ HOSTING MIGRATION (2026‑07‑01): serving moved from jsDelivr `@main` → GitHub Pages.** Reason: jsDelivr `@main` was **unreliable** — it needs a **manual, rate‑limited cache purge**, and independently caches the branch→commit mapping, so it repeatedly served **stale/older copies** from different edge nodes (this burned an entire dev session: a shipped, verified fix would not appear on the live site). **GitHub Pages** serves the two files straight from this repo, **auto‑refreshes on every push (~1–2 min), with no purge and no rate limit** → that failure mode is eliminated. New refs (set once per site, copy to spin‑offs): `https://idea-factory-umd.github.io/idea-factory-site/idea-factory.{css,js}`. **One‑time steps:** enable Pages (Settings → Pages → Deploy from branch → `main` /root) + repoint each existing site's two Custom‑Code refs to the github.io URL. Added `.nojekyll` at root so Pages serves files as‑is. Emergency fallback = immutable jsDelivr `@<SHA>` (never stale, but re‑pin per change). See OPERATING PROTOCOL §1–2 and `README.md`/`RUNBOOK.md`. **This SUPERSEDES all prior `@main`/jsDelivr delivery notes below in this section.**
- **Flagship site** (the homepage) is built and being refined directly in **Webflow via the Webflow MCP** (`data_*` tools), then published to the **staging subdomain**. This is the "master / worksheet" site.
- **Multi‑site architecture is IMPLEMENTED (core consolidation LIVE + verified).** See §4–§7 for the design; see the IMPLEMENTATION STATUS block below for what shipped. Remaining = refinements only (class cleanup, Library page, runbook).
- **Chosen model: "B" — one shared, centrally‑linked behavior file** maintained here, referenced by every site. (The user only edits code here; spin‑offs only get content edits via the Webflow UI and are **never** connected to MCP.)
- **NEW (2026‑07‑01): chrome componentized + multi‑page started.** Footer / UMD Bar / Main Nav are now **Components**; **Students** + **About** pages created as Home duplicates with wired nav links. Full detail, IDs, and the **Library promotion hand‑off** are in **§12**.
- **⚠️ MODEL CHANGE (2026‑07‑01, user‑approved): live sites now pin to the MUTABLE `@main` branch, NOT an immutable SHA.** Reason: SHA pins forced re‑pinning **every site on every change** — untenable across a suite of spin‑offs. New model: the reference is set **ONCE** (`https://cdn.jsdelivr.net/gh/idea-factory-umd/idea-factory-site@main/idea-factory.{css,js}`) and duplicates into every spin‑off. **Promote** = push verified files to `main` + **purge jsDelivr** (`curl https://purge.jsdelivr.net/gh/idea-factory-umd/idea-factory-site@main/idea-factory.{css,js}`). **Rollback** = revert `main` + purge. Dev stays on a branch; only verified work reaches `main`. **Caching:** jsDelivr edge `s‑maxage`≈12h (purge → instant); browser `max‑age`≈7d (hard‑refresh to see immediately during dev; new visitors get fresh after purge, returning visitors within the browser window). **This SUPERSEDES the "pin to immutable SHA" rule in §2/§5/RUNBOOK.**
- **BACKUP & REVERSION (2026‑07‑01):** git **is** the backup — **every commit is a permanent, immutable snapshot**, and jsDelivr serves **any** commit by SHA forever (e.g. `@c1baf6f`, `@1e2e355`), so no version is ever lost (a literal duplicate file is unnecessary/worse — git already keeps every version cleanly). **Named restore point = the `stable` branch** — advanced only after a change is verified good on the live site; **currently `c2b2940`** (= the current live‑good state: hero read‑to‑red + current‑nav marker + mobile hover). **Revert two ways:** (1) **no‑touch** — `git revert <bad commit>` on `main` + purge → all sites revert automatically; (2) **instant emergency** — repoint the affected site's ref from `@main` to **`@stable`** (or a known‑good `@<SHA>`) → immediately serves the last‑good file (immutable, cached). Workflow going forward: dev on a branch → push verified change to `main` + purge → confirm live → **advance `stable` to match**.
- Recent shipped work (all live on staging): responsive hero headline, min‑gap above the hero button, flagship marker reshape + bigger arrows, content‑grow hover on buttons. See §8.

**AUDIT (done) — true current state of the code:**
- Site loads (from `webflow-assets@v1.0.0`, jsDelivr): `idea-factory.css` (10 KB, **stale**) in `<head>`; `idea-factory.js` (12.7 KB, **stale**) before `</body>`. Plus Typekit `fdu6zpb.css` in `<head>`.
- Current behavior is **inline body embeds**, ~19 KB CSS + ~20 KB JS, in four `<style>` + four `<script>` blocks:
  - `<style>` 7.1 KB — hero‑grid breakpoint overrides + nav (LAYOUT‑CRITICAL → keep in‑site).
  - `<style>` 0.1 KB — content‑grow hover (`.if-grow-inner`), element `9f126333…`.
  - `<style>` 7.8 KB — hover/animation CSS (`if-hero-word`, footer, nav).
  - `<style>` 3.9 KB — footer CSS.
  - `<script>` 13.7 KB — the global behavior JS (hero anim, footer CTA, nav‑hide, smooth‑scroll, CSE, `__ifhero`), element `0f5b57ba…`.
  - `<script>` 0.7 KB nav‑hide; 4.3 KB; 0.9 KB smooth/IO — additional behavior.

**➡️ IMPLEMENTATION STATUS (consolidation — in progress):**
- **DECISION (user‑confirmed): host the shared file in THIS repo `idea-factory-site`** (public → jsDelivr works; and in scope). `webflow-assets` is abandoned (its `@v1.0.0` was a stale snapshot).
- **DONE:** shared files built at repo root — `idea-factory.css` (12.6 KB) + `idea-factory.js` (21 KB, 4 `try/catch` modules). Verified as an exact drop‑in via the offline headless harness (all features fire, 0 JS errors). Committed to `main`.
- **PINNED VERSION = commit `c7dc070` (v1.2.0).** (Local tags don't push via the git proxy, so live sites pin by **commit SHA** — equally immutable.) Served at `…/idea-factory-site@c7dc070/idea-factory.{css,js}`.
- **⚠️ REGRESSION + FIX (important lesson):** the first cut commit `c0fd5ed` (v1.1.0) was INCOMPLETE. The original page loaded **TWO** code sources — the inline embeds **AND** the old external `webflow-assets@v1.0.0` file — and the latter UNIQUELY held the **logo hover, four‑stages hover (`if-stage`), find‑your‑way‑in hover (`.if-aud-cell:hover h3`), the proof count‑up (`.if-countup`), and manifesto/news/events styling**. v1.1.0 dropped it as "redundant" — wrong; those features broke. **`c7dc070` (v1.2.0) folds `webflow-assets@v1.0.0`'s exact code back in** as a base layer (CSS first so newer inline layers win; JS as an isolated module). Verified via offline harness (file‑loaded, 0 JS errors): count‑up rolls, logo/stage/aud/hero hovers fire. **LESSON: a faithful shared file = the UNION of (inline embeds + webflow-assets@v1.0.0).** The exact source bytes are saved in scratchpad (`ext_v1.css`/`ext_v1.js`) and remain immutable at `webflow-assets@v1.0.0` on jsDelivr.
- **CSE SCROLL FIX → `c1baf6f` (v1.2.1).** After v1.2.0, the search-results modal was styled but couldn't scroll ("stuck"). Cause: the rules neutralizing Google's fixed-height results container (`st3`'s `.gsc-*`) sat in `<head>`; Google injects its own stylesheet into `<head>` at runtime *after* them → overrides → results clipped. Originally those rules were a `<body>` `<style>` (cascade applies body after head → they won). Fix (v1.2.1): a new `cse-late-css` JS module re-injects the CSE CSS as a `<style>` at end of `<body>`. Injection mechanism verified offline (lands in body, 0 errors); live Google-CSE behavior pending user confirmation.
- **CURRENT PIN = `c1baf6f` (v1.2.1) — LIVE & USER-CONFIRMED.** Served at `…/idea-factory-site@c1baf6f/idea-factory.{css,js}`. User repointed the 2 refs to `@c1baf6f`, published, and confirmed the search modal scrolls. **All 6 reported regressions resolved; consolidation fully complete & verified live.** (Version history: c0fd5ed=v1.1.0 broken → c7dc070=v1.2.0 restored hovers/count-up → c1baf6f=v1.2.1 CSE scroll fix.)
- **CSE behavior now confirmed working on the live site** (was the one item not testable in the offline harness).
- **SPLIT:** in‑site KEPT = `st0` (hamburger + hero‑grid/id‑band responsive overrides = LAYOUT‑CRITICAL) + Webflow's own scripts. MOVED to shared file = `st1`+`st2`+`st3` (CSS) and `sc1`+`sc2`+`sc3`+`sc4` (JS).
- **DONE — cut‑over complete, verified live:** user repointed the 2 refs (Project Settings → Custom Code, head CSS + footer JS, each with a `DO NOT DELETE` banner) to `idea-factory-site@c0fd5ed` + published. The 4 redundant inline embeds were removed via MCP (`9f126333` content‑grow, `0f5b57ba` global, `30d80649` CSE, `69c29595` back‑to‑top). Only the in‑site `st0` embed (`afd96462…`, renamed in the Navigator to "DO NOT DELETE — in‑site layout/nav CSS") + Webflow's own scripts remain inline. (`st0` left untouched on purpose — it holds functional non‑ASCII like the `✕` glyph; its sidecar `sc1` also lives in the shared file but is idempotent via `el.__ifm`, so the harmless dup was not worth risking an edit to layout‑critical CSS.) Live page dropped **74.7 KB → 43.8 KB**; offline harness re‑confirmed every feature fires with 0 JS errors.
- **THE MULTI‑SITE SHARED‑CODE ARCHITECTURE IS NOW LIVE.** Duplicating the site carries the refs, so pasted Sections work in spin‑offs. The shared file is the single source of truth (edit in repo → re‑pin → all sites).
- **REMAINING (refinements, not blocking):** (5) clean class system (remove duplicate/orphan classes, e.g. the noted `.if-sub-field` duplicate) — IN PROGRESS.
- **DONE (refinements):** (6) **Library/holding page** created — unlinked staging page for reusable Sections, page id `6a444ec15e773093da8f579e`, slug `/library`, set to **draft** (not published/crawlable). (7) **Promote/rollback runbook** written → `RUNBOOK.md` at repo root (promote, rollback, new‑spin‑off checklist, element‑reuse steps, gotchas). Read it alongside this file.

**CONVENTIONS (user‑set this session):**
1. **Bracket‑define jargon inline** the first time it appears, e.g. *repo [a project folder on GitHub]*, ≤~10 words.
2. **Every piece of in‑Webflow custom code carries a `DO NOT DELETE` banner + a concise "what it does."** The shared files already have DO‑NOT‑EDIT headers; the in‑site `st0` embed still needs its banner added (do during embed cleanup).
3. **⭐ PER‑PROGRAM‑PAGE CLASS NAMING (standing protocol, set 2026‑07‑09; ⚠️ CORRECTED 2026‑09‑23 — read the correction below, it changes the actual prefix used):** any NEW Designer class created while developing a spinoff/program page (ASPIRE, ICorps, CBSCF, or any future one) that **isn't reused elsewhere on the site** must be namespaced to that page/program, distinct from the shared `if-` vocabulary meant to travel across the whole suite — but **do NOT prefix it with the literal words `program-page-`.** Use the **program's own name itself** as the prefix (`icorps-…`, `cbscf-…`, `aspire-…`, `mips-…`, `ventures-…`) — e.g. `icorps-schedule-infometalabel`, `icorps-schedule-cohortbtn` — **never** `program-page-icorps-schedule-…`. **Why (user, 2026‑09‑23, forceful):** stating the program's name immediately *is itself* the evidence that this is a program‑page class — prepending the literal words "program-page" on top of that is redundant, and it was also directly responsible for class names growing so long they overflowed and became unclickable in the Designer's class‑selector panel (confirmed live, screenshot‑verified). The ORIGINAL `program-page-<name>-` form (set 2026‑07‑09, e.g. `program-page-aspire-hdrprog`) is now superseded — do not create any NEW class that way. **Existing already‑shipped classes using the old `program-page-<name>-` form are NOT force‑renamed by this correction alone** — that would be a sitewide bulk‑rename operation (real risk, per HARD RULE #3's own origin story) and must be its own deliberate, tracked task, done carefully one class at a time with full before/after verification — never assume it's safe to batch. Rename an old‑style class to the new form only when you're already touching it for an unrelated reason (as happened with `icorps-schedule-infometalabel`, §221) — never go looking for old ones to rename speculatively. **When work returns to a page that is NOT a program‑specific context** (Home/Students/About/Faculty, or the general shared system), **use the normal `if-` convention** — this whole scheme (old or new form) is scoped to program‑page-specific one‑offs only, never a wholesale replacement of `if-`.
4. **⭐ CMS COLLECTION NAMING + CREATION PROTOCOL (standing protocol, set 2026‑09‑23, for the upcoming multi‑subsite CMS database work):**
   - **Every collection name's first word is the subsite/program prefix** (or a prefix for Idea Factory itself, for a collection that isn't program‑specific) — **ALL CAPS**, e.g. `CBSCF`, `UICORPS`. No spaces anywhere in the name; separate remaining word components with `-`, lowercase (e.g. `CBSCF-news`, `UICORPS-events`, `CBSCF-news-cms`).
   - **Once a prefix is chosen for a subsite, every later collection for that same subsite reuses that exact same prefix** — no drift to a different abbreviation later.
   - **⛔ NEVER choose or create a collection name unilaterally — ASK THE USER EVERY TIME before creating ANY collection**, even one that seems to obviously fit the pattern. A suggestion is fine; creation requires the user's explicit approval of that exact name first. This applies to every single collection, not just the first one per subsite.
   - **If a subsite/program's full name is long or its abbreviation isn't obvious, ask the user for the exact prefix to use** — never guess/invent an abbreviation.
   - **Why this is this strict (user, 2026‑09‑23):** renaming a collection, or deleting and recreating one under the same name, has been observed to leave Webflow in a buggy state (as if it retains stale artifacts tied to the old name) — so the name must be right the first time, chosen deliberately and explicitly approved before creation, not fixed after the fact.
   - **Technical note, not a violation of the rule:** Webflow's auto‑generated collection `slug` is forced lowercase by the platform regardless of the `displayName` casing sent — the CMS panel will show the exact ALL‑CAPS‑prefixed name, but the underlying slug field will be lowercase. Expected, not a bug.
   - **⭐ SORT‑ORDER / SEQUENCE PRESERVATION (standing rule, set 2026‑09‑23, user extremely forceful — applies to ALL future CMS import/creation work, not just one migration):** when transferring items from a source CMS collection into a new one, **the original relative sequence in which items were created in the source must be preserved exactly, in addition to — never instead of — preserving every date field with exact fidelity.** These source databases are sometimes effectively ordered by date‑added rather than by a publication‑date field, because the true publication date isn't always reliably captured — so the creation‑order sequence itself can carry chronological meaning a date field alone doesn't. **Never re‑sort or reorder items by a date field's value alone when migrating; carry over both the exact dates AND the original item‑to‑item order.**
     - **Confirmed mechanism (empirically verified, not assumed):** `data_cms_tool.list_collection_items` with no `sort` parameter returns items in `createdOn` **descending** order (newest‑created first) by default — this default order IS the source's natural creation sequence and is what must be captured before any migration write happens. Always fetch with the default (no `sort` override) first to get this sequence, and preserve the full item array's order exactly as returned (reverse it if creating oldest‑first is more convenient, but never shuffle it).
     - When creating the corresponding items in the destination collection, create them in a way that preserves this same relative order (e.g. sequential creation in the same relative sequence), and check whether `create_collection_items`/`update_collection_items` accept explicit `createdOn` values per item (the tool schema exposes an optional `createdOn` field on `update_collection_items`) so the destination's own timestamps can reflect the true original sequence rather than just "whatever order the migration script happened to run in."
     - **Never call this "dead" or "unused" language on any source field/option just because it currently holds no data** — some fields/options are deliberately provisioned for future content not yet in use. Describe them neutrally ("currently unpopulated"), never dismissively, and never omit them from a migration on the assumption they're unnecessary.
5. **⭐ THE "IMPACT NUMBER" UNDERLINE STANDARD (standing protocol, set 2026‑09‑28, after a multi‑hour session recovering the same standard the user had already established) — applies to EVERY big count‑up stat number + divider line + label instance anywhere on the site, regardless of which page or which animation variant is in use:**
   - **The rule:** the divider line's length is never a fixed value and never borrowed from an unrelated container — it always equals **100% of its own immediate wrapper**, and that wrapper's own width is what actually determines the line's length. The wrapper's behavior is governed by **how many columns the layout is currently showing, not by a named breakpoint**:
     - **More than one column showing** → the wrapper (and therefore the line) spans its own column's full width.
     - **Exactly one column showing** → the wrapper (and therefore the line) shrinks to match the **number's own rendered text width** — never the full row width.
   - **⚠️ THE ACTUAL FAILURE MODE THAT COST HOURS — READ THIS PART, NOT JUST THE GOAL ABOVE:** if the number+line wrapper is nested inside a `display:flex` parent (as it usually is, e.g. a `flex-direction:column` stat‑item), **`display:block`/`display:inline-block` on the wrapper does NOTHING** — flex's default `align-items:stretch` overrides an item's own inline‑block shrink‑to‑fit sizing on the cross axis. The wrapper's shrink‑to‑fit behavior only actually takes effect via **`align-self:flex-start`** (or `align-items:flex-start` on the parent) at the single‑column breakpoint. Setting `display:inline-block` alone and calling it done is the exact mistake that shipped broken and had to be re‑diagnosed from scratch — always check whether the wrapper's parent is flex, and if so, use `align-self`, not `display`, to control its cross‑axis sizing.
   - **Reference implementation:** Home's "The Proof" section (`home-proof-numwrap` + `home-proof-goldline`, page‑forked per HARD RULE #10 — its own wrapper's parent is a plain block div, NOT flex, which is why `display:inline-block` alone worked there without needing `align-self`). The Building's facts‑band (`building-stat-numwrap` + `building-stat-rule`) is the corrected reference for the flex‑parent case, using `align-self:flex-start` at the single‑column breakpoint. **Before building or fixing any other instance of this pattern (MIPS‑Impact, MIPS‑Home, ASPIRE‑Home, Ventures‑Home, Ventures‑Impact, I‑Corps‑Impact, or any future one), check whether its own wrapper sits inside a flex parent — if yes, this is the exact gotcha to apply from the start, not rediscover.**
   - **This standard governs the line's WIDTH mechanism only.** It says nothing about color, height, or the count‑up animation itself (a separate, already‑established, unrelated mechanism — see the count‑up module note in `idea-factory.js`) — do not conflate fixing one with needing to touch the other.
6. **⭐ THE "MORE IDEA FACTORY IMPACT" CROSS‑LINK GRID STANDARD (standing protocol, set 2026‑09‑28, after the SAME reintroduced‑empty‑cell bug had to be fixed twice — see §243 in CLAUDE‑HISTORY.md) — applies to the cross‑link grid (red section background, directly above the footer) that belongs on EVERY spinoff site's own Impact page, linking out to every OTHER spinoff site's own Impact page:**
   - **The grid holds exactly one cell per site in the Idea Factory family — never more.** As of 2026‑09‑28 that's 8: ASPIRE, CBSCF, MIPS, Idea Factory, Learning and Development, Mtech Ventures, NSF I‑Corps (UMD I‑Corps), xFoundry. Each cell is either a real `Link` (styled `if-impact-more-cell-link`) pointing to that site's own `/impact` page, **or**, for the ONE entry that IS the site the page is currently on, a non‑link `Block` (styled `if-impact-more-cell-current`, e.g. "Idea Factory / You are reading this" — reword the phrasing per‑site, keep the mechanism).
   - **⛔ NEVER include a trailing empty/placeholder cell** (a content‑less `Block`, historically styled `if-impact-more-cell-empty`) to round out the grid's count, fill a visual gap, or match a layout assumption from the reference image. This is not a styling variation — it is a plain content bug, and it has already been mistakenly reintroduced twice on the Idea Factory site alone (each time while copying this grid's styling from another spinoff site's reference iteration and only meaning to swap the data).
   - **Before ever calling an instance of this grid "done," count its actual children:** it must equal exactly (number of sites in the family), with exactly ONE `if-impact-more-cell-current`‑style cell (the current site) and the rest genuine links to every other site's own impact page — zero empty cells, full stop. Re‑query the live element tree to count them; don't eyeball a screenshot.
   - **When copying this grid's styling from another spinoff site's reference/model (as the user has done repeatedly, pasting in another site's iteration for comparison):** copy the STYLING exactly, but always re‑derive the cell COUNT and CONTENT from the current, correct list of sites above — never assume the reference already excludes an empty cell; check its child count explicitly before trusting it as a template.
   - **This is the SAME class of feature HARD RULE #10 already governs** (a spinoff‑page feature reused across sites) — so per that rule, this grid's classes are forked per‑site, never shared style objects; this entry adds the specific content/count discipline on top, since the bug here was never about shared styling, only about a stray extra cell.
7. **⭐ THE "C‑RAIL" STANDARD (standing protocol, set 2026‑10‑13, user‑named, full spec — apply on the single word "C‑Rail"/"crail" with NO further clarification needed) — a static vertical gold bar, one per section, modeled exactly on the EXISTING footer instance (`if-bar-wrap` › `if-bar-inner` › `if-foot-goldline`/`if-proof-goldline`):**
   - **"C‑Rail" is short for "Continuity Rail."** The name itself names the whole point of the element: it exists so that each section's own bar instance reads as a CONTINUATION, downward through the page, of the SAME bar that starts in the header — i.e. the piece recurs section after section, here and there throughout a page, and every instance lining up at the identical position is what makes it read as one unbroken rail rather than separate, unrelated bars. See point (2) below for exactly how that continuity is achieved (mechanically, never by script).
   - **(1) Position:** right edge of the section. **(2) Horizontal alignment:** pinned at the SAME fixed offset from the page's shared max‑width (1240px) content edge in every instance — header's, footer's, any section's — via `if-bar-inner`'s own `max-width:1240px;margin:auto` (the SAME convention every ordinary content wrapper already uses). **This is mechanical, not scripted: zero JS, zero scroll‑tracking, zero per‑instance calculation.** It reads as one continuous bar scrolling past section boundaries purely because every instance independently resolves to the identical X position. **A scroll‑behavior/scroll‑performance audit must NEVER touch this — it is not a "scroll effect" in that sense, full stop.** **(3) Width:** 16px, always, fixed — never varies by section or breakpoint. **(4) Bottom termination:** the same angled clip‑cut always (`clip-path:polygon(0 0,100% 0,100% calc(100% - 2.8px),0 100%)`), height tuned PER SECTION to stop at that section's own content bottom — derive this from that section's own EXISTING bottom‑padding value (`height:calc(100% - <that value>px)`), never an invented number. **(5) Mandatory companion change:** the section's OWN content‑wrapper gets a new standalone class (forked — never edit a shared wrap class directly, HARD RULE #10/#11) whose `padding-right` = its original baseline padding **+ 16px**, held FLAT/uniform across every breakpoint (main/medium/small/tiny) — **deliberately NOT tapered at the smallest breakpoint the way the footer's own instance is** (the footer's 64px→44px taper at `tiny` is a footer‑specific special case — content re‑centering at that one breakpoint — not part of the core C‑Rail mechanism; confirmed by the user 2026‑10‑13, do not copy it). **(6) Verification, every time:** confirmed seamless across all 4 breakpoints before calling it done, same discipline as HARD RULE #2.
   - **Reusable AS‑IS, never forked (HARD RULE #10's own "data‑free look‑family" exception):** `if-bar-wrap` (`position:absolute;inset:0;pointer-events:none;z-index:3`, `aria-hidden="true"`) and `if-bar-inner` (`width:100%;max-width:1240px;height:100%;margin:auto;position:relative`). **Forked per‑section every time (HARD RULE #10/#11):** the colored bar itself (new standalone class, e.g. `<page>-<section>-crail`, full property set — `clip-path`, `background-color:#ffd200`, `height` per‑section, `position:absolute`, `top:0`, `left:calc(50% + min(100%,1240px)/2 - 16px)`, `right:calc(50% - min(100%,1240px)/2)`) AND the content wrapper (new standalone class per point 5 above).
   - **Procedure to apply "C‑Rail" to a new section:** confirm the target section's own class isn't shared elsewhere (if it is, fork that first); add `position:relative` to it; determine the bar's height from the section's own existing bottom padding; create the forked bar class (full property set above); check whether the section's content wrapper is shared on that page (almost always yes) and fork it too, adding the flat `+16px` to `padding-right`; build `if-bar-wrap` › `if-bar-inner` › `[new bar class]` as the section's FIRST child (prepend); re‑query every touched/created style to confirm exactly one match each; verify render across all 4 breakpoints (Designer snapshot, or the staging‑publish‑plus‑real‑browser fallback if the snapshot tool won't connect) before reporting done.
   - **First live execution:** UMD I‑Corps "Maryland Innovation Extension" page, "Impact Report 2025" section (`icorps-mie-sec-red`) — classes `icorps-mie-impact-crail` + `icorps-mie-impact-wrap`, 2026‑10‑13. User‑reviewed via real screenshots at 4 breakpoints before being accepted as the reference second instance. Full incident (how the ORIGINAL vertical bars were found missing from 4 of 6 spinoff sites' Impact pages, traced to §182's 2026‑09‑10 removal of a DIFFERENT, unrelated element that only looked similarly named) is in CLAUDE‑HISTORY.md §280.
   - **⚠️ AMENDMENT (2026‑12‑07, CLAUDE‑HISTORY.md §443 — read the full incident there): the procedure above ("add `position:relative` to [the section]") is unsafe whenever the target section has ANY normal‑flow sibling besides its own padded content wrapper** — e.g. a scroll‑driven JS `HtmlEmbed` living in the same section (the pattern HARD RULE #28 itself establishes for page‑scoped scroll/count‑up effects). Webflow's Designer renders an `HtmlEmbed` as a visible, non‑zero‑height "custom code" placeholder in Edit mode (scripts never execute there), even though it's genuinely invisible/zero‑height on the published page — so a bar whose `calc(100% - …)` height is anchored to the SECTION's own total height silently overflows past the section's real visual bottom in the Designer canvas specifically (confirmed first on Hinman Home's Impact section, which has exactly this shape: `hm-impact-stats` + a sibling count‑up embed). **Corrected default: anchor `if-bar-wrap`'s `position:relative` ancestor to the section's own padded content wrapper (the same element supplying the bar's height formula), never the outer section itself, whenever the section contains any sibling besides that wrapper** — the horizontal math is unaffected (the wrapper is itself centered + max‑width‑capped the same as the section), and the bar's containing block then structurally excludes any such sibling's height, Designer‑placeholder or not. When a section's only child IS its content wrapper (no other siblings), anchoring to the section itself remains fine — this amendment only bites when a sibling exists.

---

## 1. What this project is

- A flagship marketing site for the **University of Maryland / A. James Clark School — Idea Factory (MTECH)**, "where ideas get built."
- Built in **Webflow**; all edits are made through the **Webflow MCP** and then **published**. There is **no local build step** for the live site — Webflow is the source of truth for the live site; this git repo holds (a) the original Claude Design handoff and (b) **this working memory** (and, going forward, the shared code file — see §4).
- The repo also contains the original design intent: read `README.md`, `chats/chat1.md`, and `project/ui_kits/website/index.html` for the canonical look/behavior the Webflow site was built to match.

---

## 2. Environment & access — CRITICAL IDs AND FACTS

| Thing | Value |
|---|---|
| Webflow **Site ID** | `6a316b1a0f02a4cda75a50e7` |
| Webflow **Page ID** (homepage; also the `component` field in every element ID) | `6a316b1d0f02a4cda75a51fb` |
| **Staging URL** | `https://claude-accessed-migration-interface-sit.webflow.io` |
| **Adobe Fonts / Typekit kit** (Interstate; weights 400/700/800 used) | `https://use.typekit.net/fdu6zpb.css` |
| **Shared code on CDN** | `idea-factory.css` **and** `idea-factory.js` via jsDelivr from repo **`idea-factory-umd/webflow-assets`** at `@v1.0.0`. ⚠️ **This `@v1.0.0` is a stale early snapshot** — the *current* behavior runs from **inline body embeds**, NOT this file (see §0 AUDIT). Consolidation = bring this file current, re‑version, repoint, remove embeds. |
| **GitHub scope this session** | Only `idea-factory-site`. **`webflow-assets` is OUT of scope** (can't write it via MCP/GitHub here; `add_repo` unavailable). |
| **MCP cannot edit** | Project Settings / Page custom code (site‑wide head/footer). Only **embed elements**, Designer styles, and pages are MCP‑editable. Repointing the jsDelivr version is therefore a **user UI step**. |
| **GitHub repo (this one)** | `idea-factory-umd/idea-factory-site`, dev branch `claude/keen-johnson-f9w833` |

**⭐ Current site landscape — MAINTAINED LIST, user-requested (updated 2026‑11‑16: MPPM connected, completing the 10‑site target roster — all 10 now confirmed‑connected via a fresh `list_sites` call, replacing the deliberately‑dropped Mtech entry). The user has explicitly asked this list be kept current here specifically so that if a future MCP reconnect "resets" and drops a site they meant to keep, this record tells them what WAS connected so they can find and re‑add it — treat every edit to this block as touching that standing request, not just routine upkeep:**
- **This project / master:** `6a316b1a0f02a4cda75a50e7` (displayName "Claude‑Accessed Migration Interface Site") — full read/write, as above.
- **Idea Factory** (the flagship spin‑off): `6ab68d5e2db5d054067d314b`, shortName `idea-factory-site`, domains ideafactory.umd.edu/www + (also now) mtech.umd.edu/www — **write access authorized 2026‑09‑25** (HARD RULE #16's pinned exception); this is now the active build‑priority site, see §0 STATUS.
- **⭐ IF Component Library:** `6ad7957c2cee4b6c725bf76e`, shortName `if-component-library`, no custom domain — a duplicate of Idea Factory, created as the intended **Webflow Shared Library source site**. **Write authorization for the planned pruning pass has been discussed and is expected, but get the user's explicit final go‑ahead on THIS site specifically before writing.**
- **UMD I‑Corps** (spin‑off): `6ab6a3b0a622500df2d51d3f`, shortName `umd-i-corps-site`, domains icorps.umd.edu/www — read‑only, **except Nav Alignment Crisis playbook work, explicitly authorized 2026‑10‑01** (HARD RULE #16's Nav Alignment Crisis exception). **⚠️ Not to be confused with the CMS‑migration source site (`64401cac3a3988f9b7f84022`) or the stale duplicate (`5dc5b8613bccd9e7228b5dd5`) — NEITHER of those two is in the live connection as of 2026‑11‑16 (both have quietly dropped out since last pinned; the stale duplicate is no loss, but the CMS‑migration source was a genuine reference point for the planned I‑Corps CMS migration — re‑add it if that work resumes).**
- **Maryland Industrial Partnerships (MIPS)** (spin‑off): `6aa3a8e3bee6d38a120264a1`, shortName `mips-2026-demo`, domains mips.umd.edu/www — read‑only (not yet named for the Nav Alignment Crisis playbook).
  - `57f501f82833419a7800f816` ("OLD - MIPS - Archive") remains dropped as of 2026‑11‑16 (first noted dropped 2026‑10‑20) — already‑irrelevant, no loss; re‑add only if the user asks.
- **ASPIRE Program** (spin‑off): `6aa3a09a3ce07e483fc435d2`, shortName `aspire-2026-demo`, domains aspire.umd.edu/www — read‑only (not yet named for the Nav Alignment Crisis playbook).
- **Mtech Ventures** (spin‑off): `6aa3abe32bdfac7470fa7ea6`, shortName **`mtech-ventures-if`** (⚠️ corrected 2026‑11‑16 — previously mis‑recorded here as `ventures-2026-demo`), domains mtechventures.umd.edu/www — read‑only, **except Nav Alignment Crisis playbook work, explicitly authorized + completed 2026‑10‑01**.
- **Chesapeake Bay Seed Capital Fund** (spin‑off): `6ab6a9f5fb68d4cb08726d8e`, shortName `cbscf-site`, domains cbscf.umd.edu/www — read‑only, **except Nav Alignment Crisis playbook work, explicitly authorized + completed 2026‑10‑01**.
- **Out of scope for now (accessible, do not act on without the user raising it first):** UMD Startup Showcase (`6a712c9b6aeb63d8c2ae58b2`, shortName `umd-startup-showcase-demo`, domains startupshowcase.umd.edu/www).
- **⛔ Maryland Technology Enterprise Institute / Mtech (`63cfff029dfb530bf53dc0f7`, shortName `mtech-umd`) — DELIBERATELY DROPPED from the roster 2026‑11‑16, user‑confirmed.** User's own words: "I don't see why we need any of those, [t]he old MPPM" (referring to this site, which the user identified as "really the 'old' Idea Factory site"). Its one known purpose — CMS‑migration source for the original Mtech→Idea‑Factory collection copy — is already complete; the user confirmed directly ("Yes EVERY Cms collection there WAS migrated over and we have everything working now that needs to be retained") that nothing further needs retaining from it. **Do not re‑add this one unless the user explicitly asks — this supersedes the earlier 2026‑09‑23 "keep connected, will matter later" note, which never materialized into anything.**
- **⭐ MPPM spinoff — CONNECTED + WRITE‑AUTHORIZED (confirmed 2026‑11‑16 via a fresh `list_sites` call; write access granted the same day — HARD RULE #16/#29):** displayName **"Master of Professional Studies in Product Management"**, site ID `6afb5f248e7d4b4975da8c4e`, shortName `mppm-if`, **no custom domain yet**. Created 2026‑11‑16 (same day as this list's update), same workspace as every other site here. This fills the slot that replaced the dropped Mtech entry — the roster is now 10/10 confirmed. **This is now this project's THIRD generally‑writable site** (alongside the master and Idea Factory). **⚠️ Per HARD RULE #29: from 2026‑11‑16 onward, an unqualified "MPPM" means THIS site, never the master's own `mppm-*`‑prefixed pages** — those master pages (§0 STATUS) are now a superseded, build‑in‑place historical artifact; only act on them if the user explicitly names the master/Claude site for that specific request.
- **Full raw snapshot (every ID/shortName/domain exactly as returned) saved to CLAUDE‑HISTORY.md — read it there if this summary ever needs re‑deriving from scratch.**
- **Reminder:** per HARD RULE #16, write access is confined to the master site above, the Idea Factory exception, and (narrowly, per‑site, as each is explicitly named by the user) the Nav Alignment Crisis playbook exception — every other site, and every OTHER kind of write on a Nav‑Alignment‑Crisis‑exception site, is read‑only, permanently, unless the user explicitly authorizes another exception the same way.

**Webflow MCP notes:**
- Element IDs are **composite**: `{component: <pageId>, element: <id>}`. The `component` is the page ID above unless inside a real component.
- MCP tools are **deferred** — load each via `ToolSearch` (e.g. `select:mcp__Webflow__data_style_tool`) before calling. Common: `data_style_tool`, `data_element_tool`, `data_whtml_builder`, `data_element_builder`, `data_sites_tool`, `data_pages_tool`.
- **⚠️ MCP upgraded to 2.0 (2026‑07‑22) — changes which failures are worth retrying.** Per Webflow's own changelog (`developers.webflow.com/home/changelog/2026/7/21`): most element/component/style/variable edits **no longer need a Designer session** — this is why `data_style_tool`/`data_element_tool`/`data_element_builder` are reliable. But **`data_sites_tool.publish_site`, full `data_assets_tool` listing (`list_assets` etc.), and `data_pages_tool` page‑management are gated by the connected account's actual Webflow workspace role/permissions.** If that role lacks Publish/Asset/Page rights, these fail every time with `MCP error -32003: requires approval`, and **no amount of retrying, reloading, or reconnecting fixes it** (confirmed: survived a full browser restart). **DO NOT keep retrying these three blind — stop and ask the user to do it themselves**: they click Publish; they tell you an asset's filename or place a photo via native right‑click‑Replace on an already‑native `Image` element (you still apply it via `set_image_asset` once it's named — that part works fine). Separately, **`element_snapshot_tool`, canvas/selection (`designer_tool`), and uploading an image by URL still genuinely depend on an active Designer session via the Webflow MCP Bridge App** — these CAN be transiently flaky if the Bridge App itself drops/reconnects (its own connection log is visible in the Designer), so 1–2 retries can still help for those three specifically. (This supersedes the old "publish_site frequently fails, just retry" note — that was a different, now‑resolved transient bug.)
- **⚠️⚠️ `publish_site`'s `customDomains` param defaults to `[]` — omitting it means "webflow.io test subdomain ONLY," NOT "publish everywhere" (2026‑09‑29 — every fix in a whole correction round silently never reached the real production site for the better part of an hour because of this; see CLAUDE‑HISTORY.md §250 for the full incident).** `publishToWebflowSubdomain:true` alone does **not** touch the site's real custom domains. **Every `publish_site` call on this (or any) site with connected custom domains MUST also pass `customDomains` populated with each domain's **ID** (not its hostname string — a hostname fails with `400 invalid_domain`), sourced from `get_site`'s own `customDomains[].id` field.** For this site: `www.ideafactory.umd.edu` = `6aba9f5f22a113330909efdd`, `ideafactory.umd.edu` = `6aba9f590888820c72731573`. **Never declare a fix "verified live" from a `.webflow.io` fetch alone** — separately confirm `get_site`'s `customDomains[].lastPublished` matches the top‑level `lastPublished`, AND fetch the actual production custom domain, not just the test subdomain.
- **Webflow breakpoints:** `main` (base/desktop ≥992), `medium` (≤991), `small` (≤767), `tiny` (≤479).
  - **Hero stacks at ≤767px** (NOT 991) — there's a custom `!important` override that keeps the hero 2‑column down to 767, then single‑column at ≤767. The nav collapses at `medium` (≤991).

---

## 3. How we work — conventions that must be kept

- **Class namespacing:** everything custom is prefixed **`if-`** (Idea Factory). Keep this — it's what makes cross‑site copy/paste safe (Webflow matches classes by name; namespacing prevents collisions). See §4.
- **⭐ Verification is done against the REAL LIVE PUBLISHED PAGE, directly, with a real headless browser — NOT an offline HTML/CSS reconstruction (corrected 2026‑12‑07, after an offline‑reconstruction test passed while the real live page had a real, user‑confirmed bug — see HARD RULE #32).**
  - Chromium is pre‑installed at `/opt/pw-browsers/chromium-1194/chrome-linux/chrome`; Playwright is global at `/opt/node22/lib/node_modules/playwright`.
  - **⚠️ CORRECTED: the live site IS directly reachable from headless Chromium.** An earlier note here claimed otherwise ("proxy tunnel TLS closes even with `--proxy-server=$HTTPS_PROXY`") — that was never re-tested for months and was simply wrong. The actual fix: launch with `proxy:{server: process.env.HTTPS_PROXY}` **and** `args:['--ignore-certificate-errors']`, and open each page/context with `ignoreHTTPSErrors:true`. With both of those, `page.goto('https://<site>.webflow.io/<path>')` succeeds directly — confirmed live, repeatedly, including full scroll-sequence testing against the actual production URL.
  - **Working pattern, now the ONLY acceptable one for any verification: launch headless Chromium with the proxy + cert-ignore flags above → `page.goto()` the REAL live/staging URL directly → interact with it for real (scroll, resize, click) → measure/screenshot.** Never build a `file://` reconstruction (stripped scripts, re-inlined CSS, guessed font timing) and treat passing tests against it as equivalent to the real page working — a reconstruction can diverge from reality in ways that are invisible until the user finds the real bug. `curl` is still fine for quickly checking compiled CSS text/hashes, but never as a substitute for an actual browser-rendered, live-URL check before calling something verified.
  - When checking CSS in compiled output, remember Webflow writes **multi‑line rules** and **drops leading zeros** (`0.34em`→`.34em`) and may fold longhands into shorthands (`margin: .3em 0 max(.34em,30px)`). Grep accordingly.
- **Editing the big global embed** (`<style>`+`<script>`, ~21 KB, non‑ASCII + `<script>`): direct `set_settings` often throws `InputValidationError`. Proven workaround: file‑based edit + JSON unicode‑escaping (`×`→`×`, `…`→`…`, `"`→`“/”`, every `<`→`<`), back up first, verify all script tokens intact. **Small** embeds (pure ASCII) set fine directly — see the content‑grow embed in §8.
- **Native hover states:** `data_style_tool update_style` with `pseudo:"hover"` makes a compiled `.class:hover` rule — works for **element‑self** hover only. **Parent‑hover‑child** (`.parent:hover .child`) is NOT representable as a Webflow style; it must live in custom code (an embed `<style>`).
- **User interaction preferences (important):**
  - Post brief status between steps; **do not go silent** during long multi‑call sequences.
  - Use Webflow's terminology precisely — e.g. **"section"** means a top‑level full‑width Section element; call ad‑hoc groups "blocks/groups."
  - Leave **taste calls** (exact sizes, gap amounts, scales) to the user; offer the one‑value dials.
  - Verify before claiming done; show before/after evidence.
  - **⭐ Task‑status markers (user convention, set 2026‑07‑06, UPDATED 2026‑07‑22, THIRD MARKER ADDED 2026‑07‑28 — FOLLOW IT):** three standalone visual flags, each alone on its own line, so the user can read current status at a glance without reading the whole reply: **`YOU PUBLISH.`** — when the next step needs the user to click Publish (or do some other action only they can do, e.g. per the MCP‑2.0 governance note above) before anything further can happen; **`DONE.`** — when a task is fully COMPLETE (verified, not assumed); **`OPEN [Page‑name] PAGE.`** — when the next step needs the user's Webflow Designer tab switched to a specific page before a Designer‑canvas action (chiefly `element_snapshot_tool`) can succeed — see §106 for why this is needed. ⚠️ **2026‑07‑22: `DONE.`/`YOU PUBLISH.` are ALL‑CAPS with a period** — `DONE.` supersedes the earlier lowercase `Done.`. Reserve all three for genuine status — do NOT scatter them through replies or use them loosely elsewhere.
  - **⭐ "What I need from you" visual cue (user convention, set 2026‑07‑06):** whenever you have a specific question OR are WAITING on the user for something before proceeding, write the ASK in **large BOLD text** (e.g. a `##`/`###` bold heading) so it pops out immediately — the user runs several things at once and needs the visual cue. Reserve big‑bold for genuine asks/blockers (same discipline as `Done.` — don't overuse it).
  - **⭐ Permission‑prompt explanation (user convention, set 2026‑07‑08):** whenever a tool call is about to throw up a permission/approval box (publish, git push, other gated actions), accompany it with **one plain‑English line stating what that specific action is for** — not just "publishing now," but what it does/why (e.g. "Publishing so the native `is-current` combo class goes live"). One line is enough; don't over‑explain.
- **⭐ DESIGN PRINCIPLES the user requires on EVERY change (standing, set 2026‑07‑06 — apply PROACTIVELY so there's no second pass):**
  - **Responsive by default.** Whenever you add or size ANYTHING, handle all the responsive breakpoints in the SAME pass — never leave it fixed and make the user catch it later.
  - **⚠️ CORRECTED 2026‑11‑03 (user, explicit, forceful — supersedes the fluid‑`clamp()`‑by‑default guidance this bullet used to carry): a fluid `clamp(min, vw, max)` font‑size is NOT the default anymore.** Reserve it for genuine **special circumstances — large, prominent, featured items only** (a page's own hero headline, a big standalone stat number, something singularly dominant on the page). **For everything else — ordinary section headings, labels, table/body text, links, buttons, a plain sentence anywhere on the page, including "a small sentence at the bottom of a page" — NEVER use `clamp()`, EVER.** Size that text with a plain fixed `font-size`, and if it needs to change across widths, **set the different values on Webflow's native `main`/`medium`/`small`/`tiny` breakpoints** (stepped, not continuous) — the same mechanism already mandated for layout/columns elsewhere in this file. This correction is **not retroactive** — don't go back and convert already‑shipped clamp() text sizes on other pages unless specifically asked; it governs new work going forward. Original context this replaces: a fixed‑px size can still be a real bug if it's simply never checked across breakpoints at all (the Premise callout variants were fixed 48/52/56 and stayed oversized on a narrow viewport because no breakpoint override was ever set for them) — the fix for that failure mode is a native breakpoint override, per this corrected rule, not reaching for `clamp()`.
  - **Proportionality — no random values.** Never pick arbitrary numbers. Choose sizes/spacing that are proportional/harmonious with existing values (a clean fraction of another text size, an even step, etc.), then round to that harmonious near‑value rather than the raw computed one. Example: the Premise callout options **44/48/52/56px = 11/16, 12/16(¾), 13/16, 14/16 of the 64px manifesto** (an even +4px = 1⁄16 ladder; 52 also = ½ the 104px hero headline). Round to px OR to a nicer proportion if one is close (user's example: "3/5 of another text value").
- **⭐ CARD/BOX ARRAYS reuse the site's ESTABLISHED card components + hovers — NEVER invent new ones (user convention, 2026‑07‑06; these are "always hard to get right," so review meticulously — several components are involved):**
  - **The card component = `.if-prog-card`** (the Students/Faculty program grid). Shared‑CSS behavior: `.if-prog-card{transition:transform+box-shadow…}` → **`:hover → transform:scale(1.03); box-shadow:0 14px 34px rgba(0,0,0,0.14); z-index:2`**. Text grows within via the **JS‑inserted `.if-prog-bodyinner` wrapper** (module `program-card-inner` wraps `.if-prog-body`'s content) → `.if-prog-card:hover .if-prog-bodyinner{transform:scale(1.03)}`. Photo variant: `.if-prog-photo{overflow:hidden}` + `:hover img scale(1.04)`. Card text classes: `if-prog-title / if-prog-sub / if-prog-desc`.
  - **A new card grid needs the WHOLE set:** native card elements classed `if-prog-card` (+ `if-prog-body` wrapping the text, `if-prog-title/-sub/-desc`), AND the shared `program-card-inner` JS must run (it inserts `.if-prog-bodyinner`) for the body‑grow. The hover is NOT native (parent‑hover‑child + JS = shared behavior layer). Match the whole set; don't reinvent.
  - **Sibling established hovers to stay consistent with:** news cards `.if-nfeat / .if-nrow / .if-ncard` (+ `.if-news-photo img` scale 1.11) and event cards `.if-event-feat / .if-event-row` — same lift‑scale‑shadow family.
  - **⚠️ Split:** the card LOOK (box, borders, padding, typography) is **native Designer**; the HOVER is the site's **shared behavior layer** (§4). Reusing both satisfies "native/editable" AND "use established styles" at once.

---

## 4. MULTI‑SITE ARCHITECTURE — the core plan (MOST IMPORTANT)

**Goal:** one flagship "master" site here → spin‑off sites that each work standalone, share the look & behavior, and are maintained centrally **without connecting each one to MCP**.

**Workflow the user will use:**
1. Develop everything **here** (the only MCP‑connected project).
2. Use Webflow **"Duplicate Site"** to create the live home site, and again for each spin‑off.
3. In spin‑offs: edit **only content + nav** in the Webflow Designer UI. Never code, never MCP.
4. New animated features are built **here**; the user **copy/pastes the element** from here into a spin‑off and it works there.

**Why this works — two facts:**
1. **"Duplicate Site" is a full clone** — pages, all Designer classes, site‑wide + page custom code, embeds, interactions, CMS, assets, font links. A duplicate is self‑contained and functional with no MCP.
2. **Webflow matches classes by NAME on paste.** Pasting an element whose class already exists in the target (true for all duplicates, since they descend from this master) makes it **adopt the existing class and keep its styling**; new classes paste in as new. So look travels with the paste.

**The two‑layer split (internalize this):**

| Layer | What it is | How it reaches a spin‑off |
|---|---|---|
| **LOOK** | Visual styling = Webflow **Designer classes** (`if-…`) | **Travels automatically with the paste** (Webflow copies + name‑matches classes). Per‑site copies; editable in each site's UI. |
| **BEHAVIOR** | Animations, rollovers, JS, **non‑native CSS** (parent‑hover‑child, keyframes) | **One shared file** referenced by every site. Already loaded, so pasted elements just work. |

**Chosen model = B (single shared linked file), confirmed by the user.** Rationale: the user only edits code **here**, so a single centrally‑maintained file (edit once → all sites) is strictly better than per‑site copies. (Earlier "Option A / self‑contained copies" was **rejected** for this reason.)

- The **shared behavior file** lives in this repo, served via **jsDelivr** (same mechanism as the existing `idea-factory.css`).
- Each site carries a tiny **reference line** in its head/footer custom code. You set it up **once here**; it **duplicates with the site**. No per‑site code work.
- **End‑to‑end:** build feature here → its behavior code is added to the shared file (so it's instantly live in every site) + its Designer classes exist here → user pastes the element into a spin‑off → look travels with paste, behavior already linked → **publish → it works.**

---

## 5. STABILITY · SECURITY · REVERSION (non‑negotiable for the shared file)

The shared file is a single point of failure, so its safety is engineered:

1. **Reversion exists and beats Webflow backups:** the file is in **git** — every change is a reversible commit with a diff. The in‑site reference line is itself covered by **Webflow's** backups. Both ends are recoverable. Keep archived versions in‑repo too.
2. **Live sites pin to IMMUTABLE versions** — reference a jsDelivr **release tag or commit SHA** (`@v1.2.0` / `@<sha>`), **never** `@main`/`@latest`. Versioned/commit URLs are immutable + permanently cached, so **work‑in‑progress physically cannot reach a live site** until a version is deliberately promoted.
3. **Deliberate promotion + canary:** develop on a branch → test with the headless harness → cut a release → roll out to **one** site first, verify, then the rest. **Rollback = re‑pin to the previous tag** (instant, immutable, still cached).
4. **Progressive‑enhancement boundary (limits blast radius):** **layout, structure, base visual styling, and layout‑critical responsive rules stay IN‑SITE** (Designer classes + small in‑site custom code). The shared file is **additive only** (animation/hover/JS). Worst case if the shared file fails to load = sites lose *animations*, but remain correctly laid out, readable, navigable — **not broken.**
5. **Isolation within the file:** every feature is its **own IIFE module wrapped in `try/catch`** with guards for missing elements. One feature erroring cannot halt the others. **Add new modules; do not edit working ones.** CSS additions use unique `if-…` classes.
6. **Integrity/security:** private repo + branch protection (reviewed changes); immutable releases; **optional Subresource Integrity (SRI)** `integrity="sha384-…"` so a browser refuses a tampered/wrong file (trade‑off: each update also updates the hash — reinforces deliberate promotion).
7. **Test gate:** nothing becomes a release until the headless harness confirms every feature fires with zero console errors against real markup.

---

## 6. Per‑duplicate runbook (do this for each new spin‑off)

1. Webflow **Duplicate Site**.
2. **Add the new site's domain(s) to the Adobe Fonts (Typekit) kit allow‑list** — the ONE thing duplication can't do; without it the Interstate font silently fails on the new domain.
3. Confirm the shared‑file **reference line / pinned version** is present (it duplicates automatically).
4. Edit nav + content; set any **site‑specific values** (search/CSE id, absolute links, `#anchors`).
5. Publish.

---

## 7. Shared‑file design rules (when we build it)

- **Goes in the shared file:** the JS modules (hero reader, footer CTA reader, nav‑hide, smooth‑scroll, hover‑grow / content‑grow, search/CSE) and **non‑native CSS** (parent‑hover‑child transforms, keyframes, transitions).
- **Stays in‑site (Designer / small custom code):** layout, base visual styles, and **layout‑critical responsive overrides** (e.g. the hero‑grid breakpoint override at 767/991).
- **Module pattern:** `(function(){ try { /* guard for elements; bind by class; idempotent via a __flag */ } catch(e){ /* swallow */ } })();` — already how the existing JS is written.
- **Also create:** a **Library/holding page** (unlinked from nav) in the master to stage reusable items; and a **promote/rollback runbook** in‑repo.

---

## 8. Work completed (feature log — all live on staging)

- **Back‑to‑top button** (`.if-backtotop`): 32×32, slanted brand shape `clip-path: polygon(0 100%, 0 13%, 100% 0, 100% 100%)`, red `#e21833`, drop‑shadow, fixed at `right: calc(50vw - min(50vw, 620px))` (aligns to footer gold line on wide screens), hidden until scrolled (`.is-visible`).
- **Upcoming Events** hovers: featured card + 3 rows; text grows *within* the boxes in addition to the boxes growing (matched to reference `component-states.css`).
- **Footer**: all reference hover behaviors (links→gold, social→fill gold+scale, give→scale, get‑updates→darker red+scale); email field turns yellow on **focus (click)** only, not hover (`tabindex=0` + `:focus`); footer CTA "Have an idea? Let's build it." has a word‑by‑word **reading** effect on **mouse‑over**, first time per load.
- **Nav**: red header menu bar (`.if-navmenu`) hides when the footer enters view (desktop only).
- **Hero headline** (current element `aabcb7bd-38b6-f36d-eda9-8058b6018dcf`, class `if-hero-h1`): text **"Where ideas get built."** as ONE `<h1>`, 4 animated word‑spans (Where / ideas / get / built.), with **responsive breaks as one element**:
  - Desktop (≥768): **Where / ideas / get built.** (3 lines)
  - Stacked (≤767): **Where ideas / get built.** (2 lines)
  - Mechanism: two zero‑height block break `<div>`s — `if-h1-brk` (permanent) and `if-h1-brk-d` (desktop‑only, `display:none` at **small ≤767** to coincide with hero stacking). A **non‑breaking space** (U+00A0) sits after "Where" so "Where ideas" reads correctly when the break collapses. (`font-pending` class intentionally omitted — headline renders visible without it.)
- **Hero headline min‑gap above the button:** `.if-hero-h1 { margin-bottom: max(0.34em, 30px) }` — floors the gap only when it would collapse (the hero‑left is a `space-between` flex column, height `min(86vh,760px)`), without inflating roomy layouts.
- **Flagship Programs block** (in hero‑left, under Find Your Path): 4 buttons MIPS / UMD I‑Corps / Mtech Ventures / xFoundry, **same‑tab** links (§9).
  - **Markers** `.if-flag-dot-gold/.if-flag-dot-red`: now the slanted brand shape `clip-path: polygon(0 100%, 0 13%, 100% 0, 100% 100%)`, 11px, colors kept (gold `#ffd200` / red `#e21833`).
  - **Arrow** `.if-flag-arrow`: enlarged to **20px** (was 16), gold, `margin-left:8px`, `line-height:1`.
- **Content‑grow hover** on **Find Your Path** + the 4 flagships: each button's content is wrapped in `.if-grow-inner` (inline‑flex, gap 10px, `transition: transform .22s cubic-bezier(.22,1,.36,1)`, `transform-origin:center`); the box stays fixed while content scales. Rules live in a **small dedicated HTML Embed** (element `9f126333-f5f5-fbde-214e-b34f253afce7`, inside `.if-flagship`, placed OUTSIDE the hero‑left flex so it can't affect spacing):
    `.if-flag-btn:hover .if-grow-inner{transform:scale(1.07)}` and `.if-btn-primary:hover .if-grow-inner{transform:scale(1.06)}`

---

## 9. Quick reference (IDs, classes, tokens, values)

**Key element IDs** (component = page `6a316b1d0f02a4cda75a51fb`):
- Global embed (all shared CSS+JS, ~21 KB): `0f5b57ba-08a4-b91e-1136-12fc304ec3c2`
- Content‑grow hover embed (small): `9f126333-f5f5-fbde-214e-b34f253afce7`
- Hero `<h1>`: `aabcb7bd-38b6-f36d-eda9-8058b6018dcf`
- Hero CTA wrapper `.if-hero-cta`: `9636f821-0bbc-96b0-7317-8726126460a9`; Find Your Path `<a>` `.if-btn-primary`: `9636f821-0bbc-96b0-7317-8726126460a8` (href `#audience`)
- Flagship row `.if-flagship-row`: `c5159dfc-7fe0-36e0-9b7b-0c0e24db0e4d`

**Flagship links (same tab, no new‑tab):** MIPS `https://www.mips.umd.edu/` · UMD I‑Corps `https://www.icorps.umd.edu/` · Mtech Ventures `https://www.mtechventures.umd.edu/` · xFoundry `https://www.xfoundry.org/`

**Brand tokens** (from `project/tokens/`): `--md-red #e21833` · `--md-gold #ffd200` · `--md-black #000000` · `--md-white #ffffff` · `--action-hover #c2142b` · `--action-active #a40f23`. Eases: `--ease-out cubic-bezier(0.22,1,0.36,1)`, `--ease-spring cubic-bezier(0.34,1.55,0.42,1)`.

**⭐ Same palette, now also on record as real Webflow color variables (added 2026‑09‑26)** — these show up as named swatches in the Designer's color picker, not just CSS tokens. **Use these exact names on every site; never re‑derive different names for the same 10 colors.** Core 4: **Maryland Red** `#E21833` · **Maryland Gold** `#FFD200` · **Black** `#000000` · **White** `#FFFFFF`. Semantic 6 (added same day, per user request): **Text Body** `#222222` · **Text Muted** `#454545` · **Text Subtle** `#7F7F7F` · **Border** `#E6E6E6` · **Border Strong** (references the **Black** variable, not a separate static hex) · **Surface Muted** `#F4F4F4`. Currently live on all 7 sites: this master site (`6a316b1a0f02a4cda75a50e7`, always‑writable, no exception needed — user confirmed 2026‑09‑26 they'll keep working here too) and the Idea Factory spin‑off (`6ab68d5e2db5d054067d314b`, the other standing‑write site), plus, under the one‑time exception logged in HARD RULE #16 (this palette ONLY, not general write access): UMD I‑Corps/MIPS/ASPIRE/Mtech Ventures/CBSCF. **Note confirmed by the user (2026‑09‑26): there is NO separate "logo red" — a `#e11e34` value found baked into `if-logo.svg`'s fills is a corrupted/incorrect artifact, not a legitimate second red. Never use it; treat `#E21833` as the one and only official red, including if the logo SVG itself is ever corrected.** **Standing rule: as work resumes on ANY spin‑off not yet in that list, add this same 10‑color palette to it too, under these exact names, before or alongside whatever else is being done there.**

**⭐ FONT USAGE PROTOCOL (established from project start, carries to every spinoff — read this before touching any text element's font-family/size/color):**

| | Interstate | Georgia |
|---|---|---|
| **What** | Primary sans‑serif, Adobe Fonts/Typekit. Weights: 400/500/700/800 only (no 900). | Established serif, native Designer font. |
| **Used for** | Headings, nav, buttons, labels, UI chrome — always. | Body/descriptive paragraph copy on white/light backgrounds: `if-mani-p`, `if-prog-desc`, `if-tag-p`, `if-event-row-meta`, `if-aud-intro`, `premise-lead`, `syn-loop-txt`, `move-desc`, and any class built on these. |
| **Exception** | — | Small Georgia text on a colored/dark background reads badly (thin serifs) — that ONE instance gets its own scoped combo converting it to Interstate, without touching the shared Georgia base class. Confirmed instances: `cta-fine`, `program-page-aspire-hero-body`, `program-page-aspire-glance-desc-onred`, `program-page-aspire-mentor-body-light`, `program-page-aspire-alert-text`. Each is an individually‑scoped fix — never a sitewide conversion, and never grounds for treating Georgia as deprecated/marginal generally. |

**Size:** 16px minimum floor for all body text, sitewide — anything under requires the user's explicit, individual authorization.

**Weight rule:** colored/dark‑background text gets one weight step heavier than its white‑background equivalent (400→500→700→800 ladder) — the user's own stated general practice.

**⛔ HYPERLINKS INSIDE BODY TEXT — NOT A SPECIAL CASE OF EITHER COLUMN ABOVE, A THIRD, SEPARATE RULE (established from the project's start; re‑confirmed 2026‑10‑07 after being missed mid‑session — see CLAUDE‑HISTORY.md §277/§20/§72 for the full history):**
**Georgia is NEVER used for an inline hyperlink, anywhere on the site, regardless of the surrounding paragraph's own font and regardless of what a layout‑guide image appears to show at a glance.** Every inline link inside body copy uses the established class **`if-inline-link`** (confirmed live 2026‑10‑07): `font-family:Interstate`, `font-weight:700`, `letter-spacing:-0.4px`, `color:#e21833`, `text-decoration:none`, `display:inline`. This exact combination was deliberately tuned months ago — specifically *because* Georgia and Interstate don't sit at the same visual size/weight when juxtaposed — so that a bold, tightly‑tracked Interstate link visually "melds" into an adjacent Georgia paragraph instead of jarring against it. **A layout guide's low‑resolution rendering of this melded look can read as serif at a casual glance — that is not evidence it's Georgia; this rule overrides that visual impression every time.** The interactive/hover variant `if-inline-link-grow` (adds a `scale()` hover transform on the same base values, `font-size:18px` in its own contexts) is for hover‑grow use cases, not a different font treatment. On a page using page‑scoped classes instead of the shared `if-` ones directly (HARD RULE #11), recreate these EXACT values under the page's own naming convention — never invent different values, and never re‑derive a hyperlink's font from a guide image as if this were still an open decision.

**⚠️ CONSOLIDATED HERE, 2026‑11‑30, because a request for "the font rules in brief" dropped all three — they're written correctly elsewhere in this file, but under HARD RULES about other topics, not here, so anyone (human or session) scanning §9 for "the font rules" alone would miss them. They are REAL, standing, equal‑weight requirements — restated in full here, not just cross‑referenced, so this section is actually complete on its own:**
- **Never write a bundled `font` shorthand property when setting a style via `data_style_tool`.** Always the four separate longhand fields: `font-family` + `font-size` + `font-weight` + `line-height`. A bundled `font` value renders correctly but leaves Webflow's Typography panel fields blank/uneditable in the Designer — full detail and the "why" in HARD RULE #4 (which covers every bundling shorthand, not just this one).
- **A native element's typography must be verified actually RENDERING in the Designer (`element_snapshot_tool`) before calling any font change done** — never conclude "done" from compiled/published CSS alone, and never from a value merely being present in stored style data. Full detail in HARD RULE #1.
- **Every new spinoff site needs its domain added to the Adobe Fonts (Typekit) kit's allow‑list** — the one thing "Duplicate Site" cannot do for you. Skip this and Interstate silently fails on that domain with no error; the per‑duplicate runbook (§6) has the full spin‑off checklist this belongs to.

**Hero reading‑animation JS** (in the global embed): selects words via `h1.querySelectorAll(':scope > span')` (so non‑span break divs are ignored); generalized `words.forEach`; timing `D=180, gap=40, ideasExtra=520, lastExtra=640, ideasPause=110, workPause=150`; word index 1 ("ideas") gets the pause, last word gets the settle; triggers on the hero `<section>` `mouseenter`/`touchstart`; settle adds class `hero-settling`. Guarded by `h1.__ifhero`.

**Interstate woff2 (for offline test font embedding)** — from the typekit CSS `https://use.typekit.net/fdu6zpb.css`, the `interstate` normal faces: w700 and w800 `url(...)format("woff2")` entries (download with a `Referer:` header).

---

## 10. Pending / next steps (in order)

1. ✅ **DONE** — Read‑only **audit** of every code/style piece (see §0 AUDIT).
2. ✅ **DONE** — **Consolidated** behavior into the shared file; published to jsDelivr pinned by SHA.
3. ✅ **DONE** — **Wired the pinned reference** into site head/footer custom code (duplicates with the site).
4. ✅ **DONE (with a deliberate stop)** — **Class‑system audit + safe cleanup.** Removed the one true orphan (`if-old-marker`); the remaining "duplicates" are harmless and **unsafe to bulk‑remove** — full analysis + decision in **§11**.
5. ✅ **DONE** — **Library/holding page** (`/library`, draft, id `6a444ec15e773093da8f579e`) **+ promote/rollback runbook** (`RUNBOOK.md`).
6. **Verify** the live site is behavior‑equivalent before/after each future change (ongoing, via the offline harness).

---

## 11. Class‑system audit (done 2026‑06‑30) — what was cleaned, what was deliberately left

**Goal of the pass:** remove duplicate/orphan Designer classes **without risking the just‑stabilized site.**

**What was removed (safe, verified live):**
- **`if-old-marker`** — a dead leftover from the pre‑reshape flagship markers. **0 elements used it**, the name was **unique** (no same‑name twin), and it appeared in **no** code (CSS/JS). Removed via `remove_style` + published. Live compiled CSS went 82,994 → 82,793 B; the **only** selector that disappeared was `.if-old-marker` (diffed old vs new). Nothing else changed.

**What was found but DELIBERATELY LEFT (and why):**
- The Designer has **systematic same‑name duplicate style objects** — whole families minted twice (almost certainly from section rebuilds/paste passes via the HTML builder). Confirmed families (by ID prefix):
  - Header/nav/UMD‑bar/ID‑band/logo: `dea6a492…` **and** `b6a33b02…`
  - Footer: `64849047…` **and** `f9df5d3a…`
  - Events: `2d4615f7…` **and** `b470175c…`
  - Audience cells + Stage cells: a **global** copy *and* a **combo** copy of the same name (`if-aud-c1`, `if-stage-cell-1`, …).
  - Plus the noted `.if-sub-field` (2 objects, only 1 applied).
- **Why leaving them is correct / harmless:** Webflow **dedupes same‑name globals to a single rule at publish** — verified: `if-footer`, `if-logo-mark`, `if-stage-cell` each emit **one** rule in the compiled CSS despite 2–4 style objects. So the live site is **not** bloated; the duplicates are **Designer‑panel metadata clutter only**, with ~zero functional cost.
- **Why bulk removal is UNSAFE here (both available mechanisms are dangerous):**
  1. **MCP `remove_style` / `rename_style` are BY‑NAME only** (no style‑ID target). With two objects both named `if-footer` (one live, one orphan), a by‑name call **can't be aimed at the orphan copy** — it could take down the live one. There is no low‑stakes same‑name pair to safely test the semantics on (every pair has one live copy).
  2. **Webflow's built‑in "Remove unused styles" (Style Manager → Clean up) is ALSO unsafe here** — it deletes any class not applied to a **static** element, which would purge **runtime‑applied state classes whose styling lives in the Designer**, e.g. **`is-visible`** (added by JS for the back‑to‑top reveal; its `.if-backtotop.is-visible` rule is Designer‑defined, **not** in the shared file — confirmed `is-visible`/`if-backtotop` appear **0×** in `idea-factory.css`). Running Clean Up would break the reveal. (Other JS‑toggled classes to protect similarly: `if-open`, `hero-settling`, `if-hero-word*` — though several of those are styled in the shared file, so check before trusting Clean Up on any of them.)
- **Decision:** keep the harmless duplicates. The cosmetic tidiness is **not worth** the breakage risk on a business‑critical, recently‑regressed site. If we ever want them gone, the only safe route is a **careful, manual, per‑class pass in the Designer** (the Style Manager shows a live element‑count badge per class — delete only copies showing "0 elements", and **never** delete `is-visible` or other JS‑applied state classes), one at a time, publishing + verifying between deletions.

**Spin‑off note:** duplicates **travel with Duplicate Site**, but they're equally harmless there. They do **not** affect copy/paste of Sections (Webflow name‑matches on paste).

---


## 12+. FULL CHRONOLOGICAL BUILD HISTORY — split out to `CLAUDE-HISTORY.md` (2026‑09‑09)

This file had grown to 1.1MB / ~145,000 words (3,439 lines) by accumulating every session's dated §‑numbered log entry, per the MAINTENANCE RULE above — and because the whole file gets auto-injected as project instructions every session, that size was causing severe context pressure and much more frequent automatic compaction. So the log was split at exactly this point: everything before this line (HARD RULES, OPERATING PROTOCOL, STATUS, environment/ID reference, conventions, architecture) stays here and keeps getting injected every session; the full dated history that used to continue as §12 onward — every structural decision, bug, and fix across every spinoff site, through the most recent entry — now lives in **`CLAUDE-HISTORY.md`**, in this same repo, unchanged and complete. (Every "§N" reference elsewhere in this file for N ≥ 12 points into that file.)

**`CLAUDE-HISTORY.md` is NOT auto-injected.** Read it directly (Read tool, or a targeted `grep`) whenever a task genuinely needs deep historical context — e.g. recovering an old asset ID, checking why a class/ID exists, resolving a duplicate‑style‑object question, or understanding a specific page's build history.

**MAINTENANCE RULE, continued: every session must still record every structural decision, convention, and shipped feature — but append new dated entries to `CLAUDE-HISTORY.md`, continuing its numbering (the next entry is §157), NOT to this file.** Keep this active file reserved for HARD RULES, the OPERATING PROTOCOL, environment/ID reference, standing conventions, and current STATUS/pending items — only what every session genuinely needs re‑injected every time. If this file starts growing large again, that's the signal to prune stale/completed STATUS detail into the history file too, not to let it re‑balloon.
