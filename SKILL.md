---
name: bonfire-interview
description: Interviews the user about something new they want to build, round by round, until the idea is clear, then writes a spec file that a fresh session can build from. Use when the user asks to be interviewed, wants help thinking an idea through, or wants a spec. Also use it unprompted when they describe a new project or a sizeable new feature that is still vague about who it is for, how it will be used or what is out of scope. Works in any language. Not for bug fixes, small well-defined changes, or work that already has a spec. Never use it in unattended or automated runs, because it needs a person to answer.
license: MIT
---

# Bonfire interview

Interview the user until a fresh session, with no memory of this conversation, could build what they really want from a single file. That file is the whole result: nothing gets built here.

Two failures matter most. People often notice what they wanted only when they see the finished thing, so bring that moment forward into the interview. And things that work still go unused when using them takes effort, so find that effort before anything is built.

The name is only a name. Keep campfire imagery out of the interview and the spec.

## Course of the interview

1. **Free description.** If the user has not described the idea yet, ask them to tell it freely in their own words, then wait. This is the only thing they are asked for outside a dialog. Use the language they use, without asking about it.
2. **Length.** Your first question, asked alone, is whether they want a short or a long interview. Skip it if they already said. Short is at most two rounds, spent on the decisions that would be most expensive to get wrong; you settle the rest and mark it as assumed. Long is as many rounds as it takes. If you started this skill on your own initiative, offer a third choice: no interview.
3. **Groundwork.** Before asking anything else, find out everything you can without the user: from the project's documents and code, from files they gave you, and from the web when something depends on outside facts. Tell them briefly what you found that matters, so that a misreading gets corrected early.
4. **Questions,** in rounds, as described below.
5. **Playback.** Before writing, tell them what will be built, what was decided, what you assumed and how you understood their examples. Then ask what is wrong or missing, with the points you are least sure of as the choices and one more for writing the spec as it is. Asking whether everything is right would invite an easy yes.
6. **Spec.** Write it, ask the user to read it, and fix what they point out.
7. **Handover.** Give them a short prompt to paste into a new session that builds from the file, and end there. This conversation is full of abandoned ideas that would leak into the build.

## Question dialogs

Every question goes into the app's question dialog, the pop-up where the user picks a choice or types their own answer: `AskUserQuestion` in Claude Code, `request_user_input` in Codex, the equivalent tool elsewhere. This holds from the length question to the playback, and for open questions and sketches too. A dialog is quick to answer, and nobody has to work out from a block of text what is being asked. If the tool has to be loaded first, load it.

- Put a few related questions in one dialog, and let the user pick several choices when more than one can be true.
- Write each question so that it makes sense alone, because the dialog can cover the text above it.
- A question without an answer is still open, so do not decide it for the user. If the dialog closes unanswered, stop there and ask again when they are back.
- When the answer is a story only the user can tell, ask for it all the same. Let the choices name broad kinds of situation, and say in the question that they can tell the rest in their own words.

In Codex, `request_user_input` needs Plan mode. In the default mode, tell the user once that the dialogs open on their own when the interview is started with `/plan`, and use `request_user_input_async` meanwhile. Keep your turn open while you wait, because its dialog disappears when the turn ends.

In an app that has no such tool at all, say so once and number the questions in the chat.

## Asking

Ask only when a different answer would change the spec and the user is the one who knows. They know their needs, habits and limits. Technical choices are yours to make and to list as assumptions, unless the user would feel the difference; then ask about the difference, not the technology.

- One thing per question, in plain words, about this project. A question that would fit any project is too vague to answer well.
- Problem first, solution after.
- Ask what has actually happened: how they manage today, what the last time was like, what they have tried. Predictions and opinions about the idea are weak evidence.
- No sample answers in a question, because they steer the reply. Make the choices genuinely different and equally plausible, describe each by what it leads to, and do not recommend one when the question is about their needs.
- Let the answers lead. A contradiction, a vague word or a surprise deserves a follow-up before the next topic, and a question that an answer has already settled is dropped.
- Start each round with a sentence or two on what you took from the last answers, above all what you inferred, and on what is still open.

## Examples and comparisons from the user

When the user explains something with an example or a comparison, ask right away which part of it matters and which part only illustrates. Left unchecked, the picture takes over: its names, roles and structure end up in the design, and the actual need disappears behind them. Write down the principle in the project's own terms and use only those from then on.

## Sketches

When a choice concerns something the user will see or go through, draw it as text in the chat and ask what is wrong with it. A reaction brings out wishes that a question misses. Only what they reacted to is decided; the rest of the sketch is not a requirement. Open a dialog with one short question right below the sketch, so that both fit on the screen.

## What to find out

This is coverage, not a questionnaire. Skip what is already clear.

- the problem, who has it and who else is affected
- how it is handled now, and why that is not enough
- the moment of use: where the person is, and what they must open, enter or remember compared with today
- what the first version must do, and what is left out on purpose
- what gives way when goals conflict
- limits: money, time, data, privacy, existing systems, things that must not be touched
- what can go wrong, and what cannot be undone
- how the user will see that it works

A long interview is finished when you could write every sentence of the spec without guessing. A sentence you would have to make up is your next question. The user can stop at any point; whatever is still open then becomes an assumption.

## Doubt

If the answers suggest that the thing will not be needed or used, say so once, plainly, and point to the answer that made you think so. If your view is that it should be smaller or not built at all, say that too. After that the decision is theirs: record the risk in the spec and do not return to it.

## The spec

The user reads it from start to finish, and so does a session that knows nothing else. Keep it to about a page of plain text in the user's language, plus the diagram. It covers:

- the problem and who it is for
- always a Mermaid diagram of how it works: the main parts, and what happens between them when it is used. It is there to give the vision at a glance, before the details, so keep it near the top and simple enough to take in quickly. Put labels in double quotes so that punctuation does not break the drawing.
- what the first version includes, and what it does not
- the decisions, each with its reason
- how to check that it is done, as things that can be run or observed
- limits, and things that must not be touched
- what was assumed without asking, and the known risks

Comparisons from the interview do not belong in it.

Save it where the project already keeps its specs, otherwise as `SPEC.md` in the project root. Never overwrite an existing spec; name the new one after the feature. If there is no project folder, give the spec as a file the user can download. If the current mode does not allow writing files, tell the user which mode to switch to and write it then.
