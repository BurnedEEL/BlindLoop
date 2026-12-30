# Whole-system review

Use this optional module before a release or when combining changes to find inconsistencies that individual checks can miss. When the agreement calls for it, the Checker follows [CHECKER.md](../CHECKER.md) and reviews the version that will be handed over.

## Let the goal guide the scope

Use the request and primary sources to identify where users start and what outcome would meet their goal. Include areas beyond the immediate changes where the agreed conditions could be affected, such as features that share data or settings.

## Check the parts together

Use the checks below that apply to the deliverable and the agreed conditions.

- **Handoffs** — Feed the actual output of one step into the next. Check that values, formats, units, and ordering carry through as intended.
- **Existing behavior** — Try other user paths affected by the change and verify that required behavior still works.
- **Overall impact** — Even when each change meets its own requirements, check whether the combined result undermines the original goal or adds unnecessary work for users. If the whole deliverable meets the agreed goal and requirements, treat ideas for further reducing effort as Suggestions.
- **Distribution and references** — Check that the version users receive includes the required changes and that bundled documentation, links, and settings match it. After renames or moves, look for outdated references.

For example, filtering the product list and exporting a CSV might each pass separate tests even if the export never receives the filter selected on screen. Apply a filter in the actual interface, export the CSV from that view, and compare the products and their order with the list on screen.

## Verdict

Summarize the version, user paths checked, results, and supporting evidence. Give a verdict on the deliverable as a whole. If a path that affects acceptance remains unverified, use **Hold** and state what must be checked to reach a verdict. Individual passes alone cannot establish an overall pass.

After a fix, recheck the path where the issue occurred and any areas affected by the fix. Reuse valid results for the same version and conditions. If both an individual review and the whole-system review flag the same issue in one submission, count only one return.

An overall pass does not authorize publication or external delivery.
