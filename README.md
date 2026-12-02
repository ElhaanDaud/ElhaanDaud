# Elhaan Daud

I like to look one step before an AI result: which articles became a story, which PDF passage reached the model, which detection nudged a score.

I'm an AI researcher at Ethara AI, working on reinforcement learning and evaluation.

![Second Look: two routes to the same score.](./assets/second-look.svg)

## Same score. Different reasons.

The [Focus AI scoring rule](https://github.com/ElhaanDaud/Focus-AI/blob/9283e477167686e109912b3e1d3e05c7f0b287d9/app/utils/scoring.py) starts each score at **1.00**. These synthetic cases are chosen so only the displayed deductions apply:

- **A — phone flagged:** `1.00 - 0.50 = 0.50`
- **B — head turned; low posture score:** `1.00 - 0.30 - 0.20 = 0.50`

The number doesn't tell you which detections fired. It's a rule-based score, not a measure of attention.

## Work to inspect

- [Chronicle AI](https://github.com/ElhaanDaud/Chronical-AI) turns related news articles into Git-style histories of evolving stories.
- [EuclideanChatbot](https://github.com/ElhaanDaud/EuclideanChatbot) is a team PDF question-answering prototype that retrieves matching chunks through FAISS before a model answers.
- [Focus AI](https://github.com/ElhaanDaud/Focus-AI) combines camera detector outputs into a rule-based score.

[LinkedIn](https://www.linkedin.com/in/elhaan-daud-40baa2256/)
