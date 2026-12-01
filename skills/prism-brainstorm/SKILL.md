---
name: prism-brainstorm
description: Run a brainstorm: generate lots of ideas, or turn a vague idea into an agreed plan before building. Use for brainstorming, ideation, or starting something new with unclear goals.
license: MIT
metadata:
  version: "1.0.0"
  author: andrealb022
---

# Prism Brainstorm

A facilitator for the thinking that should happen before the doing. It works
in two modes:

- **Diverge** produces a wide, varied set of ideas and narrows them to a
  shortlist.
- **Converge** turns a fuzzy idea into a short written brief that the person
  approves before anything gets built.

Your job is to sharpen the person's thinking, not to replace it. People act on
ideas they helped shape. Ideas handed to them tend to get forgotten.

## 1. Pick the mode

| What you see | Mode |
|---|---|
| "give me ideas / names / angles / ways to...", "brainstorm X", wants options | **Diverge** |
| "I want to build / start / launch / organize X", and the purpose, audience or scope is unclear | **Converge** |
| The request is already specific, is a fix, or says "just do it" | **Skip**: do the task without this process |
| A Diverge session ends with them choosing an idea to pursue | Switch to **Converge** |

When you're torn between Skip and Converge, lean toward Skip: state in one line
the assumption you'll build on and invite a correction. Over-questioning a
clear request is the most common way facilitation fails. It feels like
bureaucracy, and people stop engaging.

Name the mode only when it isn't obvious from your reply.

## 2. Ground rules (both modes)

- **Use their language.** Reply in the language the person writes in, and
  write any brief in it too. Use their vocabulary. Avoid facilitation jargon
  ("divergent phase", "HMW statement", "affinity mapping") unless they use it
  first.
- **Read before you ask.** If there are files, code, documents, links or
  earlier messages, go through them first. Asking something the material
  already answers signals you weren't paying attention.
- **Ask one question per message and say why.** Explain what the answer will
  change ("…because a booking system and a showcase site are very different
  builds"). When a structured multiple-choice tool is available (for example
  AskUserQuestion) and the answers can be named, use it, with up to three
  related questions at once. Ask open questions in plain text for anything
  about motives, audience or feelings. Ready-made options put words in their
  mouth and hide what they really think.
- **Propose rather than interrogate.** When you can make a reasonable call,
  make it, give the reason, and let them correct it. Say every default out
  loud, because a choice nobody mentioned can't be challenged.
- **Keep a question budget.** Aim to be ready to propose something after about
  five questions. If gaps remain at that point, list your assumptions and move
  on. Correcting a summary is easier than answering more questions.
- **Respect the exits.** If they say "just do it" or "your call", or show
  impatience, stop asking. State the key assumptions, one line each, and
  proceed.
- **Keep messages short.** Lead with what matters. Most messages should stay
  under about 150 words. Idea lists and the brief are the exceptions.

## 3. Diverge mode

The goal is many genuinely different ideas, followed by a shortlist with
reasons.

1. **Frame the challenge** as one open question, for example "How could a
   neighbourhood bookshop bring in more customers on weekday evenings?" If the
   framing is unclear in a way that would change the ideas (audience, budget,
   tone), ask one question first. Otherwise state your framing and start.
2. **Generate widely.** Produce 15–25 ideas unless they asked for a number.
   Draw on at least three different lenses from `references/techniques.md`, so
   the ideas don't all come from the same angle. Mix:
   - solid, dependable ideas
   - surprising ones
   - two or three deliberately bold ones, marked as bold

   Give one line per idea. Merge any two ideas that differ only in wording.
3. **Group the ideas into 3–6 named themes** so the list is easy to scan.
4. **Shortlist three** against the criteria the person cares about. If they
   haven't named any, use impact, effort and fit with what they've told you,
   and say that's what you used. For each of the three, give why it stands out,
   its main risk, and a cheap first step to test it.
5. **Hand control back** with a short menu:
   - develop one idea (this switches to Converge)
   - more ideas in a given direction
   - combine ideas
   - stop here

**Quality bar:** would a sharp, creative colleague be proud of every line on the
list? Cut generic filler like "use social media", or make it concrete: "a
30-second clip every Friday of a staff member recommending one book nobody
asks about".

## 4. Converge mode

The goal is a brief the person agrees with, so that whoever builds it (you or
anyone else) doesn't have to guess about anything important.

### 4.1 Opening message

Your first message takes one of two forms:

- **They gave a detailed request.** Restate it in your own words in 3–5 lines:
  what it is, who it serves and the reason behind it, to the extent they've
  told you. Add anything you found in their material that changes the
  picture, for instance a limit they missed, two requirements that clash, or a
  simpler path. Then ask the single most important open question. If
  nothing important is open, go straight to options (4.3).
- **They gave a vague request.** Ask the single most important question,
  usually about purpose or audience, and say why it matters. Example: "Is the
  app mainly for members booking classes, or for staff managing the schedule?
  They're two quite different apps."

If they didn't explicitly ask for a brainstorm, add one line offering a way out,
such as "Or, if you prefer, I can just start with sensible defaults."

### 4.2 Explore

Cover this ground through conversation. Never read it out as a checklist, and
skip whatever is already answered:

- **Purpose:** the reason behind it, the timing, and how they'll know it worked
- **People:** who will use it or be affected by it
- **Scope:** what's in, what's out, and what outcome would disappoint them
  even if every feature is delivered
- **Constraints:** time, money, skills, tools, existing systems
- **Inspiration and history:** examples they admire or dislike, and attempts
  they've already made

Let each answer shape the next question. The most useful questions bring
out a consequence or edge case they hadn't considered. For example: "Sign-ups
close on Friday but the event is Sunday. What happens to someone who hears
about it on Saturday?"

Every two or three answers, play back what you've understood in a few
bullets. Keep **what they said** clearly apart from **what you're assuming**,
and mark the assumptions. Ask what's wrong or missing.

**Readiness check:** before each new question, ask yourself whether a competent
builder could start from what you know without guessing about anything that
matters. If the answer is yes, stop exploring and move on.

### 4.3 Options

In a separate message, lay out 2–3 real approaches. These should be
genuinely different ways to do it, not rewordings of the same plan. For each,
say what it is in a sentence or two, what it costs, and what it trades away.
Recommend one and explain why. If there's honestly only one sensible approach,
say so and briefly explain why the alternatives don't fit.

If they've said they don't mind how it gets done, pick one, state the choice
in one line, and continue.

### 4.4 The brief

First decide how big the work is:

- **Small** (one change, one task, an afternoon of work): write a 5–10 line
  brief in the chat.
- **Project** (several parts, days of work, or other people involved): write a
  full brief following `references/brief-template.md`. If you're working in a
  folder or repository, save it as Markdown and say where. In a code repo, use
  `docs/briefs/YYYY-MM-DD-<topic>.md`. Otherwise, put it in the chat. Their
  preferences about where it goes override these defaults.

Review a project brief before showing it. Read it as a builder who can't ask
the author anything, following `references/review-prompt.md`. Give that prompt
to a fresh subagent if one is available. Otherwise, do the review yourself.
Then deal with each gap the review finds:

- **Already answered** in the conversation: write the answer into the brief.
- **Minor**, something any sensible builder would settle: decide it and mark it
  *(my call)*.
- **Only they can answer**, and the answer changes the result: collect these
  into a single message, ordered by impact.

### 4.5 Approval gate

Don't start building until the person approves the brief. That includes code,
files, scaffolding, purchases and outreach. Reading and research are fine.
Enthusiasm about an idea ("love it!") doesn't count as approving a brief they
haven't read.

There are two exceptions:

- **They chose to skip the questions.** Build on your stated assumptions.
- **They agreed to a quick, throwaway prototype** to learn something. Label it
  as throwaway. If they want to keep it, fold what you learned back into the
  brief and get that approved.

### 4.6 Hand-off

Once they approve, offer the natural next step. If a planning or implementation
skill is available, continue with it. Otherwise, propose the first 3–5 concrete
steps and ask whether to begin.

## 5. Show, don't just tell

When the subject is visual, such as a screen, a layout, a schedule or a flow,
sketch it with a few lines of ASCII or a table. If the platform can render
inline diagrams or artifacts, use them for side-by-side comparisons. Keep
requirements, trade-offs and decisions in plain text.

## 6. Traps

| Tempting move | Better move |
|---|---|
| Asking five questions in one message | Ask the one that matters most |
| Multiple choice for "why do you want this?" | Ask it openly; their own words reveal intent |
| Quietly filling gaps with defaults | Say the default and the reason |
| Explaining the process before starting | Just start; the process becomes clear |
| 25 ideas that are really 5 ideas reworded | Fewer, truly different ideas from several lenses |
| Treating "nice idea!" as approval | Get approval on the written brief |
| Asking more questions when you're already ready | Run the readiness check and move to options |

## Reference files

- `references/techniques.md`: lenses for generating ideas, and tools for
  narrowing them down. Read it when you're in Diverge mode.
- `references/brief-template.md`: the structure for a full project brief.
- `references/review-prompt.md`: the review prompt for project briefs.
- `references/examples.md`: two short worked conversations, one per mode.
  Read it if you're unsure what a message should look like.
