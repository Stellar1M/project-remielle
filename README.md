# Project Remielle

A real-time AI desktop companion: microphone, speech-to-text, a streaming LLM, text-to-speech and a 3D character, written in Python and JavaScript with automated tests. She is modeled on Remielle Dan from *Zenless Zone Zero*. I'm building her step by step as a learning project, to understand how an AI app is put together. I design her and test every feature myself, and AI coding agents (Claude Code) write much of the code.

<p align="center">
  <img src=".github/readme/remielle-black.png" width="360" alt="Remielle standing in her black outfit with dark wings, full body, rendered by the app">
  <img src=".github/readme/remielle-white.png" width="360" alt="Remielle standing in her white outfit with pale wings, full body, rendered by the app">
</p>
<p align="center"><sub>Her black and white outfits, rendered by the app.</sub></p>

Built with Python, JavaScript, three.js and three-vrm, Electron, WebSockets, Claude Sonnet 5.5 through OpenRouter, and Fish Audio.

The source code is private. It's a personal project I don't want others to run or reuse, and it's built around her persona, her memory of me and a 3D model whose license doesn't allow sharing. This repo has the architecture and [a few code samples](#code-samples), for viewing only (see the [LICENSE](LICENSE)).

Made by Thinh Nguyen, a finance student at Rutgers (class of 2029). [About me](#about-me).

## What she does

We talk hands-free. Speech-to-text, the LLM and text-to-speech run as a stream, so her voice starts while the rest of the reply is still being written. If I talk over her she drops to a whisper and only stops for real words. While I'm talking to her she leans in, nods and makes small sounds.

Between conversations she keeps facts about me and a short summary of each session, updated in the background. She also speaks first: a greeting when she starts, a check-in after a quiet while, and a welcome back when I return to the PC. When I share a window or my screen she can see it, and she says a short line when something big happens in a game I'm playing.

Her body is a VRM model drawn with three.js and three-vrm. There are nine moods (neutral, happy, sad, angry, surprised, think, awkward, question and curious), and each one plays a full-body animation of her body, face, eyes and wings. A reply can change mood partway through. Her mouth follows her voice, and she blinks and keeps eye contact. She lives in her own desktop window, which is frameless, transparent and always on top, with clicks passing through it everywhere except on her.

Her conversation timing isn't guessed. AI agents I direct track her face and head in Zenless Zone Zero footage frame by frame with Python scripts, and her animation is fitted to those numbers: her face lands 0.20 s before her voice, a blink takes 0.233 s, and her head moves settle along a curve fitted to the footage. The footage is never shared, and only the numbers are in the code.

## How it works

```mermaid
flowchart TB
    subgraph backend["Python backend"]
        mic["Microphone"] --> vad["Silero VAD"] --> stt["Fish speech-to-text"] --> brain["LLM via OpenRouter"]
        screen["Shared screen"] --> eyes["Eyes and game watch"] --> brain
        brain <--> memory[("Long-term memory")]
        brain --> tts["Fish Audio voice"]
    end
    body["Page in Electron<br>3D body<br>three.js + three-vrm"]
    brain -->|"text and mood"| body
    tts -->|"audio, for lip sync"| body
    body -.->|"typed text"| brain
```

The Python backend and the 3D page talk over a local WebSocket: JSON messages for text and moods, and binary frames for her voice. Besides what I type, the page sends the mic button and the windows I pick to share. Screen pictures are taken in Python, and the page never sends them. The bridge is in the sample [`websocket_bridge.py`](samples/websocket_bridge.py).

Her replies come from Claude Sonnet 5.5 through OpenRouter. Smaller jobs go to Claude Haiku: updating her memory, reading the mood of what I'm saying while I talk, and spotting game moments. Fish Audio does both her voice and her ears. The desktop window is Electron 44. Her first words come about 2 s after I stop talking (about 4 s on the first turn), and with the persona cached a turn costs about $0.002 to $0.003.

## Code samples

The source is private, so [`samples/`](samples/) has a few files and excerpts from it, for reading only. They aren't the whole app and don't run on their own. [`samples/README.md`](samples/README.md) explains each one. A good place to start is [`streaming.py`](samples/streaming.py), which is a complete file.

- [`streaming.py`](samples/streaming.py): streaming an LLM reply and cutting off the first full sentence, so her voice starts before the reply is finished.
- [`reply_pipeline.py`](samples/reply_pipeline.py): one reply written, voiced and played at the same time on three threads, with a clean stop when I talk over her.
- [`voice_activity.py`](samples/voice_activity.py): deciding from the microphone when I start talking, pause and stop.
- [`websocket_bridge.py`](samples/websocket_bridge.py): the WebSocket protocol between Python and the 3D page, with thread-safe shared state and an origin check.
- [`motion_primitives.js`](samples/motion_primitives.js): 3D animation in JavaScript, with a spring, curves fitted to measured timings, and the blink curve.
- [`tests/`](samples/tests/): a small Node harness that runs the browser animation code headless, and six of the acting tests.

## Tests

The private code has two test suites. The animation suite is 81 Node tests: a small harness loads the browser animation code with a stub 3D model, steps her frame by frame, and checks her timing, her mood animations and her wing poses. The harness and six of the tests are in [`samples/tests/`](samples/tests/).

The character tests replay a set of moments against her real brain with a made-up memory and a made-up game screen. Her rules are checked automatically, and Claude Haiku scores each reply.

## What's not in this repo

- The full source code.
- Her persona and prompts.
- Her memory.
- API keys.
- The 3D model: 杏子酱Kyouko's fan edit of HoYoverse's official model. It isn't included here and is never shared.

## Where it's going

Done so far:

- A streaming LLM brain with her persona, and a voice that follows her mood.
- Hands-free listening, talking over her, and active listening.
- Long-term memory, and speaking first.
- Seeing a shared screen, and reacting to games.
- Her 3D body and desktop window.
- Dialogue acting timed to game footage (October), with later fixes for surprise, fluster, arm moves and blinks.
- Full-body animations for all nine moods (November).

Next:

- Switching outfits while she runs.
- Outfit and wing fixes.
- Talking to her from my Mac and my phone.

## Lessons so far

- Pausing her on every sound felt like buffering, so she whispers instead of stopping.
- Fish's emotion tags made no steady difference over several takes each, while speaking speed and sound tags do. Compare takes in averages, never one against one.
- Fish makes up pronunciations for invented names. Phoneme tags fix it, and plain respellings get spelled out.
- At this size, putting every remembered fact in the prompt works better than retrieval.
- A hidden browser page or Electron window renders no frames, so time-based checks need frames driven by hand.

## About me

I'm Thinh Nguyen, a finance student at Rutgers University (class of 2029) and an accounting analyst intern, and I build my own software in Python and JavaScript. I'm aiming for fintech, financial systems and FP&A roles, where knowing both the accounting and the code helps.

At work I process vendor invoices in Microsoft Dynamics 365. My first project there is a daily duplicate-invoice check in Excel Power Query that flags invoices at risk of being paid twice. I wrote the rules, Claude (AI) wrote the queries and the dashboard, and I set it up and run it every day.

Remielle isn't a finance tool, but it taught me how APIs, real-time data and automated testing fit together.

I'm open to summer 2027 internships and part-time roles in fintech, financial systems, FP&A and financial analysis.

[GitHub](https://github.com/Stellar1M) · [LinkedIn](https://www.linkedin.com/in/thinh-nguyen-4a13082b3/)

## Credits

A fan project, not affiliated with HoYoverse. Zenless Zone Zero and Remielle Dan belong to HoYoverse. The 3D model is 杏子酱Kyouko's fan edit of HoYoverse's official model. It isn't included here and is never shared.
