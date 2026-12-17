# AGENTS.md

Notes for coding agents (and people) working on this repo.

## What this is

Ableton Push 2 as a Traktor Pro 4 controller on macOS. Traktor can only light a
controller LED on or off, so a small Python bridge sits in the middle and draws
the pads itself:

```
Push 2 (User port)  ⇄  push_quad.py / push_bridge.py  ⇄  virtual port "Push2 Traktor Bridge"  ⇄  Traktor
```

The bridge turns Push presses into notes/CCs from `contract.py`. Traktor sends
state back on the same addresses (play on, hotcue type, beat phase…), and the
bridge renders colours and animation onto the Push.

## Files

| File | Role |
|---|---|
| `contract.py` | The MIDI agreement between the bridges and Traktor. Channels: Ch01–04 decks A–D, Ch05 global, Ch06 free pads, Ch07 user pads, Ch09–12 remix cells. **Single source of truth.** |
| `build_tsi.py` | Generates `Push2 Bridge.tsi` (≈1,120 mappings) from `contract.py`. Holds the Traktor command IDs. |
| `push_quad.py` | Four-deck layout: each 4×4 corner of the pads is a deck. Subclasses `Bridge`. Default for `install.sh`. |
| `push_display.py` | The Push 2 screen over USB (pyusb + libusb): `render(view)` draws 960×160 with Pillow, `encode()` makes the frame, `Screen` thread sends ~16 fps and reconnects. `QuadBridge.display_view()` builds the view. |
| `push_bridge.py` | 8-column layout with CUES/STEMS/REMIX/USER modes and deck focus. Also holds `Palette`, `BeatClock` and the base `Bridge`. |
| `build_simple_tsi.py` | `Push2 Simple.tsi`: 2 decks, no script, plain on/off LEDs straight to the Push User Port. |
| `make_cheatsheet.py` | Draws `docs/cheatsheet.svg` for the four-deck layout. Re-run after layout changes. |
| `install.sh` / `uninstall.sh` | Venv in `~/Library/Application Support/Push2TraktorBridge`, LaunchAgent `local.push2-traktor-bridge`, `.tsi` files to the Desktop. |
| `tests/sim_quad.py` | Fake Push + fake Traktor over virtual MIDI ports; 21 checks of `push_quad.py`. No hardware needed. |

`*.tsi` files are build output and are gitignored: `build_tsi.py` copies the
MIDI address list (`DDDC`) from Traktor's bundled Reloop READY mapping, so it
needs Traktor installed and the output isn't redistributed.

## Commands

```bash
./install.sh                                   # install + start at login
python3 build_tsi.py                           # rebuild Push2 Bridge.tsi after editing contract.py
python3 make_cheatsheet.py                     # redraw docs/cheatsheet.svg
~/Library/Application\ Support/Push2TraktorBridge/venv/bin/python tests/sim_quad.py
launchctl bootout gui/$(id -u)/local.push2-traktor-bridge    # stop the login bridge
venv/bin/python push_quad.py --monitor         # run in the foreground, print Traktor's feedback
```

Run `tests/sim_quad.py` after any change to `push_quad.py`, `push_bridge.py` or `contract.py`.

## Changing the layout

1. Need a new Traktor command? Add an address to `contract.py`, add the mapping in
   `build_mappings()` in `build_tsi.py`, rebuild, and re-import the .tsi in Traktor
   (Controller Manager → delete the old device → Import TSI).
2. Pad behaviour lives in `pad()` / `button()` / `encoder()`; colours live in `frame()`.
   `frame()` returns `{("note"|"cc", number): palette index}` and `render()` sends only
   the changes.
3. Update `make_cheatsheet.py`, the README and the tests.

## Traktor .tsi format (reverse-engineered, Traktor 4.4.2)

- XML wrapper; the `DeviceIO.Config.Controller` entry holds a base64 blob of frames:
  4-char tag + big-endian uint32 size. `DIOM > DIOI, DEVS > DEVI("Generic MIDI") > DDAT >
  DDIF, DDIV, DDIC (name), DDPT (in/out port), DDDC (address lists), DDCB > CMAS > CMAI > CMAD, DCBM, DVST`.
- `CMAI` = binding id, 0 in / 1 out, command id. `DCBM` maps binding id → `"Ch01.Note.C2"` / `"Ch01.CC.071"`
  (note 36 = C2). **Every CMAI needs its own binding id**, even on a shared MIDI address: Traktor keeps only the
  first mapping of a shared binding and silently drops the rest.
- Output (LED) CMAD tail: controller range, MIDI range, invert, **blend**. With blend off, Traktor sends MIDI max while
  the value is inside the controller range and min otherwise; numeric outputs (hotcue type, deck flavor, loop size)
  need blend on. Deck flavor values: 0 track, 1 remix, 2 stem, 3 live input.
- `CMAD` = 12 int header (version 4, control type 0 button / 1 fader / 2 encoder / 0xFFFF LED,
  interaction 0 trigger / 1 toggle / 2 hold / 3 direct / 4 relative / 5 inc / 6 dec / 8 output,
  assignment (deck/unit, -1 device target; stem slot = deck*4+slot), …, sensitivity float, …,
  value) + comment + 17 int tail (modifier conditions, controller range, MIDI range, …).
  `Mapping.cmad()` in `build_tsi.py` is the reference implementation.
- Encoders: relative mode uses Traktor's default 7Fh/01h, which is what the Push sends.

## Push 2 facts used here

- User mode sysex `F0 00 21 1D 01 01 0A 01 F7`. Without it (or the User button) the Push
  ignores LED messages on the User Port. The bridges send it on connect.
- Palette entry: `F0 00 21 1D 01 01 03 idx r_lo r_hi g_lo g_hi b_lo b_hi w_lo w_hi F7`,
  then `… 05 F7` to apply. `Palette` loads 12 colours × full/mid/dim into indices 1–36.
- Pads: notes 36–99, bottom-left first. Encoders CC 71–78 (touch = notes 0–7), master CC 79.
  Buttons: above screen CC 102–109, below CC 20–27, Shift CC 49. White-only buttons: 16 dim, 127 full.

## Gotchas

- Traktor writes the macOS port as `Ableton Push 2 (User Port)` (with brackets); mido shows
  `Ableton Push 2 User Port`.
- Only one bridge can own the "Push2 Traktor Bridge" port; the installer runs one layout at a time.
- Never edit `Traktor Settings.tsi` while Traktor is running; it overwrites it on quit.
- Hardware feedback from Traktor directly to the Push User Port (the simple .tsi) has not
  been confirmed to light the pads; the bridge path is the supported one.

## 2026-10-27: pads dim / white on USB power

- User report: the pads light but show no colour, or are just dim, and look white in shade. The Push was running on
  USB power only (no adapter).
- Checked: Traktor's saved settings have "Push 2 Bridge (smart LEDs)" on ports Push2 Traktor Bridge. The installed
  bridge matched the repo. The palette sysex matches the Push 2 layout (`03 idx` + r/g/b/w as 7-bit lsb, msb, then
  `05` to apply). The log shows the Push reconnecting several times.
- Changed: `QuadBridge.setup()` sends User mode, palette and LED brightness, and is resent 1.5 s and 5 s after every
  connect, because a Push that is still starting up can miss the palette and stay on its built-in colours.
  `Palette.sysex()` now ends with `06 127` (LED brightness: full), which also affects push_bridge.py.
  sim_quad.py: 21/21 pass. Installed to `~/Library/Application Support/Push2TraktorBridge` and restarted.
- NOT verified: on hardware with the power adapter. On USB power alone the Push 2 limits its LED brightness itself;
  "dim" (8 %) pads may then be close to invisible.

## 2026-10-28: mapping fixes found with --monitor on real hardware

- **Shared bindings were dropped.** build_tsi gave mappings on the same MIDI address one binding id. Traktor 4.4.2
  keeps only the first CMAI per binding (its saved copy had 644 of 1121, with 45 of 474 outputs), so the pad LEDs,
  Play/Cue/Sync LEDs and beatjump size/move steps were lost. Fix: one binding (and DCBM entry) per mapping, in
  build_tsi.py and build_simple_tsi.py. (Factory .tsi files seem to share ids only because they hold several devices.)
- **Numeric outputs need Blend.** CMAD tail field 13 on an output is Blend. With it off, Traktor sends MIDI max when the
  value is inside the controller range and min otherwise. So every hotcue read 7 and deck flavor read 3, and the
  bridge drew white. Fix: Blend on for outputs whose range isn't (0, 1). Float outputs already had it.
- **Deck flavor is 0 track, 1 remix, 2 stem, 3 live** (was assumed 1 = stem). `K.FLAVOR_STEM/FLAVOR_REMIX`.
- **User's layout requests (push_quad.py):** a stem pad is solid in its colour while playing and off when muted or on a non-stem
  deck. Hotcues are solid once set. Loops are solid: selected size mid, full while looping. Play still pulses (user happy). README and
  cheat sheet updated. sim_quad 21/21. The user re-imported the rebuilt Push2 Bridge.tsi (copied to the Desktop) and
  confirmed hotcues, Play, Sync and loops respond, then confirmed the solid stem/hotcue/loop layout ("perfect").
  Still on USB power only (colours dim). Installer prints a re-import note; README has an Updating section.
  Committed and pushed to GitHub 2026-10-28.

## 2026-10-28: the Push 2 screen

- User asked for the screen with everything proposed. Track titles aren't possible: Traktor sends no text over MIDI
  (the Broadcasting/Icecast route was mentioned but not built).
- `push_display.py`: frame = 16-byte header FF CC AA 88 + 160 lines of 2048 bytes (960 px BGR565 LE, red in the low bits, + 128
  filler), XOR E7 F3 E7 FF; bulk endpoint 0x01 on interface 0 of 2982:1967. Must be sent continuously (blank after 2 s).
  **The header must be its own 16-byte transfer and the pixels go in 16 KB transfers**: one long transfer
  (header + pixels) was accepted without error but the screen stayed black. It works on USB power alone.
- Data: BPM is measured from the beat-phase clock (60 / period, only while beats are fresh). The play position is a new output:
  Traktor command 103 "Seek Position" as float 0-1 on per-deck CC 10 (`K.SEEK_POS_CC`); the user must re-import the tsi
  (1125 mappings now). Everything else comes from state the bridge already had.
- Command ids can be looked up in CMDR's `cmdr.TsiLib/Commands/Interpretation/KnownCommands.cs` (TakTraum/cmdr on
  GitHub); it agrees with every id here (100, 513, 2302, 2591, 3048...). Useful ones not used yet: 64 master tempo
  (40-300 BPM), 123 tempo adjust (-1..1), 19 tempo range (enum 2 %...100 %), 402 key adjust.
- Installer: installs libusb with Homebrew if missing, copies push_display.py; requirements now include pyusb,
  Pillow, numpy. sim_quad runs the bridge with no_screen=True so the test never grabs a real display.
- Verified by the user 2026-10-28 after re-importing the tsi: "it looks really good and responds really well".
  Committed and pushed.

## 2026-10-29: mappings folder

- `install.sh` copies the .tsi files to `~/Desktop/Traktor & Push 2/` when that folder exists (the user's Mac), else the
  Desktop. Syntax-checked with `bash -n`; not rerun.

## 2026-11-02: monochrome screen (user, after the first gig: "the labels should've been more prominent, the loop and cues as well, the bpm title could be smaller and if possible a monochrome display with a white background")

- `push_display.py` redrawn black on white: button strips in 14 px bold (solid black = on), loop size in a large box
  (solid while the loop is active), hot cues as four named boxes SONG / BREAK / DROP / OUTRO (`CUE_NAMES`, the
  dj-tools edit layout; solid = set), BPM moved small into the deck header, stems as black level bars, phase meter and
  beat-in-bar as small black blocks under the position bar. Deck/FX/cue colours are no longer drawn.
- Verified: a rendered preview with a made-up four-deck state; `tests/sim_quad.py` passes; reinstalled with
  `./install.sh` (bridge restarted). Previous version: git HEAD plus the uncommitted 2026-10-29/30 changes, copy in the
  session scratchpad only.
- NOT verified: on the Push hardware (it was unplugged when installed). Not committed.

## 2026-11-02: FX per deck (user: "have the fx rethought or just straight forward, filter, delay etc on track a, b or c"; chose Delay/Reverb/Flanger and jog on Shift + knob)

- Each deck owns two knobs and four buttons, in its quarter of the screen: knob 2d+1 = deck filter (from the centre),
  knob 2d+2 = FX amount (dry/wet of FX unit d+1); upper buttons = Delay, Reverb; lower buttons = Flanger, Filter on.
  Jog moved to Shift + the deck's left knob; touching it scratches only with Shift (`scratching` set in push_quad).
- FX unit N belongs to deck N: once Traktor's state arrives the bridge sets each unit to Group mode (command 2301,
  value 0 = Group per CMDR's FXUnitMode), switches it on, and routes deck N to unit N only (Mixer FX Unit 1-4 On:
  321, 322, 338, 339). Contract: `FX_UNIT_ASSIGN_ON/OFF` (deck notes 74-81), `FX_UNIT_SET_ON`, `FX_UNIT_GROUP`,
  `FX_EFFECT` (global notes 32-51), `FX_UNIT_DRYWET_CC` (global CC 16-19). The old 2-unit FX mappings are still in the
  tsi (push_bridge.py / Push2 Simple use them). Effects themselves can't be chosen from a mapping (the selector value
  is an index into the user's own effect pre-selection, see CMDR's EffectIdentification), so the user picks Delay,
  Reverb, Flanger in each unit once; Traktor remembers.
- Screen: strips read "A DELAY" ... "A FILTER"; the deck panel shows "FX 45%" and "LP 30" / "HP 50" by the loop box;
  pitch and key moved to the title line.
- Verified: tests/sim_quad.py (new checks for knobs, buttons, Shift-jog, routing, Group mode) all pass; rendered
  preview; Push2 Bridge.tsi rebuilt (1215 mappings) and installed. NOT verified: in Traktor (needs tsi re-import, 4 FX
  units in Preferences, effects picked) and on the hardware; FX unit assignment ids 2/3 for units 3/4 assumed by
  analogy with 0/1. Cheat sheet (make_cheatsheet.py) not yet updated. Not committed.

## 2026-11-08: committed and pushed (user's request)

- The 2026-11-02 FX-per-deck and monochrome screen work above, plus `now_playing.py`, pushed at the user's request ("update everything on the github"). Before pushing, `tests/sim_quad.py` passed all 30 checks.
- `now_playing.py` (not noted before): track titles via Traktor's Broadcasting. A stand-in Icecast server on 127.0.0.1:8000 (mount /traktor) keeps only the stream's track tags and drops the audio; `push_quad.py` starts it and shows titles per deck. Traktor setup is in the module's docstring. Not verified in Traktor or on the hardware.
- Still not verified: everything marked NOT verified in the FX entry (tsi re-import, 4 FX units, hardware), and the cheat sheet hasn't been updated for the per-deck FX.

## 2026-11-08: libusb context leak in the screen thread

- `Screen.connect()` made a new pyusb libusb backend (a new libusb context) on every 2 s
  retry and never freed it. With the Push unplugged for hours that piled up, and it
  appeared to stall another USB audio device (an Akai EIE Pro being driven by
  `~/Documents/eie-pro-mac`): its streams stopped within ~2 s on every run, and were
  rock solid with the bridge paused or freshly restarted.
- Fix: the backend is created once and kept on the `Screen` (`self.backend`).
- Verified: simulator passes; `connect()` with no Push returns False and reuses the same
  backend on retry; installed to `~/Library/Application Support/Push2TraktorBridge` and the
  LaunchAgent restarted. Not verified: with the Push plugged in (screen reconnect), and
  whether a long-running fixed bridge leaves the EIE Pro alone (needs hours).
- Not committed yet.

## 2026-11-27: no stray MIDI into Ableton while Traktor is closed

- User report: "random midi" reaching tracks in Ableton. Cause: the "Push2 Traktor Bridge" virtual port was the only MIDI source on the Mac, and with Traktor closed the bridge asked for Traktor's state (`SEND_STATE`, channel 5, note 14 = D0, on then off) every 2 s forever. Ableton lists the port as an input, so armed tracks on "All Ins" got the notes. Measured: 10 messages in 10 s.
- User's fix in Ableton: Settings → Link, Tempo & MIDI, Track/Remote off for Push2 Traktor Bridge.
- Bridge fix: `push_bridge.traktor_running()` (pgrep for "Traktor Pro", checked at most every 2 s; assumes running if pgrep fails) gates the state request in both `push_bridge.py` and `push_quad.py`. `tests/sim_quad.py` stubs it to True.
- Verified: simulator 30/30 PASS. Copied `push_bridge.py` and `push_quad.py` to the install folder and restarted the login item (`launchctl kickstart -k`). With Traktor closed: 0 messages in 10 s.
- NOT verified: with Traktor open (it should get its state request within ~2 s of starting, as before) and on the Push hardware. Not committed (the 2026-11-08 libusb fix is also still uncommitted).
- Remaining traffic when Traktor is open is normal mapping traffic on the same port. Keep the port's Track/Remote off in Ableton.

## 2026-12-17: release with one zip (user's request)

- Release `v1.0.0` has `Push2-Traktor.zip` = `git archive` of the tagged commit (folder `push2-traktor/`, no .tsi: they are built on
  each Mac by `install.sh`, which needs no git). README's Install now starts from the zip; the git way is kept.
- New release: commit, then `git archive --prefix=push2-traktor/ -o Push2-Traktor.zip HEAD` and
  `gh release create vX.Y.Z Push2-Traktor.zip`. Keep the asset name: kimina.co.ke links to `releases/latest/download/Push2-Traktor.zip`.
