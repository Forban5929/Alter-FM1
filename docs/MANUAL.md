# ALTER — manual

Firmware for the M-VAVE FM-1 · test versions v0.7x (the version is shown at power-on and in SYSTEM › ABOUT).

**Power-on**: a short animation (~1.5 s): the three circles engraved in gold, the gold hand turns once and gives them their colours, ALTER appears on its ribbon; the keys light as the hand passes. Any key or button skips it. After a crash it is skipped.

**Screen asleep** (SYSTEM › SETUP › SCREEN OFF, if set): the three circles breathe, very dark, for a minute, then the screen goes really dark. Any key or button wakes it (that press does nothing else).
The one-page [controls guide](https://forban5929.github.io/Alter-FM1/editor/guide.html) has drawings of every gesture;
this manual says the same in words, with a little more about each page.

1. [The idea](#1-the-idea)
2. [The panel](#2-the-panel)
3. [The keys](#3-the-keys)
4. [Sounds](#4-sounds)
5. [Rhythm](#5-rhythm)
6. [The dice](#6-the-dice)
7. [Performance](#7-performance)
8. [Scales and chords](#8-scales-and-chords)
9. [Modulation](#9-modulation)
10. [Effects and mixer](#10-effects-and-mixer)
11. [Song](#11-song)
12. [Scenes (save and load)](#12-scenes-save-and-load)
13. [MIDI](#13-midi)
14. [SYSTEM](#14-system)
15. [The companion page](#15-the-companion-page)
16. [Combos and safety](#16-combos-and-safety)
17. [Updating, going back, rescue](#17-updating-going-back-rescue)

---

## 1. The idea

ALTER is one instrument, not a groovebox. Three **circles** play at once; each circle is a rhythm (euclidean, or a TURING
machine) with its own sound. You don't play notes on the keys: the keys mute, roll the dice, push the patterns and fire fills.
The screen shows the three circles, one row each, with a gold hand going round.

The circle you work on is the **chosen circle** (SELECT, or the CIRCLE keys). The four knobs, the quick pages and most
gestures act on it.

## 2. The panel

| Control | What it does |
| --- | --- |
| MASTER | volume |
| SELECT | the chosen circle; in a menu, a row |
| PRESETS | the chosen circle's sound (steps through the sounds of all the engines) |
| ALGORITHM | the chosen circle's envelope mode (FREE, PERC, STAB); in a menu, a tab |
| KNOB 1-4 | the four settings of the page shown (the screen names them) |
| OCT− / OCT+ | modifiers, held with the dice, SONG and REC (see [Combos](#16-combos-and-safety)) |

A page button **tapped** opens its quick page (the four knobs change with it); **held 0.5 s** it opens its menu.
**HOME tapped always brings you back** to the three circles.

| Button | Tapped: quick page | Held: menu |
| --- | --- | --- |
| (none) | the engine's four main settings | |
| SEQ | RHYTHM: LEN HITS ROT PROB (TURING: LEN LOCK DENS RANGE) | the lanes (VELO PITCH CHANCE DELAY REVERB), the lower keys are the steps; SEQ held + ALGORITHM: EUCLID / TURING |
| ENV | the envelope's four settings, by mode | ENVELOPE: the shape drawn |
| FX | DIST · INS · DELAY send · REVERB send | FX page: REVERB, DELAY (TIME FEEDBK TAPE SEND), DIST (DRIVE INS TYPE TONE) |
| LFO | LFO 1: WAVE RATE DEPTH DEST | LFO 1 2 3, GLOBAL, MATRIX |
| EDIT | the engine's four other settings | DEEP: every setting of the circle's sound as a list |
| SCL | SCALE · ROOT · CHORD · PROG | SCALES |
| GLO | BPM · LEVEL · PAN · SWING | MIXER: MIX, CONSOLE I II III, MASTER, FILTER |
| HOME | back to the circles | SYSTEM |
| ARP | SONG chain on / off | SONG page |
| SAVE | the SAVE page | (+ A B C: store a SONG slot) |
| PLAY | play / stop | |
| REC | overdub on / off | 1 s: the chosen circle's moves cleared |

## 3. The keys

On the circles' view (no menu open) the keys play ALTER, not notes.

**Lower row (16 keys), left to right:** MUTE 1 · MUTE 2 · MUTE 3 · (free) · DICE 1 · DICE 2 · DICE 3 · (free) ·
SHIFT − · SHIFT + · LOCK (TURING) · SONG A · SONG B · SONG C · (free) · (free).

**Upper row (11 keys):** CIRCLE 1 · CIRCLE 2 · CIRCLE 3 · DENSITY − · DENSITY + · DUB DELAY · DUB REVERB · TAPE STOP ·
ROLL 1/16 · ROLL 1/8 · TRIGGER.

- **MUTE n** mutes circle n. **CIRCLE n** chooses circle n.
- **SHIFT − / +** moves the chosen circle's pattern one step back / forward (on a TURING circle: the previous / next pattern).
  **DENSITY − / +** removes / adds one hit (− takes first the steps TRIGGER + REC added and the die's extra hits:
  they count as hits; at 0 the circle is silent).
- **LOCK** freezes a TURING machine's pattern.
- **SONG A B C**: see [Song](#11-song).
- The fills (DUB DELAY … TRIGGER): see [Performance](#7-performance).

## 4. Sounds

Each circle has its own sound: an **engine** plus its settings, an envelope, effects sends and a CONSOLE channel.

| Engine | Character |
| --- | --- |
| ALTER | six oscillators struck as one voice: from harmonic to metallic to dissonant (after the Basimilus Iteritas Alter) |
| PHYS | physical models (ported from DaisySP and Mutable Instruments Rings) |
| NOISE | from analog-style noise to shift-register noise, through a resonant filter |
| RESO | four resonant filters in a feedback ring: they growl, beat, scream (played by hand: the dice leave it out) |
| PLATE | a struck metal sheet: plate, cymbal, gong, cracked bell |
| CORDE | a mistreated metal string: it clangs, screams, buzzes |
| RING | a ring modulator through a resonant filter, with a wave folder (FOLD) and an AM radio (RDIO: a band-limited, crackling radio with a whistle near the top): bells, sirens, robots |
| WAVE | an industrial wavetable (v1.16): four tables (CLANG; RUST: four noises, sparse to dense; SHRED; FEEDBACK: a howl that POS climbs up the harmonics), POS moves through each; MODE picks a warp (SYNC, BEND, FM, RING, FOLD, BITS) and AMNT how much (0: none at all, whatever WENV and FLT); PENV and WENV push POS and AMNT up at each hit (WENV in proportion to AMNT); SUB adds a sine an octave down; SPRD a detuned second copy |

On PLATE, CORDE and RING, KNOB 1-4 are MATR (material), SPRD (spread), RES (ring time: the same length at every pitch) and
a fourth knob. Each engine has its own transformation (v1.12): **RING** (a ring modulator following the note: mixed in up
to the middle at half the note, then its carrier rises to rough, then metal) on ALTER (in place of NOIS) and CORDE; **FOLD**
(a wave folder: the sound folds over itself, brighter and brighter) on RING, RESO, PHYS (in place of EXC) and NOISE (in
place of DRFT); PLATE keeps **DIRT** (saturation, then grain past 90). 0 always means off; 0-10 stays subtle.

The factory **KICK** has a **RUMBLE** on KNOB 4 (v1.15, "DARK ROOM"): the kick into a long dark reverb, driven hard,
kept under 110 Hz and pumped by the kick (gone under each hit, back up just before the next). 0 = off, then LOW, MID, HIGH
in one continuous turn. **PRESETS** steps through the sounds of every engine; **EDIT** tapped gives the engine's four other settings; **EDIT held**
opens **DEEP**, every setting of the circle as one list (SOUND, ENV, FX, MIX; MIX ends with **DICE DOSE**: how far the dice
may move this circle).

**Envelope** (ENV): three modes, chosen with ALGORITHM — FREE, PERC, STAB — each with its own four settings. In PERC and STAB a new hit cuts the one still sounding (a ~1 ms fade) and starts afresh with its whole envelope (v1.2.20).
In FREE a note is held until the circle's next hit, then rings out with its own RELEASE under the next ones (up to three at
once; past that the oldest fades). Some factory sounds bring their own mode, effects or chord when you pick them (KICK:
PERC + DIST; STAB, GRIND: STAB; WARM: FREE + reverb; PAD: a triad + long delay and reverb).

## 5. Rhythm

**SEQ tapped**: LEN (5-16 steps), HITS, ROT (rotation), PROB. **SEQ held + ALGORITHM** switches the circle between
EUCLID and TURING; a TURING circle shows LEN, LOCK, DENS, RANGE.

**SEQ held** opens the **lanes**: per step VELO, PITCH, CHANCE, DELAY (a throw into the delay), REVERB (a throw). The lower keys are the 16 steps. Its knobs (v1.2.21): KNOB 1 picks a step (◀ ▶, round the circle), KNOB 2 sets its value (▲ ▼), KNOB 3 / KNOB 4 the
bottom / top of its RANGE (a new value drawn between them at each pass). Holding step keys works the same way, on all the
held steps at once (a key also picks its step).

**SWING** and **BPM** are on GLO's quick page.

## 6. The dice

The three DICE keys each draw for their own circle. What a die draws depends on what you hold with it.

| Gesture | Draws |
| --- | --- |
| DICE tapped | a new pattern: HITS, ROT and flams |
| OCT− + DICE | the VELO and CHANCE lanes, and a new LEN (5 to 16, mostly near 16) |
| OCT+ + DICE | the PITCH lane and the throws into the delay and reverb |
| DICE held 0.6 s | clean: back to the plain pattern, the draw undone |
| DEEP (EDIT held) › tab LOCKS | the chosen circle's **LOCKS** page: lower keys 1-7 lock RHYTHM (hits, rotation, flams), LENGTH, VELOCITY, CHANCE, PITCH, THROWS (delay / reverb), SOUND (what CHAOS changes on the sound: timbre, glide, envelope, force); a locked part is left alone by the dice and CHAOS (CHAOS TOTAL changes everything); SELECT or a CIRCLE key: another circle's LOCKS (the page takes its colour); HOME: back |
| DICE 1 + 2 + 3 | **CHAOS**: everything drawn on the three circles (timbre, glide and length per hit too), every effect switched off, no LFO nor modulation, EUCLID or TURING drawn too (one TURING at most); what the circle's LOCKS keep stays. Playing: the screen glitches and it lands on the 1 after a whole bar; again while it waits: cancelled |
| CIRCLE 1 + 2 + 3 | **CHAOS TOTAL**: sounds, engines, modes, rhythms (EUCLID or TURING, one TURING at most, LEN 5-16), all at random. Playing, the draw waits: the screen glitches and the new scene lands on the 1 after a whole bar (press again while it waits: cancelled). Stopped: at once. Again within 3 s of the draw: undone |

What the dice drew is kept: save the scene and it comes back. SYSTEM › RANDOM chooses
which engines and envelope modes the random may use, and which effects CHAOS TOTAL may draw (ALL FX, DIST INSERT, DELAY,
REVERB; all on by default). CHAOS switches every effect off (DIST, INSERT, the sends, the steps' DELAY and REVERB).

## 7. Performance

- **MACRO** (OCT+ held on the circles' view): one knob for the whole scene. **KNOB 1** turns it (0..127, a gauge),
  **KNOB 2** picks a recipe — **TENSION** (DRIVE, HIGH, REVERB, DELAY up on the three circles), **SPACE** (REVERB and
  DELAY sends, DELAY FEEDBACK, REVERB SIZE), **DARK** (HIGH and MID down, REVERB DAMP and LOW up), **DESTROY** (DRIVE,
  INSERT MIX, COMP, MASTER FILTER DRIVE). Each of the four rows can be changed: **SELECT** a row, **KNOB 3** its target
  (any setting MIDI LEARN reaches, or none), **ALGORITHM** its circle (I, II, III or I-III), **KNOB 4** how far it goes
  (−64..+63; the recipe's name then reads with a *). The MACRO moves the settings from where they are and gives them back
  at 0; a setting you turn by hand meanwhile keeps its new place. Kept with the scene (USER slots, patch files); CHAOS,
  CHAOS TOTAL, NEW and the factory scenes start it at 0. Also in MIDI LEARN (GLOBAL › MACRO).
- **TRIGGER**: a hit of the chosen circle at once, played like its next step (same velocity). **REC held + TRIGGER**: the hit is added to its pattern.
- **PERFORM** (v1.2.10): PLAY held 3 s (the music goes on; PLAY tapped while playing now stops when let go). No circle
  chosen: KNOB 1 2 3 = circles I II III, KNOB 4 = MASTER. FX = REVERB sends and SIZE, SEL = DELAY sends and FEEDBACK, ENV =
  DECAY and DUCK, SEQ = HITS and SWING, EDIT LFO GLO = set banks for now; tapped again = MACRO. The screen: one wheel of
  three bands (I inside), a cell per step. HOME leaves.
  Its keyboard (v1.2.13): white keys 1-3 MUTE I II III (at once, as on the normal view), black keys 1-3 CIRCLE I II III
  (a selection, ALL at first: a key adds or takes its circle, none left = ALL; DUB, FILL and MONTÉE's reverb act on it),
  A B C on the white keys after a gap (that SONG slot from the next bar, no chain), FILTER A / B (the MASTER FILTER's MORPH
  glides there in two steps and stays; both: the middle), DUB DELAY, DUB REVERB, TAPE STOP, PREV / NEXT SCENE (at the
  next 1), TEMP (held: the knobs turned come back when let go), RATE − + (1/4 1/8 1/16 1/32), FILL (held: the selection
  plays a hit every RATE step), MONTÉE (held: the MASTER FILTER's FREQ and the selection's REVERB sends rise over 4 bars,
  the bars counted; let go: all back on the next 1). The wheel: circle I outside, as on the normal view.
- **TAPE STOP** (v1.28, the upper key where DESTROY was): held, every circle slows to a stop and bends down like a tape
  brake; let go, they speed up again over 4 beats and go on from where they are (v1.2.11: no jump back onto the grid). **Jump** (v1.2.19): hold OCT− and turn any knob: the setting goes straight to its bottom (left) or its top (right), on every page; lists (waveform, scale, destination…) still move one step. **UNDO** (v1.28): OCT− + PLAY puts back the scene as it was before
  the last big gesture (CHAOS, CHAOS TOTAL, a DICE or its clean, a sound, a scene loaded, NEW, a SONG slot); again = REDO.
- **Fills** (upper keys, held): DUB DELAY, DUB REVERB, ROLL 1/16, ROLL 1/8 on the chosen circle as long as you
  hold them. With REC on, they are written.
- **REC** (overdub): the knobs you turn are written on the steps and play back in a loop. REC held 1 s clears the chosen
  circle's moves; REC held 3 s clears every circle's. (The CONSOLE's EQ and COMP are not recorded, on purpose.)

## 8. Scales and chords

**SCL tapped**: SCALE, ROOT, CHORD, PROG. PROG is a chord progression, one chord a bar, in the scale from the ROOT; CHORD
says which chord. **SCL held**: the SCALES page.

## 9. Modulation

**LFO tapped**: LFO 1's WAVE, RATE, DEPTH, DEST (destination); its wave scrolls on the screen with a dot for where it is.
**LFO held**: LFO 1 2 3, GLOBAL and the modulation MATRIX.

## 10. Effects and mixer

**FX tapped**: the chosen circle's DIST, INSERT, DELAY send, REVERB send. **FX held**: the FX page — tabs REVERB (TYPE
SIZE DAMP SEND), DELAY (TIME, FEEDBK, TAPE mode, SEND) and DIST: KNOB 1 DRIVE, KNOB 2 INS (the insert's amount, 0 = none),
KNOB 3 TYPE (OFF FOLD CRUSH: the plain drives are DIST's), KNOB 4 TONE. The insert is always full (no MIX).
REVERB types and presets (v1.19): **SHORT** (a small dense room, the default), **CAN** (a tin can), **PIPE** (hollow,
almost a note), **METAL** (the "boing" of a sheet), **SHARDS** (broken, granular reflections), **HALL**, **CLOUD**; presets SHORT BOX
CAN PIPE METAL SHARDS HALL BRIGHT HALL CLOUD. The factory sounds load dry (no sends); CHAOS TOTAL picks a short one about 2 times
in 3.

**GLO held** opens the **MIXER**:
- tab **MIX**: KNOB 1 2 3 the three circles' levels, KNOB 4 the MASTER, and the output meter;
- tabs **I II III** (ALGORITHM): each circle's **CONSOLE**. SELECT the row; KNOB 1-4 are DRIVE, LOW, MID, HIGH on the first
  row and COMP, DELAY, REVERB, LEVEL on the second. LOW, MID or HIGH at 0 is a KILL;
- tab **MASTER**: the master bus (PRESETS; SELECT the row: LOW MID HIGH COMP / DUCK SRC SHAPE CLIP);
- tab **FILTER**: the MASTER FILTER (PRESETS; SELECT the row: FREQ RES TYPE DRIVE / MOD SRC FM MIX / SLOPE DETUNE MODTYP
  MORPH; OCT− edits snapshot A, OCT+ snapshot B).

## 11. Song

Three slots **A B C** are **variations of the scene**: for each circle its HITS, ROT and LEN, nothing else (same sounds,
same CHANCE, same settings). A slot always starts at the next bar, every circle from step 1. The slots and the chain
belong to the scene: saving the scene keeps them, loading another scene brings its own (since v1.36).

| Gesture | What it does |
| --- | --- |
| A tapped, empty | what plays is captured in A (nothing changes in the sound) |
| A tapped, full | slot A plays from the next bar (a chain that was looping stops) |
| A held 1 s | A replaced by what played when the key went down |
| ARP held + REC | the chain written by playing: from the next bar, every slot played becomes a link as long as it played (16 bars at most); ARP tapped ends it and the chain loops (v1.37) |
| ARP tapped | the chain on / off |
| ARP held | the SONG page, the chain as a line of time (blocks as wide as their bars): A B C tapped add a block at the end · SELECT a block · KNOB 1 its slot · KNOB 2 its bars (1 to 16) · KNOB 3 the circles that play in it (ALL, two, one, NONE: the block drawn in three bands, I II III from the top) · KNOB 4 its TRANSPOSE (−12 to +12) · OCT− + ARP removes it · ARP tapped: the chain on / off (16 blocks at most). While ARP + REC writes a chain, what you change (HITS, ROT, LEN) goes into the slot playing. A scene with a chain loads it ON. A B C keys: half lit, the slot playing blinks |

A slot is a snapshot: what you change while it plays does not go into it; hold its key 1 s to replace it, and save the scene to keep it.

## 12. Scenes (save and load)

**SAVE** opens the SAVE page; ALGORITHM picks its tab: **FACTORY** (NEW and up to 8 factory scenes, locked; the empty places
say EMPTY), **A, B, C** (16 USER slots each, **48 scenes**) and SOUNDS. On the BETA companion page, **Propose scene…** sends
the whole scene playing (sounds, rhythms, lanes, LFOs, REC's moves, effects, MASTER, CONSOLE, MACRO, SONG) to ALTER's author:
it may become one of the factory scenes, as it is.

A **scene** is everything: sounds, rhythms, effects, CONSOLE, REC's moves, ranges, what the dice, CHAOS and CHAOS TOTAL
drew, the chord PROG. A TURING circle comes back frozen as it was saved.

- SELECT a row, **SAVE tapped**: load it.
- **SAVE held 1 s** on a USER row: the NAME page — KNOB 1 2 3 are the three characters (A-Z, 0-9, -, space); SAVE stores,
  HOME cancels. The list then reads e.g. « A05  KCK ».
- **OCT− + OCT+ + HOME**: a blank start (the engines' first sounds, no hits).

## 13. MIDI

ALTER listens on **USB** and on the **TRS** jack.

- **Fixed map**: channels 1 2 3 play / move circles 1 2 3; CC7 LEVEL, CC74 timbre, CC91 REVERB, and more.
- **Clock**: SYSTEM › SETUP › CLOCK — INT, USB, or TRS (e.g. an Elektron's clock).
- **MIDI learn** (SYSTEM › LEARN): any controller. GROUP (KNOB 1 on the first row) chooses what the list shows. SELECT a row,
  turn **KNOB 1 right**: it says WAITING — move a knob or press a pad on your controller: linked. **KNOB 1 left** clears the
  row's link. The companion page's **Learn** tab does the same from your computer (every link listed, Learn / Clear per row).

| GROUP | What its rows link |
| --- | --- |
| CIRCLE I · II · III | a setting of that circle: the sound's eight, ATTACK DECAY SUSTAIN RELEASE, the CONSOLE (DRIVE LOW MID HIGH COMP DELAY REVERB LEVEL), PAN, INSERT, CHORUS, RUMBLE, GLIDE, HITS, DICE DOSE — knobs and faders (CC) only |
| GLOBAL | MASTER, TEMPO, SWING, the MASTER FILTER (FREQ RES DRIVE MIX MORPH), DELAY FEEDBACK / COLOR, REVERB SIZE / DAMP; last row CLEAR ALL |
| ACTIONS | a key or button of the FM-1, held as long as the controller's button or pad: MUTE 1-3, DICE 1-3, CHAOS, CIRCLE 1-3, CHAOS TOTAL, DENSITY, SHIFT, LOCK, the fills, TRIGGER, SONG A B C, PLAY / STOP, REC, OCT− / OCT+, ARP |

Good to know: a link listens to its own channel and number only. One control moves one thing — learning it again moves the
link. A setting jumps to the controller's value, so set encoders to **absolute 0-127**, not relative. Links are kept after
power-off, for every scene. CCs not linked keep the fixed map.

## 14. SYSTEM

**HOME held** opens SYSTEM; ALGORITHM chooses the tab, SELECT the row, KNOB 1 changes it.

- **SETUP**: THEME (NIGHT / DAY), SMOOTH (the gold hand turns smoothly and the hits swell as they play), CLOCK, MIDI IN,
  TRS SEEN / USB SEEN (the last MIDI each jack received: handy to check a cable), CPU METER (OFF by default, nothing measured while off: the
  processor's load and the screen's frames per second, top left of PLAY).
- **LEARN**: MIDI learn (above).
- **AUDIO**: CLICK, CLICK LEVEL, SPEAKER EQ, USB LEVEL, TUNE, 2ND CORE (uses the FM-1's second processor core for more
  headroom; from the next power-on).
- **RANDOM**: which engines and envelope modes the random may use (at least one stays on); which effects CHAOS TOTAL may draw (ALL FX, DIST INSERT, DELAY, REVERB). CHAOS switches every effect off.
- **ABOUT**: the version, the build date, the credits and licences. After a crash, a **LAST CRASH** block (since power-on): how many, the last one's numbers, after how many seconds of play, and whether the second core was switched off.

**If the FM-1 crashes**: a red screen for 1.5 s, then it restarts by itself with the scene that was playing (a copy is kept every 3 s in memory that survives a restart, not a power-off; press PLAY again). After a crash, the second core stays off until the next power-off (the sound runs on one core). A crash in the first seconds after a restart starts on the first scene instead, so a scene that makes it fall cannot loop.

## 15. The companion page

<https://forban5929.github.io/Alter-FM1/editor/> in **Chrome or Edge** on a computer, with the FM-1 on USB.

- Every setting on a big screen: sounds, rhythms, modulation, MIXER (a mixing desk for the three circles), effects, song.
  What you change on the page moves on the FM-1, and the other way round.
- **Patch files**: a whole scene saved as a file on your computer; sent back, it lands in the first empty USER slot.
- **USB audio**: listen to the FM-1 on the computer, record a WAV, a level meter.
- **USB stems** (since v1.39; 8 channels since v1.2.27): the FM-1 shows up on the computer as an 8-channel audio input.
  Channels 1-2 are the master (as before); 3-4, 5-6 and 7-8 are circles I, II and III in stereo (with their DIST, INSERT,
  CONSOLE, LEVEL, PAN and RUMBLE); the effects stay in the master. The stems come before the MASTER FILTER, the MASTER
  block and the limiter: raw tracks to mix in a DAW. 44.1 kHz only.
- The page fits its window (AUTO size).

## 16. Combos and safety

| Gesture | What it does |
| --- | --- |
| CIRCLE 1 + 2 + 3 | CHAOS TOTAL (playing: a glitch, then on the 1 after a whole bar; again while it waits: cancelled; within 3 s of the draw: undone) |
| DICE 1 + 2 + 3 | CHAOS (playing: a glitch, then on the 1 after a whole bar) |
| OCT− + OCT+ + HOME | NEW SCENE (blank start) |
| REC held 1 s · 3 s | the chosen circle's REC moves cleared · every circle's |
| a key with combos held (OCT−, REC, A B C, a DICE) | after 0.4 s the screen lists what each key does with it (SYSTEM › SETUP › HINTS OFF hides it) |
| REC held + TRIGGER | a hit added to the chosen circle's pattern |
| MUTE 1 + 2 + 3 | the three mutes (nothing more) |
| **OCT− + OCT+ held 5 s, alone** | **UPDATE mode** (USB update; the FM-1 stops playing). Not while another key or button is held with them |
| **OCT− + OCT+ held at power-on** | the buttons' calibration |

## 17. Updating, going back, rescue

- **Install / update**: <https://forban5929.github.io/Alter-FM1/install/> in Chrome or Edge, FM-1 on USB.
- **Back to M-VAVE's firmware**: *Back to official V15* on [The Firmware Hub](https://thefirmwarehub.com/).
- **If an update went wrong**: OCT− + OCT+ held 5 s puts the FM-1 in UPDATE mode; the Windows rescue kit linked from the
  install page writes ALTER again.
- **UNKNOWN FLASH**: if ALTER shows this at power-on with a code (e.g. `0x123456`), your FM-1 has a memory chip ALTER does
  not know yet. It plays, but nothing is saved after power-off and the USB update is off. Use UPDATE mode to install another
  firmware, and please [report the code](https://github.com/Forban5929/Alter-FM1/issues).

---

ALTER is free software (GPL-3.0-only), built on [Felucca](https://github.com/hugelton/Felucca) by Leo Kuroshita. Not
affiliated with M-VAVE, Hügelton Instruments or Noise Engineering.
