---
name: "UI Simplicity Audit with like-a-idiot"
slug: "like-a-idiot"
description: "Review a user flow before a client demo with 60 usability checks. Identify ambiguous actions, lost context and silent failures, then give the smallest fix and an observable retest."
category: "Code Quality & Review"
framework: "Codex"
verification: listed
source: "https://github.com/hemreduru/like-a-idiot"
---

# UI Simplicity Audit with like-a-idiot

Use this review when a form, dashboard or multi-step task feels obvious to the developer and confusing to everyone else. Start with a concrete goal. For example, a receptionist needs to move a booking to Monday and notify the customer exactly once. Compare what the interface promises with what the fixture actually records. Keep the existing deposit attached to the booking.

A screenshot can expose indistinguishable controls. A running test can check duplicate submissions, interrupted saves, lost selection and keyboard focus. A first-time participant can show where an explanation is still necessary. Classify each observation by its evidence. Answer with a decision per task, the smallest change that would resolve each failure and a retest. Use the [60 checks](references/checklist.md) and [booking example](references/example.md) included here.

## Start with a job

Identify the role, goal, starting point and observable outcome. For a broad review, choose up to three frequent or consequential jobs and assess each separately. For a single screen, stay with the requested task. Infer reasonable defaults from the material and label assumptions. Ask only if the answer changes the audit materially.

Turn a developer instruction such as “Open Settings and select Reschedule” into “Move Friday's visit to Monday and make sure the customer knows.” Write down what success means, including what should stay unchanged.

## Pick the evidence you have

- **Screenshot or mockup** — Check hierarchy, words, grouping, ambiguous values and visible state. Identify the exact control. Suggest a test for anything that requires interaction.
- **Code** — Trace the visible control to its actual outcome. Cite file and line where available. Separate code evidence from a running test.
- **Running UI** — Try the shortest plausible path using authorized test data. Record what you did, what persisted and any detour. Stop before a real send, purchase, deletion or other unapproved effect. Use fixtures for destructive, repeated or unreliable-network trials.
- **Person doing the task** — Give only the goal. Stay quiet. Note the first hesitation, wrong turn, repeat or request for help. Record coached steps as failures for unaided use. Never invent participants, quotes, timings or success rates.

## Run the eight demo gates

Read [the checklist](references/checklist.md) for the numbered gates and detailed checks. For each job ask whether the person can **explain the screen, start, finish, identify the target, predict the effects, verify completion, recover from mistakes and resume after interruption**.

Use **Pass** for direct supporting evidence, **Fail** for an observed contradiction, **Unverified** for insufficient evidence and **N/A** for a step that genuinely does not apply. Say why. A visible affordance alone cannot prove a person's understanding. Label a heuristic review as such.

For a focused review, follow the applicable sections. For a full audit, account for all 60 checks per job, grouping passes and N/A by number. Choose realistic trials where they matter.

- **Glance** — Show the screen briefly, then ask what the person would do first. If three actions compete, find the one decision that should dominate.
- **Interruption** — Look away through the notification. Switch tasks, return, then check the target, saved state and draft. A disappearing toast is a poor memory aid.
- **Mistake** — Try one invalid input and a correction. With safe fixtures, test a duplicate tap and a failed connection. Verify the actual result before retrying.
- **Repetition** — Walk the next item through the same flow. Count repeated choices, focus jumps and retyping. Compare mouse, Enter and touch where supported. Check whether scrolling changes a focused value.
- **Small screen** — Use realistic long values, the phone keyboard and zoom. Verify the primary action, current target and outcome stay accessible.

## Make the smallest useful recommendation

Prioritize wrong actions, data loss, unexpected charges and blocked tasks. Then address repeated friction. Prefer plain outcome labels, trusted defaults, fewer choices up front and durable status. Preserve necessary safeguards, expert paths and familiar workflows. A hidden essential action is still a problem on a beautiful screen.

For an audit, report findings. When asked to implement, make the smallest change that addresses the cause, then rerun the failing path and one adjacent path. If someone needed coaching, ask for a fresh unaided trial before marking that gate passed.

## Return a decision

Lead with the **job**, **evidence** and one verdict per job.

- **Hold** — Any applicable demo gate failed, or any check exposed a blocked task, credible data loss, a wrong operation or an unexpected financial effect.
- **Needs verification** — No hold condition was observed, but an applicable gate lacks evidence.
- **Ready for demo** — Every applicable gate passed and there are no known blockers. State what was outside the review.

Give the top findings first. For each, include the location and check number, evidence, user consequence, smallest fix and a concrete retest with an expected result. Distinguish observed failures from risks to test. Include outstanding gate numbers. Skip percentage scores and filler. Use the user's language.

For a sample report or a borderline verdict, see [the worked example](references/example.md).

## Installation

The [upstream MIT package](https://github.com/hemreduru/like-a-idiot) includes the portable SKILL.md and its references. Pick one install method.

### Direct repo install

```sh
git clone https://github.com/hemreduru/like-a-idiot.git
mkdir -p ~/.agents/skills
cp -R like-a-idiot/skills/like-a-idiot ~/.agents/skills/
```

### Optional third-party installer

For Codex, Claude Code or Cursor, run the pinned Skills CLI in a project and select the target agent.

```sh
npm exec --package=skills@1.13.1 -- skills add hemreduru/like-a-idiot --skill like-a-idiot
```
