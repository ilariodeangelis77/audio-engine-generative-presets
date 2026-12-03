# Audio Engine Generative Presets

Patches that play themselves: rhythms, tunes and slow weather made from the Audio Engine's generative nodes. Load one and it starts.

## Subscribe

In Audio Engine, open the preset browser, choose **Manage repos…** and add this link:

```
https://raw.githubusercontent.com/ilariodeangelis77/audio-engine-generative-presets/main/index.json
```

The app fetches `index.json`, lists the presets, and installs the ones you pick into `Documents\Audio Engine\Repos\audio-engine-generative-presets\`. It sits beside the first demo repository, [audio-engine-demo-presets](https://github.com/ilariodeangelis77/audio-engine-demo-presets); subscribe to both to see two repositories in the browser.

## What is in it

Every patch plays as soon as it loads: a Clock node runs it, at the host's tempo in a DAW and at the patch's own BPM elsewhere. Nothing here needs a keyboard, a sample or a MIDI file. The patches need an Audio Engine build with the generative nodes (December 2026 or later).

| Preset | Kind | Category | Generative nodes | Snapshots | Morph | Folder |
| --- | --- | --- | --- | --- | --- | --- |
| Euclid Kit | patch | Drum & Percussion | Chance, Clock, Euclid, Gate Length | Straight, Broken, Sparse, Rolling | XY | Patches/Clockwork Rhythms |
| Polymeter Bells | patch | Bell & Mallet | Clock, Counter, Gate Length | None |  | Patches/Clockwork Rhythms |
| Logic Groove | patch | Drum & Percussion | Clock, Euclid, Gate Length, Logic | None |  | Patches/Clockwork Rhythms |
| Turing Pluck | patch | Pluck | Chance, Clock, Gate Length, Key, Note Out, Quantize, Sample & Hold, Shift Register | Locked, Wandering, Sparse, Busy | Field | Patches/Melody Machines |
| Canon in Lydian | patch | Arp & Sequence | Chance, Clock, Gate Length, Key, Note to Hz, Quantize, Sample & Hold, Shift Register | None |  | Patches/Melody Machines |
| Ladder Steps | patch | Arp & Sequence | Clock, Counter, Math, Note to Hz, Quantize, Steps | Ladder, Pendulum | A/B | Patches/Melody Machines |
| Two Hands | patch | Arp & Sequence | Chance, Clock, Euclid, Gate Length, Key, Note to Hz, Quantize, Sample & Hold, Steps | E minor, E Phrygian | A/B | Patches/Melody Machines |
| Glass Rain | patch | Bell & Mallet | Chance, Clock, Gate Length, Math, Note Out, Quantize, Sample & Hold | Drizzle, Shower | A/B | Patches/Slow Systems |
| Tide Organ | patch | Drone & Atmosphere | Clock, Counter, Key, Latch, Math, Note to Hz, Quantize, Sample & Hold, Slew, Switch | None |  | Patches/Slow Systems |
| Weather Vane | patch | FX & Texture | Chance, Clock, Compare, Gate Length, Logic, Sample & Hold, Slew | Calm, Gusts, Rain, Storm | Field | Patches/Slow Systems |
| Saw Cathedral | patch | Drone & Atmosphere | Chance, Clock, Compare, Counter, Euclid, Gate Length, Key, Latch, Logic, Math, Note Out, Quantize, Sample & Hold, Shift Register, Slew, Steps, Switch | Dawn, Glacier, Aurora, Undertow, Nebula | Field | Patches/Showcase |
| Coin-Thinned Clock | snippet | Arp & Sequence | Chance, Clock, Gate Length | None |  | Snippets |
| Key and Quantizer | snippet | Utility | Key, Note to Hz, Quantize | None |  | Snippets |
| Wandering Control | snippet | Utility | Clock, Sample & Hold, Slew | None |  | Snippets |
| Shuffled Sixteenths | module | Utility | Clock | None |  | Module Presets |
| Tresillo | module | Utility | Euclid | None |  | Module Presets |
| D Dorian, Two Octaves | module | Utility | Quantize | None |  | Module Presets |
| Three in Four | module | Utility | Chance | None |  | Module Presets |
| Glacial Glide | module | Utility | Slew | None |  | Module Presets |

## Patches

- **Euclid Kit** (Clockwork Rhythms): A drum kit from four Euclid rings on one clock: four kicks, a backbeat, a ring of hats a coin thins, and a tresillo blip through an echo. The XY pad moves between Straight, Broken, Sparse and Rolling.
- **Polymeter Bells** (Clockwork Rhythms): Four bells on one clock, each struck every third, fourth, fifth or seventh eighth note by a Counter: they line up again only every 420 steps.
- **Logic Groove** (Clockwork Rhythms): Two Euclid rings combined by Logic nodes: where exactly one of them hits, a closed hat; where both hit, a clap. A four-on-the-floor kick under them, and a wash at every bar.
- **Turing Pluck** (Melody Machines): Eight remembered notes go round a Shift Register in D minor pentatonic; a coin sometimes writes a new one and another lets notes through. Note Out plays them on a poly pluck, so tails overlap. Its snapshots are wells in the Lodestone field: Locked, Wandering, Sparse and Busy.
- **Canon in Lydian** (Melody Machines): One Shift Register, two voices: the lead plays stage 1, the bass plays stage 4, so it answers the lead three steps later, an octave down. A coin sometimes writes a new note; a Key node keeps both in F Lydian.
- **Ladder Steps** (Melody Machines): An eight-step figure in A minor that climbs a scale step each bar for four bars, then starts over: a Counter counts the bars and Math adds them to the Steps line before the quantizer. Snapshot B plays it as a pendulum with wider rungs.
- **Two Hands** (Melody Machines): A bass line and a melody that share one Key node by its cable: the bass steps through five notes on a Euclid rhythm, the melody samples noise when a coin says so. Change the Key and both follow; snapshot B moves them from E minor to E Phrygian.
- **Glass Rain** (Slow Systems): Sparse glass notes in A Hirajoshi: a coin lets a few triplet sixteenths through, each samples a note and a velocity, and Note Out plays them on eight voices so the long tails ring together. Drizzle or Shower.
- **Tide Organ** (Slow Systems): A D Dorian drone from a Key node: root, octave and fifth, with a top voice a Switch glides between the sixth and the seventh every two bars (a Latch flipped by a Counter of bars). A slewed random value breathes in the filter and the level.
- **Weather Vane** (Slow Systems): Wind from filtered noise, gusting with a slewed random value; when the gust passes a Compare threshold, rain starts (a coin on triplet sixteenths), and the strongest gusts bring thunder. Its snapshots are wells in the Lodestone field: Calm, Gusts, Rain and Storm.
- **Saw Cathedral** (Showcase): The showcase: a whole piece that plays itself. A bank of four written phrases, chosen at random every two bars by coins and a tree of Switches, moves along a D-G-F-A progression over a pedal drone; a gliding four-voice saw pad follows the chords, fast random arpeggios run on eight Note Out voices, bells sing back notes a Shift Register remembers, and a Latch rests the lead every other eight bars. Five Lodestone wells (Dawn, Glacier, Aurora, Undertow, Nebula) slowly change the mode, the arpeggio's speed and the whole sound.

Three patches, Turing Pluck, Weather Vane and Saw Cathedral, are saved in the Lodestone field: open the Field panel from the Snapshots bar and the stone already moves among their snapshots. Turing Pluck, Glass Rain and Saw Cathedral's arpeggio play through Note Out, so their notes get voices and their tails overlap.

## The showcase: Saw Cathedral

One patch of over a hundred modules that uses nearly every generative node at once. Open it and follow the cables:

- **Form.** An eighth-note Clock drives a Counter of sixteen steps: two bars, one phrase. At each phrase's end a Chance node decides whether a new phrase comes; if it does, two Sample & Holds and two Compares make two random bits.
- **The phrase bank.** Four Steps nodes hold four written phrases (Rise, Call, Fall, Answer), all read at the Counter's step through their Index input. Two trees of three Switches each pick one phrase's notes and gates by the two bits.
- **Harmony.** A Steps node walks a progression (D, G, F, A) every two bars; a Math node moves the phrase along it, and another makes the chord's root from the Key node's Root. Four Math and Quantize pairs build the chord's root, third, fifth and seventh in whatever mode the Key holds, glided by Slews into four saws (the Oscillator's Note input).
- **The pedal.** The Key's Root, two octaves down, holds two detuned saws, a fifth and a sine sub.
- **The arpeggio.** A fast Clock thinned by a Chance moves a Steps node in Random order over chord tones; Math adds the chord's root, Quantize snaps it, and Note Out plays it on eight voices.
- **The lead.** Quantized and glided, two saws and a square; a Latch flipped every eight bars by a Counter, through Logic, rests it every other eight bars unless the well says it always plays.
- **Memory bells.** A Shift Register writes the lead's notes as they play; a Chance strikes a bell that sings the note five eighths back, a Quantize holding it while it rings.
- **Heartbeat and weather.** A Euclid tresillo of soft thumps; a value held every bar and slewed over four seconds breathes in the drone, the pad, the wind and the hall.
- **The Lodestone field.** Five wells, Dawn (D Dorian, sparse), Glacier (D minor, the progression in random order), Aurora (D Lydian, thirty-second notes, a heartbeat), Undertow (D Phrygian, a pendulum arpeggio, a resonant drone) and Nebula (sparse arpeggio, many bells, a long octave shimmer). The stone drifts among them, so the mode, the arpeggio's speed and density, the filters and the space change slowly on their own. Drag the stone to choose a place.

## Packs and art

Each folder of `Patches/` is a pack of its own in the browser, with its own art; the snippets and module presets belong to the repository itself. Every picture is original, drawn by the project's script from shapes and noise: a square tile (512 x 512) and a 3:1 banner (1536 x 512).

| Pack | Folder | Accent | Focus | Tile | Banner |
| --- | --- | --- | --- | --- | --- |
| Audio Engine Generative Presets | (the repository) | `#b5cf5a` | 0.75, 0.50 | 51 KiB | 108 KiB |
| Clockwork Rhythms | Patches/Clockwork Rhythms | `#ed6335` | 0.72, 0.50 | 40 KiB | 100 KiB |
| Melody Machines | Patches/Melody Machines | `#4fc4d1` | 0.72, 0.50 | 32 KiB | 72 KiB |
| Slow Systems | Patches/Slow Systems | `#6fc082` | 0.72, 0.50 | 33 KiB | 86 KiB |
| Showcase | Patches/Showcase | `#d9645a` | 0.72, 0.50 | 56 KiB | 151 KiB |

## Licence

All presets and pictures are by Ilario De Angelis and licensed under the Creative Commons Attribution 4.0 International licence (CC-BY-4.0): you may use, share and adapt them, including commercially, with credit. Sounds you make or record with the presets are yours, with no credit needed. See LICENSE.md.

## How it is made

The presets are generated by a script in the Audio Engine project and published with the app's own "Make repository from folder" code, which writes `index.json` with each preset's size, SHA-256 and version. Before publishing, every patch is rendered offline and must make sound, stay finite and not clip. Changing a preset and publishing again bumps its version; ids stay the same.
