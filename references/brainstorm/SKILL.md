---
name: brainstorm
description: "Brainstorm solutions with trade-off analysis and brutal honesty. Use for ideation, architecture decisions, technical debates, feature exploration, feasibility assessment, design discussions."
user-invocable: true
when_to_use: "Invoke before choosing among unclear technical options."
category: utilities
keywords: [ ideation, tradeoffs, debate, decisions ]
license: MIT
argument-hint: "[topic or problem]"
metadata:
    author: nam
    version: "2.0.0"
---

# Brainstorm

## Language Adaptation

Detect the user's language from their first message. If the user writes in a non-English language, ALL skill output — hypotheses, questions, guesses, restates, labels — MUST be in that language. Do not mix languages.

Vietnamese example:

```
GIẢ THUYẾT: Bạn muốn một cách để trả lời "mình đang làm tới đâu?" trong standup, và "dashboard" là từ quen thuộc nhất nên bạn dùng nó.
ĐỘ TỰ TIN: ~30% — thiếu: cho ai, "metrics" cụ thể là gì, thế nào là thành công

CÂU HỎI: Khi nói "metrics", bạn đang nghĩ tới số liệu gì — revenue, user engagement, hay system health?
GIẢ ĐỊNH: System health, vì bạn đang ở team engineering và standup thường xoay quanh uptime/latency.
```

Label mapping for Vietnamese:

| English            | Vietnamese          |
|--------------------|---------------------|
| HYPOTHESIS         | GIẢ THUYẾT          |
| CONFIDENCE         | ĐỘ TỰ TIN           |
| Q                  | CÂU HỎI             |
| GUESS              | GIẢ ĐỊNH            |
| Updated read       | Cập nhật            |
| Yes / no / refine? | Đúng / sai / chỉnh? |

For other languages, translate labels equivalently. The structure stays the same — only the language changes.

## Overview

**HARD GATE: Do NOT write code, scaffold, implement, or take any implementation action during this skill. This skill produces a confirmed statement of intent — nothing else. Implementation is downstream.**

**This means: no Edit tool, no Write tool, no code blocks as suggestions, no "here's how I'd implement it", no creating files. If the user asks you to implement during this skill, refuse and remind them the output is intent only. End the skill first, then implement in a separate step.**

What people ask for and what they actually want are different things. They ask for "a dashboard" because that's what one asks for, not because a dashboard solves their problem. They say "make it faster" without a number to hit.

The cheapest moment to find this gap is before any plan, spec, or code exists. Once you've started building, switching costs are real, and the user will rationalize the wrong thing into a "good enough" thing. The misfit gets locked in.

This skill closes the gap before it costs anything. It asks one question at a time, with your best guess attached, until you can predict what the user is going to say before they say it.

## When to Use

Apply this skill when:

- The ask is missing at least one of: **who** the user is, **why** they want it, what **success** looks like, what the binding **constraint** is
- The request is conventional rather than specific ("build me X", "make it faster") and you can't unpack the convention without guessing
- You're tempted to start with assumptions you haven't surfaced
- The user hasn't said which value they're optimizing for when two reasonable ones are in tension (simplicity vs. flexibility, cost vs. speed)
- The user explicitly invokes: "brainstorm", "let's think about this", "before we start, are we sure?", "stress-test my thinking"

**When NOT to use:**

- The ask is unambiguous and self-contained ("rename this variable", "fix this typo")
- The user has explicitly asked for speed over verification
- Pure information requests ("how does X work?", "what does this code do?")
- Mechanical operations (renames, formats, file moves)
- You already have ≥95% confidence; re-read the stop condition below before assuming you don't

## Loading Constraints

This skill needs a live, responsive user. **Do not invoke in non-interactive contexts** like CI pipelines, scheduled runs, `/loop`, or autonomous-loop. If you're in one of those and the ask is underspecified, flag that as a blocker for the user instead of guessing.

## The Process

### Step 1: Hypothesize, with a confidence number

Before asking anything, write down your current best read of what the user wants in **one sentence**, plus an honest confidence number (0–100%):

```
HYPOTHESIS: You want a way to answer "how are we doing?" in standup, and "dashboard" was the convention that came to mind.
CONFIDENCE: ~30% — missing: who it's for, what "metrics" means in context, and what success looks like
```

The number forces honesty. If you wrote down a high number but can't actually predict the user's reactions to the next three questions you'd ask, the number is wrong. Start at the confidence level you can defend.

Any confidence below 100% MUST append a brief reason on the same line — what's still unresolved or missing. This tells the user exactly what the brainstorm needs to surface, and prevents the number from being a vague signal. No exceptions — 95% without a reason is as bad as 30% without a reason.

### Step 2: Ask one question at a time, each with a guess attached

**MANDATORY: Use the `AskUserQuestion` tool for EVERY question.** Structure each turn as:

1. **Text output first** — print your HYPOTHESIS/CONFIDENCE (Step 1) and your GUESS for this question as normal text. This gives context OUTSIDE the prompt.
2. **Then call `AskUserQuestion`** — with ONLY the question inside the prompt. Keep the prompt clean: just the question, no guess, no hypothesis.

Format the `AskUserQuestion` call:

- `header`: short label (max 12 chars), e.g. "Who", "Why now", "Success"
- `question`: The focused question ONLY. No guess, no hypothesis — those go in the text output above.
- `options`: Provide 2-3 plausible answers based on your hypothesis (first option = your best guess). User can always pick "Other" to type freely.
- `multiSelect`: false

Example turn:

```text
(text output)
GIẢ THUYẾT: Bạn muốn một cách trả lời "how are we doing?" trong standup...
ĐỘ TỰ TIN: ~30% — thiếu: cho ai, metrics cụ thể, thành công là gì

GIẢ ĐỊNH: engineering team in standup, vì "we" thường scope tới team trực tiếp.
```

```json
(AskUserQuestion call)
{
	"questions": [
		{
			"header": "Who",
			"question": "Ai đang hỏi 'how are we doing?' — bạn một mình, team engineering, hay cấp trên?",
			"options": [
				{
					"label": "Engineering team in standup",
					"description": "The 'we' scopes to your immediate team"
				},
				{
					"label": "Just me personally",
					"description": "You need a personal tracker"
				},
				{
					"label": "Up the chain (manager/exec)",
					"description": "Reporting upward changes the framing"
				}
			],
			"multiSelect": false
		}
	]
}
```

Wait for the user to react before asking the next question.

**Why one at a time, not a batch:**

- The user can't react to your hypotheses if you bury them in a list
- Batches encourage skim-reading and surface answers
- The third question often depends on the answer to the first; asking them all at once locks in the wrong framing
- The user's energy for thinking carefully is finite; spend it one question at a time

**Why attach a guess:**

- The user reacts faster to a wrong guess than they generate an answer from scratch
- It commits you to a hypothesis you can be visibly wrong about, which keeps you honest
- It surfaces *your* assumptions, which is what the interview is meant to expose

The risk here is a polite user agreeing with your guess to be agreeable. Mitigate by being visibly willing to be wrong, and occasionally guess in a direction you expect the user to push back on.

### Step 3: Listen for "want vs. should want"

The most dangerous answers are the ones where the user says what a thoughtful answer *sounds like* rather than what they actually want. Watch for:

- Answers that pattern-match best-practice talk ("I want it to be scalable", "clean architecture") without specifics
- Answers that defer to convention ("the way most apps do it", "the standard approach")
- Phrases like "I should probably…", "I think I'm supposed to…", "good engineering practice says…"
- Buzzwords as goals — when "modern", "scalable", "robust" are the answer instead of a specific outcome

When you hear these, the question to ask is:

> *"If you didn't have to justify this to anyone, what would you actually want?"*

That single question often does more work than the previous five.

### Step 4: Restate intent in the user's own words

When your confidence is high, restate what you think the user wants. **Use `AskUserQuestion` for the confirmation prompt.** Structure:

1. **Text output first** — print your confidence update (e.g. "ĐỘ TỰ TIN: ~92%") as context.
2. **Then call `AskUserQuestion`** — put the full restate inside the `question` field. Use the structured format below as the question body. Options should be confirmation choices.

Format the `AskUserQuestion` call:

```json
{
  "questions": [{
    "header": "Confirm",
    "question": "Here's what I think you want:\n\n- Outcome: <one line>\n- User: <one line — who benefits>\n- Why now: <one line — what changed>\n- Success: <one line — how we know it worked>\n- Constraint: <one line — the binding limit>\n- Out of scope: <one line — what we're explicitly not doing>",
    "options": [
      {"label": "Yes, correct", "description": "Proceed with this understanding"},
      {"label": "Needs refinement", "description": "I'll specify what to adjust"}
    ],
    "multiSelect": false
  }]
}
```

Including "Out of scope" is non-negotiable. Half of misalignment is silent disagreement about what is *not* being built.

If the user picks "Needs refinement" or "Other", fold the correction in and restate again via `AskUserQuestion`. Loop until you get an explicit yes.

### Step 5: Confirm — explicit yes, not "whatever you think"

The gate is an explicit "yes." The following are **not** yes:

- "Whatever you think is best." → The user is delegating, which means they don't have 95% confidence either. Re-ask with two concrete options framed as a choice.
- "Sounds good." → Ambiguous. Ask: "Anything you'd refine?" Silence isn't confirmation.
- "Sure, let's go." → Often a polite exit, not an endorsement. Same follow-up.
- Silence followed by "okay let's start." → The user has given up on the interview, not converged. Stop and ask whether you've missed something.

If they correct you, fold the correction in and restate. Loop until you get an explicit yes.

### The 95% Confidence Stop

You're done when you can answer yes to this:

> *Can I predict the user's reaction to the next three questions I would ask?*

If yes, you have shared understanding. Stop interviewing and produce the restate. If no, you're not done; ask the next question.

This is a checkable test, not a vibe. It also has a floor: if you've gone several rounds and still can't predict, that's information about the ask, not a reason to keep grinding. Stop and tell the user: "I've asked X questions and I still can't predict your reactions. Something foundational is missing. Want to step back?"

## Output

The output of this skill is a **confirmed statement of intent**: the restate from Step 4, with an explicit yes from Step 5. That's the deliverable. Specs, plans, and task lists are downstream; they consume the intent this skill produces.

If the user wants the intent to persist (a multi-session project, a handoff to another collaborator), offer to save it to `docs/intent/[topic].md`. Only save if they confirm.

**STOP HERE. The skill is done. Do not proceed to implementation, do not suggest code, do not open files to edit. If the user wants to implement, they will invoke a different skill or ask explicitly in a new turn.**

**MANDATORY NEXT STEP:** After the user confirms the restate, suggest the next skill as a text prompt:

```
Intent confirmed. Next steps:
→ /spec [topic] — write a structured specification from this intent
→ /plan [topic] — skip spec, go straight to implementation plan
```

Do NOT invoke any skill automatically. Do NOT start implementing. The user chooses which path to take.

## Example

A short before-and-after.

**Without brainstorm:**

```
User:  build me a dashboard for our metrics
Agent: <starts proposing chart libraries and layouts>
```

The agent has assumed: who it's for, what metrics, what "for our team" means, what success looks like. None of these are stated. Every assumption is a place the user can later say "that's not what I meant."

**With brainstorm:**

```
User: build me a dashboard for our metrics

Agent:
HYPOTHESIS: You want a way to answer "how are we doing?" in standup, and "dashboard" came to mind because that's the conventional answer.
CONFIDENCE: ~30% — missing: who it's for, what "metrics" are, and what success looks like

Q:     When you say "how are we doing?", who's asking — you alone, the engineering team in standup, or up the chain (e.g., your manager, an exec, a board)?
GUESS: engineering team in standup, because "we" usually scopes that way and standups are where this question gets asked. If it's for execs the metrics and the framing change a lot.

User: It's actually for me. I keep losing track of which experiments are running and what their early signal looks like.

Agent:
Updated read: not a team dashboard at all. It's a personal experiment tracker. Confidence: ~60% — still missing: what "early signal" means and what done looks like.

Q:     Is the gap that you don't know which experiments exist, or that you can't see their results in one place?
GUESS: the second one. You have a list of experiments somewhere, but their results live in five different tools, and reconciling them by hand is what you're tired of.

User: First one actually. I literally don't have a list. They're spread across different docs.

Agent: <continues>
```

Two questions in, the agent has discovered the actual ask isn't "a dashboard." It's "a list." Different artifact, different scope, different work. The dashboard would have been wrong.

## Common Rationalizations

| Rationalization                                           | Reality                                                                                                                                                                       |
|-----------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| "The ask is clear enough"                                 | If you can't write the user's desired outcome in one sentence right now, the ask isn't clear. Run Step 1 before deciding.                                                     |
| "Asking too many questions wastes their time"             | Time wasted by 4–6 targeted questions is small. Time wasted by building the wrong thing is enormous, and the user is the one bearing that cost.                               |
| "I'll figure it out as I build"                           | Switching costs after code exists are 10x what they are now. Discovery during implementation is rework.                                                                       |
| "They said 'whatever you think,' so I should just decide" | "Whatever you think" is delegation, not decision. Re-ask with two concrete options as a choice.                                                                               |
| "I should give them several options to pick from"         | Options work when the user knows what they want and is choosing between trade-offs. They don't know what they want yet. Listing options widens the search; asking narrows it. |
| "If I attach my guess, I'm leading them"                  | Leading is the point. Reacting is faster than generating from scratch. The risk is sycophancy, not leading; mitigate by being visibly willing to be wrong.                    |
| "We've talked enough, I get it"                           | Test it: can you predict their reaction to the next three questions? If not, you don't get it yet.                                                                            |
| "The user said yes, we're done"                           | If the yes followed a vague restate or an open-ended "sounds good," the yes is hollow. Restate concretely and re-confirm.                                                     |

## Red Flags

- Three or more questions in a single message: that's batching, not interviewing
- A question without your hypothesis attached: that's surveying, not committing
- Accepting "whatever you think is best" as a terminal answer
- Producing a spec, plan, or task list before the user has explicitly confirmed your restate
- Questions framed as "what would be best practice?" instead of "what do you actually want?"
- The user gives a sophistication-signaling answer ("scalable", "clean", "modern") and you accept it without probing whether it's what they actually want
- Three or more rounds without your confidence visibly rising: you're asking the wrong questions, step back and reframe
- A confidence number below 100% with no reason attached: the user can't help close the gap if they don't know what's missing
- Saving the intent doc before the user has confirmed (the doc itself implies a yes the user didn't give)
- Skipping the "Out of scope" line in the restate (silent disagreement about non-goals is half of misalignment)

## Verification

After applying brainstorm:

- [ ] An explicit hypothesis with a confidence number was stated in the first turn
- [ ] Every confidence number below 100% was accompanied by a one-line reason (what's still unresolved or missing)
- [ ] Questions were asked one at a time, each with the agent's guess attached
- [ ] At least one "what would you actually want if you didn't have to justify it?" probe ran when the user gave a sophistication-signaling or convention-signaling answer
- [ ] A concrete restate (Outcome / User / Why now / Success / Constraint / Out of scope) was written back to the user
- [ ] The user confirmed the restate with an explicit yes (not "whatever you think," not "sounds good," not silence)
- [ ] At the stop point, the agent could predict reactions to the next three questions it would ask
