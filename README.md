# Generative → Agentic AI Roadmap

A single-page learning roadmap that takes you from beginner coder to shipping a working
appointment-booking agent, and from there to a Forward Deployed Engineer job — with every
learning resource gathered in one place and your progress tracked as you go.

Most roadmaps hand you a list of topics and leave you to find the material. This one pairs
each step with the specific video, doc, or exercise that teaches it, tells you honestly how
long the step takes, and remembers what you've already finished.

## What it does

**Puts the resources where the topic is.** The roadmap is built around the CampusX
*Generative AI using LangChain* playlist as its spine, with the gaps that playlist doesn't
cover filled in from other sources. Every step links to the material that teaches it, so
there's no separate hunt for "what do I actually watch for this."

**A course outline.** The eight phases are listed on the left. Pick one to see its steps as a list,
grouped by topic, with a tick button on each row. A step opens a side panel with its lesson and
what to learn it from; a phase opens its full panel — what you'll be able to do, why it
matters on an FDE job, resources, practice drills, quiz, and the project and check. Every box and
panel has its own link (`#/step/p3-loop`, `#/phase/3/quiz`), so you can bookmark where you are.

**Three paths, one course.** Choose *New to coding*, *Developer (1–3 years)* or *Experienced engineer
(5+ years)*. The time estimate, the lesson layout and the Job kit adapt. Every phase has a skip-check:
score 7 of 8 to mark its lessons as already known. Experienced engineers also get advanced lessons on
multi-agent design, memory, prompt caching and batching, enterprise deployment and leading an engagement.

**Made for complete beginners.** A *Start here* page sets up your laptop step by step (Mac or Windows,
with a check after each install), explains how to use the site, gives a weekly study routine, a
92-word glossary and answers to common worries. Every lesson starts with an explanation in plain
words, key terms, and exactly what to do, then walks through the example line by line and ends
with a hands-on *Try it* exercise (starter, hint and solution, all runnable in the browser).

**Gets you hired.** A *Job kit* page covers what a Forward Deployed Engineer does all week, the
portfolio to build, CV, LinkedIn and outreach templates, 36 interview questions with model answers,
take-home advice, a 30-day job-search plan and where to look for roles. Separate sections cover students
still in school (the realistic ladder to FDE) and experienced engineers switching in (reframing your
experience, levels, senior interview questions, negotiation, moving internally).

**Teaches every step.** Each of the 104 steps has a short lesson in the side panel: the idea in
plain English, a worked example or code you can copy, the most common mistake, and a self-check
question: you write your answer first, then compare it with the model answer and rate yourself.

**Runs Python in the browser.** Python examples are editable with a Run button, and the Python lab page
is a free-form editor. It uses [Pyodide](https://pyodide.org), so there's nothing to install. Examples that
need the Claude API or pip-only packages say so and are meant to be copied to your own computer. The videos and docs are there to go deeper, not to replace it.

**Tells you what to do next.** A card at the top shows the next unfinished step, the
resource that teaches it, and a one-click "Mark as done".

**Tracks your progress.** Each step is a checkbox, and so is each resource you've watched or
read. Every phase ends with a "Don't move on until" check you tick only when you can honestly
pass it, and a notes box for your project link and lessons learned. Everything saves in the
browser, and a progress code moves it to another device.

**Makes you practise, then checks you.** Every phase has three small hands-on drills, each
with a hint and a solution sketch you open only after trying, and a five-question quiz with
instant feedback and an explanation for every answer. Options are shuffled on each try, and
your best score is saved with the rest of your progress.

**Aims at a real job.** An FDE readiness page scores the seven abilities FDE job posts ask
for from the steps you've finished, points you to the next step for each, and is honest about the usual path (an AI or
solutions engineering job first, then FDE). The FDE skills are built into the phases: messy
data, SQL beyond the basics, OAuth and webhooks, one real cloud, enough TypeScript, discovery
and scoping with a real business, a measured pilot, post-mortems and handover docs.

**Turns weeks into dates.** Enter a start date and your hours per week, and every phase gets a
target date. The next-step card says whether you're ahead, on pace or behind.

**Is honest about the timeline.** Week estimates assume around 6.5 hours a week and total
roughly 70 weeks (about 455 hours). They're deliberately realistic rather than motivating — moving faster is
fine, but the estimates won't flatter you.

**Says what the playlist doesn't cover.** A dedicated section spells out what you won't get
from the playlist alone: Python itself, calling a model without a framework, writing the
agent loop by hand, designing tools, FastAPI, databases, testing, deployment, idempotency,
race conditions, timezones, the channel users reach the bot through, personal data, tracing,
evals, prompt-injection defence, and cost caps. Roughly two-thirds of what the booking agent actually needs sits
outside the playlist.

**Tags every resource by language and type.** Each entry is marked Hindi, English, Docs or
Article (plus one Korean guide), so you can see at a glance what you're about to open.

## The eight phases

| Phase | Focus |
|-------|-------|
| 0 | **Python Foundations** — language basics, then working like a developer |
| 1 | **Generative AI core + LangChain** — the model itself |
| 2 | **RAG** — the information bot |
| 3 | **Crossing into agentic** — including writing the agent loop by hand |
| 4 | **Backend engineering** — serving it, remembering things, shipping it, customer-grade integrations |
| 5 | **The appointment booking agent** — built for a real business: discovery, scope, pilot |
| 6 | **Production hardening** — tracing, evals, defence, post-mortems, handover |
| 7 | **Getting hired as a Forward Deployed Engineer** — case studies, interview practice, applying |

It works like a small learning platform: a **dashboard** (next step, pace, course map), one page
per **phase** (what you'll be able to do, why it matters on an FDE job, then tabs for Steps,
Resources, Practice, Quiz, and Project & check), an **FDE readiness** page that scores the seven
abilities FDE job posts ask for from the steps you've finished, and **Schedule & save**. Pages
have their own links (`#/phase/3`, `#/career`), so you can bookmark where you are. The design is
deliberately plain: one blue accent, green only for what's done.

Two things the roadmap insists on: don't skip Phase 0, and don't skip the hand-written agent
loop in Phase 3.

## Structure

`index.html` is the entire site — a single self-contained file with no build step and no
dependencies.

Every step has a permanent ID (for example `p3-loop`), and progress is saved by ID, so steps
can be added or reordered without scrambling anyone's ticks. Never rename or reuse an ID.
Progress saved by the first version of the page, which stored ticks by position, is carried
over automatically.

To view it, open `index.html` in any browser.
