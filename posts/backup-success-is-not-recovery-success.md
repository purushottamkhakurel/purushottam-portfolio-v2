# A successful backup is not a successful recovery

A backup dashboard can show green every morning. That is good news, but it answers only one question: did the backup job report success?

It does not necessarily tell us whether the organization can recover the information it needs, within the time it has, when the original system is unavailable.

That difference matters during ransomware incidents, accidental deletion and ordinary infrastructure failures. A backup is a copy. Recovery is the ability to turn that copy into a working service.

## Start with the business, not the backup schedule

Different systems have different recovery needs. A public marketing website and a payment processing system may not tolerate the same amount of downtime or lost information.

Two useful measures are the recovery time objective (RTO), which describes the target time to restore a service, and the recovery point objective (RPO), which describes the tolerable amount of data loss measured in time.

Imagine a service with a four-hour RTO and a one-hour RPO. A daily backup alone would not normally meet the data loss target. Even if more frequent copies exist, a restore that takes eight hours would miss the time target.

These objectives should come from business needs, not simply from the capabilities of the backup product. They are targets, not guarantees.

## Test more than a single file

Restoring a sample document is useful, but it does not prove that an entire application can return to service.

Consider a customer portal that depends on a database, application configuration, identity provider and encryption keys. Restoring the database might be straightforward. If the application cannot authenticate or decrypt its records, customers still cannot use the service.

A meaningful recovery exercise should consider:

- The data and configuration needed to rebuild the service
- Dependencies such as identity, networking and encryption keys
- The order in which systems must be restored
- Whether restored records are complete and usable
- Whether a business owner can perform a representative transaction

Use an isolated, authorized test environment where possible. Avoid exposing production data or interrupting live services during the exercise.

## Protect the copies themselves

A backup that shares the same administrative access as the production environment may be vulnerable to the same compromise.

Consider separate administrative identities, restricted deletion permissions, protected or offline copies where appropriate, and monitoring for unusual changes to backup settings.

Encryption matters too, but the recovery team must have a secure way to retrieve the necessary keys when the original environment is unavailable.

No single storage design guarantees recovery. The right combination depends on the threat model, the service and the organization's resources.

## Measure what actually happened

A restore test is more useful when it produces evidence rather than just a completed checkbox.

For example, a recovery record might include the system tested, the backup timestamp, the start and finish times, the data validation performed, the dependencies encountered and the person who confirmed the service was usable.

Compare the results against the agreed objectives. If the exercise takes longer than expected, record the reason. If the restored data is older than the target allows, investigate the gap.

A failed exercise can be valuable if it reveals a problem before a real incident. Assign an owner and a follow-up date, then test the affected steps again after improvements.

## Ask better questions during security assessments

When reviewing a vendor or an internal service, asking whether backups exist is a reasonable starting point. A more useful assessment goes further:

1. Which systems and data are covered, and what is excluded?
2. What recovery objectives apply to the service?
3. How are backup copies protected from unauthorized modification or deletion?
4. When was a representative restore last tested?
5. Did the test meet the objectives, and how were exceptions addressed?

Evidence should be proportionate to the importance of the service. A summary of a recent recovery exercise may be sufficient for some assessments; a critical service may justify more detailed evidence.

## Recovery is a capability

There is nothing wrong with celebrating reliable backup jobs. They are an important part of resilience.

But the outcome that matters is whether people can resume their work, access trustworthy information and deliver the service again.

The next time a dashboard shows a successful backup, ask one more question: when did we last demonstrate that we could recover from it?

## Further reading

- [NIST SP 800-34 Rev. 1: Contingency Planning Guide for Federal Information Systems](https://csrc.nist.gov/pubs/sp/800/34/r1/final)
- [CISA StopRansomware Guide](https://www.cisa.gov/stopransomware/ransomware-guide)
