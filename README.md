# Filip Dimitrijević

**I build open-source tools that check the work before you trust it.**

AI agents write code faster than people can review it. Networks announce upgrades that nobody has verified. New tokens launch with more marketing than evidence. My tools answer one question each, show the evidence, and say what they do not know.

| | Tool | Question it answers |
|---|---|---|
| **Building with AI agents** | [spec-council](https://github.com/Cofson/spec-council) | Did we build what we meant, and what will it cost? |
| | [code-council](https://github.com/Cofson/code-council) | What is wrong with this code? |
| | [noetivus](https://github.com/Cofson/noetivus) | Where do the tokens and money go, and did a change help? |
| **Crypto and finance** | [pq-council](https://github.com/Cofson/pq-council) · [pqcouncil.com](https://pqcouncil.com/) | Who is ready for quantum computers, and what is the evidence? |
| | [launch-risk-radar](https://github.com/Cofson/launch-risk-radar) | What is known, and not known, about this new token? |

## One person, a team of agents

I run these projects on my own, with AI agents doing much of the legwork: they write code, research and draft. I set the direction, decide what gets built and answer for the result.

That is why these tools exist. When agents do the work, someone has to check it:

- **Before the work:** spec-council turns the idea into an agreed spec and a cost estimate.
- **After the work:** spec-council checks the result against the spec, and code-council reviews the code.
- **Over time:** noetivus shows what the agents cost.

PQ Council and Launch Risk Radar apply the same rule outside my own work: no claim without evidence, and unknown stays unknown.

## How the agent tools fit together

```mermaid
flowchart LR
    A[Idea in plain English] --> B[spec-council<br/>spec, review, estimate]
    B --> C[Coding agent<br/>builds it]
    C --> D[spec-council<br/>does it match the spec?]
    C --> E[code-council<br/>is the code sound?]
    D & E --> F[noetivus<br/>what did it really cost?]
    F -->|better next estimate| B
```

Each tool also works on its own.

## What they have in common

- **Evidence with every claim:** a file and line, a requirement ID, a session or a linked source.
- **Unknown stays unknown.** Missing data is never shown as a good result.
- **Limits are written down** in every README, including what has not been tested.
- **A person decides.** The tools report; they do not approve, merge or trade.

## Background

About ten years as a technical product and program manager, mostly on blockchain protocols and infrastructure: IOG (Cardano), Parity (Polkadot), Matter Labs (zkSync) and the Institute of Free Technology, where I led the RFC specification process for the Nomos/Logos blockchain. The spec-first habit in these tools comes from that work.

Side project: [parry-protocol](https://github.com/Cofson/parry-protocol), a utility-AI duelist for first-person and VR melee combat in Unity.

## Contact

[LinkedIn](https://www.linkedin.com/in/filip-dimitrijevi%C4%87-8ba3a4b3) · agent tools: [filip@noetivus.com](mailto:filip@noetivus.com) · PQ Council: [filip@pqcouncil.com](mailto:filip@pqcouncil.com)
