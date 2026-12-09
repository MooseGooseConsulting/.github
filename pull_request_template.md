<!--
Read the opening prompts before editing. Check them again against the final diff.

Open the issue, spec, or original request. Identify who or what ordered this change (user request in main chat, issue #N, incident/alert, scheduled maintenance) and where the decision is recorded. Identify who experiences the problem or needs the capability, what triggered the work, and what changes for them. Find the exact plan you are executing; if it lives only in conversation, write its summary down. Open the closest authoritative repository goal, roadmap item, ADR, or non-goal. Find the passage this work advances or conflicts with, for both the local subsystem goal and the overall project goal. If the repo has no stated goal for it, use the task objective and surface any uncertainty about fit. For a behavior change, identify the non-negotiable invariants, safety rules, or design constraints every edit must respect, and the callers or readers of each value you change. Decide what is deliberately out of scope and what follow-up work remains.

Before making a consequential design choice, find the closest existing path. Compare reusing or extending it with the proposed change. When leaving the behavior alone is viable, compare the cost of doing that too. Ask which actual constraint changes the choice, such as a public API guarantee, deployment topology, data lifetime, or measured budget. Verify that constraint in code, docs, specs, APIs, hardware facts, live observations, policy, or a measurement. Record the cost of the chosen option and the assumption carrying the decision.

For a fix, reproduce the reported symptom on the base where feasible. For visible UI or a claimed performance change, capture the same interaction or workload you will rerun on the candidate. Save the input, relevant environment, and observation. If the candidate has already changed, use a clean checkout of the base. If you cannot reproduce the baseline, keep that limitation with the result.

Read the full diff against the PR base. Match changes to the original request, the plan you executed, and the contracts they touch. Record any deliberate deviation from the plan. Remove unrelated edits you introduced. Check changed tests for deleted or relaxed assertions. If one changes a promised behavior or hides a regression, fix it or surface the unresolved change with a permalink. Record edge cases not handled, paths not tested on live hardware, temporary workarounds, and known debt the diff introduces.

Pick a plausible failure for the requested behavior or affected contract. Run the smallest check through a supported entry point that would distinguish that failure from the expected result. Use the same scenario on base and candidate when the comparison is meaningful. If CI already covers it, inspect the actual assertion and run. If the check fails, fix and rerun or leave the failure visible. Recheck affected behavior after fixes.

Name the assumption that would most change the decision if false. If you can test it from your working environment, do, and report the result. Otherwise, mark it untested under Risks and gaps or ask it in Review pointer. Ask when the nearest alternative would be better, and check the first concrete case you can. If evidence favors the alternative, change course or surface the decision before handoff. Recheck the rationale against the implementation actually in the diff.

For changes to persistent data, deployment order, flags, permissions, or external contracts, trace one realistic failure to recovery. Check whether a code revert would leave data, messages, or config behind. If it would, identify the affected environment and the action needed to recover. Record the environmental assumptions, hardware/OS dependencies, rollout ordering, or conditions under which this code is expected to work. Check whether users or operators need a migration or release instruction.
-->

## Risks and gaps

<!--
Lead with a concrete finding or missing check if it could change the review decision. Name the behavior, the observed result or reason it was untested, and the consequence. Include evidence against the approach, the assumption it challenges, or the result that would make you switch. Be blunt: edge cases not handled, paths not tested on live hardware, temporary workarounds, and known debt introduced here. State the environmental assumptions, hardware/OS dependencies, rollout ordering, or conditions under which this code is expected to work, and the action operators must take. Add deliberate or risky deviations from the plan you executed and conditions for recovery where material. Remove the section when there is nothing material to report.
-->

[Signal or gap] — [what happened or remains unknown] — [consequence or decision it could change]

## Why this change

<!--
Who or what ordered this change (user request in main chat, issue #N, incident/alert, scheduled maintenance), and where is the decision recorded? Name the specific problem, document, failure, or conversation that triggered the work and what the user or operator gains. Link issues, PRs, logs, or docs. Link or summarize the exact plan you executed. State your understanding of both the local subsystem goal and the overall project goal, citing the specific repo goal, obligation, or non-goal, so reviewers can catch misalignment immediately. If the goal is implicit, name the task objective as such. Name the non-negotiable invariants, safety rules, or design constraints that shaped every edit, with the caller, file:line, or doc that holds them, and the readers of changed values you checked and did not. State what was deliberately left out of this PR and what follow-up work remains; this stops reviewers from demanding out-of-scope rewrites. Put partial fulfillment or a conflict with the repo’s direction under Risks and gaps.
-->

[Ordered by] — [user request in main chat, issue #N, incident/alert, scheduled maintenance] — [decision record link]

[Original trigger and observable outcome] — [subsystem goal and project goal, with source]

[Plan executed] — [link, or summary if it lived only in conversation]

[Invariant kept] — [non-negotiable invariant, safety rule, or design constraint, with file:line] — [readers of changed values checked, and any not checked]

[Deliberately left out] — [what and why] — [follow-up link]

## Why this approach

<!--
For a consequential choice, name the path taken, the closest viable alternative actually considered, and the specific constraint that separated them. Map the concrete changes in this diff back to the goals under Why this change, and explain why this approach was chosen over obvious alternatives. Link the deciding fact: the file, doc, spec, API, hardware fact, live observation, measurement, or ADR that told you this was the right approach. Name the cost or limitation accepted. If a person made the call, link where they decided. If the alternative won on something material, say what. If a finding or unverified assumption could reverse the decision, put it under Risks and gaps. A routine edit with no material choice needs only Why this change.
-->

[Chosen approach over the closest viable alternative] — [deciding constraint and source] — [trade-off accepted]

## Verification

<!--
For each result that adds information to the Checks tab or diff, show the scenario, what you observed, and one rerun command or direct evidence link. Show base and candidate observations when you ran both. Use the job or artifact for the relevant revision. Link long output, and keep the consequential result visible. Remove routine CI recaps, claims about quality, and empty sections.
-->

[Scenario] — [observed result, or base → candidate] — [permalink or exact rerun steps]

## Review pointer

<!--
Add a pointer only if the boundary, assertion, or decision would otherwise be hard to find. Link the changed line or test and name the concrete question it raises. Leave the reviewer free to decide which other files or checks are relevant. Remove the section if the diff makes the answer easy to find.
-->

[Permalink] — [specific question about the affected boundary]

<!--
Use the repo’s target branch, title style, template headings when required, reviewer routing, and issue-linking rules. Close an issue only when the diff delivers its full remaining scope. Stage the intended hunks and inspect the staged diff before committing. Preserve unrelated working-tree changes.

Check what the PR already shows before publishing. Remove green CI recaps, file inventories, checklist narration, and any repeated claim. Follow the repo’s draft and approval rules and check statuses on the current head. If you update the PR, refresh evidence invalidated by the latest diff and keep unresolved risks visible.
-->
