## v0.8.12 — 2026-12-10 — Filter resonance measured on a real Mirage

### Sound engine

- **Improved:** Filter resonance (P37) now follows a curve measured on a real Mirage: low and middle settings are noticeably more resonant, and settings 34 to 40 no longer sound the same.

### Maintenance

- Built on JUCE 9.0.7.

## v0.8.11 — 2026-12-08 — The DISK light is back in LLE; no white lines in the Windows standalones

### Hosts & formats

- **Fixed:** The Windows standalone apps no longer show thin white lines along the window at 125 % and other display scales.

## v0.8.10 — 2026-12-08 — The licence asked once; the tour shows programs, the sequencer and the tabs

### UI

- **New:** The tour shows the program buttons. It runs once more after updating.
- **Fixed:** The tour's disk-library card points to the disk name in the header, not the disk button that was removed.
- **Fixed:** A tour or tutorial card shown above what it points at no longer covers it; Mample's "Play it" card covered the top of the keyboard.

### Hosts & formats

- **Fixed:** The Windows installers ask you to accept the licence once when installing for all users, not again after the administrator prompt.

## v0.8.9 — 2026-12-02 — Mample plays all four programs; DSKlusion's fonts built in

### Browser

- **New:** Previewing a sound shows buttons 1 to 4 to hear each of its programs, and LOAD loads the one you picked.

### UI

- **New:** Each loaded half has buttons 1 to 4 beside its waveform to switch program, with the program's name; that half's notes stop and the other half plays on.
- **Fixed:** Mample's bold and medium text is drawn at its real weight, and the tour and menus use Mample's font.

### Hosts & formats

- **New:** MIDI Program Change 1 to 4 selects that program on both halves.
- **New:** A saved project reopens each half on the program it was playing.

## v0.8.8 — 2026-11-29 — HLEv2 Copy Program; looped samples play their whole loop

### Sound engine

- **Fixed:** A looped sample with a silent byte inside its loop plays its whole loop, as on the Mirage; BEATS1 sound 3 no longer buzzes on its middle keys.

## v0.8.6 — 2026-11-25 — HLEv2's front panel edits like OS 3.2; every save asks first

### Sound engine

- **Fixed:** Osc 2 Detune (P33) goes down to 0 as on the Mirage; a disk's 0 or 1 is no longer raised to 2.

## v0.8.5 — 2026-11-25 — .mid import and export, drag-to-edit parameters, held keys repeat

### UI

- **Improved:** Settings and About use the same popup look as the rest of the app: tabs in a strip under the title, pill buttons.

## v0.8.4 — 2026-11-23 — Program changes in HLEv2, step-by-step tutorials, a new look for popups

### UI

- **Improved:** Popups share one look with friendlier buttons, and Settings, About and the intro tour use one set of fonts and sizes.

### Maintenance

- Built on JUCE 9.0.6.

## v0.8.3 — 2026-11-21 — The Mirage follows your host's tempo; notes land on time

### Sound engine

- **Improved:** Filter resonance (P37) is scaled closer to a real Mirage's: a tester heard our 40 as a Mirage's 20 to 22. Provisional until it is measured on hardware.

## v0.8.0 — 2026-11-17 — Expansion cartridges: the sequencer expander, the ISF-1 and your own ROMs

### Hosts & formats

- **Fixed:** Each plug-in names its one VST3 preset "Default", so it passes the VST3 validator in pluginval.

## v0.7.10 — 2026-11-14 — One-shots play to their end; sections show what plays

### Sound engine

- **Fixed:** One-shot wavesamples (loop off) now play to their real end, as on the Mirage; they were cut short at the end page, and some lost most of their sound.
- **Fixed:** A wavesample whose start and end page are the same now gets its keys, as on the Mirage.

### UI

- **Improved:** The waveform's sections show exactly the pages each wavesample plays, and the Upper half no longer shows sections no key reaches.
- **Fixed:** Where sections overlap, only the one sounding lights, and only while it sounds.

### Hosts & formats

- **Fixed:** Reopening a project saved at a different window size now resizes Mample's window if it is already open.
- **Fixed:** A project restored while Mample's window was hidden now shows its disks and settings when the window appears.

## v0.7.8 — 2026-11-06 — The side block, macros, sampling and the LLE audio fix

### Browser

- **Fixed:** On macOS, the disk library's lock file is hidden instead of showing in the Mirage_Disks folder.

### UI

- **New:** Settings → Advanced → Save debug dump, in both products, records what the engine was doing: press it while a problem is happening and send us the file privately, since it can hold the sounds of the disk you were playing (DSKlusion's dump holds sample RAM; a Mample dump holds only the last 0.2 s of its output).
- **Improved:** Settings has six tabs: Sound, Disks, MIDI / Audio, Appearance, Privacy and Advanced.
- **Improved:** The update notice is a red dot on the About button, and About names the update.
- **Improved:** The eject key has left the header; the disk name opens the disk browser, as it already did.

### Hosts & formats

- **Fixed:** A project saved with an out-of-range window scale now reopens at the nearest allowed size.
- **Fixed:** A whole-number parameter set from your host no longer lands one step low.
- **Fixed:** A host preparing audio again at the same or a smaller block size no longer risks a glitch.

## v0.7.4 — 2026-10-27 — HLEv2 panel display fixes

### UI

- **Improved:** The WIDTH knob is marked M and S at the two ends of its sweep.
- **Fixed:** Mono shows on / oF, as the Mirage shows a switch, instead of 01 / 00.

### Hosts & formats

- **Fixed:** The licence page in both installers shows the text in paragraphs, instead of breaking every line at 80 columns.

## v0.7.3 — 2026-10-26 — Mample's KoS look, Hi-viz theme, redrawn browsers

### Browser

- **New:** Both disk browsers get a quieter look: Graphite keys instead of amber, a LIBRARY (n) count, and a Current: line.
- **New:** A ☰ menu in the browsers holds Hide duplicates and label export and import. Hide duplicates is turned on for everyone in this version, even if you had turned it off; switch it off again if you like.
- **New:** Recent shows the last 10 disks you loaded, kept across restarts.
- **Improved:** Rescan is now an icon, and tags are one flat list you can filter by.
- **Improved:** The User Library now lives inside the Mirage_Disks folder, and both products share its protect and rename records.
- **Improved:** Disk catalogue 2.8: corrected disk names now reach existing installs.
- **Improved:** The Sound view is one list sorted by name.

### Sound engine

- **New:** A WIDTH knob replaces MONO / STEREO: 0 is mono, 1 the DSK-1 spread. A v0.7.2 project saved in STEREO reopens at mono.
- **New:** Settings → Sound offers Render quality, which is remembered.

### UI

- **New:** The header has a stereo VU meter.
- **New:** The waveform screens light each wavesample while it plays. Under MASOS or Sound Process in the LLE, no wavesamples light.
- **New:** Dots follow the playing notes along the envelope. Settings → Appearance → Show playing notes turns them off.
- **New:** A Parameters view beside the waveforms (Waveforms | Program | Wavesamples) shows the program and wavesamples, read-only.
- **Improved:** Settings → Appearance is laid out as a grid in both products.
- **Improved:** The tours are updated and show once more.

### Skins

- **New:** The KoS look: a header like DSKlusion's, with matching panels and screens.

### Hosts & formats

- **Improved:** Release packages are named with their platform and architecture, such as win-x64 or mac-universal.

## v0.7.2 — 2026-10-23 — DSKlusion's new look, tours and a faster browser

### Browser

- **New:** The disk browser opens at once with the last list it showed, then refreshes in place.
- **New:** A Rescan button in the disk browser re-reads your library on demand.
- **Improved:** Both products keep sound disks in one shared folder, Documents\KnivesOnStrings\Mirage_Disks, by default.

### UI

- **Improved:** The tour now shows how to browse by disk or by sound, and appears once more so you can see it.
- **Fixed:** The CUT / RES / DET / BAL / MONO readout row no longer runs past the edge of its panel.

## v0.7.1 — 2026-10-23 — Mono mode, voice reuse, LLE filter tuning

### Sound engine

- **New:** Mono mode (P29) plays as on the Mirage: one voice per keyboard half, the lowest held key wins, and a lower key changes pitch without restarting the note (legato).
- **Improved:** A key struck again while its note still rings restarts on that same voice, as the Mirage does.
- **Improved:** Mac and Windows now render identically.
- **Fixed:** Resonance (P37) now matches DSKlusion's LLE engine, so resonant sounds are stronger than before.

### UI

- **New:** A MONO readout beside CUT / RES / DET / BAL shows when a sound plays in mono mode.

## v0.7.0 — 2026-10-22 — The Mirage's real clock, and HLEv2 matched to it

### Sound engine

- **New:** A Note Timing setting: Tight (the default, unchanged) or Authentic, which adds the Mirage's own note-on and note-off delays.
- **Improved:** Timing follows the Mirage's measured clock.
  - **Improved:** Voices are allocated as on the Mirage: a released, still-ringing voice is reused before a held note is cut, and a held one-shot frees its voice when its sample ends.
  - **Improved:** Two-layer sounds start their second layer with the Mirage's own small delay, so velocity responds as on the hardware.
  - **Improved:** Envelope and LFO rates follow the Mirage's measured clock, about 1–2% slower than before.
  - **Fixed:** Envelope decays and releases follow the Mirage's ROM. Long tails were up to about a third too long.

## v0.6.73 — 2026-10-20 — Stereo, a tidier browser, and ASIO

### Browser

- **New:** The disk browser can hide duplicate disks: identical copies show once, with a count.
- **New:** Tags in one set of chips, in both views: pick a family (Keys, Strings, Brass & wind, Synth, Percussion, Voice) to see the tags inside it.
- **New:** Disks and sounds with no tags get automatic tags from their names. They look dimmer, and you can remove any of them.
- **New:** The browser remembers its view, filters and last disk.
- **New:** In the Sound view, identical sounds show as one row with a count; open it to see, audition or load each copy.
- **Improved:** The library is no longer rescanned after a DAW restart; only new or changed disks are read.
- **Improved:** The Sound view's HALF and TYPE filters share one line.
- **Fixed:** A disk of your own named like a factory disk no longer shows that factory disk's names and sounds.
- **Fixed:** Your labels stay with a disk when you save over it.
- **Fixed:** Eight factory sound names now close their quotes, as in Low Voices "AH".

### Sound engine

- **New:** A STEREO button sends each voice to the left or right output, as on a DSK-1 Mirage. MONO stays the default.

### UI

- **New:** A new Mample logo in the header and the About box, and a thank-you to our beta testers.
- **Improved:** Report an Issue sits with the Website, Manual and GitHub links in About.
- **Fixed:** The voice readout no longer shows more than 8 during an audition; it reads "n/8" with a dimmer "+k" for the audition's voices.

### Hosts & formats

- **New:** The Windows Standalone apps support ASIO audio drivers.
- **Improved:** On Windows, "Install for me only" installs for the signed-in user and no longer asks for administrator rights.

ASIO is a trademark of Steinberg Media Technologies GmbH, registered in Europe and other countries.

## v0.6.71 — 2026-10-20 — DSKlusion Windows installer

### UI

- **Improved:** The on-screen keyboard, voice count and zone lights redraw only when something changes, instead of thirty times a second while idle.

## v0.6.70 — 2026-10-20 — Parameter ranges match the Mirage

### Sound engine

- **Fixed:** Pitch Bend Range (P22) stops at 12, as on the Mirage. A session saved with a higher value reopens at 12.

### Hosts & formats

- **Fixed:** A 2-sided HFE disk image loads from the right tracks instead of showing as damaged.

## v0.6.68 — 2026-10-19 — The Mirage's own digits; the panel reads back setup values

### UI

- **Improved:** The data window's 7-segment digits now match the Mirage's own display: its 9 is open at the bottom, and its 7 has no left upright.

## v0.6.67 — 2026-10-19 — Lower and Upper tabs

### UI

- **New:** LOWER and UPPER tabs above the info panel choose which half the disk, sound, wavesample, parameter and envelope readouts show.
- **Fixed:** A half you unload no longer leaves its old waveform on screen.

## v0.6.64 — 2026-10-18 — Moved disks found; the window follows a restore

### Browser

- **Improved:** A project finds a disk you moved to another folder of your library under the same name, even a very large one, and never waits more than half a second for a disk it can't reach.

### Hosts & formats

- **Fixed:** When the host restores a session or preset with the window open, the window updates at once: sound and disk names (including [MISSING]), loaded markers, and the audition banner.

## v0.6.63 — 2026-10-18 — Wrong-sized disk images are refused

### Hosts & formats

- **Fixed:** A disk image file that is too short or too long to be a whole Mirage disk no longer loads, and the status line says so, giving its size.

## v0.6.62 — 2026-10-18 — Auditions show on the keyboard

### Browser

- **Fixed:** While you audition a sound, the on-screen keyboard and the voice count show the notes it plays, including one in each key zone, even with nothing loaded.
- **Fixed:** A sustain pedal already held when you start an audition now holds its notes, and releasing it releases them.

## v0.6.61 — 2026-10-18 — Each half keeps its own disk

### Browser

- **Improved:** A project finds a disk you moved or renamed in your library by its sound (in a very large library, load it again if it is not found), and saving another sound to the same disk no longer marks a half [MISSING]; a half whose sound is nowhere shows [MISSING] and the other half still loads.
- **Fixed:** Loading a sound from another disk no longer replaces the other half's sound or changes the instrument's master tune and bend range; these come from the first disk loaded and are saved with the project.

## v0.6.59 — 2026-10-18 — Audition pitch fixed

### Browser

- **Fixed:** Auditioning an Upper sound no longer plays some keys two octaves too high.

## v0.6.58 — 2026-10-17 — Browse by sound, audition before loading, and update checks

### Browser

- **New:** Browse by Sound: the disk browser can list every sound in your library, grouped by type, with tag chips, a Lower / Upper / Both filter, search and ★ Favourites.
- **New:** Audition a sound before loading it: ▶ plays one note in each of its key zones, then keeps the sound playable in its own half until you LOAD it, audition another or cancel. Space auditions a sound, Enter loads it, Escape ends the preview.
- **New:** IMPORT MY LABELS… beside EXPORT in the disk browser merges a labels file from Mample or DSKlusion into yours: its names and tags replace yours where both have one, nothing is deleted, and your labels are backed up first.
- **New:** Unload Upper and Unload Lower: right-click a waveform panel or the keyboard to empty one half without loading another.
- **Fixed:** Loading or unloading a sound while Mample was playing could glitch or crash; a note held on the other half now plays on through a load of the same disk.

### UI

- **New:** Mample can tell you when a newer version is out. Choose how often it checks in Settings → Privacy → Check for updates (Daily, Weekly, Monthly or Never; Weekly by default), or press Check now. A quiet "Update available" notice in the header links to the changelog. The check sends only the product name, and Mample never downloads or installs anything itself.
- **Improved:** Every network request Mample makes now carries the same fixed headers, naming only KosNet and its version, never your DAW, operating system or language.
- **Fixed:** Right-clicking the waveforms or keyboard no longer offers a "Reload" item that reloaded the interface.

## v0.6.57 — 2026-10-17 — A volume readout, and held loops that follow their loop point

### Browser

- **Improved:** The disk catalog names London 1's six drum kits and titles London 1 and 3.
- **Improved:** The manual explains that the disk library is incomplete and how to add missing names and tags.

### Sound engine

- **Fixed:** A wavesample whose loop switch is stored as any value other than 0 or 1 now loops, as on the Mirage, instead of playing once (Factory Disk OS 3.2, Upper sound 2, wavesample 6).

### UI

- **New:** Hovering, dragging or focusing the VOLUME knob shows its level, for example "75 % −7.5 dB". Double-click returns it to the default, and the arrow keys adjust it once it has focus.

## v0.6.56 — 2026-10-17 — Saving sounds in HLEv2; Mample's default volume is 75%

### Browser

- **Improved:** The disk catalog adds 28 disks (K-Muse L.A., Sound Cells, Minotaur and the self-oscillating filter OS) and names 122 sounds, including K-Muse London 4.
- **Improved:** The disk browser reopens at the disk you last used, or at the disk that is loaded, instead of the top of the list.

### Sound engine

- **Improved:** The master volume's soft clipping is smooth at both limits, and its added colour is the NE570's own 0.4%, so loud sounds distort far less.
- **Improved:** **Breaking change:** the default volume is now 75% instead of 100%, to leave headroom for loud sounds and chords. Projects and standalone sessions saved by any earlier version open at 75%, whatever volume they had; once saved in this version, your volume is kept. A tick on the volume knob marks 75%.

### UI

- **Improved:** New Mample windows open at the window scale you last chose on this computer. Saved projects keep their own scale.

## v0.6.55 — 2026-10-16 — MIDI diagnostic trace in Mample

### Hosts & formats

- **New:** Settings → MIDI / Audio → Diagnostics has a MIDI diagnostic trace. When switched on, it records the MIDI your host sends and what Mample does with each note to a text file you can send with a bug report. It is off every time Mample opens.

## v0.6.54 — 2026-10-16 — Wheels on any MIDI channel

### Hosts & formats

- **Fixed:** The on-screen pitch and mod wheels, and automation of them, work again when Receive Channel is set to anything other than Omni or 1.

## v0.6.53 — 2026-10-15 — LED-font readouts

### UI

- **Improved:** The About box credits the DSEG7 Classic typeface.
- **Improved:** The CUT, RES, DET and BAL readouts use a true 7-segment LED font, with the unlit segments faintly visible.

## v0.6.52 — 2026-10-15 — Waveforms fit at every window scale

### UI

- **Fixed:** After changing Window Scale, the waveform panels and envelope graph no longer spill over each other or under the keyboard.

## v0.6.51 — 2026-10-14 — Envelope and filter switches move to Settings

### UI

- **Improved:** The envelope and filter on/off switches moved from the main window to Settings → Sound, giving the envelope graph more room.
- **Improved:** A switched-off envelope or filter shows as a thin, faded trace in the envelope graph.

## v0.6.50 — 2026-10-14 — Favourites, tags and LED readouts

### Browser

- **New:** Star a sound half in the disk browser and show only your ★ Favourites; stars are yours alone, shared between Mample and DSKlusion, and never exported.
- **New:** The catalog now tags 429 sounds by type (keys, strings, brass & wind, synth, percussion, voice), so you can filter the factory and third-party libraries by tag.

### UI

- **Improved:** The CUT, RES, DET and BAL readouts show on Mirage-style 7-segment LEDs.
- **Improved:** A "Program:" line says which half (Lower or Upper) the readouts and envelope graph show.

## v0.6.48 — 2026-10-14 — Shorter release notes

### Maintenance

- Release notes are shorter and tagged New, Improved or Fixed, so they are quicker to scan.

## v0.6.45 — 2026-10-13 — Validation passes; sample loading fixed

### Hosts & formats

- **Improved:** Passes clap-validator and pluginval (strictest level) in both products.
- **Fixed:** Pitch Bend's displayed value drifted when a host stored it as text.

## v0.6.43 — 2026-10-13 — Damaged disk images flagged

### Sound engine

- **Fixed:** In HLEv2, a disk with out-of-range system settings, such as a master tune above 99, no longer detunes every voice.

### Hosts & formats

- **Improved:** A damaged disk image still loads, and the status line names what is missing or unreadable.

## v0.6.42 — 2026-10-12 — Out-of-range notes; velocity values

### Sound engine

- **Improved:** In HLEv2, notes outside the Mirage's keyboard (36–96) fold by octave onto the key the Mirage plays, with retrigger and sustain per note.
- **Fixed:** Velocity parameters P45/P46/P48/P49 and P55/P56/P58/P59 keep their full value through edits, undo, copy and save.
- **Fixed:** The amp release's velocity shift (P59) works as on the Mirage.

## v0.6.41 — 2026-10-12 — 32 tags per sound half

### Browser

- **Improved:** A sound half can carry up to 32 tags; ADD CATALOG TAGS adds only those that fit.

## v0.6.40 — 2026-10-12 — Sound tags and your labels

### Browser

- **New:** Tag each half of a sound in the disk library's editor: up to 16 tags of 64 characters, with suggestions. **Apply to both halves** copies them across.
- **New:** Tags and program names are kept in your own labels file, `disk_catalog.user.json`, which wins over the catalogue.
- **New:** Search matches tags, and clicking a tag filters the library by it.
- **New:** **EXPORT MY LABELS…** saves your labels to a file you can send us for the shared catalogue: content IDs and labels only, no file names or user names.
- **New:** Where a name differs from the catalogue's, the editor shows "Catalog: <name>"; **USE** restores it.
- **New:** **ADD CATALOG TAGS (n)** adds the catalogue's tags a half lacks; a **+tag** chip adds one.
- **New:** Program names can be edited in the disk library.
- **Improved:** Names and tags you give a disk show in both products.
- **Improved:** Catalogue updates rename and retag only what you haven't changed yourself.
- **Improved:** The shipped catalogue is version 2.4.
- **Improved:** A disk without a content ID can't take tags or program names, and the editor says so.
- **Improved:** When labels can't be saved, the library says so and puts back what wasn't kept.
- **Improved:** The loaded sound shows your own names, so a sound renamed in DSKlusion reads the same in Mample.

## v0.6.37 — 2026-10-11 — Mix mode and Keyboard Balance

### Sound engine

- **Fixed:** In HLEv2 with mix mode on (P28), each key plays the Mirage's wavesample pair, fixing piano and MELPRO sounds.
- **Fixed:** Keyboard Balance (P24) balances the two halves as on the Mirage.
- **Fixed:** Relative Amplitude (P69) sets levels exactly as on the Mirage.
- **Fixed:** A mix-mode sound's second layer plays at the first layer's P69 level, changing about 20 library sounds.

## v0.6.36 — 2026-10-11 — One master tune and bend range

### Sound engine

- **Fixed:** In HLEv2, master tune, bend range, velocity curve, balance and link (P21–P25) and P78–P80 are one setting for the whole instrument, as on the Mirage.
- **Fixed:** In HLEv2, the pitch wheel's range follows P22.
- **Fixed:** In HLEv2, MIDI controllers 2–7 and channel pressure work where a sound assigns them (P78/P79).
- **Fixed:** Pitch bend lands exactly, including at rest.

### Hosts & formats

- **Fixed:** The editor sizes correctly under Ableton Live's plug-in auto-scale.

## v0.6.35 — 2026-10-11 — Key-scaled decay; two-layer mix

### Sound engine

- **Fixed:** In HLEv2, decay scales by key (P47/P57), so higher notes decay faster on about 20% of library sounds.
- **Fixed:** In HLEv2, two-layer programs mix as on the Mirage: by mod wheel at P35 = 0, by velocity above 1.
- **Fixed:** In HLEv2, the second layer stays audible at its quietest level instead of going silent.

### UI

- **Improved:** The envelope picture says which key it is drawn at.

## v0.6.34 — 2026-10-10 — Per-half LFO

### Sound engine

- **Fixed:** In HLEv2, each half vibratos with its own LFO speed and depth (P31/P32).
- **Fixed:** In HLEv2, the LFO no longer moves the filter, so vibrato sounds may change slightly.
- **Fixed:** In HLEv2, the second layer keeps its vibrato and pitch bend through the release.
- **Fixed:** In HLEv2, LFO edits apply from the next note, as on the Mirage.

## v0.6.31 — 2026-10-10 — VOLUME knob on older macOS

### UI

- **Improved:** If the controls can't load, the knob shows "Volume unavailable".
- **Fixed:** The VOLUME knob no longer jumps on first touch.

### Hosts & formats

- **Fixed:** The VOLUME knob works on older macOS versions (Knives-On-Strings/mample#3).

## v0.6.29 — 2026-10-10 — macOS minimum per Mac

### Hosts & formats

- **Improved:** The installers and Mample manual state the macOS minimum: 10.15 on Intel Macs, 11 on Apple Silicon.

## v0.6.25 — 2026-10-09 — Tighter MIDI; clean releases

### Sound engine

- **Fixed:** In HLEv2, re-striking a held or sustained key, or a doubled controller, could leave a note sounding.

### Hosts & formats

- **Improved:** MIDI plays at the exact sample the host sends it (up to 12 ms tighter at a 512-sample buffer), so releases no longer sound early.

## v0.6.24 — 2026-10-09 — Top Key keeps to the keyboard

### Sound engine

- **Fixed:** P72 Top Key ranges 1–61, as on the Mirage, and defaults to 61.

## v0.6.22 — 2026-10-08 — Fine tune uses its full range

### Sound engine

- **Fixed:** P68 Fine Tune uses the Mirage's full 0–255 range, shown in hex. Factory sounds keep their pitch.

## v0.6.20 — 2026-10-08 — Mample manual updated

### Hosts & formats

- **Improved:** The manual covers current requirements (Windows, or macOS 10.15 and later), both installers and uninstalling.

## v0.6.19 — 2026-10-08 — Mac disk-image installer

### Hosts & formats

- **New:** On macOS, each product ships as a signed, notarized disk image with its installer, read-me, licences and uninstaller.
- **Fixed:** The licence agreement no longer opens with an internal draft note.

## v0.6.18 — 2026-10-07 — Contact addresses

### Hosts & formats

- **Improved:** The licence and Mample manual give our legal@, privacy@, support@ and hello@knivesonstrings.com addresses; bug reports still go to GitHub issues.

## v0.6.17 — 2026-10-07 — macOS 10.15 Catalina

### Hosts & formats

- **Improved:** Both products run on macOS 10.15 Catalina on Intel Macs (Apple Silicon needs macOS 11); keep Safari up to date there.

## v0.6.16 — 2026-10-07 — Internal tooling

### Hosts & formats

- **Improved:** The Mample manual gives hello@knivesonstrings.com for general questions.

## v0.6.14 — 2026-10-05 — Mample Windows installer; no ASIO

### UI

- **New:** The About box says "Beta Tester Version".

### Hosts & formats

- **New:** A Windows installer for the VST3, CLAP and standalone app, for all users or just you; uninstalling keeps your settings and sounds.
- **New:** The installer isn't code-signed yet, so Windows SmartScreen may warn before it runs.
- **Improved:** The Windows standalone apps use WASAPI or DirectSound; ASIO is no longer supported. Plug-ins are unaffected.
- **Improved:** The manual lists the standalone app's audio device types on Windows.

## v0.6.13 — 2026-10-04 — Mample network fixes

### UI

- **Improved:** Usage statistics no longer include your operating system's name, and the host version is sent as "unknown". Nothing is sent until you allow it.

### Hosts & formats

- **Fixed:** Closing Mample just after Report an Issue, with no network, could crash the host.

## v0.6.11 — 2026-10-03 — Panel saves reach your files

### Hosts & formats

- **Fixed:** Closing Mample on a busy computer could stall the host for two seconds.

## v0.6.6 — 2026-09-29 — Damaged catalogue kept

### Browser

- **Fixed:** A disk catalogue that can't be read is never saved over, so your names and protection tabs can be recovered.
- **Fixed:** Merging duplicate catalogue entries for a disk keeps it protected if either was.

## v0.6.5 — 2026-09-28 — Renames survive a bad save

### Browser

- **Fixed:** Saving a disk's details writes only the disk's own information to the catalogue.
- **Fixed:** Saving a disk's details in Mample never changes its write protection.

## v0.6.4 — 2026-09-28 — Filters sit where the Mirage puts them

### Sound engine

- **Fixed:** Filters sit where the Mirage puts them, honouring each wavesample's filter limit; most sounds are darker.

## v0.6.1 — 2026-09-24 — Clean oversampling

### Hosts & formats

- **Fixed:** Closing Mample while it was sending usage data to an unreachable server could crash some hosts.

## v0.5.120 — 2026-09-23 — The filter at every sample rate

### Hosts & formats

- **Improved:** The window opens faster after the first time in a session, and closing it leaves no files behind.
- **Fixed:** Reopening a project shows the restored parameter values in the host, notably in CLAP hosts.
- **Fixed:** Plug-in scanners and validators get a fully prepared plug-in.

## v0.5.119 — 2026-09-22 — Window scale for Mample

### UI

- **New:** Settings → Appearance → Window Scale sizes the window from 50 % to 200 %, saved per project instance.

## v0.5.118 — 2026-09-22 — Notices, corrected

### Hosts & formats

- **Fixed:** The third-party notices state ASIO support correctly.

## v0.5.117 — 2026-09-22 — Naming the keyboard button

### UI

- **Fixed:** Screen readers name the show/hide keyboard button "Show keyboard" or "Hide keyboard".

## v0.5.115 — 2026-09-22 — A brighter Mample icon

### UI

- **Improved:** A brighter application icon.

## v0.5.114 — 2026-09-22 — Keyboard access to Settings

### Browser

- **Improved:** Disk rows in the browser can be chosen from the keyboard.

### UI

- **Improved:** Settings option lists work from the keyboard and with screen readers.

## v0.5.113 — 2026-09-22 — ASIO notice

### UI

- **Fixed:** The About box carries the ASIO trademark notice.

## v0.5.111 — 2026-09-22 — Privacy link back in view

### UI

- **Fixed:** The tour's consent step no longer hides the privacy policy link off-screen.

---

## v0.5.110 — 2026-09-22 — Install id disclosed

### UI

- **Fixed:** Mample's privacy wording now says a random install id is sent, matching the privacy policy.

---

## v0.5.109 — 2026-09-22 — Install id created only when needed

### UI

- **Fixed:** The anonymous install id is created only when something is about to be sent.

---

## v0.5.108 — 2026-09-21 — Mample guided tour

### UI

- **New:** A short guided tour the first time you run Mample; Settings → APPEARANCE → Show Tour replays it.
- **New:** If you haven't answered the privacy question, the tour's last step asks it, with a link to the privacy policy.

## v0.5.104 — 2026-09-19 — A light theme for Mample

### Skins

- **New:** A Light theme in Settings → APPEARANCE, shared by the standalone and the plug-in; active displays stay dark.

---

## v0.5.92 — 2026-09-16 — Two windows at once

### Hosts & formats

- **Fixed:** On Windows, a second open window no longer blanks or crops the first.

---

## v0.5.91 — 2026-09-16 — Built on JUCE 9.0.2

### Maintenance

- Built on JUCE 9.0.2.

---

## v0.5.87 — 2026-09-13 — Consistent Settings

### UI

- **Improved:** Settings rows look the same in both products.

---

## v0.5.85 — 2026-09-13 — Standalone settings kept

### Hosts & formats

- **Fixed:** The standalone apps keep the settings you choose; a folder lost this way needs choosing once more.

## v0.5.84 — 2026-09-12 — About box links and credits

### UI

- **Improved:** Credits link to the projects behind them.
- **Fixed:** The About box's Website, GitHub and Manual buttons open real pages; Manual appears only in Mample.
- **Fixed:** The mc6809 CPU core is credited to its author, and the HFE format to the HxC Floppy Emulator project.

---

## v0.5.83 — 2026-09-12 — Typeface credits

### UI

- **Improved:** The About box credits the shipped fonts: Inter, Noto Sans Symbols 2, Noto Sans Math, Courier Prime and IBM Plex Mono.
- **Fixed:** The About box names JUCE 9, not JUCE 8.
- **Fixed:** The About box no longer claims HLE and LLE modes; Mample has one engine, HLEv2.

---

## v0.5.81 — 2026-09-12 — Mample's info panel reports the sound

### UI

- **Improved:** The info panel reports each half's key zones and loops, in plain English.
- **Improved:** The parameter boxes read `P36 CUT`, `P37 RES`, `P33 DET` and `P34 BAL`.
- **Fixed:** The `WS` badge counts the sound's zones; it always read eight.

---

## v0.5.79 — 2026-09-12 — One type scale

### UI

- **Improved:** Text in both products follows one five-step type scale.

---

## v0.5.77 — 2026-09-11 — Mample visual polish

### UI

- **Improved:** Mample uses one typeface, Inter, and live numbers no longer jitter.
- **Improved:** Mample bundles its own symbols, so they match on every system.

---

## v0.5.74 — 2026-09-11 — Mample sees disks in subfolders

### Browser

- **Fixed:** The library shows and loads disks in subfolders, as collapsible groups; same-named disks in different folders are separate rows.

---

## v0.5.73 — 2026-09-11 — Choose your disk folder

### Browser

- **New:** Settings → Sound chooses where your sound disks live; an unreachable folder falls back to the default.
- **Fixed:** A restored session names its sounds again.

---

## v0.5.72 — 2026-09-11 — Upper above lower

### Browser

- **Improved:** Upper sits above lower in the browser's sound list.
- **Improved:** The browser header names the loaded disk.
- **Fixed:** Each waveform panel names its own sound's disk.

---

## v0.5.71 — 2026-09-11 — Waveform panels name their sound

### Browser

- **Improved:** All six halves of a three-slot disk fit the browser at once.

### UI

- **Improved:** Each waveform panel names its disk, half, slot and patch.

---

## v0.5.70 — 2026-09-11 — No pale edge lines

### UI

- **Fixed:** No pale seam where the page meets the window.
- **Fixed:** The pale line along the bottom of the window is gone.

---

## v0.5.69 — 2026-09-08 — Opt-in telemetry, switched off

### UI

- **New:** Opt-in telemetry and an issue reporter, switched off in every build so far. When on, nothing is sent until you agree, and never audio or samples.

---

## v0.5.66 — 2026-09-07 — Disk catalogue and one shared engine

### Browser

- **New:** A bundled catalogue of 400+ disks recognises each disk by its content, even renamed or Gotek-numbered.
- **New:** Disk metadata (wavesamples, key ranges, program names) is editable.
- **Fixed:** Disk loads reach sounds 2 and 3.
- **Fixed:** The browser opens every disk it lists.

### Sound engine

- **New:** Mample plays through DSKlusion's HLEv2 engine.
- **Improved:** Output level matches DSKlusion.

### UI

- **New:** App icons on Windows, macOS and iOS.
- **Improved:** The keyboard is half its old height and the waveform panels about 30% smaller.
- **Improved:** Four octaves at DSKlusion's key proportions, with buttons to reach the rest.
- **Improved:** The AMP and FLT envelope graphs are combined into one.
- **Fixed:** A key you slide off the on-screen keyboard no longer sticks.
- **Fixed:** Settings no longer crash on open.

### Hosts & formats

- **New:** `.edm` images load, and HFE and EDM disks boot in HLEv2.
- **Improved:** A file that isn't a Mirage disk is reported as invalid.

