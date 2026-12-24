# How TeachBack handles interruptions

[Back to the project overview](README.md)

These examples illustrate the behaviour described in the backend documentation. The revision numbers and student answers are fictional.

## Two answers arrive together

A student has the same binary search question open in two browser tabs. Both copies of the session are at revision 7.

| Event | Saved conversation | What the student sees |
| --- | --- | --- |
| Tab A sends “I look at the middle item.” | The update matches revision 7 and advances the session. | The answer appears in the conversation. |
| Tab B sends “First I sort the list.” using revision 7. | The server detects that the revision has changed. It keeps the answer from tab A. | Tab B shows the latest conversation and puts its unsent text back in the input box. |
| The student reads the new state. | No automatic overwrite occurs. | The student can revise the draft or discard it. |

A request identifier handles a different problem. Retrying the same submission should return the existing result. Two different answers based on the same version require conflict handling. A duplicate check alone cannot tell the student which conversation is current.

## A recap worker stops

A recap may involve a paid external call. The recovery decision depends on whether the worker had started that call.

| Last recorded state | Recovery | Reason |
| --- | --- | --- |
| No provider request started | Return the job to the queue. | Another worker can pick it up without duplicating a provider request. |
| A request started but its outcome is unknown | Release the credit hold and let the student choose whether to try again. | An automatic retry could repeat work the provider already completed. |
| The session was deleted before the result arrived | Discard the late result. | A background job should never restore content that the student removed. |

Each worker attempt has its own number. A worker that resumes after losing its lease cannot overwrite a newer attempt.

## What the local checks establish

The backend documentation describes tests with two browser sessions, edited study material, worker interruptions and simulated groups of up to 25 students. PostgreSQL, the application routes and the worker ran locally. External calls used test doubles.

The useful question in these tests is whether the right answer, notes and review choice survive each interruption. A separate evaluation would be needed to judge whether a real tutor's follow-up helps a student explain the missing step independently.
