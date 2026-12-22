---
name: brainstorming
description: "Use when asked to build, design, or change something and the request leaves open what the user wants or why - a new feature or system, a behavior change, a vague idea - or when the user asks to brainstorm or talk a design through before building. Finds the intent and gets it approved before implementation. Not for requests that already say everything that matters, bug fixes with a known expected behavior, or documents whose goal is already fixed."
---

# Brainstorming

Find out what the user wants and why, and get that approved, before anything is built. The why
settles the many small decisions the user never mentions.

If the request already says everything that would change what gets built, this skill does not
apply: do the work.

## 1. Look before asking

Read what the user pointed at and the code or material it touches, until you can explain how the
relevant part works today and what the change would affect. Do not ask what the project already
answers, and do not reopen what the user already decided.

If you find a constraint, a conflict, or a cheaper path that would change the request, say so
first.

## 2. Ask open questions, one at a time

- **Until you know why they want it, ask for a description, with no options attached.** Options
  only let the user choose inside your frame. Symptom: the user picks the recommended option and
  later says that is not what they meant.
- **Once you know why, offer named choices** where a decision has them: what each trades off, and
  which you would pick.
- Ask only when the answer changes what gets built. Otherwise state your call and the reason, so
  the user can correct it.
- Build each question on the last answer or on something you found, and say what the answer would
  change.
- Where seeing beats reading (a screen, a layout, a flow), sketch it in text. Offer a throwaway
  spike when trying it is the cheapest way to find out.

## 3. Read it back in parts

As soon as one part is clear (what it is for, how one piece behaves), describe it back and ask
what is wrong or missing. Then go on to the next part.

**Mark what you filled in as your guess, with the reason.** Only what the user said goes in as
theirs. A default they never heard is one they could not reject.

## 4. Lay out the approaches

Give the two or three ways of building it that survive what you learned, what each trades off, and
your recommendation. Include only alternatives you actually considered. When there is one sensible
way, say so and why the others do not fit.

## 5. Get the whole description approved

Nothing gets built until the user approves the whole description: intent, goals and non-goals,
constraints, the chosen approach, and the guesses still standing. For a small change this is a few
lines in the conversation, not a document.

- **Approval covers what you showed.** "Sounds good" to an idea, or to a summary, does not approve
  details that were not in it.
- **An unanswered question stays open.** Skipping it does not hand the decision to you.
- A spike the user agreed to may be built before approval. Keeping its code is a new decision that
  needs approval.
- If the user says to just go ahead, stop asking. State the significant choices you are making in
  a line each, and start.

## After approval

Continue with the project's own flow. Where a design document goes, whether one is needed, and what
reviews it are the project's rules; if it has none, write a document only when the work is too
large to carry in the conversation. This skill adds no planning step of its own.

If the work grows past what was approved, stop and return to the part that changed.
