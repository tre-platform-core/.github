# Technical leadership: how decisions flow

How an engineering team can decide on technology, record what it decided, apply it and check it. **RFCs show how we got there, guidelines show where we are, and the architecture review shows who checked it.**

This is a personal showcase maintained by [tweep](https://github.com/tweep). **Example Lab is fictional**, as are its people, results and targets. Nothing here is legal or compliance advice.

## How it flows

```mermaid
flowchart TD
    N["Need or open question"] --> R["RFC written"]
    R --> Q{"Needs board review?"}
    Q -->|"yes"| A["Architecture review"]
    Q -->|"no"| D{"Decider"}
    A -->|"outcome recorded"| D
    D -->|"rejected or postponed"| H["Reason recorded"]
    D -->|"accepted"| B["Spec, build, release"]
    B --> E["Evidence from real work"]
    E --> G["Guidelines updated"]
    G -->|"revisit trigger"| R
    X["External regulations"] --> A
    X --> G
```

| Repository | Holds | Who approves a change |
| --- | --- | --- |
| [tl-rfcs](https://github.com/cloud-platform-core/tl-rfcs) | Proposals, decisions and specs | The decider named in each RFC |
| [tl-guidelines](https://github.com/cloud-platform-core/tl-guidelines) | What applies today | Guideline owners, usually after an RFC |
| [tl-architecture-review](https://github.com/cloud-platform-core/tl-architecture-review) | The review board's work | The board |

## Each process: state, proposal and why

| State | Meaning |
| --- | --- |
| Worked example | Written out with a fictional example |
| Draft | Written and open for comment, not adopted |
| Proposed | Suggested from research, none accepted |
| Started | Partly written |

### 1. RFCs

- **State:** Worked example. [Read it](https://github.com/cloud-platform-core/tl-rfcs)
- **Proposal:** Write significant choices down, name one decider, set a review window and record dissent.
- **Why:** Problems surface while changes are cheap, and later readers see what was turned down.

### 2. How we build

- **State:** Worked example. [Read it](https://github.com/cloud-platform-core/tl-guidelines/blob/main/how-we-build.md)
- **Proposal:** Go from requirement to RFC, spec, small changes, staged release and a check of the results.
- **Why:** Engineers and contractors share one definition of done.

### 3. Technology agreement

- **State:** Draft. [Read it](https://github.com/cloud-platform-core/tl-guidelines/blob/main/agreement.md)
- **Proposal:** Keep principles, standards and patterns as separate levels, introduced after some things have been built.
- **Why:** Practical detail can change often while the reasoning stays steady. Agreeing too early records guesses.

### 4. Standards

- **State:** Proposed. [Read them](https://github.com/cloud-platform-core/tl-guidelines/blob/main/standards/proposed.md)
- **Proposal:** Start with ten rules that can be checked.
- **Why:** A named method such as Twelve-Factor helps only when it becomes something a team can verify.

### 5. Technology register

- **State:** Draft. [Read it](https://github.com/cloud-platform-core/tl-guidelines/blob/main/technology-register.md)
- **Proposal:** One table of technologies marked Assess, Trial, Adopt or Hold, each with an owner.
- **Why:** People can find the default, and a tool earns it with evidence.

### 6. External regulations

- **State:** Started. [Read them](https://github.com/cloud-platform-core/tl-guidelines/tree/main/regulations)
- **Proposal:** One page per regulation: when it applies, key dates, evidence the team shows and who interprets it.
- **Why:** Legal and quality experts interpret the rules; the team needs to know what to show them.

### 7. Architecture review

- **State:** Draft charter. [Read it](https://github.com/cloud-platform-core/tl-architecture-review/blob/main/charter.md)
- **Proposal:** A small board reviews only RFCs that meet stated triggers.
- **Why:** Costly or far-reaching designs get a second look without slowing routine work.

## What to introduce when

| When | Introduce |
| --- | --- |
| First | RFCs |
| After a few decisions and some building | Technology agreement, standards and register |
| When a board with named members exists | Architecture review |

External regulations apply from the start wherever the law or quality rules say so.
