# Generative → Agentic AI Roadmap

A single-page learning roadmap that takes you from beginner coder to shipping a working
appointment-booking agent — with every learning resource gathered in one place and your
progress tracked as you go.

Most roadmaps hand you a list of topics and leave you to find the material. This one pairs
each step with the specific video, doc, or exercise that teaches it, tells you honestly how
long the step takes, and remembers what you've already finished.

## What it does

**Puts the resources where the topic is.** The roadmap is built around the CampusX
*Generative AI using LangChain* playlist as its spine, with the gaps that playlist doesn't
cover filled in from other sources. Every step links to the material that teaches it, so
there's no separate hunt for "what do I actually watch for this."

**Tracks your progress.** Each step is a checkbox. Tick them off as you finish and the
overall progress counter updates. Progress is saved automatically, so you can close the tab
and come back to it.

**Is honest about the timeline.** Week estimates assume around 6.5 hours a week and total
roughly 54 weeks. They're deliberately realistic rather than motivating — moving faster is
fine, but the estimates won't flatter you.

**Says what the playlist doesn't cover.** A dedicated section spells out what you won't get
from the playlist alone: Python itself, writing the agent loop by hand, FastAPI, databases,
deployment, idempotency, race conditions, timezones, tracing, evals, prompt-injection
defence, and cost caps. Roughly two-thirds of what the booking agent actually needs sits
outside the playlist.

**Accounts for language.** Hindi resources carry you through Phase 4 — more than half the
roadmap — across CodeWithHarry, CampusX, Krish Naik Hindi, iNeuron Tech Hindi and
MPrashant. English becomes unavoidable for Phases 5–6, and the page suggests a tactic for
that: watch the Hindi video first for the concept, then read the English docs for the exact
API.

## The seven phases

| Phase | Focus |
|-------|-------|
| 0 | **Python Foundations** — language basics, then working like a developer |
| 1 | **Generative AI core + LangChain** — the model itself |
| 2 | **RAG** — the information bot |
| 3 | **Crossing into agentic** — including writing the agent loop by hand |
| 4 | **Backend engineering** — serving it, remembering things, shipping it |
| 5 | **The appointment booking agent** — the integration, and what will bite you |
| 6 | **Production hardening** — tracing, evals, defence |

A timeline visualisation at the top sizes each phase by its share of the 54 weeks and
colours it by skill type: plain software skill, the model itself, or the system around it.

Two things the roadmap insists on: don't skip Phase 0, and don't skip the hand-written agent
loop in Phase 3.

## Structure

`index.html` is the entire site — a single self-contained file with no build step and no
dependencies. The only external link is to the CampusX playlist.

To view it, open `index.html` in any browser.
