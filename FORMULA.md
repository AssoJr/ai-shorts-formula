# LOCK-3: The AI Shorts Formula That Holds to the Last Frame

**One sentence:** Promise something checkable in the first 2 seconds, prove it on screen
before the viewer can doubt it, and never let 4 seconds pass without a new question.
Three locks — **Hook, Caption, Retention** — set once, reused every Short. Only the
promise changes; the machinery never does. That is what makes it a series instead of
a pile of unrelated clips.

Built from a working narrator-hook pipeline: a spoken promise in the first seconds,
then footage that proves it, with a locked character sheet so the same face survives
every AI generation, assembled phone-first in CapCut.

---

## LOCK 1 — HOOK (0.0–2.0s): The Checkable Promise

Generic formulas say "start with a hook." LOCK-3 says exactly which hook, in which
words, over which frame.

### The template (fill the brackets, never improvise the structure)

> **"[I / My AI] [did X] while [constraint]. [Result number]. But [one thing] went wrong."**

Three payloads in under 2 seconds of speech (~14 words max):
1. **The act** — what happened ("I let my AI farm a testnet while I slept")
2. **The proof number** — a specific, checkable figure ("$4.17 became $11.90")
3. **The open loop** — the unresolved problem ("but one transaction is still stuck")

The number is the lock. "It made money" is a claim; "$4.17 became $11.90" is a
receipt the viewer stays to audit. The open loop is the second lock: the payoff is
named but withheld, so leaving early feels like leaving money on the table.

### The opening frame (exact)

- **Never** a logo, title card, or establishing shot. Frame 1 is the *result*, frozen
  mid-action: the balance screen, the finished build, the alarm clock reading 06:00.
- Subject fills ≥60% of frame height. One focal object only. Background darkened
  −30% so the eye has nowhere else to go.
- A burned-in **result chip** top-left from frame 1: `06:00 · $11.90 ▲` — the viewer
  reads the ending before hearing the beginning, then watches to learn *how*.
- First cut lands at **0.8s**, not 2s. Motion in the first second (alarm ringing,
  balance ticking up, hand entering frame) beats any static "wait for it" frame.
- Voice starts at **0.15s**, mid-breath, no intro music sting. Silence before the
  first word is where thumbs move.

### Hook quality gate (all four or rewrite)

| Test | Pass condition |
|---|---|
| Mute test | Frame 1 + chip alone make a stranger ask "how?" |
| Number test | Contains one specific figure a viewer could verify |
| Loop test | Names a problem that is only resolved after second 20 |
| Swap test | Cannot be pasted onto a different video unchanged |

---

## LOCK 2 — CAPTION: The Second Narrator

Captions are not subtitles. They are a second narrator that says what the voice
cannot: the numbers, the timestamps, the receipts.

### System

- **Word-by-word karaoke**, max **3 words on screen**, each word pops at 110% scale
  for 80ms as it is spoken. Line captions let eyes run ahead and leave early;
  word-by-word forces the eye to travel at speech speed.
- **Font:** heavy grotesque (Montserrat ExtraBold / Anton), all caps, white fill,
  6px black stroke, soft shadow. Minimum size = 7.5% of frame height.
- **Placement:** lower third, baseline at **68% of frame height** — above the
  platform UI (description, buttons) and below the subject's face. Never centered:
  center captions fight the subject; lower-third captions ride under it.
- **Highlight rule — only three word classes get color, everything else stays white:**
  - **Numbers and money → green** (`#2EE66B`): the proof. Eyes hunt green.
  - **Times and deadlines → yellow** (`#FFD23F`): the schedule, the pressure.
  - **The problem word → red** (`#FF4D4D`): exactly one red word per Short, at the
    failure beat. Scarcity is what makes it land.
- **Receipt captions:** when the voice says a number, the caption shows the number
  *and* a small source tag (`02:00 · tx confirmed ✓`). The voice claims; the caption
  documents. This split is the trust engine of the whole format.
- Captions are generated from the voice track (CapCut auto-captions), then hand-fixed:
  every number, name, and timestamp checked against the script. One wrong digit
  kills the receipt effect.

---

## LOCK 3 — RETENTION: The 4-Second Rule

**No 4-second window may pass without a new question, a new number, or a visual
change of state.** Retention is not "being interesting"; it is a metronome.

### Beat map for a 30-second Short (scale proportionally for 15s / 60s)

| Time | Beat | Job |
|---|---|---|
| 0.0–0.8 | Result frame + chip | Stop the thumb |
| 0.15–2.0 | Hook line (act + number + loop) | Plant the audit |
| 2–5 | Proof shot #1: the "before" state | Make the number believable |
| 5–9 | Action 1 (timestamped) | First deposit of evidence |
| 9–13 | Action 2 (timestamped) + running total chip updates | Progress the viewer can track |
| 13–17 | **Re-hook:** "Then at 05:00 it did something I didn't tell it to." | Renew the loop before the mid-video dip |
| 17–21 | Action 3 / the surprise | Pay partial interest |
| 21–25 | **The failure beat** (the one red word) | The loop from second 2 comes due |
| 25–28 | Resolution + final balance, chip turns green | Full payoff |
| 28–30 | **Loop-back ending:** tomorrow's question, last frame ≈ first frame | Rewatch + next-video click |

### Retention mechanics (the non-obvious parts)

- **Running-total chip:** a persistent corner counter that updates at every beat
  (`$4.17 → $6.02 → $9.44 → $11.90`). Viewers don't rewind for story; they stay for
  a number that is visibly unfinished.
- **Re-hook at 45% runtime**, always. The mid-video dip is predictable, so the
  second open loop is scheduled, not improvised: *"Then it did something I didn't
  tell it to."* New question, same video.
- **State change every ≤2.5s:** cut, zoom punch-in (100%→115%), chip update, or
  caption color event. A static frame longer than 2.5s is a leak.
- **Payoff stacking:** never pay the whole loop at once. Partial payoff at ~70%
  (the surprise), full payoff at ~90% (the balance), new loop at 100% (tomorrow).
  The viewer is always owed something.
- **Loop-back ending:** final frame matches frame 1 composition (same alarm, same
  angle, new number). Autoplay restart feels like continuation, and the changed
  number rewards the rewatch.
- **Sound:** voice −14 LUFS integrated, music bed −28 LUFS (ducked −6dB under
  voice), one **click/pop SFX on every chip update** and a soft alarm or UI tick at
  each timestamp beat. Sound marks progress for viewers watching half-attentively.
  No trending audio under narration — it dates the video and fights the voice.

---

## TOOLCHAIN — Exact Settings (phone-first, no PC required)

| Stage | Tool | Exact settings |
|---|---|---|
| Script | Any LLM / notes app | Hook from template; ≤85 words for 30s (≈2.8 words/sec with pauses); every claim paired with a number |
| Character lock | Master character sheet | One reference sheet per recurring character: front / profile / three-quarter / expressions / full body, generated once from the source photo; attached as image reference to **every** generation so the face never drifts between scenes or episodes |
| Video gen | AI video generator | Vertical 9:16, 720×1280 minimum; 5–10s clips; prompt locks: "photorealistic, natural light, smooth natural motion, not too dark"; same seed/style wording reused verbatim across clips; generate 2–3 takes, keep the winner — randomness is budgeted, not fought |
| Voice | TTS or own voice | One locked voice per series (same voice ID forever); rate 1.05×; pauses trimmed to ≤120ms between sentences |
| Captions | CapCut auto-captions | Word-by-word karaoke; Montserrat ExtraBold; baseline 68% height; color rules above; hand-check all numbers |
| Edit | CapCut (phone) | 9:16, 30fps; cuts on voice beats; punch-in zoom 115% on re-hook; chip overlay as sticker/text with keyframed number changes; SFX clicks on chip updates |
| Export | CapCut | 1080×1920, 30fps, H.264, highest bitrate; AI-content label ON when the platform asks |
| Post | Shorts / Reels / TikTok | Title = the hook line verbatim; first comment pins tomorrow's question; post same time daily — the series clock is part of the format |

**Consistency rule that separates series from spam:** the character sheet, voice ID,
caption style, chip position, and beat map are *frozen*. Only the promise, numbers,
and failure change per episode. Viewers subscribe to the machinery they recognize.

---

## APPLIED BEAT BY BEAT — "I Let My AI Farm a Testnet While I Slept" (30s)

**0.0s — Frame 1:** Phone alarm screen `06:00`, wallet app behind it showing
**$11.90**. Chip top-left: `06:00 · $11.90 ▲`. Alarm sound, hand reaches in.
**0.15–2.0s — Hook (voice):** *"I let my AI farm a testnet while I slept. $4.17
became $11.90. But one transaction is still stuck."* Captions karaoke; `$4.17` and
`$11.90` green, `stuck` red — the only red word, spent early as a promise.
**2–5s — Before state:** Screen recording / generated shot of last night's wallet:
`$4.17`, timestamp chip `23:47 · before`. Voice: *"Last night: four dollars,
seventeen cents, and an agent with one job — claim every faucet, swap nothing
without asking."*
**5–9s — 02:00 beat:** Dark room, phone glowing on nightstand (character sheet keeps
the same sleeper if a person appears). Chip updates `$4.17 → $6.02` + click SFX.
Voice: *"02:00 — it claimed the first faucet. Six dollars, two cents."* `02:00`
yellow, `$6.02` green, receipt tag `tx confirmed ✓`.
**9–13s — 03:30 beat:** Agent log scrolling, second claim. Chip `$6.02 → $9.44`.
Voice: *"03:30 — second faucet, plus a quest I forgot existed. Nine forty-four."*
**13–17s — Re-hook (punch-in zoom 115%):** Voice drops half a tone: *"Then at
05:00, it did something I never told it to."* Beat of silence ≤120ms. Chip freezes
— the unfinished number holds the viewer through the dip.
**17–21s — The surprise:** It staked the idle balance in a testnet pool. Chip
`$9.44 → $11.90`, green flash. Voice: *"It staked the idle coins. Eleven ninety.
My agent has a savings account now."*
**21–25s — Failure beat:** One transaction spinning, `pending…` for 6 hours.
Voice: *"But this one swap? Still stuck. If it clears, tomorrow starts at
fourteen dollars. If it doesn't—"* (sentence deliberately unfinished).
**25–28s — Payoff:** Final balance full-screen, chip solid green `06:00 · $11.90 ▲
+185%`. Voice: *"Four seventeen to eleven ninety, while I did absolutely nothing."*
**28–30s — Loop-back:** Same alarm frame as 0.0s, new chip: `tomorrow · $14.00?`
Voice: *"Tonight it gets a bigger wallet. What could go wrong?"* Last frame matches
first frame; autoplay restart reads as the next night beginning.

Word count ≈ 82. Numbers on screen: 9. Color events: green ×6, yellow ×4, red ×1.
State changes: 13 in 30s — never more than 2.5s without one.

---

## CARRYING THE THREE LOCKS INTO A SERIES

1. **Hook lock:** same template, new numbers. Episode titles form a ledger viewers
   can audit: *Night 1: $4.17 → $11.90. Night 2: $11.90 → ?* Yesterday's final chip
   is today's opening chip — continuity is the cheapest retention there is.
2. **Caption lock:** same font, position, and three-color law forever. A viewer
   should recognize the series from a muted screenshot. The single red word becomes
   a signature: regulars watch *for* the failure beat.
3. **Retention lock:** same beat map, same re-hook at 45%, same loop-back ending.
   Each episode ends by naming the exact question the next episode answers, and the
   next episode's hook repeats that question in its first 2 seconds. The series is
   one long open loop, paid in daily installments.
4. **Frozen assets folder:** character sheet, voice ID, caption preset, chip
   template, SFX pack, beat-map checklist. A new episode is filling blanks, not
   reinventing — 30 minutes from idea to export, sustainable daily.
5. **Weekly audit (the numbers that matter):** swipe-away rate at 2s (hook health,
   target <30%), average view duration vs. length (retention health, target ≥85%),
   rewatch rate (loop-back health), comments naming the red-word moment (failure
   beat health). Change **one** variable per week; the locks make A/B tests clean
   because everything else is frozen.

**The formula in one line, for the wall above the desk:**
*Promise a number, prove it in installments, owe the viewer something at every
second, and end owing them tomorrow.*

**Pre-post checklist (60 seconds, every episode):** hook passes all four gates ·
exactly one red word · chip updates ≥4 times · re-hook at 45% · last frame matches
first · every caption number hand-checked · title = hook line verbatim.
