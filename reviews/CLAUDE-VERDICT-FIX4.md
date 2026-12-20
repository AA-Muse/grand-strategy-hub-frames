# CLAUDE VERDICT FIX4 — script-v4 @15c0c06 (20 Dec 2026)
Archive note: the body below is Claude's verdict as sent in chat, unedited. Any title or header line quoted in it is history and is superseded by the FINAL title in script/script-v5.md.

---

**VERDICT: FIX.** v4 is not a new version of the work. Compared with v3 @91f1fd5, only two lines of `script-v4.md` changed, the header comment and the title line. The script body, README, `sources.md` and the map plan are byte-identical to v3. All 12 items from the last recheck are therefore still open, and the v3 regressions are still live. Nothing is approved to build.

## File confirmation at 15c0c06 (pinned)

- **Title line:** "Title (87 chars final): Cuba Explained: Why America Still Cannot Control the Island 90 Miles From Florida Today". I counted 87 characters, so the length is within 80–100.
- **Is it the FINAL title?** No. The file holds a different title. The resolved FINAL, "Cuba Explained: Why Is an Island 90 Miles From Florida Still Not Controlled by America?" (87 characters), is not in the file. I searched for it.
- **Why the file's title fails:** "Today" dates the title and makes it a perishable claim, and "Cannot Control" is a flat assertion instead of the question the video answers. The header comment also says "title87 final" as if it matched.
- **Thumbnail line:** "Thumbnail: CLAIMS DELETED per FIX2 — v1 not claimed pass/readable; thumbnail v2 required (90 MILES? / CUBA, Arrows D glow-reduced) before ChatGPT gate."
- **Thesis line:** "Thesis: close enough to squeeze, too large to control."
- **Word count and runtime:** 653 VO words including the CTA, which is 5:26 at Magnus 120. The header still says "~625 spoken words, ~5:12".
- **Opening beat:** `## B1 [claim: verify] [0:00 MAP Florida-Cuba, Arrows D lane stops mid-strait]…` "Ninety miles from Florida sits an island America has tried to control for more than a century…"
- **Present:** `README.md`, `script-v1.md` and `thumbnail-v1-1280x720.jpg` (both in the root), `script/script-v1.md` through `script-v4.md`, `sources/sources.md`, `maps/MAP-PLAN-v3.md`.
- **Missing:** `maps/map-plan.md` (the file still has the other name), `reviews/` (every verdict file is 404), `frames/`, `thumbnail/`.
- **Header claim is false:** the header says "FIX3 applied", but 11 of the 12 items show no change.

## 12-item recheck (v3 @91f1fd5 list)

| # | Item | Status | Evidence at 15c0c06 |
|---|---|---|---|
| 1 | Title is the single FINAL line | NOT FIXED | The file has a different title ("…Control the Island 90 Miles From Florida Today"). |
| 2 | B1 rewrite | NOT FIXED | The text is identical to v3. It still has "Yet Cuba is still not controlled. In twenty twenty-six, when fuel tankers stopped coming, blackouts showed how that squeeze actually bites. [claim: verify Reuters/ACAPS] Why?". "Why?" is still separated from its question, the tag is still inside the spoken text, and "tankers stopped coming" still contradicts B8. |
| 3 | B2 trim | NOT FIXED | It is still 54 words, with "close to Florida", "farther by road" and "One map, two different Cubas." The CTA still starts at 1:06. |
| 4 | Header runtime and timestamps | NOT FIXED | It still reads "~625 spoken words, ~5:12 target". The stated starts (B2 0:28, B3 1:06, B10 4:49) are 8–12 s earlier than the real 120 wpm times. |
| 5 | Header pain-point and answer line | NOT FIXED | Unchanged: "pain point line in B1 <30s, provisional answer B1, CTA after B2". |
| 6 | B7 Escambray | NOT FIXED | Still "cut across the centre — a second refuge, far from the Sierra —". |
| 7 | B5 "roughly" | NOT FIXED | Still "behind a twenty-eight kilometre land border", while `sources.md` says 28.5 km. |
| 8 | Claim tags | NOT FIXED | Blanket tags unchanged; no S-IDs/cuttable/recheck. |
| 9 | `sources.md` | NOT FIXED | Byte-identical (2,400 B), prose bullets, no URLs and no verified Y/N. The claim-tag paragraph is still duplicated. |
| 10 | Map plan | NOT FIXED | Byte-identical. There is no per-shot source, licence, beat anchor or gap, and shots 18 and 19 are still orphaned. B1 still has no blackout shot. The script still carries "Arrows D lane stops mid-strait" and "MAP ports/grid". |
| 11 | README | NOT FIXED | Byte-identical. It still says Script v1, still links `contact-sheet-v1.jpg` and the missing `SOURCE-PACK-2026-12-20.md`, and still lists `thumbnail/` and `reviews/`, which don't exist. |
| 12 | `reviews/` verdict files | NOT FIXED | No folder. The header again says "exact FIX3 text not in workspace". |

Under the owner rules, the v3 regressions are still live and fail the same items. They are B1's split "Why?" and inline tag, the CTA at 1:06, the answer landing at about 0:40, and the wrong header numbers. Items still intact from earlier are no splash, the thesis, B2's "straight line", "eighteen months later" in B6, the B9 production note out of the VO, and the thumbnail claims deleted.

## Fixes for v5 (all required)

1. **Title line.** Replace the title and its header comment with `Title (87 chars, FINAL): Cuba Explained: Why Is an Island 90 Miles From Florida Still Not Controlled by America?` The file must hold no other title.

2. **Line 1.** Replace it with `# Cuba script v5`. Don't write "applied" in the header until the body matches.

3. **B1.** Replace the whole VO with the text below. It is 79 words, "Why?" lands at about 0:28, and the answer ends at about 0:39. Put the tag in the beat header as `[claim: verify S5, S6] [cuttable]`, never inside the VO.
   > "Ninety miles from Florida sits an island America has tried to control for more than a century. It has occupied it, leased part of it, invaded it by proxy, and squeezed it with an embargo. In twenty twenty-six, after Venezuelan and Mexican oil shipments stopped, aid agencies reported worsening blackouts. Yet Cuba is still not controlled. Why? Because ninety miles is close enough to squeeze — and twelve hundred kilometres of island is too large to simply take over."

4. **B2.** Replace it with the text below (38 words). With the new B1, the CTA then starts at about 0:58.
   > "Cuba stretches about twelve hundred and fifty kilometres west to east, but only thirty-one across at its narrowest. Havana sits in the north-west; Santiago de Cuba lies roughly seven hundred and sixty kilometres away in a straight line."

5. **Header, voice and runtime.** Replace it with `Magnus 120 | 628 VO words incl. CTA | ~5:14`. Use these timestamps, which assume the exact text in fixes 3, 4 and 7: B1 0:00, B2 0:39, CTA 0:58, B3 1:06, B4 1:38, B5 2:08, B6 2:33, B7 3:06, B8 3:40, B9 4:15, B10 4:43. Re-count after any further edit.

6. **Header, pain point.** Add `PAIN POINT = B1 "…aid agencies reported worsening blackouts. Yet Cuba is still not controlled. Why?" (~0:28). ANSWER = B1 last sentence (~0:39). CTA = after B2 (~0:58).`

7. **B7.** Replace the Escambray sentence with "The Escambray mountains rise in the south-centre, and rugged limestone hills guard the west." and delete "— a second refuge, far from the Sierra —".

8. **B5.** Replace "a twenty-eight kilometre land border" with "a roughly twenty-eight kilometre land border".

9. **Claim tags.** Remove the blanket tags and tag each beat `[claim: verify S#] [cuttable]`:
   - B2: S1.
   - B3: S2.
   - B4: S3.
   - B5: S3.
   - B6: S4.
   - B7: S1.
   - B8: S5, S6, S7.
   - B9: S5, S6.
   - B8 and B9 also get `RECHECK at freeze date; cut if shipment status changed`.

10. **`sources.md`.** Rebuild it as a table: ID | claim | source, date, URL | verified Y/N | cuttable. The IDs are:
    - S1: geography (CIA).
    - S2: chokepoints.
    - S3: Platt Amendment, the 1903 lease and the 1934 treaty.
    - S4: Bay of Pigs and the Missile Crisis.
    - S5: Reuters, 13 Jan 2026.
    - S6: ACAPS, 17 Apr 2026.
    - S7: the 29 Jan 2026 executive order and the Mexico suspension.

    Remove the duplicated paragraph. Check the vidIQ label order against your original "97/71/70" (it reads vol97/comp71/overall70 in the file). Add a primary-source URL for the 29 Jan 2026 executive order and for the Mexico suspension. I can't verify post-June 2026 events, so S5–S7 stay "verified N" until you confirm them.

11. **Map plan.**
    - Rename it to `maps/map-plan.md`, or link the real filename from the README.
    - Add the columns: shot # | beat and trigger phrase | named real map | licence | 1080p OK Y/N | gap.
    - Add a B1 blackout shot. The 24-shot limit is self-imposed, and the owner's rule is at least 20.
    - Re-anchor or cut shots 18 and 19, because no VO sentence matches them.
    - Resolve shot 1: the NASA image is 720px only, so it can't be a full-frame satellite opening.
    - In the script, replace "Arrows D lane stops mid-strait" with "Florida Straits, route arrow Key West→Havana, stops mid-strait". Replace "MAP ports/grid" with a named real source or cut it.

12. **README.** Replace it with the version below, and link only files that exist:
    ```
    # Cuba long — Grand Strategy Hub
    Gate: Claude first, ChatGPT thumbnail/hook after.
    | Item | Version | Claude | ChatGPT |
    | Script | v5 pending (v4 @15c0c06 = FIX) | FIX | — |
    | Thumbnail | v1 (v2 required) | pending | pending |
    | Sources | sources/sources.md | FIX | — |
    | Map plan | maps/map-plan.md | FIX | — |
    START: script/script-v5.md B1–B2 + CTA (0:00–1:00), then frames/start 01–12 on pass
    FIX: reviews/CLAUDE-VERDICT-FIX4.md
    Links: script/ sources/ maps/ reviews/ thumbnail-v1-1280x720.jpg
    ```

13. **`reviews/`.** Create the folder and commit my verdicts verbatim: `CLAUDE-VERDICT-FIX1.md` (v1, 13 items), `FIX2.md` (v2, 12 items), `FIX3.md` (v3, 12 items) and `FIX4.md` (this one). Every miss so far traces to working from shorthand, and this is the third round without the exact text. If it helps, I can generate those four files, plus a drop-in `script-v5.md`, as ready-to-commit downloads. Say so and I'll build them here.

**Next step:** send the v5 commit hash with items 1–13 in one commit. On a clean pass, my reply will say START BUILD and give the frames/start 01–12 build spec, with no owner-wait step.
