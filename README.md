**English** | [日本語](locales/ja/README.md) | [한국어](locales/ko/README.md) | [简体中文](locales/zh-CN/README.md) | [繁體中文](locales/zh-TW/README.md) | [Français](locales/fr/README.md) | [Deutsch](locales/de/README.md) | [Русский](locales/ru/README.md)

# BlindLoop

**Delegate work to AI, verify that the result matches your request, and stop when the goal is met.**

Have you seen any of these problems when handing a substantial task to AI?

- The work gradually drifts away from your original goal.
- The AI spends time polishing details while the main feature is still unfinished.
- It reports that the work is done without ever running it.
- A second AI reviews the work and simply echoes the first one's explanation.
- Every review produces more ideas for improvements, and the work never ends.

BlindLoop is a lightweight Markdown playbook designed to reduce these problems when working with AI tools such as Codex and Claude Code.

## Features

- **Two files to get started** — No dedicated software to install or new task board to maintain.
- **Use the AI you already have** — Let it plan and divide the work. Before adding a task, it checks whether the task is necessary to fulfill your request.
- **Independent verification through Blind Review** — The **Checker** compares the actual deliverable with your request before reading the explanation from the **Maker** who produced it.
- **A clear stopping point** — Only issues that must be fixed to meet the agreed conditions require rework. Optional improvements stay out of scope unless you choose them.

## Getting started

1. Place [BLINDLOOP.md](BLINDLOOP.md) and [CHECKER.md](CHECKER.md) in the same folder where your AI can read them.
2. Add this sentence to your usual request.

   > Follow BLINDLOOP.md to complete this task.

If a document or issue already describes the requirements or completion criteria, just point your AI to it. You can keep using your existing specifications and progress tracker.

### How much can you delegate?

If your AI can delegate a review with a separate conversation history, receive the verdict, and resume work, it can handle the necessary fixes and rechecks without waiting for instructions after each round.

If delegation is unavailable, ask the Checker to review the work in a new session and relay the verdict to the original session. How agents start and run automatically depends on your environment.

### Example request

> Follow BLINDLOOP.md to fix the product list's CSV export.
> When I export a filtered list, the CSV includes products that aren't on screen.
> Make the products and their order in the CSV match the list on screen. Keep the column names and filename unchanged.

The Checker applies a filter, exports the CSV, and compares it with the list on screen.

| Observation | Verdict |
|---|---|
| The products match, but the order is different. | **Return**. The request also specifies the order. |
| There is no test data to verify the filter. | **Hold**. Identify the data needed to run the check. |
| The products, order, column names, and filename all meet the requirements. | **Pass**. Stop here, even if a column picker might be useful. |

## How to run an independent review

Maker and Checker are roles. You choose how many agents to use and how to start them. What matters is **what the Checker knows at the outset**.

1. The Checker derives the expected outcome from the request, specifications, and primary sources, then inspects the actual deliverable.
2. After reaching a provisional verdict, the Checker reads the Maker's explanation and test results and compares them with its own observations.
3. After a return, the Maker and Checker can discuss what still stands in the way of the goal. The Maker applies what they learned. A new Checker reviews the revision without inheriting the conversation.

Even a separate agent may see the Maker's conclusions if it inherits the conversation history. If you cannot delegate with a separate history, start a new session and ask for a review using [CHECKER.md](CHECKER.md). Make sure the Checker can access the same version of the deliverable.

If independent review is unavailable, the AI reports what remains unverified and does not mark the work as passed.

## When work stops

- **The goal is met** — Work ends once the individual parts and the final deliverable as a whole meet the requirements.
- **Fixes have stalled** — The default limit is four returns per issue. Even before that limit, the AI asks for human input if attempts make no progress and no promising approach remains.
- **A human decision is needed** — The AI pauses affected work and asks before changing acceptance criteria or proceeding with publication or external delivery that you haven't authorized.

## Optional resources

To use a review module, name it in your request or existing specification. You can use modules without the templates.

> Follow BLINDLOOP.md to update the screen. Include modules/ui_review.md in the review.

| File | When to use it |
|---|---|
| `templates/CURRENT_SPEC.md` | You need a place to record the goal and acceptance criteria. |
| `templates/BOARD.md` | You need to carry unresolved issues and return counts across sessions. |
| `modules/ui_review.md` | You want a closer look at the actual interface and how it works for users. |
| `modules/whole_review.md` | You want a deeper review of the integrated result, for example before a release. |

## Scope and limitations

BlindLoop works best for tasks with verifiable outcomes, such as fixing bugs, implementing a specification, or checking a document against primary sources. During brainstorming, you may still be exploring what a good result would look like, so there may be no basis for a verdict yet.

BlindLoop is a set of Markdown instructions. Agent startup, conversation isolation, and access controls depend on your environment. Independent reviewers can still miss problems. Use your environment's permissions and approval features for high-impact actions such as publishing and deletion.

## License

[MIT License](https://github.com/BurnedEEL/BlindLoop/blob/main/LICENSE)
