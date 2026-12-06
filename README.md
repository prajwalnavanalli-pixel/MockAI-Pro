# MockAI Pro

MockAI Pro is a browser-based AI mock interview simulator powered by the Anthropic API (`claude-sonnet-4-6`).  
It features role-tailored questions, interviewer personas, countdown timers, voice/code input, and webcam/fullscreen proctoring.  
After each answer, it provides instant scoring, model answers, follow-up questions, and a personalized study plan.

## Features

- **Tailored Interview Setup:** Configure target role, job description, resume highlights, interview type (*Technical*, *Behavioral*, *System Design*, *Mixed*), difficulty (*Entry* to *Staff+*), question count, and per-question time limits.
- **Interviewer Personas:** Choose between **Alex** (friendly & thorough), **Priya** (technical & precise), and **Marcus** (challenging & senior).
- **Proctored Session Mode:** Verifies camera, microphone, and fullscreen before starting, and tracks tab switches, fullscreen exits, paste attempts, and blocked shortcuts (`0/3` strike limit).
- **Answer & Coding Tools:** Built-in Web Speech API voice dictation, confidence rating selector, private notes panel, and multi-language code pad (JavaScript, Python, Java, TypeScript, C++, SQL).
- **AI Evaluation & Results:** Scores answers out of 10 across 5 dimensions (*Communication*, *Technical depth*, *Structure*, *Examples*, *Relevance*), offers follow-up probes, expert model answers, rethink/retry, session history (`localStorage`), and a 1-week study plan.

## Running Locally

Because browsers block camera and microphone access on `file://` URLs, serve the file over HTTP (e.g., localhost):

```bash
python -m http.server 8000
```

Then open [http://localhost:8000/mockai-pro.html](http://localhost:8000/mockai-pro.html) in Chrome, Edge, or Firefox, sign in (or click **Continue as demo**), and enter your Anthropic API key (`sk-ant-...`).
