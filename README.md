# Company as code

Martin Monperrus, December 2026.

**Company as code applies the best practices of software engineering to the management of a company. The goal is a company with full integrity, full provenance and full automation.**

## Three properties

- **Integrity**: the company is in the state that was decided, and nothing else can change it.
- **Provenance**: every fact about the company leads back to the change that introduced it, with its author, its approver, its date and its reason.
- **Automation**: once a change is decided, machines carry it out.

The three support each other. Automation removes the manual steps where integrity is lost. Provenance tells the machine which changes are legitimate. Integrity makes it safe to let the machine act.

## An example

An email announces that a supplier has a new bank account. This is a well-known fraud, and the loss is only discovered when the real supplier asks for its money.

In a company as code, the bank account of the supplier is a line in a file. The email leads to a proposed change of that line. A test compares the new account with the supplier's official records. A second actor, independent of the first, reviews the change. Once it is merged, the payment system is updated by a machine, and no other path to update it exists. Years later, the history of the line still tells who changed it, who approved it, and why.

The test and the independent review protect integrity. The history of the line is provenance. The update of the payment system is automation.

## The practices

### For integrity

- **Code review.** No actor approves its own change. The reviewer is independent: it has its own identity, and the author does not control it.
- **Checking.** The rules of the company are tests that run on every change, such as "a contract above this amount has two approvals" or "every system has an owner".
- **Least privilege.** Each actor has the access that its work needs. Access is declared in a file, so granting it and removing it are reviewed changes.
- **Drift detection.** A machine compares the declared company with the real one every day, and reports each difference as an incident.

### For provenance

- **Version control.** A decision is a merged change. Its history is the memory of the company.
- **Signed changes.** Each change carries the cryptographic signature of its author, under the author's own identity.
- **Decision records.** Each change states its reason and the alternatives that were rejected.

### For automation

- **Continuous deployment.** Merging a decision executes it: the account is created, the price is updated, the access is removed.
- **Reproducibility.** The systems of the company can be configured again from the repository alone.
- **Rollback.** Reverting a decision is itself a decision, executed in the same way.

## Humans and agents are equal actors

Every rule applies to an actor, whether it is a human or an agent. Both propose, review and approve. What an actor may do depends on its access and on its record, which are declared and visible to all.

Equality makes the company stronger. A rule with an exception for humans leaves a path that no test covers. A rule with an exception for agents stops the automation. One set of rules has neither problem, and it stays valid when agents become more capable.

Equality also requires identity. An agent acts under its own name, never under the name of a human, because a record that names the wrong author destroys provenance.

## Related work

**Describing a company in files.** Daniel Rothmann proposed a declarative language for the structure and the policies of a company in [Company as Code](https://blog.42futures.com/p/company-as-code) (2026). The [Company as Code standard](https://github.com/Pirol-ai/company-as-code) of Pirol defines typed Markdown files for goals, roles, processes and policies. [CorpoSpec](https://corpospec.com) defines schemas for the data of a company, from its shareholders to its brand. These formats are a possible syntax for this vision, which defines how the files change and how the changes take effect.
