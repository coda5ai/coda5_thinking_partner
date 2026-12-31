# Coda5 Thinking Partner

Coda5 Thinking Partner is an AI skill for getting a second opinion, exploring an idea, or working through a difficult decision. It helps you spot assumptions, compare options, and decide what evidence would change your mind.

Start with a question in your own words. If the decision takes more than one conversation, turn on **Thinking Mode** to keep a record of what you learned and what still needs testing.

## Try it

In a project where the skill is available, ask your AI assistant to use Coda5 Thinking Partner. Try a question like this one.

> Our weekly status meeting takes an hour and nobody likes it. Should we replace it with a written update?

In **Free-form Mode**, the default, you can get a quick second opinion. Here’s how the assistant might respond.

> 🔵 **Clarify** — Think back to the last three meetings. What decisions did the team make together?
>
> 🟠 **Alternative** — Try written updates for two weeks. Keep a 15-minute slot for decisions that need discussion, and cancel it when there’s nothing to decide. You may save time, but someone will need to flag unresolved questions.

The answer depends on what the meeting does for the team. If people mostly report progress, a written update may be enough. If they use the meeting to resolve disagreements, you’ll want to preserve a way to do that.

## Work through a decision in Thinking Mode

Continue the same conversation with a prompt like this.

> Enable Thinking Mode. Help me test whether we can cut meeting time without leaving decisions unresolved.

The skill guides you through three phases. You can revisit an earlier phase when new evidence changes your understanding.

| Phase | What you do | Meeting example |
| --- | --- | --- |
| 🟥 Problem | Define the outcome and check your assumptions. | How much time does the team spend in meetings, and how long do decisions take today? |
| 🟧 Solution | Explore options and explain the trade-offs. | Compare a shorter meeting, written updates, and a mix of both. |
| 🟨 Execution | Plan a test, run it, and review the results. | After two weeks, compare time spent writing and meeting, then check how many decisions are still open. |

The **Thinking Journal** records evidence, open questions, decisions, and test results. When you pause Thinking Mode, the journal marks where you stopped and what to pick up next. In a workspace with file access, look for it in the `Thinking Journals` folder.

## Useful shortcuts

You can ask in plain language or use a shortcut. Shortcuts are case-insensitive.

| Shortcut | What to ask for |
| --- | --- |
| `HLP` | Show all commands and automatic behaviors. |
| `PCR` | Compare options, recommend one, and explain the deciding trade-off. |
| `TT` | List the 150 thinking tools and what each one does. |
| `ETM` | Enable Thinking Mode for the current subject. |
| `TJ` | Show the link to the current Thinking Journal. |
| `MI` | Ask me about missing information and update the journal. |
| `NS` | Show where we are, what’s missing, and what comes next. |
| `DTM` | Pause Thinking Mode and return to Free-form Mode. |

Using `TJ`, `MI`, or `NS` also turns on Thinking Mode if it’s off.

## Explore the skill

- [Skill instructions](SKILL.md) — Read the full command list, visual cues, and thinking process.
- [Thinking tools](references/thinking-tools.md) — Browse 150 mental models, when to use them, and the question each one helps you ask.
- [Thinking Journal template](references/thinking-journal-template.md) — Preview the record the skill keeps during Thinking Mode.

## License

Released under the [MIT License](LICENSE).
