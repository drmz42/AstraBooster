# Independent review on meaningful risk

Load for auth, money, production, storage migrations, shared state, high-impact multi-file refactors or external integrations.

At High or Restricted risk an independent review is expected: start a **fresh** subagent (not a fork), so it does not see your reasoning, and keep at most 3 Claude subagents running at once. If no agent can be started, say so and label self-review. At Medium and Low risk skip it and write `independent review not needed: <reason>`.

Give the reviewer the original user objective, acceptance criteria, scoped diff, environment, check commands and factual check results; never your own conclusion that it works. Tell it to run the checks itself and try to disprove the result, and not to push, install, use sudo or touch anything outside the scope. Exclude credentials, customer information and irrelevant transcript material.

Ask for **reproducible violations**, not aesthetic preferences: broken requirements, hidden mocks, access-control flaws, silent failures, concurrency errors, regression and unsafe recovery.

Report findings as:
- Confirmed: severity, file/component, violated criterion, reproduction, proposed remedy.
- Hypothesis: what remains unobserved and a concrete safe check.
- No finding: exact scope inspected, not a blanket security guarantee.

Resolve significant confirmed findings and rerun affected tests; hand a fixed serious finding back to the reviewer. Loop limits are in section C of SKILL.md. If only self-review is available, label it self-review.
