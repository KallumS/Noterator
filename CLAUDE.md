# Noterator

A JUCE notation app for macOS (Apple silicon only; Windows later) whose music
mostly comes from the family's generators: Good Idea (the main one, drums
included), Midi Suggester and Midi Variator under Generate, Starting Blocks as
its own Blocks toolbox of chords, arpeggios, runs and intervals (0018, 0024),
and Midi Catalogue loaded but not listed (0017). The score is MIDI;
the notation is engraved from it every time it is drawn.

**Names:** in the app the user sees **Generate Notes** (Good Idea), **Suggest
Notes** (Midi Suggester) and **Vary Notes** (Midi Variator) (0025). Code, ids
and these docs keep the engines' own names; talk to the user in the app's.

The user is not a developer. Explain in plain words, show screenshots of what
changed, and make sure every change reaches them as a downloadable Mac app
(the CI's `.dmg`).

## Where the reasons are

- **[`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)** - the shape of the app and
  every big decision on one page. Start here.
- **[`docs/decisions/`](docs/decisions/README.md)** - one record per choice
  someone could reasonably make the other way. Referred to by number:
  **(0006)** is `docs/decisions/0006-instruments-carry-their-context.md`. Not
  edited to stay true: a reversed decision keeps its text and gains a pointer.
- **[`docs/sessions/`](docs/sessions/README.md)** - one log per working
  session: the route, the mistakes, what looked broken and was not.

Write to all three when something changes. A rule here without its reason
gets undone.

## Shape of it

| | |
| --- | --- |
| `Source/Core/` | The music. **No JUCE in here, ever** - it is what makes it testable in seconds. |
| `Source/Core/Score.*` | Parts of notes in ticks (960 a quarter), meters and keys by bar, tempos by tick. |
| `Source/Core/Engrave.*` | Notes in, a laid-out page out, in staff spaces. Decides; draws nothing. |
| `Source/Core/Edit.*` | Every change the editor can make, as a function. |
| `Source/Core/Instruments.*` | The one table of what each instrument is (0006). |
| `Source/Core/Templates.*` | The ensembles a new score starts from, in score order (0022). |
| `Source/Core/Spelling.*`, `ScaleModel.h` | Keys, spelling, signatures. `ScaleModel.h` is ScaleView's, **unchanged**. |
| `Source/Core/Detect.*` | Chords and keys along the score (0014). |
| `Source/Core/AutoCC.*` | AutoCC's curves, computed for a whole part (0013), as of AutoCC 1.3: fitted to Lorne Balfe's mock-ups (0058). |
| `Source/Core/Follow.h` | How the page follows the playhead - scrolling along or a page at a time - and the steady clock that keeps it smooth (0033, 0034). Shared with Miderator. |
| `Source/Core/Perform.*`, `MidiFile.*`, `ScoreFile.*` | The score as MIDI events (channels in banks, 0023), as a .mid, as a .noterator (JSON). |
| `Source/Core/Xml.*`, `MusicXml.*` | MusicXML in and out with our own small XML reader/writer (0021). |
| `Source/Engines/LuaEngine.*` | The embedded Lua host. Speaks only to the adapters. No JUCE. |
| `Source/Engines/Generators.*` | A generator's context, fitting to an instrument, placing a result (0011). |
| `Source/Engines/Orchestrate.*` | A result shared across chosen parts by instrument: sections, tune, bass and its octave, voice-led inner parts (0040). |
| `Engines/<app>/` | The family's engines, **copied unchanged** (0003), embedded at build time. |
| `Engines/adapters/` | The only Lua written here: one adapter per engine, protocol in `common.lua`. |
| `Source/App/Controller.*` | Owns the score, undo, selection, caret; every window piece asks it. |
| `Source/App/ScoreView.*` | The page: galley, lanes, sticky names, caret, mouse. |
| `Source/App/ScoreRenderer.*` | The ink: a layout into Bravura glyphs. Shared with `tools/RenderScore.cpp`. |
| `Source/App/AudioEngine.*`, `Exporter.*` | Playback through a rack of synths, one per 16 channels (0023), previews, MIDI input; MIDI, MusicXML and WAV export (0007). |
| `Source/App/GeneratorPanel.*`, `BlocksPanel.*`, `SettingsList.*` | The Generate tab (0017), the Blocks toolbox (0018, 0024), and the settings menus both draw from an adapter. |
| `Source/App/Panels.*`, `MainComponent.*`, `Theme.*` | Toolbar, the status line under it, Parts tab, keys and menus (File holds New, Open, Save, Export, Undo, the score's settings, Sound, Note input and Dark page, 0037-0039; View holds Interface Size, 0048), colours, the keyboard's ring. |
| `Source/App/SystemSettings.*` | The Mac's Increase Contrast and Reduce Motion, read through the Objective-C runtime (0048). |
| `Tests/Test*.cpp` | Core tests (106), no JUCE. `Tests/TestApp.cpp` and `Tests/TestWindow.cpp` are the JUCE-side tests (33); `TestWindow` holds the window to Apple's guidelines (0048). |
| `tools/` | `RenderScore.cpp` (PNG renderer), `try_generators.lua`, `sync_engines.sh`. `build-mac.command`, at the top, builds the app on the user's Mac (0045). |

## Working in it

```sh
# core and its tests: seconds
cmake -B build-core -G Ninja -DNOTERATOR_BUILD_APP=OFF && cmake --build build-core && ./build-core/NoteratorTests
# the adapters, outside the app
lua5.4 tools/try_generators.lua
# everything (downloads JUCE 8.0.15 on first configure)
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release && cmake --build build
./build/NoteratorAppTests_artefacts/Release/NoteratorAppTests
./build/NoteratorRender_artefacts/Release/NoteratorRender demo out.png 12 light
```

- **Look at a render after any engraving change** (0010). `demo` exercises
  most of the engraver; `generated` drops Catalogue lines into a string trio.
  Crop and enlarge (`convert big.png -crop ...`) to see detail.
- **Drive the real app headless** for anything in the window: start `Xvfb :99`,
  run `build/Noterator_artefacts/Release/Noterator` with `DISPLAY=:99`, click
  and type with `xdotool`, screenshot with `import -window root`. Popup menus
  open with the *current* item over the box, so screenshot a menu before
  clicking into it. There is no sound device in the container: for playback,
  `apt-get install pulseaudio libasound2-plugins`, start
  `pulseaudio -D --exit-idle-time=-1 -n --load="module-null-sink sink_name=silent" --load=module-native-protocol-unix`,
  and put `pcm.!default { type pulse }` in `~/.asoundrc` - the playhead then
  moves in real time, silently. Record with ffmpeg's `x11grab` to judge
  motion; build `RelWithDebInfo` for that (Debug draws too slowly to tell).
- **The Mac app is built and tested on CI** (0012); the user can also build
  it on their own Mac with `build-mac.command` (0045), which runs no tests. After pushing, check
  the run (GitHub MCP `actions_list` / `get_job_logs`). The Mac test log
  should say "rendering through Apple General MIDI (built into macOS)".
- **Commit and push early.** A session's container can restart.
- **Miderator (KallumS/Miderator) shares this repository's music code**,
  byte for byte: `Source/Core` (but its own `Roll.*`), `Source/Engines`,
  `Engines/`, the Generate tab, export and the core tests. A change to them
  here is copied there with its `tools/sync_from_noterator.sh`. Decision
  numbers run in one sequence across both apps (0026-0032 are Miderator's).
- When fixing a bug, have the test fail on the old code first.
- Build with no warnings: JUCE's recommended flags are strict (`-Wswitch-enum`
  wants every enum case, `-Wfloat-equal`, sign conversions).

## Rules that are easy to break

- **The notation is never stored** (0002). If something needs remembering
  about a note, it is a field on `Note`, not a property of the page.
- **Never edit `Engines/<app>/*.lua`.** Fix it in that app's repository and copy
  it across (`tools/sync_engines.sh`), so the copies never drift. Record the
  commit in `Engines/VENDORED.md`. Adapters are fair game.
- **`ScaleModel.h` is the ScaleView plugin's file, and ScaleView Pro is the
  reference.** A chord-naming change is made and measured in ScaleView Pro
  (`ScaleView-for-Reaper/reascripts/ScaleView Pro.lua`), ported to the
  plugin's `Source/ScaleModel.h` with its output diffed against Pro, and
  copied here unchanged. Never the other way round.
- **The audio thread does not allocate or lock** beyond try-locks: the
  sequence is swapped in whole (`std::atomic_store`), messages from the window
  queue under a lock the audio thread only tries.
- **An Audio Unit is created on the message thread** - including for audio
  export, which makes its synth before starting its thread.
- **Pointers into `score.parts` die when a part is added.** Hold ids.
- **A result never overwrites the music it came from** (0011): Suggester's
  lines go into parts silent in those bars, Variator's after the selection.
  A line with chords never goes to a one-note instrument. The exceptions are
  bars the user chose (0019), which Good Idea fills, and Vary Notes: one
  part's music gets its variation after it, several parts' after it shared
  across them (0053) - or, set to **In place of the selection** (0055,
  `varyReplaces`, off at first), in its place.
- **Every generated line is fitted to the part it lands in** (0036,
  `fitToPolyphony`): no more notes at once than the instrument plays. New
  ways of placing a result must keep `InsertOptions::fitPolyphony` on;
  only Blocks turn it off. An audition is never fitted: every note on a
  piano, drums on a kit (0043, `addAudition`).
- **Who plays what across chosen parts is decided in `orchestrate`** (0040):
  by section and by each instrument's best register, never by score order.
  A result's parts are known by name first ("Melody", "Chords", "Bass").
- **Where a result lands is decided in `Controller::place`**, in this order:
  chosen bars (0019) - one part takes all of it, several share it (0041) -
  a block at the caret (0018), the selection (0011), and with nothing chosen
  every part from the caret's bar (0041) - or only the parts chosen by name
  (0051); a single line goes to one part (`lineTarget`: the first chosen),
  and chosen bars are filled once, never repeated (0042), block by block (0051). Change it there, not in the
  panels. **No part is ever added** for a result: lines with nowhere to go
  are named (`InsertReport::unplaced`).
- **Selecting notes clears the chosen bars** (`select`, `selectAll`,
  `selectNext`, moving, pasting). Code that sets `selection` directly must
  decide whether `range` still holds.
- **The core reads and writes MusicXML itself** (0021, `Xml.*`): no JUCE XML
  in `Source/Core`. Only `.mxl` unzipping is in the app.
- **The engraver must stay near-linear.** Anything per element per measure
  goes through the by-measure buckets; the 200-bar test holds it under a second.
- **A Blocks chord's name comes from its recorded root** (0046,
  `Score::chordRoots`, `nameFromRoot`): the lane reads notes only where
  nothing recorded how they were made. New data about a span of the score
  goes on `Score`, is saved by `ScoreFile` and moved by `insertBars` and
  `deleteBars`, or it drifts.
- **General MIDI gets CC7 and CC11 only** from AutoCC; a .mid gets all four (0008).
- **A part's channel is bank x 16 + channel** (0023). Never assume 0-15: files
  take `% 16`, the audio thread routes by `Sequence::Event::bank`, and
  channels 15 and 16 of bank 0 belong to the keyboard and previews. A new
  synth for a bank is made on the message thread, before it is needed.
- **Menu ids come in ranges** (`MainComponent.cpp`): every range check names
  its own end, or it swallows the next range's items (0038).
- Letters in shortcuts arrive in either case: compare them upper-cased.
- **Text on screen follows Apple's writing guidelines** (0054): title-style
  menus, buttons and dialog titles, `…` when more input follows, sentence-style
  messages and tooltips, "cursor" not "caret", Mac key symbols. Any literal
  beyond ASCII goes through `ui()`; `tools/check_ui_text.py` must pass.
- **No references into temporaries in tests**: `f().front().x` inside
  `CHECK_EQ` dangles. It passed with GCC and failed on the Mac.
- Instrument ids are stored in files: never rename one.
- **The window follows Apple's guidelines** (0048, `docs/apple-hig-review.md`).
  A control whose face is a letter, a sign or a picture gets a title for
  VoiceOver ("Mute", not "M"); one made after the window gets
  `theme::clicksKeepFocus`, so a click leaves the keyboard with the score; one
  drawn by hand draws `theme::focusRing`. `TestWindow.cpp` checks the panels.
- **Nothing that matters along the window's bottom edge** (0048): it is often
  below the screen. The status line is under the toolbar.
- **Tab is the window's own** (`MainComponent::keyPressed`): the score, every
  control in reading order, the score again. A component that wants the
  keyboard joins the cycle; a scrolling list should not (`clicksKeepFocus`
  turns that off).

## Colour

The house scheme (Good Idea's `docs/COLOUR.md`), in `Theme.*` (0015): a dark
cool-grey ground, light grey controls with **dark ink on every button and
tab**, one yellow (`#FFF200`) for what is on - a chosen button, the
selection, the sounding note, the caret in note input. Every grey has
R < G < B. Red `#D2483F` is warnings only. The page is set in ink on its own
paper: black on white by default, white on dark with **Dark page** (0020,
remembered between launches); on white the accent is the yellow shaded down.

Text is at least 7:1 on what it sits on (0048): secondary text in `textDim`,
labels in `stepNumber`, an error in `warnText` - never in the house red,
which is 3.4:1 on the ground and only marks things. The keyboard's ring is
the text colour, so the yellow still only means "on". With the Mac's
Increase Contrast on, `useIncreasedContrast` strengthens them further.

## Engraving conventions

Starting Blocks Notation's, ported and grown (see `Engrave.h`): a note is
written as its share of the bar where it was gated short; a duration with a
symbol of its own is written as that symbol; rests show the beat; the key
signature is scored; stems measure from the far head; beams lean a quarter of
the interval, at most a space and a bit; accidentals last to the bar, carry
across a tie and pack into columns; a crossed head's side is decided once,
and a unison of two spellings sits side by side. New here: every staff
shares one set of columns per bar (0004); a sustained low note under moving
music goes to the lower voice; triplets are found per beat by picking the
coarsest grid that fits; a drum hit is written to the next hit, at most a beat.

## Where it stands

Working, and tested by the user on their Mac; since then MusicXML in and out,
chosen bars, the Blocks toolbox, templates up to full orchestra and big band,
and Follow: the page scrolls smoothly with the music as it plays, or turns a
page at a time (0033, 0034); Space from bar 1, Shift+Space from the caret,
and buttons to the start and the end (0035); generated music fitted to what
each instrument can play (0036); New, Open, Save and Export under one File
button (0037), with the Score tab's settings, Undo, Sound, Note input and
the page's look in it too (0038, 0039); generated music orchestrated across
the chosen parts, or every part with nothing chosen, a single line to one part (0040-0042), all merged into `main`; and
auditions that play every note on a piano (0043), a name click that
lets go of bars chosen elsewhere (0044), `build-mac.command` (0045),
Blocks chords named in the Chords lane from their own root (0046) and
each chord offering the inversions it has (0047), merged into `main`;
then the window checked against Apple's Human Interface Guidelines (0048),
merged into `main`. Then, from two sessions: Escape letting go of
everything, the caret's part too (0049), Undo bringing back the ideas a
Generate replaced (0050), several parts chosen with Cmd, Shift and Cmd+A and
blocks of bars with Cmd (0051), no More button (0052), Vary Notes on several
parts going after the music, across them (0053), every word to Apple's
writing guidelines (0054) - on `claude/adoring-feynman-bihxp2` - and Vary
Notes after or in place of the selection (0055), Voicing starting on Any
(0056) and Clear All (0057), all brought together on
`claude/blissful-bohr-lqwr1j`. The user tested 0049 on a Mac; Follow and
0035-0057 otherwise not yet.
Miderator (KallumS/Miderator), this app with a piano roll, was copied from
here the same day and shares the music code. Not built yet, roughly in the order the
user is likely to want them: a page view; dynamics, articulations and slurs;
drawable CC lanes; VST3/CLAP instruments and SoundFonts; real-time
recording; Windows. Known rough edges are in the latest
session log's "Not done yet".
