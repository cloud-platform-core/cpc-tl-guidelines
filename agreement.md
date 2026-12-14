# Technology agreement

> A proposal for how a team makes technology choices. Example Lab is fictional, and the numbers here are suggested starting points.

| Field | Value |
| --- | --- |
| Status | Draft, to be introduced when the triggers below are met |
| Author | Principal engineer |
| Decider | Research Computing lead |
| Review | Five working days, then two for new objections |
| Example | [Move Nextflow to Adopt](https://github.com/cloud-platform-core/cpc-tl-rfcs/blob/main/proposals/example-nextflow-to-adopt.md) |

## Summary

Keep one short, shared agreement on how we weigh technology choices, what we expect of our work, and how to meet those expectations. It saves repeating the same debate and shows operating costs early. The main cost is that someone has to keep it current.

## Why

- Two tools end up doing the same job, and both need patching and support.
- New people and contractors cannot tell what the default is.
- A settled choice is argued again because nobody recorded the reason.
- A tool is in production before anyone has agreed to run it.

## When to introduce it

Not on day one. An agreement written before anything is built records guesses. Start with [RFCs](https://github.com/cloud-platform-core/cpc-tl-rfcs/blob/main/README.md) for individual decisions, learn from what gets built, then agree the defaults.

Introduce this agreement when any two of these are true:

- Three or more accepted RFCs have chosen a tool.
- Two tools in production do the same job.
- A tool in use has no named owner.
- People give a newcomer different answers about the default.

The first version describes what the team already runs, including what it would not choose again.

## Scope

**In:** languages, cloud services, infrastructure tooling, workflow and data tools, and anything someone must operate, secure or pay for.

**Out:** personal tools such as editors, and libraries that one team can replace without affecting others.

## Three levels

Separating the levels lets the practical detail change often while the reasoning stays steady.

| Level | What it holds | How often it changes | Example Lab |
| --- | --- | --- | --- |
| Principles | How we weigh trade-offs | Rarely | Prefer what we can operate |
| Standards and defaults | Expectations someone can check, and default technologies | Now and then | Production pipelines must pin their software versions |
| Patterns | A tried way to meet a standard | Often | Reference each container by digest |

The example chain comes from [RFC 0001](https://github.com/cloud-platform-core/cpc-tl-rfcs/blob/main/rfcs/0001-workflow-engine.md) and its [spec](https://github.com/cloud-platform-core/cpc-tl-rfcs/blob/main/specs/0001-workflow-engine-mvp.md).

Standards say how strong they are, using the words defined in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119): **must** is required, and skipping it needs the decider’s agreement; **should** is the expected choice unless there is a good reason; **may** is optional. A draft standard lists its open questions until the team has answered them.

Start small: the principles, a few standards that describe what already runs, and patterns added as they prove useful.

The agreement does not stop experiments, and it does not replace security, privacy or compliance review.

## Principles and register

- [Principles](principles/README.md): how we weigh trade-offs.
- [Technology register](technology-register.md): default technologies and their rings.
- [Proposed standards](standards/proposed.md) and [patterns](patterns/README.md).

## How RFCs fit

RFCs make the decisions. The agreement records where they have landed, so people can find the current answer without reading every RFC.

```mermaid
flowchart TD
    Q["A question the agreement does not answer"] --> R["RFC"]
    R -->|"rejected or postponed"| N["Reason recorded"]
    R -->|"accepted"| T["Register: Trial"]
    T --> S["Spec and MVP"]
    S --> E{"Success signals met?"}
    E -->|"not yet"| W["Stay in Trial, or open a new RFC"]
    E -->|"yes"| P["Short proposal with evidence"]
    P --> A["Agreement updated: Adopt, standard or pattern"]
    A -->|"revisit trigger"| R
```

### Over time

| Stage | Role of RFCs |
| --- | --- |
| Before the agreement | Each significant choice gets its own RFC |
| Introducing it | The first version is filled from accepted RFCs and from what already runs |
| Afterwards | RFCs change principles and standards, and start new trials |

### Which route a change takes

| Change | Route |
| --- | --- |
| Add or change a principle | RFC, reviewed by the whole team |
| Add or change a standard | RFC for that one standard, without reopening the rest |
| Add or improve a pattern | Reviewed pull request |
| Add a technology to Assess | Pull request with one line saying why; anyone can open it |
| Move to Trial | RFC with success signals |
| Move to Adopt | Short proposal with evidence from the trial, linking the RFC |
| Move to Hold | Short proposal covering existing use; a new RFC if it reverses an accepted one |
| Time-limited exception | Written exception, no RFC |
| Routine work following an adopted default | Nothing extra |

If a case is unclear, the [RFC triggers](https://github.com/cloud-platform-core/cpc-tl-rfcs/blob/main/README.md#when-to-write-one) decide. A gap with no standard or pattern is a reason to propose one, so a one-off solution can become a shared one.

### Followed through in Example Lab

| Step | What happens |
| --- | --- |
| [RFC 0001](https://github.com/cloud-platform-core/cpc-tl-rfcs/blob/main/rfcs/0001-workflow-engine.md) accepted | Nextflow enters the register in Trial |
| [Spec 0001](https://github.com/cloud-platform-core/cpc-tl-rfcs/blob/main/specs/0001-workflow-engine-mvp.md) built | A read QC pipeline tests the decision |
| Success signals checked | The [example proposal](https://github.com/cloud-platform-core/cpc-tl-rfcs/blob/main/proposals/example-nextflow-to-adopt.md) asks to Adopt it on Slurm |
| Practice settles | Referencing containers by digest is written up as a pattern |
| Revisit trigger fires | A new RFC reconsiders the choice |

## Checks and decisions

Before anything reaches **Adopt**:

1. It has done real work and met its success signals.
2. At least two people can operate it.
3. A runbook exists and has been tried by someone who did not write it.
4. Security, data handling and cost have been reviewed.
5. We know how we would leave it.

One named decider, never the author, settles each proposal and records any dissent.

## Exceptions

Using something outside **Adopt** is allowed when it is written down: the reason, an owner and an end date. The decider approves it. On the end date the exception closes, or becomes a proposal.

## Keeping it current

- Owners review their entries every six months.
- The team reviews the agreement itself once a year.
- An entry with no owner moves to a review, not silently to Hold.

## Open questions

| Question | Owner |
| --- | --- |
| Which triggers fit our team, and are the numbers right? | Author, from review comments |
| Who is the decider for choices that cross teams? | Research Computing lead |

## Sources

- [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119): the meaning of must, should and may.
