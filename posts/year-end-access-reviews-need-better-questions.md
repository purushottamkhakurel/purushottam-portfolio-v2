# An access review should be more than a list of names

December is a useful time to look at the access people and systems have accumulated throughout the year. Teams change, projects finish and responsibilities move from one person to another. Permissions do not always follow those changes.

An access review can help identify that gap. But sending a spreadsheet to a manager and asking them to approve every name is not necessarily a meaningful review.

The question is not simply whether we recognize the person. It is whether they still need the access they have.

## Start with what the permission allows

Imagine a finance application with three roles: viewer, payment approver and administrator. All three might appear as active users in an account export, but their ability to affect the business is very different.

A manager may recognize an employee and approve their account without realizing that the employee can change payment settings.

Give reviewers enough information to make a decision. Include the application, role, relevant permissions, account owner and business purpose. Where possible, explain powerful permissions in plain language rather than relying on technical role names.

## Look beyond employees who have left

Removing access when someone leaves is important. However, people who remain with an organization can also accumulate unnecessary permissions.

Consider an employee who temporarily joined a project six months ago. The project ended, but the access granted for it was never removed. The account is legitimate, yet the permission may no longer be justified.

Reviewers should pay attention to changes in responsibilities, temporary grants, external collaborators and accounts with broad administrative privileges.

A last login date can help prioritize questions, but it should not determine the outcome on its own. Some emergency accounts are intentionally rarely used. Their purpose, safeguards and ownership still need to be checked.

## Do not forget accounts without a person behind them

Applications, integrations and automated jobs often use service accounts or other machine identities. These may not appear in an employee directory.

For each important machine identity, establish which service uses it, who owns it and what permissions it requires. Check whether its credentials are managed appropriately and whether the integration is still active.

Avoid disabling an unfamiliar account without understanding its dependencies. Removing access without coordination can interrupt a business process. A controlled change with an identified owner is usually a better approach.

## Make the review a decision, not an email exercise

A useful review can record one of several outcomes: retain access with a reason, reduce permissions, remove access or investigate further.

For example, suppose a former project lead still has administrator access to a reporting tool. Their current job requires reading reports but not changing configuration. The reviewer could request a change to a read-only role rather than removing the account entirely.

Record who made the decision and when. Assign unresolved cases to an owner with a due date. If access is retained as an exception, document the reason and when it should be reconsidered.

## Verify that the changes actually happened

A completed review spreadsheet is evidence that decisions were recorded. It is not necessarily evidence that permissions were changed.

After remediation, compare the approved decisions with a fresh account or permission export. For sensitive access, retain appropriate evidence from the system itself. Protect that evidence because it may contain confidential account information.

When reviewing a vendor's access management process, useful questions include:

- Which systems and account types are included in the review?
- How are privileged permissions and machine identities considered?
- Who decides whether access is still necessary?
- How are removal requests tracked and verified?
- What happens when a reviewer does not respond?

The level of evidence should reflect the sensitivity of the service and the access involved.

## Carry the lesson into the next year

An annual review can be a useful checkpoint, but it should not replace timely access changes when people leave, move roles or finish projects. More sensitive systems may also need more frequent reviews.

The goal is not to produce a perfect spreadsheet in December. It is to enter the next year with fewer unnecessary permissions, clearer ownership and a process that keeps access aligned with business needs.

A familiar name is not a justification for access. A current business need is.
