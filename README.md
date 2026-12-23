# LANears

LANears talks with people through the AVB network in your home or office.
It runs on one Linux computer with an NVIDIA GPU and uses the AVB and Milan
endpoints already on the network as its rooms. Say "Avery" near any
endpoint that has a mic and a speaker, ask something, and LANears answers
through that speaker. It holds a conversation in every room at once, up to
four. Speech recognition, the conversation model and the voice all run on
the computer's GPU, and nothing you say leaves your network unless you turn
on live answers.

This repository holds LANears' releases and this guide. LANears' source
code is not public.

## How it works

Each endpoint with an audio input (a mic) and an audio output (a speaker)
becomes a room. LANears takes the room's mic stream and sends its voice to
the room's speaker over AVB, with both sides on the network's gPTP clock.
For each room it runs:

- Nemotron Speech Streaming 0.6B, which turns speech into text as you talk
- Silero VAD and Smart Turn v3.2, which tell when you've finished speaking
- a wake word model for its name, which LANears trains itself, and the
  "Okay Nabu" wake word (ESPHome's microWakeWord model)
- Qwen4-35B-A3B, the language model that writes the answers, in
  llama.cpp's llama-server. On a computer with less than a 16 GB GPU or
  32 GB of memory, the smaller Qwen3-4B writes them instead.
- Kyutai TTS 1.6B, the voice that speaks them
- a small model, all-MiniLM-L6-v2 fine-tuned for LANears, which tells a
  question from a request so the short acknowledgement before a slow
  answer fits it
- echo cancelling, for endpoints that don't cancel their own echo

### The whole system

Every room is an endpoint with a mic and a speaker, and its audio crosses
the AVB switch as AVTP streams. On the LANears computer, gptpd keeps the
network's gPTP clock and avb-endpointd sends and receives the streams,
handing each room's audio to lanearsd through a pair of shared rings.
lanearsd keeps a conversation going in every room at once: speech to text
and the voice each run all the rooms in one batch on the GPU, and the
talker keeps a slot for each room's conversation.

```mermaid
flowchart TB
    subgraph rooms["Rooms: up to four endpoints"]
        r1["Kitchen<br/>mic and speaker"]
        r2["Office<br/>mic and speaker"]
        r3["Bedroom<br/>mic and speaker"]
    end
    sw["AVB switch<br/>stream reservations and gPTP"]
    subgraph pc["The LANears computer: Linux and an NVIDIA GPU"]
        gptpd["gptpd<br/>keeps the gPTP clock"]
        ep["avb-endpointd<br/>binds each room's streams,<br/>sends and receives AVTP audio"]
        cmd["lanears command<br/>setup, status, rooms"]
        subgraph daemon["lanearsd"]
            rc["A conversation loop per room<br/>wake words, end of turn,<br/>acknowledgements, barge-in"]
            stt["Nemotron speech to text<br/>all rooms in one batch"]
            talker["Qwen talker<br/>a slot per room"]
            tts["Kyutai TTS voice<br/>all rooms in one batch"]
        end
        notes[("Notes<br/>memory.txt")]
    end
    cloud["Claude, through the claude command<br/>live answers, off at first"]

    r1 <-- "48 kHz AVTP streams:<br/>mic in, voice out" --> sw
    r2 <--> sw
    r3 <--> sw
    sw -. "gPTP" .- gptpd
    sw <--> ep
    gptpd -. "time" .- ep
    ep -- "mic audio,<br/>a ring per room" --> rc
    rc <--> stt
    rc -- "the turn's words" --> talker
    talker -- "the answer" --> tts
    tts -- "voice,<br/>a ring per room" --> ep
    talker <--> notes
    talker <-. "lookups" .-> cloud
    cmd -. "control socket" .-> rc
```

### From the mic to the answer

A room's mic audio has LANears' own voice taken out, by the endpoint or by
LANears, and is then heard three ways at once: Nemotron writes the words,
Silero VAD marks speech, and the wake word models listen for the name.
Once a turn is over, two things start together. The ack-kind model picks
a short acknowledgement that waits for its moment, and the turn's words go
to Qwen, or to a lookup when live answers are on and the question needs
live facts.

```mermaid
flowchart TB
    mic["Endpoint mic: an ESP32 board or any<br/>AVB or Milan endpoint"]
    net["AVTP stream through the AVB switch<br/>48 kHz, gPTP time stamps"]
    ring["avb-endpointd: the room's input ring"]
    down["The mic channel, 48 kHz to 16 kHz"]
    own{"Does the endpoint cancel<br/>its own echo?"}
    aec3["WebRTC AEC3 takes out LANears' voice,<br/>matched to what was sent by gPTP time"]
    clean["The room's clean 16 kHz mic"]
    mic --> net --> ring --> down --> own
    own -- yes --> clean
    own -- no --> aec3 --> clean

    nemo["Nemotron Speech Streaming 0.6B on the GPU,<br/>all rooms in one batch: words as they're said"]
    vad["Silero VAD<br/>when speech starts and stops"]
    ww["Wake words: 'Okay Nabu' (microWakeWord)<br/>and the name's own model, which LANears<br/>trains on renders of the name"]
    tw["The name said first in the words<br/>'Avery, what time is it?'"]
    clean --> nemo
    clean --> vad
    clean --> ww
    nemo --> tw

    follow["The 20 s after an answer"]
    listen["Listening to the turn"]
    ww -- "heard" --> listen
    tw -- "heard" --> listen
    follow -- "no name needed" --> listen
    vad -- "speech starts and stops" --> listen

    smart["When they pause: Smart Turn v3.2 checks at<br/>0.1, 0.22 and 0.82 s of quiet; 1.2 s ends the<br/>turn anyway, 2 s if the words hang"]
    quiet{"Is the turn over?"}
    spec["After 64 ms of quiet, Qwen starts early<br/>on the words so far, taken back if they go on"]
    listen --> smart --> quiet
    listen -.-> spec
    quiet -- "not yet" --> listen
    words["The turn's words, once Nemotron has heard<br/>the end (up to 0.5 s more)"]
    quiet -- "over" --> words
    stage2["After a wake word, the words must hold it,<br/>or Qwen judges whether they were meant for it"]
    s2{"Was it for LANears?"}
    words --> stage2 --> s2
    gone["No turn: back to waiting for the name"]
    turn["The turn"]
    s2 -- no --> gone
    s2 -- "yes, or a follow-up" --> turn

    kind["Ack-kind model: all-MiniLM-L6-v2 fine-tuned,<br/>a question, a request or anything else"]
    pick["An acknowledgement of that kind: a sound like<br/>'Mm-hm.' 8 times in 10, else a few words,<br/>rendered at start in the room's voice"]
    wait["Waiting for 1 s after the person stopped"]
    began{"Has the answer's<br/>audio started?"}
    again{"Did they start<br/>speaking again?"}
    due{"Is it 1 s yet?"}
    skip["Not said"]
    played["Played, then 0.2 s of quiet,<br/>with the answer queued behind it"]
    turn --> kind --> pick --> wait --> began
    began -- yes --> skip
    began -- no --> again
    again -- yes --> skip
    again -- no --> due
    due -- "not yet" --> wait
    due -- yes --> played

    set{"A request with<br/>a set answer?"}
    line["A set line, no model needed: a goodbye,<br/>'what did you say?', a new voice or name,<br/>'what do you remember?'"]
    live{"Live answers on,<br/>and live facts needed?"}
    qwen["Qwen4-35B-A3B in llama-server, or Qwen3-4B on a<br/>smaller computer: the prompt, the clock, matching<br/>notes and the room's conversation so far"]
    wrote{"What did Qwen write?"}
    answer["The answer, on to the voice"]
    notes[("Notes: memory.txt")]
    lookup["The room's lookup thread: a warm, headless<br/>Claude session allowed only web search, for<br/>the weather, news, scores and such"]
    looking["A 'looking' line at once,<br/>'still looking' after 5 s"]
    notfound["After 20 s with nothing:<br/>it says it couldn't find out"]
    turn --> set
    set -- yes --> line
    set -- no --> live
    live -- yes --> lookup
    live -- no --> qwen
    spec -.-> qwen
    qwen --> wrote
    wrote -- "an answer" --> answer
    wrote -- "REMEMBER or FORGET" --> notes
    notes -. "matching notes" .-> qwen
    wrote -- "LOOK UP" --> lookup
    lookup --> looking
    lookup -- "what it found" --> qwen
    lookup --> notfound
```

### From the answer to the speaker

Qwen's answer goes to the voice a sentence at a time, so the first
sentence plays while the rest is still being written. A fact Claude found
comes back through Qwen, which answers with it. Every room's voice is
rendered in one batch, queued behind the acknowledgement, and written to
avb-endpointd's output ring, with a copy kept for the room's echo
canceller.

```mermaid
flowchart TB
    found["What Claude found"]
    redo["Qwen answers with it: the answer is held<br/>whole, and the fact is said if it's left out"]
    qwen["Qwen's answer, as it's written"]
    pieces["Cut into pieces at sentence ends"]
    checks["Checks: two sentences at most, a line copied from<br/>the prompt's examples cut, an offer of more help cut,<br/>an answer about the person dropped if it makes<br/>something up"]
    found --> redo --> pieces
    qwen --> pieces --> checks

    lines["Set lines: farewells, 'looking', 'still looking',<br/>a note kept, a new voice or name"]
    early{"Was it started before<br/>the turn was over?"}
    held["Held"]
    dropped["Thrown away"]
    say["To the voice, piece by piece"]
    checks --> early
    early -- no --> say
    early -- yes --> held
    held -- "the turn is confirmed" --> say
    held -- "they went on talking" --> dropped
    lines --> say

    kyutai["Kyutai TTS 1.6B on the GPU, all rooms in one<br/>batch, in the room's voice, at 24 kHz"]
    train["While every room is quiet: the name in<br/>112 voices, for wake word training"]
    trim["The quiet before the first word trimmed"]
    up["24 kHz to 48 kHz, as frames<br/>for the endpoint's channels"]
    queue["The room's queue"]
    ack["The acknowledgement clip, at its time"]
    cues["The wake and close cues"]
    say --> kyutai --> trim --> up --> queue
    kyutai -.-> train
    ack --> queue
    cues --> queue

    level["Full level, or 15 dB down while<br/>someone talks over it"]
    barge["Talked over for 0.5 s: the queue is cleared,<br/>Qwen stops, and what they said is the next turn"]
    outring["avb-endpointd's output ring"]
    ref["A copy for the echo canceller, by gPTP time,<br/>where LANears cancels the room's echo"]
    avtp["AVTP stream through the AVB switch,<br/>played at its gPTP presentation time"]
    spk["Endpoint speaker"]
    mic["Endpoint mic"]
    queue --> level
    level -.-> barge
    level --> outring --> avtp --> spk
    level --> ref
    spk -. "the mic hears it" .-> mic
    ref -. "taken back out of the mic" .-> mic

    after["The answer has played out"]
    follow["20 s to reply without the name"]
    idle["Waiting for the name again"]
    next["The next turn"]
    spk --> after --> follow
    follow -- "nothing said" --> idle
    follow -- "a reply" --> next
```

## Requirements

The computer:

- Linux on x86_64 with glibc 2.39 or later and systemd: Ubuntu 24.04,
  Debian 13, Fedora 40, Arch Linux, or newer
- An NVIDIA GPU from the RTX 30 series (Ampere, compute capability 8.0)
  or newer, with NVIDIA's driver 580 or newer. RTX 20-series cards aren't
  supported. With a 16 GB card and 32 GB of memory, LANears answers with
  Qwen4-35B-A3B: with four rooms it takes up to 13.3 GB of GPU memory,
  and the computer's memory caches the rest of the model, about 28 GB,
  as it's used. With less, it answers with Qwen3-4B and takes up to
  11.8 GB of GPU memory, and 12 GB is the least.
- About 44 GB of disk in your home folder for the models and NVIDIA's
  libraries, which LANears downloads the first time it starts (11 GB
  where Qwen3-4B answers)
- An internet connection for that first start
- A desktop session: LANears runs in it, as avb-endpointd does. On a
  computer nobody sits at, set the desktop to log in automatically.

The network:

- A wired port on the computer with hardware time stamps, connected to the
  AVB network. LANears has run on Intel's I225 and I226.
- An AVB switch. A switch without AVB works through AVB Lite; see
  [avb-endpointd's guide](https://github.com/scrambletools/Linux-AVB-Endpoint).
- At least one AVB or Milan endpoint with a 48 kHz audio input and output:
  a mic to hear you and a speaker to answer.

## Install

LANears needs two other packages, which put the computer on the AVB
network: gptpd keeps the network's time, and avb-endpointd runs the
computer's own AVB entities. Each LANears release carries the versions it
was tested with, and both also have releases of their own:
[gptpd](https://github.com/scrambletools/gptp/releases) and
[avb-endpointd](https://github.com/scrambletools/Linux-AVB-Endpoint/releases).

Download the files for your system from the latest release, then:

| System | Command |
|---|---|
| Debian, Ubuntu | `sudo apt install ./gptpd_*_amd64.deb ./avb-endpointd_*_amd64.deb ./lanears_*_amd64.deb` |
| Fedora | `sudo dnf install ./gptpd-*.x86_64.rpm ./avb-endpointd-*.x86_64.rpm ./lanears-*.x86_64.rpm` |
| Arch Linux | `makepkg -si` with gptpd's PKGBUILD, then avb-endpointd's, then LANears' (`lanears-bin`) |

`SHA256SUMS` in each release lists every file's checksum.

## The first start

The package starts LANears with every desktop login. To start it now, and
watch each step, run:

```bash
lanears setup
```

`lanears setup`:

1. checks the GPU and its driver, and picks the language model:
   Qwen4-35B-A3B, or Qwen3-4B on a smaller computer;
2. starts avb-endpointd on the AVB port, which starts gptpd there. The
   port is the one avb-endpointd already runs on, or else the only wired
   port with a link. With several, name one: `LANears setup --interface
   enp5s0`;
3. writes your settings file, `~/.config/lanears/lanearsd.toml`, with
   that port;
4. downloads the models and NVIDIA's libraries, about 44 GB (11 GB with
   Qwen3-4B), into
   `~/.local/share/lanears`, checking every file and resuming a download
   that breaks off;
5. loads every model on the GPU once, to check them;
6. starts LANears, which finds every endpoint on the network with a mic
   and a speaker and makes each one a room.

If you just log in instead, LANears starts avb-endpointd and downloads
what it needs by itself, without writing settings or checking the models,
and `lanears status` shows how far it's got.

## Talking to LANears

- Start with its name, "Avery", then your question: "Avery, what time is
  it?" The name has to come first, after a pause; "Hey Avery" works too.
  "Okay Nabu" always wakes it as well. If you say the name on its own, a
  short rising sound tells you LANears is listening.
- To give it another name, say "your name is Sam now". From then on "Sam"
  wakes it, and "what's your name" tells you the name it has.
- LANears learns to hear a new name in a few minutes. While nobody is
  talking, its voice says the name and other speech in 112 voices, and a
  small wake word model learns from them. Until that model is ready, the
  name wakes LANears through the speech-to-text words, a moment later.
- It keeps learning from the rooms. When you said the name and LANears
  answered without being stopped, it keeps the sound features of the name.
  When the model wakes it and no name was said, it keeps that moment too,
  with up to an hour of other sound, as examples of what isn't the name.
  These are numbers the wake word model reads, not audio. They
  stay in `~/.local/share/lanears/wake`, a folder for each name, so going
  back to an old name needs no new training. `room_speech = false` under
  `[wake_training]` turns this off.
- Answers are kept to two sentences.
- After an answer you have 20 seconds to reply without the wake word.
- Talk over LANears to stop it.
- Say goodbye to end the conversation.
- Ask it to remember something, and it keeps a note that outlives
  restarts. Ask what it remembers, and it reads its notes back. The notes
  are in `~/.local/share/lanears/memory.txt`, where you can read and edit
  them.
- Each room has its own conversation, and people can talk in several
  rooms at once.

## Live answers

Live answers are off at first. With them on, LANears looks things up on
the web when a question needs live facts, such as the weather, games,
schedules or the news. They go through Claude, so they need the `claude`
command (Claude Code) installed and signed in to your own Claude account,
under its terms. Lookups count toward your Claude plan's usage, not an API
bill: LANears leaves `ANTHROPIC_API_KEY` and `ANTHROPIC_AUTH_TOKEN` out of
the `claude` it starts, unless you set `api_key = true` under `[lookup]`.
`lanears setup` turns them on when it finds `claude` signed in to a Claude
account. To turn them on later, add this to
`~/.config/lanears/lanearsd.toml` and restart LANears:

```toml
[lookup]
enabled = true
```

## What leaves your network

- At the first start, LANears downloads its models from Hugging Face and
  GitHub, and NVIDIA's libraries from NVIDIA.
- In use, the audio, what it hears and says, and its notes stay on the
  computer. LANears' log, in your user journal, includes what it heard and
  said.
- With live answers on, each lookup sends the question to Anthropic, with
  the town or area of your home if your notes give it.

## Settings

Settings go in `~/.config/lanears/lanearsd.toml`. Every setting is
optional: `/usr/share/doc/lanears/lanearsd.example.toml` lists them with
their defaults and what each does. After a change, restart LANears:

```bash
systemctl --user restart lanears
```

You can choose the AVB port and LANears' voice, name rooms, fix a room to
an endpoint, leave an endpoint out, set a room's echo cancelling, and change
the time to reply without the wake word and how long answers are. The voice
is one line naming one of ten, such as `voice = "jordan"`: alex, avery
(the default), charlie, jamie, jordan, morgan, parker, riley, robin or
taylor. You can also ask LANears: "use Jordan's voice" changes it from the
next sentence and writes that line for you, and "what voices do you have"
lists them. Its name is the line `name = "Avery"`, one word, which a
spoken new name writes too.

## Echo cancelling

LANears' voice comes out of the same endpoint whose mic is listening, so
the mic hears it. An endpoint that cancels echo itself keeps doing so, and
LANears uses its cleaned mic. For any other endpoint, LANears cancels the
echo itself with WebRTC's AEC3, which compares the mic with what LANears
sent to the speaker, lined up by the network's clock, so you can still talk
over it.

LANears only knows what it sent. If an endpoint also plays other audio,
such as music from another source, that audio reaches the mic uncancelled,
and LANears may take it for speech.

## Commands

| Command | What it does |
|---|---|
| `lanears status` | The GPU, the AVB port and its gPTP, the downloads, and the rooms |
| `lanears rooms` | Each room: its endpoint, its streams and what it's doing |
| `lanears connect ROOM --talker ID:N --listener ID:N` | Binds a room to an endpoint's streams by hand |
| `lanears disconnect ROOM` | Unbinds a room |
| `lanears check` | Loads every model on the GPU once and takes a step with each |
| `lanears fetch --verify` | Checks every downloaded model file against its SHA-256 again, and downloads any that changed |
| `lanears licences` | Every model and library LANears downloads, with its licence and source |

## Status and problems

```bash
lanears status
journalctl --user -u lanears
```

| What you see | What to do |
|---|---|
| No NVIDIA GPU, or the driver is too old | Install NVIDIA's driver, 580 or newer, and restart the computer |
| The GPU's compute capability is too low | LANears needs an RTX 30-series card or newer |
| Not enough GPU memory | Close other programs using the GPU. `nvidia-smi` shows them |
| No wired interface has a link, or several have | Connect the AVB port, or name it: `lanears setup --interface NAME` |
| gPTP isn't in sync | Check that the switch is an AVB switch, or see avb-endpointd's guide for AVB Lite |
| An endpoint isn't a room | Check that it's on the same network, has both a mic input and a speaker output, and isn't already in use by another controller |
| The download stopped | It carries on at the next start. `lanears fetch` carries it on now |
| LANears stopped and doesn't start again | It found a problem it can't fix itself: `lanears status` names it. Then `systemctl --user restart lanears` |
| LANears answers itself | The endpoint is playing other audio, or its own echo cancelling is off. Set the room's echo cancelling in the settings |

## Updating and removing

To update, install the new release the same way.

To remove LANears:

| System | Command |
|---|---|
| Debian, Ubuntu | `sudo apt remove lanears` |
| Fedora | `sudo dnf remove lanears` |
| Arch Linux | `sudo pacman -R lanears-bin` |

Removing LANears leaves its models, notes and settings in
`~/.local/share/lanears` and `~/.config/lanears`. Delete those folders to
free the space. gptpd and avb-endpointd are separate packages, and other
programs may use them.

## Licence

LANears is free for any noncommercial purpose under the
[PolyForm Noncommercial License 1.0.0](LICENSE): personal research, study
and hobby use, and use by charities, schools, universities, public research
organizations and government. Using it in or for a business needs a
commercial licence from Scramble Tools. To ask for one, use the
[contact page](https://scramble.tools/contact/).

The models LANears downloads keep their own licences:

| Model | Licence |
|---|---|
| Nemotron Speech Streaming EN 0.6B (NVIDIA) | NVIDIA Open Model License |
| Qwen4-35B-A3B and Qwen3-4B (Alibaba Cloud's Qwen team) | Apache-2.0 |
| Kyutai TTS 1.6B and its voices (Kyutai; Alba MacKenna; the VCTK corpus) | CC-BY-4.0, and CC0 for Jordan |
| Silero VAD | MIT |
| Smart Turn v3.2 (Daily) | BSD-2-Clause |
| okay_nabu (ESPHome's microWakeWord) | Apache-2.0 |
| openWakeWord 0.5.1's feature models (David Scripka; Google's speech embedding) | Apache-2.0 |
| all-MiniLM-L6-v2 fine-tuned by Scramble Tools, for the acknowledgement | PolyForm Noncommercial 1.0.0; its base model, config and tokenizer Apache-2.0 |

NVIDIA's libraries, which LANears also downloads, come under NVIDIA's
licences for them: the [CUDA Toolkit EULA](https://docs.nvidia.com/cuda/eula/)
and the [cuDNN licence](https://docs.nvidia.com/deeplearning/cudnn/latest/reference/eula.html).
`MODELS.md` gives the credits the models' licences ask for. LANears
includes llama.cpp's llama-server (MIT) and other third-party software,
listed in `THIRD-PARTY-LICENSES.txt` with its licences. Once LANears is
installed, all of these are in `/usr/share/licenses/lanears`.

Required Notice: Copyright (c) 2026 Scramble Tools (https://github.com/scrambletools)
