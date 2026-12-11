# H.E.L.E.N.: a local AI agent that improves itself

> **Highly Evolved Learning & Execution Network.** A personal AI agent that runs entirely on one Windows PC: voice,
> memory, tools that act on the computer, and a nightly self-improvement loop that keeps a change only if the tests and
> a tool-choice benchmark say it's better.
>
> *Source code is private. Code walkthrough available on request.*

[![HELEN demo: click to watch](media/thumbnail.png)](media/helen-demo.webm)

https://github.com/user-attachments/assets/2891995b-c554-4d53-8006-d0fed6cc1928

**▶ [Watch the 75-second demo](media/helen-demo.webm)**: everything shown is live: the local model choosing its own
tools, the measuring code, the part maker and the benchmark (the photo being measured is a sample image).

**✋ Hand tracking ([23-second clip](media/helen-hands.webm))**: grab a 3D object by pinching, scale and turn it with two
hands. MediaPipe runs in the browser on the webcam feed (corner), no special hardware.

[![Hand tracking: click to watch](media/hands-thumbnail.png)](media/helen-hands.webm)

**▦ The Board ([48-second clip](media/helen-board.webm))**: say "research the VR headset market" and a research wall fills
with sourced numbers and charts.
Then "maximise the headset chart", "bring up that VR report" or "go to sleep", all by voice.

[![The Board: click to watch](media/board.png)](media/helen-board.webm)

## What it does
| | |
|---|---|
| **Talks and listens** | Local speech-to-text (NVIDIA Parakeet, ONNX on CPU) with a wake word, and a voice that starts speaking while the model is still thinking. |
| **Uses tools** | 36 tools: apps and windows by name, files, web, notes, tasks, routines, weather, email brief, and handing big coding jobs to a background worker. |
| **Remembers** | Long-term memory as one markdown file per fact, recalled by meaning (hybrid embedding + keyword search). |
| **Improves itself** | Every night it reads user feedback, edits its own code, and keeps the change only if all tests pass and its tool-choice score doesn't drop; otherwise it rolls back. |
| **Measures from a photo** | Put an object on printer paper and take a photo; computer vision un-tilts the paper and measures the object to under 1 mm. |
| **Designs printable parts** | Turns measurements into 3D-printable files (boxes, stands, organizers), combines parts, and checks whether things fit before you buy them. |
| **Works hands-free** | Webcam hand tracking: swipe to change slides, hold a palm to pause, pinch to scroll. |
| **Researches on a wall** | "Research X" hands the topic to Claude, which searches the web and returns sourced figures as JSON cards. HELEN validates them, animates them full-screen and lets you steer them by voice. Every board is saved as a note. |
| **Lets you interrupt** | The mic stays on while she talks. Talk over her and she stops; what you said becomes the next request. |
| **Thinks with two minds** | Commands run on the local model; hard questions (decisions, debugging, careful writing) are routed to Claude, which answers as HELEN with her memory of you. |
| **Speaks up first** | Watches job email and updates the application tracker by itself (applied, interview, offer, rejected), builds an interview-prep board when an invite arrives, and warns before deadlines. |
| **Works from the phone** | Paired over home Wi-Fi with a one-time code; still runs on the PC's model, so no cloud and no API costs. |

## Engineering highlights
- **Eval-driven development.** A benchmark of 68 everyday requests scores whether the model picks the right tool *first*,
  at temperature 0 so the score only moves when the code does. Rewriting tool descriptions (not the test) took it from
  **86% to 98%**. The misses found real bugs, e.g. "what am I looking at" opened the webcam instead of the screen.
- **Self-modifying code with guardrails.** An AI editing itself is only safe if something other than the AI decides
  what's kept: a script runs the test suite and the benchmark before and after, and reverts on any regression.
- **Computer vision, verified.** Photo measuring uses a perspective warp (homography) from the paper's corners.
  I traced a +1.4% error to the paper corners sitting inside the true edge (fixed with sub-pixel refinement), then
  a constant +1 mm error to the object's threshold (fixed by cutting halfway between paper and object brightness).
  Tests generate photos with known sizes, so accuracy is checked on every change.
- **Security by design.** The main server only listens on localhost. The phone port needs a device token, stored only
  as a hash. Anything risky (deleting, installing, commands outside its workspace) needs an on-screen Approve.
  Gesture control can only send a fixed list of harmless keys.
- **Barge-in without echo cancellation hardware.** The mic hears HELEN's own voice from the speakers. While she talks,
  the loop learns the ratio of mic loudness to what she is playing, and only stops her for sound well above that
  expected echo. Transcripts that repeat her own last sentences are dropped.
- **A router decided in code, not by the model.** Small models rarely admit a question is beyond them, so a
  tested rule sends hard thinking to Claude and keeps commands local. With it the benchmark reached 68/68.
- **A big model for facts, a small one for control.** The local 9B model invents numbers, so research goes to Claude
  with a rule against unsourced figures, and its JSON is checked field by field before anything is drawn.
- **Local-first.** The language model runs through Ollama on the PC's GPU; chats never leave the machine. The one
  exception is Board research, where only the research topic is sent to Claude.

## Architecture
```mermaid
flowchart LR
  U[Voice / typing / phone] --> S[FastAPI server + websocket]
  S --> A[Agent loop<br/>streams tokens, up to 10 tool steps]
  A <--> L[Local LLM via Ollama]
  A --> T[36 tools]
  T --> PC[Windows: apps, windows, files, keys]
  T --> M[Memory + notes vault]
  T --> W[Background coding worker]
  T --> R[Board research via Claude<br/>validated JSON cards]
  S --> UI[Web UI: chat, 3D views, Holo Desk, Board]
  N[Nightly self-improvement] --> A
  N --> B[Tests + tool benchmark gate<br/>roll back on regression]
```

## Stack
Python · FastAPI · WebSockets · Ollama (Qwen 3.5 9B) · ONNX Runtime · OpenCV · NumPy · JavaScript (no framework) ·
three.js / WebGL · MediaPipe · Win32 API (ctypes) · pytest

## By the numbers
- ~4,700 lines of Python, ~10,700 lines of interface code
- 36 tools, 73 automated tests, 68/68 on the tool-choice benchmark
- Runs fully offline on a consumer PC (Board research is the one online, opt-in feature)

---
© Ethan Dinh. All rights reserved. This repository shows the project; it does not license any code.
