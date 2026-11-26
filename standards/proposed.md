# Ten proposed starting standards

**State:** proposed, from desk research dated 2026-11-26. Strengths and checks are recommendations, not wording from the sources. Confirm a source before quoting it. Review periods and thresholds are for the team to set.

| # | Standard | Strength | How to check | Why |
| --- | --- | --- | --- | --- |
| 1 | Classify and threat-model each system | Must, scaled to risk | A versioned record of intended use, data types, regulatory screening with approver, and threats with a decision for each | Risk decides how much assurance is enough ([threat modeling](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html)) |
| 2 | Record decisions and exceptions | Must for significant ones | Decision records in the repository; each departure links an accepted record with an owner | Reasons survive staff changes ([decision records](https://adr.github.io/madr/)) |
| 3 | Review and test every change | Must for production code and infrastructure | Protected branch needs passing tests and approval by someone other than the author | Catches faults before release ([branch rules](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets)) |
| 4 | Build once, deploy by pipeline, prove recovery | Must | The released artifact matches the tested one; rollback or roll-forward has been exercised | What was tested is what runs ([minimum delivery practice](https://minimumcd.org/)) |
| 5 | No standing credentials or committed secrets | Must | Short-lived identities; secrets from a managed store; secret scanning on | Long-lived keys leak ([cloud guidance](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)) |
| 6 | Pin and scan dependencies and pipeline actions | Must | Committed lockfiles; actions pinned; new serious vulnerabilities block the change | Builds stay repeatable ([pipeline security](https://docs.github.com/en/actions/reference/security/secure-use)) |
| 7 | An owner and contract for each interface and dataset | Must across teams, should within | Published interface or data contract; breaking changes blocked without a new version | Teams change things without surprising each other ([data contracts](https://bitol-io.github.io/open-data-contract-standard/latest/)) |
| 8 | Time-limited, repeat-safe remote calls | Must for services and integrations | Timeouts, capped retries in one layer, and a test showing a repeated message has one effect | Layered retries multiply load ([timeouts and retries](https://builder.aws.com/content/3EumjoZascWd1oZiEgL8ORlv3qE/timeouts-retries-and-backoff-with-jitter)) |
| 9 | Operate what you ship | Must in production | Owner, safe logs, runbooks, incident review and a dated restore test | Recovery is proven, not assumed ([incident reviews](https://sre.google/sre-book/postmortem-culture/)) |
| 10 | Test AI features before release and limit what they can do | Must for production AI | Versioned evaluations with agreed thresholds; permissions enforced outside the model; people approve consequential actions | Prompt injection may not be fully preventable ([guidance](https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection)) |

## Two well-known methods

| Method | Proposed use | Why only in part |
| --- | --- | --- |
| [Twelve-Factor App](https://12factor.net/) | Should for deployable services. Must for dependencies, configuration, build/release/run and logs | Fits poorly with databases, notebooks and low-code work; secrets now belong in a secrets manager |
| Decoupling | Clear ownership and interfaces, with a [modular monolith](https://martinfowler.com/bliki/MonolithFirst.html) as default | Splitting into [microservices has a cost](https://martinfowler.com/bliki/MicroservicePremium.html) that needs a decision record |
