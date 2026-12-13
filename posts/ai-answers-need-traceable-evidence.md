# An AI answer is only as useful as the evidence behind it

A well written answer to a security questionnaire can sound convincing even when it is wrong. AI makes it easier to produce polished answers quickly, but the difficult part of customer assurance is still knowing whether those answers are true.

Imagine a customer asking whether all production databases are encrypted. An AI assistant finds an encryption policy and drafts a confident yes. The policy describes what should happen, but it does not necessarily establish what happens across every production database.

The answer needs evidence, not just better wording.

## Keep the source attached to the claim

A useful AI assistant should help a reviewer find the material behind an answer. That could mean a policy section, an audit report page or a current configuration record.

Consider the difference between saying that access is reviewed quarterly and pointing to a policy that requires quarterly reviews alongside a record of the most recent completed review. The second approach gives the reviewer something concrete to check.

A source reference should identify the document, its version or date and the relevant section. A link to a large folder is less useful than a reference to the specific passage that supports the claim.

## Check scope before accepting an answer

Security documents often describe particular products, environments or legal entities. An audit report covering one service does not automatically cover every other service offered by the same company.

If an AI assistant retrieves a statement about encryption from a document covering a hosted product, a reviewer should check whether the customer's question concerns that product or a different deployment model.

The same applies to dates. A report from last year may be relevant historical evidence, but it may not establish the current state of a control.

A useful review asks three questions: does the source cover the right service, does it support the actual claim, and is it current enough for the purpose?

## Make uncertainty visible

Sometimes the available evidence is incomplete. A policy may require annual penetration testing without providing evidence that the latest test occurred.

In that situation, the assistant should distinguish between what the policy says and what has been verified. It can flag the missing test summary for follow-up rather than turning a requirement into a statement of fact.

This is particularly important when answers become customer commitments. A confident but unsupported statement can create more work later than an honest request for clarification would have created today.

## Protect the evidence itself

Not every document used to prepare an answer should be shared with the customer. Audit reports, internal architecture diagrams and configuration records may contain sensitive information.

Keep access to source documents limited to authorized people and approved tools. Check whether a document can be disclosed before attaching it to an external response. An internal reference can help a reviewer validate an answer without exposing the underlying material to an unauthorized recipient.

## Build a small review routine

For an AI assisted questionnaire workflow, a practical review could include:

- Read the proposed answer alongside the original question.
- Open the cited evidence and confirm that it supports the claim.
- Check the service scope, document date and any exceptions.
- Mark unsupported statements for clarification.
- Obtain approval from the appropriate owner before sending sensitive or consequential answers.

This routine does not need to make every response slow. Straightforward answers supported by current, approved evidence can move quickly. Ambiguous or high impact claims deserve more attention.

## Measure the quality of the evidence

Time saved is a useful measure, but it is not the only one. A team can also sample completed answers to see how often the cited evidence actually supports the statement, how often reviewers need to correct the scope and how often missing information is flagged appropriately.

These observations can help improve document organization, retrieval and review instructions. They can also reveal when a particular type of question should remain with a human specialist.

## Confidence is not the same as assurance

AI can help people find information, organize evidence and prepare clear responses. That is valuable work. But the final answer should remain accountable to the facts.

A good security questionnaire response is not simply one that reads well. It is one that someone can check, explain and stand behind.
