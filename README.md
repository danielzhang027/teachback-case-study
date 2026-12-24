# TeachBack

**An AI study app where the student does the explaining.** I built TeachBack so students could practise explaining an idea in their own words, get a follow-up question about a missing step and decide what to revisit.

This is an engineering case study of the hosted backend. The application source and student data are private.

![A student explains an idea in the browser. Next.js handles the interview, PostgreSQL stores sessions and a background worker prepares the recap.](architecture.svg)

## One study session

1. **Choose a source.** The student enters notes or reviews text extracted from a PDF. Each study session keeps the version it started with, so later edits leave earlier citations intact.
2. **Explain the concept.** The student gives an answer. The interviewer can ask a follow-up about a gap in the reasoning.
3. **Review the attempt.** A recap distinguishes points the student made independently from those they reached after a hint. A student can return to a particular gap or practise the whole topic again.
4. **Choose when to return.** The student controls the review schedule. AI feedback alone cannot add or remove a topic from the queue.

## Engineering decisions

| Problem | Design choice |
| --- | --- |
| A student double-clicks Start | Treat the second submission as a repeat of the same request. |
| Two browsers submit different answers | Accept the first valid update. Keep the other answer as a draft and return the latest conversation. |
| A long recap holds up the interview | Handle conversational turns in the request and move recap generation and narration to background jobs. |
| A student edits their notes | Link each session to a specific material version so the evidence stays consistent. |

[Follow a two-browser example and a worker interruption](DESIGN.md)

## Implementation and testing

The backend uses **TypeScript, Next.js and PostgreSQL**. It integrates with Supabase for accounts and file storage, Anthropic for AI interactions, ElevenLabs for narration and Stripe for billing.

The documented tests ran the application, background worker and a real local PostgreSQL 17 database. External providers were simulated, including the AI responses and payment flow. The tests checked how the parts fit together. Live integrations, production capacity and tutoring quality were outside that test scope.
