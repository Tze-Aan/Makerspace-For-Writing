# Design notes and open questions

These are assumptions built into the prototype. They need confirming with Dr Chia before the pilot.

## Assumptions in the current build

- Reviews show the reviewer's name. Anonymous review would be a small change.
- Review is two-way within a team: everyone can question everyone else's essay, but not their own.
- Reviewers answer the prompt with a question to the writer. They never fix the text.
- Writers must write a reflection before they can mark a question as addressed (the ✓ button asks for one first). A question also closes when the writer revises the tagged phrase and a new version is saved.
- A new version is saved after one minute without typing, when the writer leaves the page, or on import/restore.
- A "repeated pattern" means the same shortcut used two or more times on one essay.
- Reviewers can delete or edit only their own questions. Writers cannot delete questions they received, so no feedback or research data is lost.
- A question needs at least 4 words ("ask, don't judge").
- The 11 QuickMarks, their explanations and thinking prompts come from Dr Chia's table (17 Dec 2026). S/S, Speech Punctuation and Repeated Word have no Turnitin explanation, so that layer is left blank for now. The extra "attitude or feeling" prompt sits under Unclear Transition.
- The prompts are written in the writer's voice ("Am I..."). Reviewers can tap one to start their question; it is turned into "Are you...". "(this)" is replaced by the tagged phrase.

## Research data

Every action is logged (prompt opened, cancelled or saved, time spent on a prompt, questions and reflections written or edited, versions, questions addressed, phrase lookups). Students never see the log. The Professor account sees a team dashboard and can export the full log as CSV.

## Phrase explanations

- Inside the Claude app, "Explain" asks Claude for the meaning of a phrase in the context of its paragraph.
- On a normal website, "Explain" works for single words only, using the free Dictionary API (dictionaryapi.dev). Explaining whole phrases in context there would need a small server with an AI API key. The key must never go in this file, because anyone can read it.
- Answers are cached so the same phrase in the same paragraph is only looked up once.

## What a real pilot would need

- Logins, and a shared database so the whole team sees the same essays and questions (for example Supabase or Firebase).
- Ethics approval (NTU IRB) before collecting student essays or activity data, and a consent notice in the app.
- Real teams and essays in place of the sample team.
