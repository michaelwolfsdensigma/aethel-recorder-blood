<div align="center">

# ❖ Æthel Voice Recorder · Blood ❖

**A voice recorder that lives in the terminal, and a coach that draws your voice as you speak.**

*An experiment by Michael Wolfsden, built with Claude, 30–31 December 2026*

<img src="pictures/voice-coach.png" alt="The voice coach: a brass line on a dark screen traces the pitch of a voice, with arrows marking whether each phrase rose or fell" width="820">

<sub>The voice coach at work. The voice in this picture is synthetic.</sub>

</div>

---

## The question

Blood is a very young programming language. It is strict: a program must state up front whether it may touch files, start other programs or use the network, and the compiler refuses code that does anything it hasn't declared.

That sounds good on paper. We wanted to know something plainer:

> **Can you build something real with it? Something you'd actually enjoy using?**

I already had a voice recorder I use every day, written in Python. So we kept that one exactly as it was, and built a second one in Blood beside it, to play with and compare.

## What we set out to do

1. **Make it handsome.** Brass and verdigris on near-black, with a big struck-metal clock.
2. **Make it trustworthy.** A recorder that loses a take is worse than no recorder.
3. **Then ask more of it.** Give Blood heavy sums to do while it records, and see if it stumbles.

## What we built

<img src="pictures/blood-edition.png" alt="The recorder: a large brass clock, a level meter running from green to gold, and a scrolling sound wave" width="820">

<sub>The recorder view, with made-up sound.</sub>

**A recorder.** Microphone, computer sound, or both together. It saves FLAC, WAV, OGG or MP3. Pausing switches the microphone off completely. If the program crashes mid-take, the next start rescues what was recorded.

**A voice coach.** Press **V** and speak. Your pitch becomes a moving line. When a phrase ends, an arrow tells you whether your voice rose, fell or stayed level. Your pace and pauses are counted as you go. It's handy for narration, and for anyone learning how English rises and falls.

## What happened

**It worked.** The first look became a working recorder, then a live voice coach, over two days.

| We asked | We found |
|---|---|
| Does it lose sound? | No. With the screen frozen for 4 seconds in a 35-second take, not one sample went missing |
| Does it survive a crash? | Yes. We killed it mid-take; the recording was rescued at the next start |
| Is it light? | Under 1% of one processor core and about 4 MB of memory, while recording and coaching |
| Is the pitch right? | Within a semitone 99% of the time, against an established method (pYIN) on real and synthetic speech |
| Does it count syllables well? | 96% of the true count on average, over ten fresh synthetic clips |
| Can it tell a rise from a fall? | Mostly. It matched the older method about 3 times in 4, and flatly contradicted it 4 times in 67. **A hint, not a verdict** |

Then came the test that isn't in the table: I sat down and played with it, and I liked it. I plan to use it for narration.

### What Blood was good at

Its strictness earned its keep. One warning from its checker led us to a real danger: the recorder treated *any* trouble reading a file as "this take is empty", and empty takes are thrown away. A real recording could have been deleted because of a passing disk fault. We fixed that before it ever happened.

### Where it fell short

- **It can't hear by itself.** Blood has no way to reach a microphone, so a standard Linux tool does the capturing.
- **It can't make FLAC, OGG or MP3.** The `ffmpeg` program does that. WAV files are pure Blood.
- **It misses the first blink.** About a fiftieth of a second is lost as each take starts, while the capture tool wakes up.
- **It's young.** I wouldn't move anything I depend on over to it yet.

### What we haven't proved

The coach has been measured on one real voice and one synthetic one. We don't know yet how well it does with children, with other accents or in a noisy room. No take longer than 35 seconds has had a formal test.

## The verdict

**A successful experiment.** A brand-new language carried a real, pleasant, useful program, including live sums on sound, without dropping a beat. It needed help at the edges, and it told us the truth about where those edges are.

---

## Try it

You need Linux with PipeWire, Blood 0.0.28, and `parec`, `pw-play`, `pactl`, `setpriv`, `xdg-open` and `ffmpeg`. Then, in a real terminal window of at least 64 by 23 characters:

```sh
./aethel-recorder-blood            # builds itself the first time
./aethel-recorder-blood --still    # just a picture, with made-up sound
blood test app                     # the 28 tests
```

| Key | Does |
|---|---|
| **Space** | Record, pause, carry on |
| **S** | Save |
| **X, X** | Throw the take away (twice, because X sits beside S) |
| **V** | Voice coach, and back again, even while recording |
| **D** | Next microphone |
| **A** / **B** | Computer sound / computer and microphone together |
| **F** / **M** | File type / mono or stereo |
| **↑ ↓ Enter** | Choose a take from this session, and play or stop it |
| **O** / **Q** | Open the folder / quit (an open take is saved first) |

Recordings go to `~/Recordings-Blood`.

<details>
<summary><b>For the technically curious</b></summary>

<br>

| File | Job |
|---|---|
| `app/recorder.blood` | State and keys. Touches no sound or file |
| `app/engine.blood` | Recording, saving, rescue and playing |
| `app/coach.blood` | The voice coach's ear |
| `app/sound.blood` | Levels, mixing, the WAV header |
| `app/screen.blood`, `app/palette.blood` | Drawing |
| `app/main.blood` | The main loop |
| `lib/batatui/` | Batatui v0.1.1 with its `main` removed, so it works as a library |

**Why sound isn't lost.** PipeWire's `parec` writes straight to a file in `~/Recordings-Blood/.unfinished`, and Blood reads that file back for the meters. A slow or crashed screen can't touch it. If the recorder dies, the kernel stops the capture too, so the microphone can't stay on.

**How the coach listens.** Pitch uses the YIN method on 8 kHz sound, 100 times a second, for voices from 60 to 500 Hz. Syllables are counted from dips in loudness between 300 and 900 Hz, after de Jong and Wempe. A phrase "rises" or "falls" if it moves 1.5 semitones over its last half second. The dotted line is the speaker's own usual pitch.

**Permissions.** The program declares the terminal, clock, environment, files and processes. It doesn't declare the network.

**For testing.** `AETHEL_BLOOD_DIR` sets the save folder, and `AETHEL_BLOOD_SOURCE` a sound source to use in place of the microphones. `build/recorder-blood --measure FILE` prints the coach's figures for raw mono 16-bit 48 kHz sound.

</details>

## Licence

[MIT](LICENSE): use it, change it and share it, as long as you keep the copyright notice.

## Thanks

The screen is drawn with [Batatui](https://github.com/orhun/batatui) by orhun, used under the MIT licence (see `lib/batatui/LICENSE`).
