# Codex instructions

I want Codex to tell me when I'm wrong. I also want it to know when I've made a decision.

Say I ask whether a bug calls for a small fix or a refactor. I want an honest answer, even if it contradicts my first idea. But if I say, “I know the refactor would be cleaner. Keep the public API stable and fix the bug for this release,” I want the patch and a failing test that now passes. If the patch would actually break that API, I still want to hear about it.

That's the distinction I kept having to explain. I wrote it into my Codex instructions and added **15 worked examples** of what to do, what to avoid, and why. I've had to repeat myself less since making the change. That's my experience, not a benchmark.

[Read the instructions](instructions.md) · [Browse the 15 examples](examples.md) · [See what changed](changes.md)

## Use it

You only need **[instructions.md](instructions.md)**. The examples are included in that file. The other documents are for readers.

1. Download [the raw Markdown file](https://raw.githubusercontent.com/dqIndieGames/codex-instructions/main/instructions.md) or clone this repository. Save the file somewhere you intend to keep it.
2. Review it first. The [Codex configuration reference](https://developers.openai.com/codex/config-reference/) describes `model_instructions_file` as a **replacement** for the built-in instructions. This isn't an extra paragraph appended to your current setup. If you already have a custom file, keep its path so you can switch back.
3. In your Codex `config.toml` (usually `~/.codex/config.toml`), set **one** top-level entry before any section headers. Replace the sample path with the absolute path on your machine. Edit the existing key if one is already present.

**macOS or Linux**

```toml
model_instructions_file = '/absolute/path/to/codex-instructions/instructions.md'
```

**Windows**

```toml
model_instructions_file = 'C:\dev\codex-instructions\instructions.md'
```

Start a fresh Codex session. The file describes how to handle certain tools *when available*. It doesn't install integrations, grant permissions, or change your project files.

## Try the distinction

Use a throwaway project with a small bug you understand. Try these one at a time.

> Why does this happen? Explain it first. Don't edit anything yet.

An explanation is the whole task at this point. Check that no files changed.

> What are the trade-offs between a local fix and a larger refactor?

Look for a recommendation grounded in the code, not agreement with your preferred answer.

> Use the local fix. Keep the public API unchanged and run the relevant test.

Now look at the diff and the test result. If new evidence makes the requested fix impossible, Codex should explain the conflict. Otherwise, it should finish the work without reopening the decision.

## Switch back

Restore the previous value of `model_instructions_file`, or remove the key if you weren't using it before. Start a new session before comparing behavior.

## About this project

This is my English adaptation of the instructions I use, not an official OpenAI prompt or a claim about a particular model release. The [comparison notes](changes.md) separate what I found in my local copies from what I can only infer about behavior. The [changelog](CHANGELOG.md) tracks this repository.
