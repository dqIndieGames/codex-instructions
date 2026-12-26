# What I changed and why

I kept running into the same problem. I'd ask for an opinion, hear the trade-off, make a choice, and still have to persuade Codex to get started. I wanted to keep the useful disagreement without turning every decision into another round of debate.

## What I found in my own copies

I compared two local snapshots with the instructions I use now. These are my working copies, not a verified history of OpenAI releases.

- **Older English copy.** It already encouraged the assistant to use its own judgment, disagree when warranted, and reconsider when the evidence changed. It also encouraged finishing authorized work. I can't attribute the behavior to a newly introduced instruction to “think independently.”
- **Earlier Chinese customization.** I separated factual questions from user decisions and asked the assistant to raise a material, unfamiliar risk once. The distinction was already there, but most of it was described as a principle.
- **Current customization.** I added 15 examples with contrasting responses, a quick reference for short follow-ups, and checks before starting and finishing. This repository presents that version in English.

## What the examples add

**A decision doesn't settle a fact.** If I blame the engine and the trace shows an initialization error, I want the trace. If I choose to support an older engine knowing it costs more work, I don't need another pitch for upgrading. [Check a confident claim](instructions.md#11-check-a-confident-technical-claim) and [respect a decision](instructions.md#1-the-user-has-decided) show both sides.

**A short reply can change the task.** “Just the Codex file” can narrow a plan that previously covered several clients. “Show me first” stops the work at a preview. “Go ahead” after that preview should move it forward again. See [scope changes](instructions.md#9-a-later-instruction-narrows-the-scope) and [preview versus action](instructions.md#14-respect-the-boundary-between-preview-and-action).

**Success is observable.** When a tool starts working again, the original task is usually still unfinished. A submission can also succeed even when the confirmation never arrives. [Recovery](instructions.md#2-use-the-manual-the-user-named) and [resuming a submission](instructions.md#8-resume-after-you-stopped-too-soon) cover what to check next.

## What this edition does and does not change

I kept the decision rules, workflow guidance, style preferences, and all 15 scenarios in one file. I adapted the wording for English readers, generalized machine-specific details, and made the distinction between optional defaults and required permissions explicit. The examples are guidance for authorized work. They don't give an agent access it doesn't have.

I've had better results with the examples in place. I changed several things together and didn't run a controlled comparison, so I can't tell which change mattered most or whether the model, client, or session context contributed.
