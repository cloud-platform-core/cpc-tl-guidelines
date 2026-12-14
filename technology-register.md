# Technology register

**State:** draft, with fictional Example Lab entries.

## Rings

Default technologies are kept in one table in the repository, changed only by pull request. The four rings are adapted from the [Thoughtworks Technology Radar](https://www.thoughtworks.com/radar/faq), which calls its outer ring Caution; here **Hold** means no new use.

| Ring | Meaning | Allowed use |
| --- | --- | --- |
| Assess | Worth a closer look | Time-boxed experiments, no production or sensitive data |
| Trial | Being proven | Named pieces of real work, with an owner and success signals |
| Adopt | Default for new work | No further approval needed within its stated scope |
| Hold | Being left behind or avoided | No new use; existing use has a plan or a stated reason to stay |

An entry records: name, ring, scope, owner, link to the decision, and next review date.

## Entries

| Technology | Ring | Scope | Owner | Decision | Next review |
| --- | --- | --- | --- | --- | --- |
| Slurm | Adopt | Existing local cluster | Research Computing lead | In use before the register | Six months after first entry |
| Nextflow | Trial | New production pipelines | Research Computing lead | [RFC 0001](https://github.com/cloud-platform-core/cpc-tl-rfcs/blob/main/rfcs/0001-workflow-engine.md); [proposal to Adopt on Slurm](https://github.com/cloud-platform-core/cpc-tl-rfcs/blob/main/proposals/example-nextflow-to-adopt.md) in review | 90 days after the pilot starts |
| AWS Batch | Trial | Synthetic data only | Research Computing lead | [RFC 0001](https://github.com/cloud-platform-core/cpc-tl-rfcs/blob/main/rfcs/0001-workflow-engine.md) | Six months |

## Changing an entry

See [which route a change takes](agreement.md#which-route-a-change-takes).

## Source

- [Thoughtworks Technology Radar FAQ](https://www.thoughtworks.com/radar/faq): rings for tracking technologies.
