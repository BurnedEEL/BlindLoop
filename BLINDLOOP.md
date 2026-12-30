# BlindLoop

Complete the requested work, have it independently verified, and stop when it meets the agreed goal.

The **Maker** produces the deliverable. The **Checker** independently decides whether it passes. Use the capabilities of your AI and working environment to plan, divide, delegate, and integrate the work. Choose how many agents to use and how to start them.

## 1. Establish what counts as done

Check the request and existing specifications for the following. If something is already clear, there is no need to restate it or seek approval again.

- **Goal and scope** — What must the work achieve? What is out of scope?
- **Requirements** — What observations would show that the goal has been met?
- **Acceptable trade-offs** — Which differences or compromises are allowed?
- **Authority** — What actions have you been authorized to take?

Adapt the approach as needed. Changes to the goal, scope, acceptance criteria, or authority require an explicit human decision.

## 2. Do the work needed

Before adding work, ask yourself, **“Which agreed condition would remain unmet or unverified if I skipped this?”** If there is none, skip it.

The Maker produces the deliverable and distinguishes what was actually verified from what remains unchecked. Make it possible for the Checker to trace what was checked, how, and with what result. Existing test results, diffs, and logs can serve as evidence.

## 3. Arrange an independent review

For each review, including after fixes, start a Checker in a fresh context following [CHECKER.md](CHECKER.md). Do not carry over conversation history or include earlier findings or verdicts in the initial briefing.

Start with the agreement, primary sources, the deliverable and its version, and any instructions or environment details needed to verify it. Keep the Maker's conclusions, rationale, and test results separate until the Checker has reached a provisional verdict.

If independent review is unavailable, say so and identify what still needs checking. A self-check alone cannot establish a pass.

## 4. Act on the verdict

- **Pass** — Check the conditions for overall completion.
- **Return** — If the cause or remedy is unclear or the problem persists, the Maker and Checker discuss what stands in the way of fulfilling the original request and its intent. Fix what is necessary to meet the agreed conditions and recheck the affected areas.
- **Hold** — Supply missing materials or arrange a suitable verification environment if you have the authority to do so. If a human decision is needed, explain what would allow work to resume.

Even when the overall verdict is Hold, you may address Blocking findings that can be fixed independently of the open questions. Count a return only for issues you proceed to fix in that case.

Leave optional improvements out of the work unless a human selects them.

The Maker carries forward lessons from previous attempts and discussions, along with the return count for each issue. Unless otherwise agreed, allow **up to four returns per issue**. If another return would be necessary, stop work on that issue and tell the human what you tried and what remains unresolved. Carry the count forward across changes of assignee, task name, or session.

## 5. Know when to ask a human

Pause the affected work and ask for the decision you need in the following cases. Unaffected work may continue.

- The agreement needs to change, or conflicting or missing information leaves the scope or acceptance criteria unclear.
- Repeated attempts have made no progress and there is no promising new evidence or approach, regardless of the return count.
- You lack explicit approval for the specific action and target when publishing, sending material externally, deleting beyond routine edits, or changing BlindLoop's review or stopping rules.
- The outcome of an external action is unknown and you cannot verify whether it took place. Never repeat the action just to find out.

## 6. Verify the whole and finish

Individual parts can all pass while the combined result still falls short. The Checker evaluates the version to be handed over against all requirements for the deliverable as a whole. For a task spanning several screens, for example, verify that a user can complete it from start to finish.

If the agreement or deliverable changes, revisit affected verdicts. There is no need to repeat checks already completed on the same version under the same conditions.

Once all requirements are met and no open question affects acceptance, briefly report the deliverable, verification results, and remaining limitations. Then stop.
