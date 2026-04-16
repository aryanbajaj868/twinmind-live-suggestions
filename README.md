# TwinMind — Live Suggestions

A real-time AI meeting copilot that listens to your mic, transcribes speech, and continuously surfaces 3 contextually relevant suggestions — questions to ask, talking points, live answers, fact-checks, and clarifications.

## Live Demo

> Paste your Groq API key in Settings on first load. No backend needed.

---

## Stack

| Layer | Choice | Reason |
|---|---|---|
| Frontend | Vanilla HTML/CSS/JS (single file) | Zero build tooling, instant deploy anywhere, no dependencies |
| Transcription | Groq Whisper Large V3 | Fastest open-source STT available |
| LLM | Groq `openai/gpt-oss-120b` | Assignment-specified shared model for suggestions and chat; configurable in Settings |
| Audio capture | Web Audio API + MediaRecorder | Native browser, no libraries |
| Deployment | Any static host (Vercel, Netlify, Replit, GitHub Pages) |

---

## Setup

1. Clone / download the repo.
2. Open `index.html` in a browser **or** deploy to any static host.
3. On first load, the Settings modal opens. Paste your Groq API key (`gsk_…`).
4. Click the mic button. Talk. Suggestions appear every ~30 seconds.

### Deploying to Vercel (one command)
```bash
npx vercel --prod
```

### Deploying to Netlify
Drag-and-drop `index.html` to [app.netlify.com/drop](https://app.netlify.com/drop).

---

## Prompt Strategy

This is the core of the assignment. Here's the reasoning behind every decision.

### Live Suggestion Prompt

**Context window**: 800 words of recent transcript (configurable). This covers roughly 5–6 minutes of normal speech — enough context to understand the current topic without noise from earlier in the meeting.

**Two-tier context**: When the transcript is longer than the window, the prompt also receives a 200-word snippet from earlier as "earlier context (summary only)". This prevents the model from losing track of who's involved or what the overall meeting is about, while still prioritizing recency.

**Type selection logic** (enforced in the prompt):
- If a question was asked but not answered → one suggestion **must** be `ANSWER` type
- If a specific claim was made → consider `FACT_CHECK`
- Never give 3 suggestions of the same type

This forces variety and context-sensitivity. The most common failure mode in copilots is generating 3 generic "you could ask about X" suggestions when someone just asked a direct question that needs answering.

**Preview quality rule**: The prompt explicitly states that the preview must deliver real value on its own — a person reading just the card should learn something. This is the hardest constraint to prompt for but the most impactful for UX.

**Temperature: 0.7** — enough creativity to avoid repetitive suggestions across batches, but grounded enough to be specific.

### Detailed Answer Prompt (on click)

Uses the **full transcript** as context (up to 3000 words, configurable). The system prompt instructs the model to vary structure by suggestion type:
- `ANSWER` → direct answer with evidence
- `FACT_CHECK` → what's accurate, what's off, and why it matters
- `QUESTION` → why this question matters and what a good answer looks like
- `TALKING_POINT` → build the argument with evidence and counterarguments
- `CLARIFICATION` → thorough explanation with examples

**Temperature: 0.6** — slightly lower than suggestions for more reliable, structured output.

### Chat Prompt

Continuous session chat with full transcript context. The model is instructed to reference specific things from the transcript where relevant, and to be transparent when answering from general knowledge vs. what was said. This is critical for trust — users need to know whether the answer came from the conversation or from the model's training.

### What I tried and rejected

- **Sending the full transcript every time for suggestions**: Too slow on long sessions; the last 800 words captures what matters.
- **Asking the model to classify the meeting type first**: Extra latency for marginal gain. The suggestion prompt handles context-switching implicitly.
- **Streaming suggestions**: Groq is fast enough that the full JSON arrives in ~1–2s. Streaming JSON is messy to parse incrementally. Not worth it.

---

## Architecture

```
index.html
├── State (plain JS object)
├── Audio pipeline
│   ├── MediaRecorder → 30s data chunks
│   └── Each chunk → Groq Whisper → appendTranscript()
├── Suggestion pipeline
│   ├── Auto-refresh every 30s
│   ├── Manual refresh button
│   └── Recent transcript → Groq LLM → JSON parse → renderSuggestions()
├── Chat pipeline
│   ├── Suggestion click or user input
│   ├── Full transcript + chat history → Groq LLM (streaming)
│   └── Token-by-token render
└── Export
    └── JSON dump: transcript + suggestion batches + chat history
```

---

## Tradeoffs

**Single file vs. framework**: A React app with a proper component tree would be cleaner for a production product. For this assignment, single-file HTML eliminates any deployment friction and keeps the evaluator focused on the prompt engineering and logic — not the build toolchain.

**Client-side only**: No backend means the Groq API key is in browser memory. For production, API calls should go through a server. For this assignment, the spec explicitly allows user-pasted keys.

**30s chunk timing**: Uses `MediaRecorder.start(30000)` so the browser emits a chunk roughly every 30 seconds without stopping the mic between chunks. Manual reload calls `requestData()` first, so it tries to transcribe the current in-progress audio before generating fresh suggestions.

**No streaming for suggestions**: Suggestions are structured JSON — streaming partial JSON is complex and error-prone. The app asks Groq for JSON object output and parses the complete response. Chat streams token-by-token since it's prose.

---

## Settings (all editable in UI)

| Setting | Default | Notes |
|---|---|---|
| Groq API Key | — | Required; stored in memory only |
| LLM Model | `openai/gpt-oss-120b` | Any Groq chat model |
| Suggestion context window | 800 words | Recent transcript fed to suggestion prompt |
| Chat context window | 3000 words | Full transcript fed to chat/detail prompts |
| Live suggestion prompt | See source | Full system prompt for suggestion generation |
| Detailed answer prompt | See source | Prompt for on-click expanded answers |
| Chat prompt | See source | Prompt for free-form chat |
