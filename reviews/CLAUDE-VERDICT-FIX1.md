# CLAUDE VERDICT FIX1 — script-v1 @27f5bf3 (20 Dec 2026)
Archive note: the body below is Claude's verdict as sent in chat, unedited. Any title or header line quoted in it is history and is superseded by the FINAL title in script/script-v5.md.

---

**VERDICT: FIX.** Nothing is approved to build yet.

**Did I read the right file?** Yes. I fetched `script/script-v1.md` at commit `27f5bf3` through the commit-pinned raw URL (HTTP 200, 4,620 bytes), not `main`.
- Its header reads: "Cuba script v1 — for Claude gate, NOT VO yet. Target ~640 words, ~5:00 at verified Magnus pace. No splash. Frame1 map+90 MILES."
- Its opening beat is `[0:00 MAP Florida-Cuba, Arrows D lane stops mid-strait]` and begins "Ninety miles from Florida sits an island America has tried to control for more than a century."
- I counted **666 VO words** across 10 beats plus a 15-word CTA, not ~640.
- At that same commit, `sources/sources.md` and `maps/map-plan.md` both return **404**.
- The thumbnail text from `thumbnail-v1` is "90 MILES? / CUBA". The script file doesn't contain it.

**What passes:**
- There's no splash.
- Beat 1 gives the provisional answer in the first ~30s.
- The structure is one map per paragraph with timestamps.
- Most of the history checks out as written: 1898, 1902, the Platt Amendment, the 1903 lease, 1934, and the Bay of Pigs in April 1961 with about 1,400 exiles.

**Fixes (all required before v2):**

1. **Top of file, title and thumbnail.**
   - Problem: neither is stated.
   - Fix: add as the first lines `TITLE: Cuba Explained: Why Is an Island 90 Miles Away Still Not Controlled?` (68 chars) and `THUMBNAIL: 90 MILES? / CUBA (thumbnail-v1, ChatGPT gate pending)`.

2. **Header, Magnus speed and runtime.**
   - Problem: it says "verified Magnus pace" with no number, and "~5:00" is wrong. Your timestamps imply about 136 wpm in some beats and about 113 in others.
   - Fix: write `Magnus 120`, and write the real word count and runtime after the edits. At Magnus 120, v1 as written is 666 words, about 5:33 with the CTA.
   - Recompute every timestamp cumulatively from the final word count. At 120 wpm, the v1 beats start at 0:00, 0:30, 1:02, 1:36, 2:08, 2:35, 3:08, 3:42, 4:16, 4:47, and the CTA at 5:25.

3. **Header, thesis.**
   - Problem: there is no explicit one-line thesis.
   - Fix: add `THESIS: Cuba is close enough to squeeze and too big to simply take.`

4. **Beat numbers.**
   - Problem: beats are unnumbered, and the pain point and CTA aren't marked.
   - Fix: number the beats B1–B10 and mark `PAIN POINT = B1 ("Yet Cuba is still not controlled. Why?"), ends 0:30`, `ANSWER = B1`, `CTA = after B2`.

5. **B1, the answer sentence is broken.**
   - Problem: "ninety miles is close enough to blockade — and far too large to simply take over." The subject is a distance, and a distance can't be "too large to take over."
   - Fix: replace with "Because Cuba is close enough to squeeze, and too big to simply take."

6. **CTA placement.**
   - Problem: the CTA is at the very end, about 5:25. The header says "~4:40", which also doesn't match your own timing, and my gate said by 1 min.
   - Fix: move the CTA to start at about 0:58, directly after B2. Keep the wording "If you want the next chokepoint explained on the map, subscribe to Grand Strategy Hub." Delete the end CTA or keep only a one-line outro.

7. **B2, trim to land the CTA by 1:00.**
   - Problem: B2 as written pushes the CTA past 1:00, and it holds two unsourced numbers.
   - Fix: cut "longer than the drive from Miami to Atlanta" (8 words). That brings B2 to about 56 words, ending around 0:58.
   - Also add "straight-line" before "seven hundred and sixty kilometres", because Havana to Santiago is about 760 km straight-line and much more by road.

8. **B6, wrong interval.**
   - Problem: "A year later, Soviet nuclear missiles" is wrong. The Bay of Pigs was April 1961 and the missile crisis was October 1962.
   - Fix: replace with "Eighteen months later, Soviet nuclear missiles in western Cuba brought the world to the edge in thirteen days."

9. **B9, a production note is inside the VO.**
   - Problem: "Both claims belong on screen, attributed." would be read aloud.
   - Fix: move it to the visual column and replace the VO with "Both claims are on screen, attributed to who made them."

10. **B10, the broken sentence.**
    - Problem: "too far from Havana to its own east to simply control" doesn't parse.
    - Fix: replace with "Close enough to squeeze. Too large, too organised and too rugged at its eastern end to simply control." The final line "The distance was never the problem. The island is." frames Cuba as the problem, so change it to "The distance was never the obstacle. The island is."

11. **Claims, no "to verify" or cuttable tags and no sources.**
    - Problem: `sources.md` doesn't exist at this commit.
    - Fix: create it and tag each claim below with a source ID (S1…), marked `cuttable`:
      - B2: 1,250 km length, 31 km at narrowest, and the Havana–Santiago distance.
      - B5: the "28 km land border" and the 1934 treaty mutual-agreement clause (primary text).
      - B6: the 1,400 exiles and "under three days".
      - B7: Pico Turquino at about 1,974 m, and the Escambray "cut across the centre" (soften to "rise in the south-centre").
      - B8: Cuba's fuel dependence, Venezuela as the largest supplier, the January 2026 seizure of the Venezuelan president, the tariff threat, and the Mexican suspension. Attribute each to its primary source (executive order text, Mexican government or Pemex statement, Reuters).
      - B9: the aid-agency blackout reports, and "Havana called it an energy blockade" and "Washington blamed Cuba's own system" (each with a direct, dated statement).
    - Also add a dated recheck on B8–B9: `RECHECK before render: status of shipments as of the freeze date; cut if changed`. I can't verify post-June 2026 events, and these two beats are the most perishable.

12. **Visuals, too thin and cryptic.**
    - Problem: 10 map placeholders for about 5:30 means about 33 seconds per map. The owner's order is 20+ distinct maps with shots matched sentence by sentence. "Arrows D lane stops mid-strait" and "MAP ports/grid" aren't actionable, and nothing says they're real, licence-verified maps.
    - Fix: split each beat into two sentence-anchored shots, for at least 20 total, each with a map source and licence in `map-plan.md`. Arrows only on routes. For example:
      - B1: shot 1 "Ninety miles… more than a century" = Florida Straits close-up with a leader line Key West to Havana; shot 2 "Why?… too big to take" = whole-island scale.
      - B3: one shot per strait, in the order Florida Straits, Yucatan Channel, Windward Passage.
      - B8: separate shots for the Venezuela route and the Mexico route.
      - B9: the grid and ports shot needs a named real source, or cut it.

13. **Missing map plan.**
    - Problem: `maps/map-plan.md` is 404 at this commit.
    - Fix: create it, with a numbered list, source, licence status and gaps, before any frames are built.

**Resubmit:** v2 as a new commit with `sources.md` and `map-plan.md` in the same commit. Send me the new hash and I'll gate it again. I haven't looked at `frames/` at this commit and won't until v2 passes.
