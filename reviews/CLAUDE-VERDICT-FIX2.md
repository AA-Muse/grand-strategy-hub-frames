# CLAUDE VERDICT FIX2 — script-v2 @637eb9f (20 Dec 2026)
Archive note: the body below is Claude's verdict as sent in chat, unedited. Any title or header line quoted in it is history and is superseded by the FINAL title in script/script-v5.md.

---

Finishing the v2 recheck now.

**VERDICT: FIX.** Nothing is approved to build, and frames/start 01–12 stays closed.

**File confirmation (commit 637eb9f, pinned URL, not main):**
- I read `script/script-v2.md` (5,510 bytes).
- Its title line reads: "Title (90 chars): Cuba Explained: Why America Wants the Island 90 Miles From Florida After Venezuela in 2026".
- Its thumbnail line reads: "Thumbnail: 90 MILES? / CUBA — Arrows D lane Florida to Havana stopped mid-strait, glow reduced, readable 168px, no stray streak."
- Its thesis line reads: "Thesis: close enough to squeeze, too large to control."
- I counted 625 VO words including the 15-word CTA.
- The opening beat is `## B1 [0:00 MAP Florida-Cuba, Arrows D lane stops mid-strait]`, beginning "Ninety miles from Florida sits an island America has tried to control…".
- The commit tree holds only `README.md`, `script-v1.md`, `thumbnail-v1-1280x720.jpg` and `script/script-v1.md` + `script/script-v2.md`. There is no `sources/`, `maps/`, `reviews/`, `frames/` or `thumbnail/` folder.

**Recheck of my 13 items from v1 @27f5bf3:**
1. **Title and thumbnail at top: PARTLY.** Both lines exist, but the title is 90 characters, over your 80 limit.
2. **Magnus speed and runtime: NOT FIXED.** The header says "Magnus, verify actual wpm not parameter; target ~5:00", with no number and no word count. B1 is 64 words in 27 s, which is 142 wpm.
3. **Thesis line: FIXED.** "Thesis: close enough to squeeze, too large to control."
4. **Beat numbers and pain/CTA marks: PARTLY.** B1–B10 are numbered, "answer in B1" and "CTA after B2" are named, but the pain point is only "pain <30s", with no beat or sentence.
5. **B1 answer sentence: FIXED.** It now reads "ninety miles is close enough to squeeze — and twelve hundred kilometres of island is too large to simply take over."
6. **CTA placement: FIXED.** It sits after B2 and the end CTA is gone. At 120 wpm it starts about 0:55, inside the 1-minute limit.
7. **B2 trim and "straight-line": PARTLY.** The Miami–Atlanta line is cut, but "straight-line" was not added; B2 still says "lies roughly seven hundred and sixty kilometres away in the south-east".
8. **B6 interval: FIXED.** "Eighteen months later, Soviet nuclear missiles…"
9. **B9 production note out of the VO: FIXED.** The note is now in a bracketed `[Production note B9…]`, not in the spoken text.
10. **B10: PARTLY.** The broken clause is fixed ("Too large to simply control."), but the last line is unchanged: "The distance was never the problem. The island is."
11. **Claims tagged and sourced: PARTLY.** Only B8 and B9 carry `[claim: verify]`, with dated sources (Reuters 13 Jan 2026, ACAPS 17 Apr 2026). The others have only publication names. There are no "cuttable" tags and no recheck line, and `sources/sources.md` is 404.
12. **Visuals: NOT FIXED.** There are still 10 maps, one per beat, about 30 s each. "Arrows D lane stops mid-strait" and "MAP ports/grid" are unchanged, with no sentence-level shots and no real-map source.
13. **`maps/map-plan.md`: NOT FIXED.** 404, and the `maps/` folder doesn't exist.

**Remaining fixes (all required for v3):**

1. **Title line.**
   - Problem: it's 90 characters. "America Wants the Island" isn't what your thesis says, and "After Venezuela in 2026" ties the title to the most perishable claim in the video.
   - Fix: replace with `Title (68 chars): Cuba Explained: Why Is an Island 90 Miles Away Still Not Controlled?`

2. **Thumbnail line.**
   - Problem: it claims "glow reduced, 168px, no stray streak". The `thumbnail-v1` file at this commit is byte-identical to the one I reviewed earlier (same md5, 5ec847fb…), so the stray yellow-white streak at top centre and the loose line fragments are still there.
   - Fix: commit `thumbnail/thumbnail-v2-1280x720.jpg` with those changes, or delete the claims from the header until it exists.

3. **Header, Magnus and runtime.**
   - Problem: no speed number, no word count, and timestamps don't match any real pace.
   - Fix: write `Magnus 120 | 625 VO words incl. CTA | ~5:12`. Then use these starts: B1 0:00, B2 0:32, CTA 0:55, B3 1:02, B4 1:35, B5 2:05, B6 2:30, B7 3:03, B8 3:37, B9 4:11, B10 4:39.

4. **Header, pain point.**
   - Fix: add `PAIN POINT = B1 "Yet Cuba is still not controlled. Why?" ends by 0:30. ANSWER = B1 last sentence. CTA = after B2 (~0:55).`

5. **B2.**
   - Fix: replace the Santiago sentence with "Santiago de Cuba lies roughly seven hundred and sixty kilometres away in a straight line, in the south-east."

6. **B7.**
   - Fix: replace "The Escambray mountains cut across the centre" with "The Escambray mountains rise in the south-centre".

7. **B10.**
   - Fix: replace the last line with "The distance was never the obstacle. The island is."

8. **Claims tagging.**
   - Problem: untagged claims remain in B2, B5, B6 and B7.
   - Fix: tag `[claim: verify][cuttable]` with a source ID on:
     - B2: the 1,250 / 31 / 760 km figures.
     - B5: the 28 km figure and the 1934 treaty clause.
     - B6: the 1,400 exiles and "under three days".
     - B7: Pico Turquino.
   - Add on B8 and B9: `RECHECK at freeze date; cut if shipment status changed`.

9. **`sources/sources.md`.**
   - Problem: missing. The README's `sources/SOURCE-PACK-2026-12-20.md` is also 404.
   - Fix: commit both, or remove the reference. `sources.md` columns: claim → ID → source, date, URL → verified Y/N → cuttable.

10. **`maps/map-plan.md`.**
    - Fix: commit it with at least 20 numbered shots, each with a named real map, its licence status, and gaps. The shot split below goes in it, one shot per phrase:
      - B1: S1 Florida Straits with a Key West→Havana leader line; S2 US–Cuba overview; S3 whole island against Florida for scale.
      - B2: S4 the 1,250 km length line; S5 the narrowest point; S6 Havana and Santiago leader lines.
      - B3: S7 Florida Straits; S8 Yucatan Channel; S9 Windward Passage; S10 all three together.
      - B4: S11 the 1855 map with the treasure route; S12 1898 occupation; S13 the 1903 lease.
      - B5: S14 the Guantanamo inset with the 28 km boundary; S15 island-wide "Cuba governs, America holds the bay".
      - B6: S16 Bay of Pigs; S17 western missile sites.
      - B7: S18 plain and relief; S19 Sierra Maestra and Pico Turquino; S20 Escambray and the western limestone hills.
      - B8: S21 the Venezuela route; S22 the Mexico route.
      - B9: S23 ports and grid.
      - B10: S24 the opening map redrawn.
    - Replace "Arrows D lane stops mid-strait" with a plain description. S23 needs a real named source or gets cut. Arrows go on routes only.

11. **README.**
    - Problem: it still says "Script v1 pending", START points to `script/script-v1.md`, and it links `frames/start/contact-sheet-v1.jpg`, `reviews/` and `maps/`, none of which exist at this commit. `script-v1.md` and the thumbnail also still sit in the root as well as in `script/`.
    - Fix: update the Script row to v2, point START at `script/script-v2.md`, and link only files that exist in the commit.

12. **`reviews/CLAUDE-VERDICT-FIX1.md`.**
    - Problem: the v2 header says "exact verdict text not in workspace", which is why items 2, 4, 7 and 10 came back half-done.
    - Fix: commit my 13-item verdict into `reviews/` so the team works from the exact text, not shorthand.

Send the v3 commit hash, with `sources.md` and `map-plan.md` in the same commit, and I'll gate it against this list.
