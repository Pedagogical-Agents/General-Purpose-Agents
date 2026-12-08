# General Purpose Agents

This is for agents that might fit into any topic of study. If in doubt, share your agent here.

## Agents Living Here

| Name  | Purpose | Creator | Contact |
|-------|---------|---------|---------|
| [MiLLy](https://github.com/Pedagogical-Agents/milly) | **Mastery Learning Loop.** Tests understanding: quizzes the student on their assignment one question at a time (conceptual, procedural, predictive, corrective, transfer), gives an honest verdict on each answer, and ends with a summary of what is solid and what needs practice. Implemented at KTH Stockholm as part of the AI First Programming initiative. | Ric | glassey@kth.se |
| [LiMMy](https://github.com/Pedagogical-Agents/limmy) | **Learn in the Moment, Myself.** Helps while working: explains what the task and its prompts are asking, explains concepts as directly as the student wants, and gives the smallest hint that gets a stuck student moving, without writing the submission. Early version. | Ric | glassey@kth.se |
| [TaLLy](https://github.com/Pedagogical-Agents/tally) | **Take a Last Look.** Checks completeness before hand-in: builds a checklist from the task description, checks each item against the repository, runs the task's tests if it can, and reports what is done, missing or not checked. Not a grader. Early version. | Ric | glassey@kth.se |

Each of these agents is a template repository: make a task repository from it and add your own task. The agents are independent of one another, so use one or combine them. They run in whatever AI assistant the student already uses (Copilot, Claude Code, Codex, a web chat), and all follow the course's AI policy in `POLICY.md`.

An earlier single-file version of MiLLy for Copilot is still in this repository at [`.github/agents/milly.md`](.github/agents/milly.md).
