# Before scaling an AI pilot, decide what failure looks like

A convincing AI demonstration can make a difficult task look easy. Give a model a clean document, ask a clear question and watch it produce an answer in seconds.

But a demonstration tells us what a tool can do under particular conditions. It does not tell us how reliably it will work on a busy Monday morning, with incomplete information and unusual requests.

Before expanding an AI pilot, I think it is worth asking a less exciting question: what would make us decide that this tool is not ready?

## Start with the work, not the model

Imagine a team testing an AI assistant to help review vendor security questionnaires. The assistant extracts information from policies and suggests answers for a reviewer to check.

The goal should not simply be to generate more answers. It might be to reduce the time spent finding evidence without increasing the number of unsupported statements sent to customers.

Write down the task, the intended users and the decisions that remain with people. Then record how the work is currently performed. A small baseline of review time, corrections and common mistakes gives the team something meaningful to compare against.

## Build a test set that reflects reality

A handful of carefully selected examples can hide important weaknesses. Include ordinary requests as well as difficult ones.

For the questionnaire assistant, useful examples might include:

- A policy that clearly answers the question
- Two documents that contradict each other
- An outdated report that no longer covers the relevant service
- A question for which no evidence is available
- A document containing irrelevant instructions that the assistant should ignore

Use authorized, appropriately protected data. Keep some examples separate from those used to tune prompts, so the final evaluation is not simply a repeat of the practice exercise.

## Measure errors by their consequences

Not every mistake carries the same risk. A formatting error is inconvenient. An unsupported claim that customer data is encrypted may create a much more serious problem.

Consider tracking three things separately: the quality of the answer, the strength of its supporting evidence and the effort required to correct it.

For example, a pilot might process 50 representative questions. If 45 answers are useful but two incorrectly assert that a security control exists, the overall usefulness score alone does not tell the whole story.

The numbers here are illustrative, not a universal acceptance threshold. Each team needs to decide which errors are tolerable for its own use case and which require the pilot to stop.

## Make human review a real control

Human review sounds reassuring, but it only works when reviewers have the information and time to challenge the output.

An assistant that provides a suggested answer alongside the relevant source passage is easier to review than one that produces a confident paragraph with no evidence. It should also be able to indicate when the available information is insufficient.

For consequential decisions, make clear who approves the final output and who handles disagreements. Do not assume that a person clicking an approval button has independently verified every claim.

## Decide when to pause

Before rollout, agree on a few practical conditions for continuing, limiting or stopping the pilot.

A team could require that sensitive information stays within approved systems, that unsupported claims are flagged for correction and that reviewers can report recurring errors. It could also decide that any unauthorized disclosure triggers an immediate pause and investigation.

Record the model and prompt versions used during testing. When the tool, data sources or workflow changes, repeat the relevant evaluations. A good result from an earlier version is not proof that the current version behaves the same way.

## A useful pilot creates evidence

The purpose of a pilot is not to prove that AI is impressive. It is to learn whether a particular tool helps people perform a particular task under acceptable conditions.

Sometimes the right outcome is a wider rollout. Sometimes it is a narrower use case, better safeguards or a decision not to proceed.

All three can be successful outcomes if they are based on evidence rather than enthusiasm.

Before asking how quickly an AI tool can scale, ask whether the team knows what a bad result looks like, how to detect it and what to do when it happens.
