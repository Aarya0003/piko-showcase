# Piko — a local-first AI agent for your Windows PC

> **Showcase repository.** Piko (formerly Banto, and before that Mochi) is a private project, so its source code is not public. This repo documents what it does, how it's built and how it's tested. Happy to walk through the code live in an interview: [linkedin.com/in/aarya-j](https://www.linkedin.com/in/aarya-j).

You type or say a request, like "open VS Code", "find my machine-learning PDFs and summarise them" or "remind me before my next meeting", and Piko does it on the PC, in one step or as a multi-step task. Language models run **on the PC through Ollama**; cloud models are optional and use your own keys. **Every change it makes to the PC goes through one safety kernel** that rates the risk, asks first when it matters, records what happened and can undo it.

![Piko dashboard](docs/screenshots/dashboard.png)

<sub>Screenshots are from a test run with simulated system readings and the language model switched off (hence the banner). No personal data.</sub>

## What's in it

| Part | What it is | Built with |
|---|---|---|
| PC agent | Voice and text input; an agent engine that plans, acts, checks and replans; **149 skills** (built-ins plus 12 tool packs); encrypted memory; scheduler and monitors; connectors; the safety kernel; a local server and dashboard | Python 3.10, FastAPI, Ollama |
| Hub | Pairs a phone with the PC and relays **end-to-end encrypted** messages it can't read | Python, FastAPI |
| Android app | Chat and voice notes, approval cards, tasks, reminders, files both ways | Kotlin, Jetpack Compose |
| MCP | Uses third-party MCP tools (namespaced, approval-gated, scanned for tool poisoning, descriptions pinned) and exposes its own skills as an MCP server | Model Context Protocol |

| Health | Memory | Devices |
|---|---|---|
| ![Health](docs/screenshots/health.png) | ![Memory](docs/screenshots/memory.png) | ![Devices](docs/screenshots/devices.png) |

## Architecture

```mermaid
flowchart LR
  U[You: voice or text] --> A[Agent engine<br/>plan · act · check · replan]
  Ph[Android app] <-->|end-to-end encrypted| H[Hub<br/>relay, can't read messages] <--> A
  A <--> L[Local LLM<br/>Ollama]
  A --> K{Safety kernel<br/>risk tier · approval · audit · undo}
  K --> S[149 skills<br/>files, apps, documents, web, calendar, mail, GitHub]
  K --> M[MCP tools]
  A <--> Mem[(Encrypted memory<br/>search by meaning)]
```

## Engineering stories worth discussing

1. **3/33 → 31/33 on a local model by finding a silent bug.** Model-routed requests were failing almost every time (3 of 33 right). The cause wasn't the model: Ollama's OpenAI-compatible endpoint always used a 4,096-token context and silently cut longer prompts, so the model never saw most of the tool list. Switching to Ollama's native API, which can set the context window, fixed it; the latest live run gets 31 of 33 right with a median of 0.95 s, on a laptop GPU.
2. **One safety kernel for every action.** Skills don't touch the PC directly. Each change is given a risk tier; risky ones show an approval card (on the PC or phone). Deletes go to quarantine first, and actions record what's needed to undo them. "Switch to light mode" runs in 42–85 ms and undoes in 26–55 ms.
3. **A phone link the server can't read.** Phone and PC encrypt end to end, so the hub can run anywhere without being trusted.
4. **Long tasks survive interruptions.** If the network or app drops mid-task, the task pauses as *interrupted* and resumes without repeating finished steps.

## Testing

| Check | Result |
|---|---|
| Python test suite (30 Nov 2026) | **2,851 passed**, 1 failed, 7 skipped |
| Android JVM tests | 311 recorded |
| Evals: intents / skills / safety | 64/64 · 33/33 · 11/11 |
| Real-app control (held-out apps) | 18/22 |
| 10 end-to-end acceptance tests (27 Nov 2026) | All 10 run for real on the development PC; 3 fully proven, 7 proven with stated limits (e.g. synthetic speech instead of a microphone, an Android emulator instead of a phone) |

## Status (honest)

- **Works:** the PC agent, dashboard, safety kernel, memory, the 149 skills and the encrypted phone link, as tested above.
- **Limits:** it can't defend against malware already running as your Windows user, and there's no operating-system sandbox. Multi-step control of other apps is slower (≈7 s) and less reliable (~80%) than native skills. It hasn't been tested on a real phone or by outside users.
- **Next:** a narrow, very reliable skill catalogue and user interviews.

## How it was built

Designed and built by **Aarya J** (final-year B.Tech CSE, AI & ML, RV University) with AI coding agents (Claude Code). I set the goals and safety rules, reviewed the code and ran the tests and evals; I'm happy to explain any part of the design.

---
© 2026 Aarya J. All rights reserved. See [NOTICE](NOTICE).
