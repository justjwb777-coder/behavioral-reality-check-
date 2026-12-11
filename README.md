# Behavioral Reality Check

A shareable AI skill for finding overlooked human behavior and contextual pressures in AI-generated advice, plans, and policies.

An answer can be logically consistent yet depend on people having time, money, authority, trust, or attention they do not have. This skill makes those assumptions visible, distinguishes evidence from uncertainty, and suggests practical adjustments.

Developed as a project for Handshake's **Turn a Repeat Task Into a Shareable AI Skill** activity. This is an AI-assisted portfolio project, not a Handshake certification or a validated behavioral assessment.

## Files

- [SKILL.md](SKILL.md): reusable instructions and metadata.
- [examples.md](examples.md): three worked illustrations, including an example where no revision is needed.
- [tests.md](tests.md): eight evaluation cases, expected behaviors, and a results template.

## Try it in a fresh chat

No coding or paid API is required by the skill itself. You need an AI assistant that accepts pasted instructions or uploaded text files; provider access and charges vary.

1. Start a new chat without previous project context.
2. Paste the contents of `SKILL.md`, or attach it and explicitly ask the assistant to follow it.
3. Provide the intake below. You can leave unknown context marked “unknown.”
4. Inspect the output, particularly whether hypothetical concerns are labeled as uncertain.

```text
Follow the attached/pasted Behavioral Reality Check instructions.

Recommendation or AI output:
[Paste the advice, plan, or policy here.]

Audience:
[Who is expected to act?]

Goal:
[What should this accomplish?]

Known context:
[Relevant facts, constraints, resources, and power relationships.
Use “unknown” when information is unavailable.]

Review this recommendation. Separate supplied facts from hypothetical
concerns, preserve the goal, and suggest only material adjustments.
```

## Use as a native skill

Download this folder with `SKILL.md` at its root. If your assistant supports folder-based skills, add the folder through that product's documented skill installation/import mechanism. Installation paths and packaging differ by product; this package does not claim a universal installer. Otherwise use the fresh-chat method above, which needs no native skill installation.

## Example input and output

**Input:** “To finish the certification, study from 7–9 p.m. every weekday without exception.” Audience: a working parent. Goal: finish a 20-hour course in four weeks. Context: the learner has childcare duties until 8 p.m. and has confirmed six available study hours each week at other times.

**Illustrative output:** Material contextual gaps. The fixed evening schedule conflicts with the supplied childcare obligation and assumes that time is available. This is a supported, blocking feasibility concern. Preserve the goal by scheduling five of the confirmed six weekly hours across the learner's actual available periods, leaving one hour of buffer. Twenty hours over four weeks meets the stated course workload, assuming that estimate includes the required work. Ask which available periods the learner prefers before assigning exact times.

This is a worked illustration, not a recorded independent model test. Additional illustrations are in `examples.md`.




## Project credit

Concept: the project owner. Drafting and packaging: developed with AI assistance. Before submission, personalize this credit and describe your own testing and revisions accurately. No prior conversation is required to run the skill.
