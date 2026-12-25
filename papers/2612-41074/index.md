# ForeGuard: Task-Grounded Predictive Multimodal Safety for Embodied Agents

- Paper: [2612.41074](https://arxiv.org/abs/2612.41074v1)
- Authors: Bohao Liao, Boyu Deng, Qipeng Song, Jin Cao, Jieling Wang, Jingchao Wang
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Embodied agents follow natural language instructions by repeatedly observing and acting on their surroundings. External messages can distort an agent's interpretation of its task, and each action changes what the agent sees and does next. Existing safeguards often overlook the distinct relationships among modalities that determine each risk. Predictions based on fixed action sequences also miss how agents respond to future observations. We introduce ForeGuard, a task-grounded framework for predictive multimodal safety. ForeGuard combines two complementary views of text, action-conditioned spatial queries, and goal-guided visual matching to assess prompt injection, task conflict, collision, and incorrect stopping. To anticipate the consequences of a proposed action, ForeGuard alternates between a world model that predicts observations and a copy of the agent's own policy that chooses subsequent actions. Current observations determine which actions may proceed. Predictive warnings let the agent reconsider its plan. Across four agents on UAV-ON, ForeGuard detects some hazards in advance, reduces mean collision and incorrect stopping rates under attack, and improves mean task success both with and without attacks.

## Summary (pipeline, original wording)

_No summary generated._
