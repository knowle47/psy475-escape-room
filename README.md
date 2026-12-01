# PSY475 escape room: puzzles 5 and 6

Two self-contained web pages. No internet, no install, no server. Copy the whole folder to a USB stick or laptop and double-click a page to open it in Chrome (best) or Safari.

```
PSY475_escape_room/
  puzzle_A_interrogation.html   Puzzle 5: The Interrogation (divided attention)
  puzzle_B_photographs.html     Puzzle 6: The Crime Scene Photographs (change blindness)
  audio/    round1.m4a, round2.m4a        <- your recordings go here
  photos/   set1_A.jpg, set1_B.jpg, ...   <- your photos go here
```

Both pages work **right now, before any assets exist**:
- Puzzle A reads its scripts aloud with the computer's built-in voice.
- Puzzle B shows four drawn scenes: a study desk, a writing table, a kitchen table and a bedside table.

Once the real files are in place, the pages use those instead. Nothing in the code needs to change.

## Opening the puzzles from a link (slide show)

A link to an `.html` file in Google Drive won't run the puzzle: Drive only shows the code. A path on your own computer only works on that computer. To get a link, put the whole folder on a free static web host.

**Netlify Drop (easiest)**
1. Sign up for a free account at app.netlify.com, so the site doesn't expire.
2. Go to app.netlify.com/drop and drag the whole `PSY475_escape_room` folder onto the page.
3. The links are the site address plus the file name, e.g. `https://your-site.netlify.app/puzzle_A_interrogation.html` and `.../puzzle_B_photographs.html`.

**GitHub Pages**
1. Create a public repository and upload the folder's contents.
2. Go to Settings → Pages → Deploy from a branch → `main`.
3. The links are `https://yourname.github.io/reponame/puzzle_A_interrogation.html` and `.../puzzle_B_photographs.html`.

After adding recordings to `audio/` or photos to `photos/`, upload the folder again.

On a host, results are kept in that browser on that device, the same as opening the file locally. Still click **Download CSV** (or **Copy CSV**) after every session. Anyone who views the page source can see the answers.

## Running a team (both puzzles)

| Control | What it does |
| --- | --- |
| **Reset** (top right) | Click twice to clear the page for the next team. Logged results are kept. |
| **Timer** (top right) | Counts up from the moment the team starts. Set `TIME_LIMIT_S` to count down instead. |
| **Ctrl+Shift+F** | Opens the facilitator panel: answers, skip/hint controls, the counterbalancing switch, the results table and **Download CSV**. |
| **Ctrl+Shift+A** | Flashes the answer at the bottom of the screen. |
| Press and hold the case title for 1.5 s | Opens the facilitator panel on a tablet. |

**After every class session, open the facilitator panel and click Download CSV.** Results live in the browser on that one device. They survive a reload but are lost if the browser data is cleared or a private window is used.

## Puzzle A: The Interrogation

**How it plays**
1. The team gets a briefing that lists what to listen for, then presses Play.
2. The statement plays while the polygraph spikes 7 times. Players press **SPIKE** (or the space bar) at each spike.
3. They file case notes: 4 questions on the statement, plus "how many spikes?"
   Small spelling slips are accepted ("Wiliams", "Volkswagon", "Mersades"), so a wrong answer means the fact was missed, not misspelled. Words of 4 letters or fewer must be exact. Set `TYPO_TOLERANCE: false` to require exact spelling.
4. Each digit of the 4-digit badge number is earned by a different piece of evidence:
   - Digit 1: who + where
   - Digit 2: car + street
   - Digit 3: ≥75% of spikes tapped within 1.5 s
   - Digit 4: exact spike count

   One player cannot get all four alone.
5. Round 2 repeats this with the other polygraph modality. Digits carry over between rounds. The results screen shows both rounds side by side.
6. Players enter the badge number on a keypad, which reveals the handoff text.

**Round 1 vs round 2.** Round 1 plays the polygraph as **tones** over the voice (same modality); round 2 shows it as a **moving trace** (cross modality). To counterbalance order across teams, open the facilitator panel before a team starts and switch to "Round 1 trace, round 2 tones". Alternate this between teams.

**Recording the audio.**
- The two scripts are in the `ROUNDS` block at the top of the page. Each has 17 lines and about 70 seconds of speech.
- Record each one at a normal pace with a phone voice memo and save as `audio/round1.m4a` and `audio/round2.m4a`.
- The spike times (`spikes:`) are seconds from the start of the recording, and are used as written. If a recording is too short for them, the page squeezes them proportionally so the last spike lands 4 s before the recording ends (`SPIKE_END_MARGIN_S`). Squeezing changes the gaps between spikes. If you want the exact timings, retime the spikes to your recording instead.
- With the built-in voice (no recording yet), the voice's speed varies by computer. Each spike is therefore pinned to its point in the script and timed from the voice's measured pace, so all spikes fall inside the speech.
- A round ends as soon as the statement has finished and the last spike's tap window (1.5 s) has passed.
- The CSV logs the spike times actually used (`spike_times_s`) and how they were set (`spike_timing`).
- If you change the target facts, also change the matching `questions` and their `accept` lists.

## Puzzle B: The Crime Scene Photographs

**How it plays**
1. There are 4 sets, alternating flicker and straight cut, so each condition gets two scenes. Set 1 loops photo A → grey → photo A′ → grey (flicker).
2. Players type the name of what changed. Matching ignores case, "the/a/an", punctuation and plurals, and accepts the word inside a phrase, so "the red lighter" matches "lighter".
3. Once solved, the same pair loops again with no grey frame ("Look again."). The change now jumps out.
4. Set 2 runs as a straight cut (the control condition). Set 3 is flicker again and set 4 is a straight cut.
5. After 90 s on a set, everything except the quadrant holding the change is dimmed.
6. The facilitator can also swap in the easy reserve pair, or skip a set.
7. When all 4 sets are solved, the 4 found objects are shown as the handoff (placeholder answers: lighter, key, pills, photo).

**Shooting the photos.**
- Phone on a tripod or propped so it **does not move** between shots. Same lighting and no zoom change.
- Shoot A, change exactly one object, then shoot A′.
- You need 4 pairs plus the reserve. Name the files `set1_A.jpg`, `set1_B.jpg`, `set2_A.jpg`, `set2_B.jpg`, `set3_A.jpg`, `set3_B.jpg`, `set4_A.jpg`, `set4_B.jpg`, `reserve_A.jpg`, `reserve_B.jpg`.
- Use a different surface or room for each set, and put the changes in different corners.
- Then edit `PAIRS` at the top of the page: replace `'CHANGE ME'` with every name players might type for the object, and set `quadrant`.
- Difficulty: put Set 1's change on something of medium interest (not the weapon). The reserve pair should change something central and obvious.
- To counterbalance, the facilitator panel can switch any set between "grey blank" and "straight cut". Alternate this between teams so each scene is seen under both conditions.

## Retuning

Every playtest parameter is in the `CONFIG` block at the top of each file. That includes durations, spike times, beep pitch and volume, hint delay, badge code, digit rules, captions and handoff text. Edit it in any text editor and reload the page.

## Data for the write-up (CSV columns)

**Puzzle A:** one row per round. Columns:
- `polygraph_mode` (audio/visual), `facts_correct`, `facts_accepted_with_typo` (how many of those were accepted only thanks to typo tolerance)
- `spikes_hit`, `false_taps`, `mean_rt_s`, `count_correct`
- `replays_used`, every tap time, and the typed answers

The comparison you need is facts and spikes in audio-mode rows versus visual-mode rows.

**Puzzle B:** one row per set. Columns:
- `grey_blank` (yes/no), `detect_s`, `solve_s`
- `wrong_guesses`, `hint_shown`, `used_reserve`

`detect_s` is the time to the first keystroke of the answer that turned out correct, which is the best proxy for the moment of detection. `solve_s` adds typing time. Report detection times from rows with `hint_shown = no` and `used_reserve = no` separately, because hints shorten the search.

## Design decisions that differ from, or add to, the brief

- **Two matched scripts, not one statement played twice.** Replaying the same statement in round 2 would let practice explain any improvement, and the comparison would no longer separate Wickens from Kahneman. The rounds are matched on load:
  - Same 4 facts, 17 lines and 7 spikes in each round.
  - The same set of spike intervals, played in reverse order in round 2.

  Counterbalancing the modality order across teams removes the leftover order effect.
- **Visual spikes fade after about 1.2 s.** A beep is gone in 0.18 s. A trace that stayed on screen would let players catch spikes late, so round 2 would differ in *persistence* as well as modality. Tune this with `TRACE_PERSIST_S`.
- **Small decoy wobbles on the trace** (`TRACE_DISTRACTOR_SIZE`) make the visual round slightly harder. That works *against* the predicted advantage for cross-modality, so a difference that still appears is more convincing. Set it to 0 to remove them.
- **The "Look again." replay** after the flicker set lets players feel the transient mechanism right after solving, without any on-screen explanation.
