# Offline MARL in Complex Simulated Environments: A Comprehensive Review

A systematic literature review of **66 studies (2019–2026)** on offline multi-agent reinforcement learning. Course paper for *Autonomous Learning*, Intelligent Systems Group, Kiel University, 2026. It has not been peer reviewed.

📄 **[Read the paper (PDF)](AuLearn_Exam_Paper.pdf)**

**Authors:** Simone Tavilla, Miruna Linte, Benyamin Ramezani, Luca-Alexandru David

## Motivation

Offline RL trains agents from a fixed dataset, which matters when exploring in the real world is unsafe or expensive. With several agents this gets harder: each agent sees only part of the state, the joint action space grows exponentially, and value estimates are unreliable for actions missing from the data. Earlier surveys mostly treat offline RL or multi-agent RL separately. This review looks at where they meet.

## Research questions

1. How has the field evolved, and which benchmarks dominate?
2. Which architectures are used, and how do they handle large action spaces and partial observability?
3. How are out-of-distribution (OOD) actions and the "deadly triad" addressed?
4. What limits current methods, and which research gaps remain?

## Method

A PRISMA-based selection from ACM Digital Library (364), Scopus (145) and IEEE Xplore (54):

```mermaid
flowchart LR
    A[563 records] -->|remove duplicates| B[436 screened]
    B -->|title and abstract| C[166 full texts]
    C -->|eligibility criteria| D[66 included]
```

Included studies are accepted, English-language papers on offline RL, tested in complex simulated environments. Secondary studies and purely theoretical work were excluded.

## Key findings

### Trends and benchmarks

| Year | 2019 | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 (partial) |
|---|---|---|---|---|---|---|---|---|
| Papers | 1 | 0 | 2 | 1 | 14 | 12 | 20 | 16 |

Most used benchmarks: SMAC (20 studies), Multi-Agent MuJoCo (15), SMACv2 (9), MPE (8), D4RL (6).

### Architectures

Value-based methods lead (about a third), followed by Transformer / Decision Transformer variants (23%) and actor-critic (20%).

| Challenge | Main approaches |
|---|---|
| Large joint action space | Value decomposition, autoregressive action generation, decentralised optimisation, trajectory diffusion, sequential agent updates |
| Partial observability | Recurrent history, attention over history, communication between agents, privileged experts |

### Handling OOD actions

| Strategy | Studies |
|---|---|
| Pessimism / conservative value estimation | 24 |
| Implicit policy constraints | 16 |
| Behaviour cloning regularisation | 12 |
| Sequence modelling / trajectory optimisation | 8 |

A study can appear in more than one category. Datasets are mostly mixed or sub-optimal (38.6%) and custom or synthetic (30.1%), followed by human or expert demonstrations (21.7%) and random policies (9.6%).

### Open problems

| Limitation | Proposed directions |
|---|---|
| Computational cost in real time | Model distillation, faster sampling, sparse attention |
| Sensitivity to dataset quality | More diverse data, aligned representations, active perception |
| Gap between simulation and reality | Modelling noise and delays, uncertainty-aware world models, field trials |

## Author contributions

| Author | Sections |
|---|---|
| Miruna Linte | Abstract, Introduction |
| Simone Tavilla | State of the Art, Methodology, RQ1 |
| Luca-Alexandru David | RQ2 |
| Benyamin Ramezani | RQ3, RQ4, Conclusion |

## Acknowledgements

We thank Prof. Sven Tomforde, Connor Schönberner and Svea Wisy for their support and the course materials.
