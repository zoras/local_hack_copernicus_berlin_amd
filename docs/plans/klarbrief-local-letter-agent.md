# Klarbrief: German letters, explained on the laptop

Superseded for this event. The live project is [cup-robot.md](cup-robot.md): drive the robot to a paper cup.

Stage name: **Amtsbrief**. Build name: **Klarbrief**.

Photograph or drop in any German official letter (Jobcenter, Finanzamt, landlord, health insurance, Ausländerbehörde). A fully local agent reads it, explains it in your language, extracts deadlines and required actions, and drafts the German reply. Nothing leaves the laptop.

Build it on the teammate's Ryzen AI 9 HX 370: the Radeon 890M reads the page, the XDNA 2 NPU writes the explanation and the reply. Today is the day, so the scope is what four people can finish in about five hours.

Study tutors will fill the room because the brief names them. A letter decoder is specific to Berlin, to Copernicus’s international learners, and to the reason local AI exists: you do not upload a Finanzamt or Ausländerbehörde letter.

## Why it can win

- **Local is the point.** These documents contain IDs, income, health and immigration data that people should not upload to a cloud service. Judges see the privacy argument immediately.
- **The audience knows the problem.** It is relatable in Berlin.
- **It is multimodal and agentic**, which is what the challenge asks for. Lemonade serves text, speech and images through one local API. GAIA is AMD’s open-source framework for agents that run on AMD hardware.
- **The silicon is visible.** This laptop is a Ryzen AI 9 HX 370, which is the class GAIA’s hybrid NPU+iGPU mode is built for.

## The demo (90 seconds)

1. Turn Wi-Fi off. Say: “This letter is not going to a cloud.”
2. Start with one human story: a newcomer in Berlin holding a Steuerbescheid they cannot safely paste into a chatbot.
3. Drop a photo of that synthetic letter.
4. The screen shows a result, not a chat transcript:
   - What the letter actually wants, in English, plus an urgency rating.
   - The sender, the deadline as a date and “in N days,” with the German legal word glossed (Widerspruch, Frist, Bescheid).
   - A checklist of documents to bring or send.
   - A formal German reply, with a toggle that shows the translation.
   - An `.ics` the user can save. If the letter is a tax assessment, also offer a Widerspruch template.
5. A trust strip names the live split on this machine: the photo was read by a vision model on the Radeon 890M, the reply was written by `gemma4-it-e4b-FLM` on the XDNA 2 NPU, host `127.0.0.1`.

Label the output as a reading aid, not legal advice. Every sample letter is fictional and dated so the deadline is still in the future on 11 Dec 2026 (payment due mid-January, objection window end of December).

Have a stage fallback that you do not pretend is live: a screen recording of a successful run, plus three extra sample letters. If a judge offers their own letter, accept it. If the model stumbles, show the raw JSON and say what failed.

## The demo laptop

Present on the teammate’s machine, not a Mac.

- CPU: Ryzen AI 9 HX 370, Strix Point, 12 cores / 24 threads, up to 5.1 GHz
- GPU: Radeon 890M (the 880M name in the readout is the same iGPU family)
- NPU: XDNA 2, up to 50 TOPS. FastFlowLM supports this 300-series chip on Linux and Windows
- Memory: 32 GB unified, enough to keep a small vision model and the NPU model loaded together

GAIA’s hybrid NPU+iGPU mode needs a Ryzen AI 9 HX 300 series or newer. This laptop qualifies. Older Ryzen chips use a Vulkan path. Anything else falls back to CPU. Pick small, quick models and measure in the first hour.

The NPU path is text (and Whisper). It does not read photos. So the product uses both pieces of silicon on purpose:

- `read_letter` calls a vision GGUF on the Radeon 890M. Start with **Gemma-4-E2B-it**. If the sample letter OCRs poorly, switch the reader to **Qwen3.5-4B** (~3.6 GB). Stay at this size. A 30B model will still be downloading at 16:00.
- `draft_reply` and the plain-language explanation call **`gemma4-it-e4b-FLM`** on the NPU. That is the model `gaia init --profile npu` downloads, and the one GAIA has evals for.

The trust strip is the AMD slide: “Radeon 890M read the page. The NPU wrote the reply. Nothing left the laptop.”

The hardware string looks like a Linux fastfetch. On Linux, NPU setup is the risky hour: `amdxdna` loaded, NPU firmware 1.1+, the user in the group that owns `/dev/accel/accel0`, and `ulimit -l` unlimited. `gaia init --profile npu` checks these and can raise the memlock limit, which needs a reboot. If the laptop is Windows, that memlock dance does not apply; install Lemonade and run the same init.

Lemonade serves an OpenAI-compatible API. The default base URL in current AMD docs is `http://localhost:13305/api/v1`. Confirm it against the process log on first run. If that path 404s, try `http://localhost:13305/v1`.

```mermaid
flowchart LR
  photo[Photo or PDF] --> ui[Single page UI]
  ui --> agent[GAIA agent]
  agent --> readTool[read_letter]
  agent --> replyTool[draft_reply]
  agent --> ragTool[search_my_docs]
  readTool --> gpu[Radeon 890M vision GGUF]
  replyTool --> npu[XDNA2 NPU gemma4 FLM]
  ragTool --> folder[Local documents folder]
  agent --> icsTool[write_ics local file]
  agent --> badge[trust strip from system_info]
```

## Pipeline

1. **Input.** Photo or PDF of the letter, via the local vision model. PDF text extraction is the fallback if vision is weak.
2. **Understand.** The local LLM returns structured JSON: summary in the user’s language, sender, what they want, deadline as an ISO date, required actions, amounts, glossary terms, and an urgency rating. The UI computes “in N days” from the ISO date.
3. **Agent tools (GAIA):**
   - `write_ics` — a calendar event for the deadline
   - `draft_reply` — a formal German reply, with a translation toggle in the UI
   - `widerspruch` — fill a short objection template when the letter is a Bescheid
   - `search_my_docs` — RAG over a small local folder of the user’s own documents, so the reply can say “my rental contract says X”
   - `hardware_badge` — `LemonadeClient.get_system_info()`
4. **Voice (stretch).** Speak a question (“do I have to pay this?”) through local speech-to-text and hear a spoken answer. Cut this first if the core loop is late.

JSON mode is `response_format: {"type": "json_object"}` on the chat completions endpoint. Parse, and if it fails, retry once.

## Suggested split for 4 people

- **Person 1:** Lemonade setup, model selection, NPU bring-up, OpenAI-compatible API wiring.
- **Person 2:** Document ingestion, vision or OCR, extraction into structured JSON.
- **Person 3:** Agent tools: calendar, letter drafting, Widerspruch template, RAG over the local folder.
- **Person 4:** UI, the demo letters, and the pitch.

## What to build

Keep it to one Python process and one page. No React build, no accounts, no cloud APIs.

- [app/agent.py](app/agent.py) — GAIA agent. Tools: `read_letter(image_path)` (vision model on the 890M, JSON only), `draft_reply(letter_json, language)` (NPU model `gemma4-it-e4b-FLM`), `widerspruch(letter_json)`, `search_my_docs(query)`, `write_ics(title, date)`, `hardware_badge()` via `LemonadeClient.get_system_info()`. Pattern from AMD’s playbook: `from gaia import Agent, tool` and `from gaia.llm.lemonade_client import LemonadeClient`. Each card in the UI names which device produced it.
- [app/server.py](app/server.py) — FastAPI: `POST /explain` accepts an image or PDF, runs the agent, returns the structured card. Serves the page.
- [app/static/index.html](app/static/index.html) — one screen: drop zone, urgency, deadline hero, glossary chips, reply with a translation toggle, Widerspruch action, `.ics` download, trust strip. Big type.
- [fixtures/](fixtures/) — four fictional letters: Steuerbescheid, Ausländerbehörde appointment, Krankenkasse missing document, landlord or Jobcenter. Render a clean image of the Steuerbescheid. That image is the only path you rehearse. A tiny `fixtures/my-docs/` folder (a fake rental contract) is the RAG corpus.
- [README.md](README.md) — install, the exact model pull, and the spoken demo script.

## Timeline

- **12:00–13:00, on the HX 370.** Install Lemonade and GAIA. Run `gaia init --profile npu`. If it asks to raise memlock, do it and reboot once. Pull `gemma4-it-e4b-FLM` and Gemma-4-E2B-it. Prove one NPU completion and one image-to-JSON. Someone else writes the four letters and the page shell during this hour.
- **If the NPU is not serving tokens by 13:00,** run the reply on the 890M too and keep going. Still show `system_info` so the chip is visible. A working letter beats a driver fight.
- **By 14:00.** The core loop works end to end on the Steuerbescheid: photo in, English explanation, deadline, checklist, German reply out.
- **13:00–16:00.** Tools, then polish: `.ics`, translation toggle, Widerspruch template, RAG over the rental-contract folder, trust strip. Warm both models and leave them loaded. Voice only if the rest is already solid.
- **16:00.** Freeze features.
- **16:00–16:40.** Rehearse the Wi-Fi-off demo twice on the fixture. Record one successful run as the crash backup. Fix only what breaks the rehearsed path.
- **16:40–17:00.** Five spoken beats, no slides required. One person talks, one drives the laptop.

## What judges will reward

1. A working demo over a big vision. One flow, made solid.
2. Proof it is local. Wi-Fi off on stage is the best five seconds of the pitch.
3. Proof it is on the AMD hardware. Name the NPU and the Radeon 890M. Show the trust strip.
4. One human story. A real kind of letter, a confused newcomer, then the result.
5. A fallback. The recording and the extra sample letters exist so a crash does not end the talk.

## Backups, if the team prefers a different direction

- **Local study buddy.** Lecture audio goes through speech-to-text, then notes, flashcards and a quiz, with RAG over the student’s own PDFs. Safe, and crowded. A standout twist would be oral-exam practice with voice.
- **Offline accessibility lens.** A camera feed described aloud: street signs, medicine labels, menus. Strong emotional demo. Offline use is a real benefit.
- **Confidential-professions assistant.** A note-taker for lawyers, therapists or doctors, where cloud AI is legally or ethically off the table. Strong privacy story, harder to demo credibly in five minutes.

Stay on Amtsbrief unless vision is unusable. Do not restart as a lecture-quiz app at 14:00. Half the room will already be building one.

## Cut if you are behind at 15:00

Drop voice, RAG, extra languages beyond an English explanation plus a German reply, and the letters you have not already rendered. Keep the photo, the deadline, the urgency line, the reply, the `.ics`, and the trust strip.

## Pivot if vision is unusable by 13:30

Same product, paste or PDF text instead of a photo. The privacy story still holds. Only change `read_letter` to take text.

## Sources

- [GAIA on GitHub (AMD)](https://github.com/amd/GAIA)
- [Lemonade by AMD: A Unified API for Local AI Developers](https://amd.com/en/developer/resources/technical-articles/2026/lemonade-for-local-ai.html)
- [AMD GAIA playbook: Building Your First Agent](https://developer.amd.com/playbooks/gaia-agents)
- [AMD Lemonade getting started playbook](https://developer.amd.com/playbooks/lemonade-getting-started)
