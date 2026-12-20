# CLAUDE VERDICT FIX3 — script-v3 @91f1fd5 (20 Dec 2026)
Archive note: the body below is Claude's verdict as sent in chat, unedited. Any title or header line quoted in it is history and is superseded by the FINAL title in script/script-v5.md.

---

**VERDICT: FIX.** v3 fixes part of the list but regresses on items that were fixed in v2, so under owner rule 2 it fails. Nothing is approved to build.

## File confirmation at 91f1fd5 (pinned)

- **Title line:** "Title (90 chars, owner SEO 80-100 rule overrides FIX2 'title68' shorthand — flag to Claude): Cuba Explained: Why America Wants the Island 90 Miles From Florida After Venezuela in 2026"
- **Thumbnail line:** "Thumbnail: CLAIMS DELETED per FIX2 — v1 not claimed pass/readable; thumbnail v2 required (90 MILES? / CUBA, Arrows D glow-reduced) before ChatGPT gate."
- **Thesis line:** "Thesis: close enough to squeeze, too large to control."
- **Word count:** I counted 653 VO words including the CTA. The header says "~625 spoken words, ~5:12". At Magnus 120 the real runtime is 5:26.
- **Opening beat:** `## B1 [claim: verify] [0:00 MAP Florida-Cuba, Arrows D lane stops mid-strait]…` "Ninety miles from Florida sits an island America has tried to control for more than a century…"
- **Files that exist:** `README.md`, `script-v1.md` (root), `thumbnail-v1-1280x720.jpg` (root), `script/script-v1.md`, `script/script-v2.md`, `script/script-v3.md`, `sources/sources.md`, `maps/MAP-PLAN-v3.md`.
- **Missing:** `maps/map-plan.md` (the file is named differently), `reviews/`, `frames/`, `thumbnail/`.

**Changes across the three commits:**
- **782375f:** adds `script/script-v3.md`.
- **ca4f4a2:** adds `sources/sources.md`. The script is byte-identical to 782375f.
- **91f1fd5:** adds `maps/MAP-PLAN-v3.md`. The script and README are byte-identical to the previous commit.
- **README:** never changed in any of the three. It is the same as v2.

## Title conflict, resolved

**The owner's 80–100 rule wins.** It is the later, explicit rule, and 100 is YouTube's own cap. The 80-character ceiling I used came from the earlier SEO limits. My 68-character title also falls under the owner's 80 minimum, so I'm withdrawing it.

**FINAL title (87 characters, counted by script):**
`Cuba Explained: Why Is an Island 90 Miles From Florida Still Not Controlled by America?`

- It keeps Cuba, 90 Miles and Florida, and it follows your "X Explained:" pattern.
- I'm dropping the old wording for two reasons. "America Wants the Island" isn't what the script argues. "After Venezuela in 2026" puts a `[claim: verify]` item in the title, and the keyword data in `sources.md` backs Cuba (vidIQ 97/71/70), not Venezuela.
- The file must hold only this one line, marked FINAL, with no alternatives.

## Regressions against v2 (each fails its item)

- **B1 pain sentence:** the new sentence sits between "Yet Cuba is still not controlled." and "Why?", so "Why?" no longer follows its question.
- **B1 inline tag:** `[claim: verify Reuters/ACAPS]` is now inside the spoken text.
- **B1 overstatement:** "when fuel tankers stopped coming" contradicts B8, which says only Venezuelan and Mexican shipments stopped.
- **CTA timing:** at 120 wpm the CTA now starts at 1:06, which fails "by 1 min".
- **B1 answer timing:** the answer lands at about 0:40, not inside the file's own "<30s".
- **Header and timestamps:** the header numbers and every stated timestamp are wrong, by 8–12 seconds early.

## 12-item recheck

| # | Item (v2 @637eb9f) | Status | Evidence |
|---|---|---|---|
| 1 | Title | PARTLY | The 90-character length is compliant under the owner rule. The wording is unchanged and the conflict is only "flagged", not resolved. |
| 2 | Thumbnail line | FIXED | "CLAIMS DELETED per FIX2". There is still no thumbnail v2 file, which blocks the ChatGPT gate but not frames/start. |
| 3 | Magnus and runtime header | PARTLY | "Magnus speed 120, ~625 spoken words, ~5:12 target" is present but wrong (653 words, 5:26). |
| 4 | Pain point and answer marks | PARTLY | The header says "pain point line in B1 <30s, provisional answer B1, CTA after B2" without quoting the sentence. B1's pain sentence is split and the answer ends at about 0:40. |
| 5 | B2 "straight line" | FIXED | "in a straight line in the south-east — farther by road". |
| 6 | B7 Escambray | NOT FIXED | Still "cut across the centre", and it adds "a second refuge, far from the Sierra", which is a new unsourced claim. |
| 7 | B10 last line | FIXED | "Ninety miles was never control." The loaded "problem" line is gone. |
| 8 | Claim tags | PARTLY | Every beat except the CTA is blanket-tagged `[claim: verify]`. There are no "cuttable" tags, no source IDs and no recheck line. The B1 inline tag is a regression. |
| 9 | `sources.md` | PARTLY | It exists (2,400 B) but is prose bullets with no table, no URLs and no verified Y/N. The claim-tag paragraph is duplicated. The README's `SOURCE-PACK-2026-12-20.md` is still 404. |
| 10 | Map plan | PARTLY | It exists as `maps/MAP-PLAN-v3.md` with 24 numbered shots, but there is no per-shot source, licence, beat anchor or gap. Shots 18 and 19 match no VO sentence. B1's new blackout sentence has no shot. The script still carries 10 beat-level MAP labels, with "Arrows D lane stops mid-strait" and "MAP ports/grid" unchanged. |
| 11 | README | NOT FIXED | It is byte-identical at all three commits. It still says Script v1, links `contact-sheet-v1.jpg` and `SOURCE-PACK`, and lists `thumbnail/` and `reviews/`, which don't exist. |
| 12 | `reviews/` verdict file | NOT FIXED | There is no `reviews/` folder. The v3 header again says "from CLAUDE-VERDICT-FIX2.md shorthand; exact verdict text not in workspace". |

Still intact from earlier: no splash, the thesis line, "eighteen months later" in B6, the B9 production note kept out of the VO, and the thumbnail claims deleted.

## Fixes for v4 (all required)

1. **Title line.** Replace it with `Title (87 chars, FINAL): Cuba Explained: Why Is an Island 90 Miles From Florida Still Not Controlled by America?` and delete the flag text.

2. **B1.** Replace the whole VO with the text below, and move the tag to the beat header as `[claim: verify S5, S6] [cuttable]`, outside the VO. It is 79 words. "Why?" lands at about 0:28 and the answer ends at about 0:39.
   > "Ninety miles from Florida sits an island America has tried to control for more than a century. It has occupied it, leased part of it, invaded it by proxy, and squeezed it with an embargo. In twenty twenty-six, after Venezuelan and Mexican oil shipments stopped, aid agencies reported worsening blackouts. Yet Cuba is still not controlled. Why? Because ninety miles is close enough to squeeze — and twelve hundred kilometres of island is too large to simply take over."

3. **B2.** Replace it with the text below (38 words). With the new B1, the CTA then starts at about 0:58.
   > "Cuba stretches about twelve hundred and fifty kilometres west to east, but only thirty-one across at its narrowest. Havana sits in the north-west; Santiago de Cuba lies roughly seven hundred and sixty kilometres away in a straight line."

4. **Header, runtime.** Replace the voice line with `Magnus 120 | 628 VO words incl. CTA | ~5:14`. Use these timestamps, computed from the exact text in fixes 2, 3 and 6: B1 0:00, B2 0:39, CTA 0:58, B3 1:06, B4 1:38, B5 2:08, B6 2:33, B7 3:06, B8 3:40, B9 4:15, B10 4:43. Re-count after any further edit.

5. **Header, pain point.** Add `PAIN POINT = B1 "…aid agencies reported worsening blackouts. Yet Cuba is still not controlled. Why?" (~0:28). ANSWER = B1 last sentence (~0:39). CTA = after B2 (~0:58).`

6. **B7.** Replace the Escambray sentence with "The Escambray mountains rise in the south-centre, and rugged limestone hills guard the west." and delete "— a second refuge, far from the Sierra —".

7. **B5.** Replace "a twenty-eight kilometre land border" with "a roughly twenty-eight kilometre land border", since `sources.md` says 28.5 km.

8. **Claim tags.** Remove the blanket tags and tag each beat `[claim: verify S#] [cuttable]`:
   - B2: S1.
   - B3: S2.
   - B4: S3.
   - B5: S3.
   - B6: S4.
   - B7: S1.
   - B8: S5, S6, S7.
   - B9: S5, S6.
   - B8 and B9 also get `RECHECK at freeze date; cut if shipment status changed`.

9. **`sources.md`.** Rebuild it as a table: ID | claim | source, date, URL | verified Y/N | cuttable. The IDs are:
   - S1: geography (CIA).
   - S2: chokepoints.
   - S3: Platt Amendment, the 1903 lease and the 1934 treaty.
   - S4: Bay of Pigs and the Missile Crisis.
   - S5: Reuters, 13 Jan 2026.
   - S6: ACAPS, 17 Apr 2026.
   - S7: the 29 Jan 2026 executive order and the Mexico suspension.

   Remove the duplicated paragraph. Check the vidIQ label order against your original "97/71/70" (it reads vol97/comp71/overall70 in the file). Add a primary-source URL for the 29 Jan 2026 executive order and for the Mexico suspension. I can't verify post-June 2026 events, so these stay `verified N` until you confirm them.

10. **Map plan.**
    - Rename the file to `maps/map-plan.md`, or link it from the README under its real name.
    - Add the columns: shot # | beat and trigger phrase | named real map | licence | 1080p OK Y/N | gap.
    - Add a B1 blackout/tanker shot. The 24-shot limit is self-imposed, and the owner's rule is at least 20.
    - Re-anchor or cut shots 18 (quarantine line) and 19 (embargo trade lanes), because nothing in the VO matches them.
    - Resolve shot 1: `sources.md` says the NASA image is 720px only, so it can't be a full-frame satellite opening.
    - In the script, replace "Arrows D lane stops mid-strait" with "Florida Straits, route arrow Key West→Havana, stops mid-strait". Replace "MAP ports/grid" with a named real source or cut it.

11. **README.** Replace it with the version below, and link only files that exist:
    ```
    # Cuba long — Grand Strategy Hub
    Gate: Claude first, ChatGPT thumbnail/hook after.
    | Item | Version | Claude | ChatGPT |
    | Script | v4 pending (v3 @91f1fd5 = FIX) | FIX | — |
    | Thumbnail | v1 (v2 required) | pending | pending |
    | Sources | sources/sources.md | FIX | — |
    | Map plan | maps/map-plan.md | FIX | — |
    START: script/script-v4.md B1–B2 + CTA (0:00–1:00), then frames/start 01–12 on pass
    FIX: reviews/CLAUDE-VERDICT-FIX3.md
    Links: script/ sources/ maps/ reviews/ thumbnail-v1-1280x720.jpg
    ```

12. **`reviews/`.** Create the folder and commit my verdicts verbatim as `CLAUDE-VERDICT-FIX1.md` (v1, 13 items), `FIX2.md` (v2, 12 items) and `FIX3.md` (this one). Delete "shorthand; exact verdict text not in workspace" from the script header. Every error in v3 traces to working from shorthand.

**Next step:** send the v4 commit hash, with the script, `sources.md`, `map-plan.md`, README and `reviews/` in one commit. If it passes, my reply will say START BUILD for frames/start 01–12, with no owner-wait step.
