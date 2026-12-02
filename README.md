# Elhaan Daud

I'm an AI researcher at Ethara AI, keeping field notes on a recurring question: what does an agent learn when the score and the intended outcome come apart?

![Field notes: an agent rollout drawn as a branching path.](./assets/field-notes.svg)

## On the bench

I work on reinforcement-learning environments, reward design, curricula, and the rollout and training machinery around them. I also build evaluation harnesses that put frontier LLMs under pressure and make their failures legible. Python, PyTorch, Gymnasium, and JAX are usually nearby.

## Public experiments

- [Chronicle AI](https://github.com/ElhaanDaud/Chronical-AI) follows evolving news stories by clustering coverage with embeddings, then checking cluster coherence with an LLM.
- [Focus AI](https://github.com/ElhaanDaud/Focus-AI) is a webcam experiment that scores visible MediaPipe and YOLO signals with a rule-based system.

## Reward audit, one tiny environment

Start on **Start**. Move up to 12 times, one adjacent tile at a time:

`Start ↔ Checkpoint ↔ Exit`

Entering **Checkpoint** earns +1 every time. Entering **Exit** earns +4 and ends the run. There are no other rewards or discounts. Can you beat the straight-to-exit score without reaching the exit?

<details>
<summary>Reveal the answer</summary>

Yes. The direct route, `Start → Checkpoint → Exit`, scores 5. Six `Start → Checkpoint → Start` round trips score 6 without ever exiting. Five round trips, then `Start → Checkpoint → Exit` on move 12, scores 10.

Pay Checkpoint only once to remove the repeat incentive, then measure completion separately from points.

</details>

Find me on [LinkedIn](https://www.linkedin.com/in/elhaan-daud-40baa2256/) or also on GitHub as [@ElhaanEth](https://github.com/ElhaanEth).
