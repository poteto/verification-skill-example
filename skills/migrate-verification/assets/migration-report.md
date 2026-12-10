# Verification migration handoff

**Candidate** _branch and checkout_

**Started from** _original branch and base commit_

**Tested revision** _commit containing the tested map, instructions, and checks_

**Start everyday work at** _link to the agent entry point and map_

## Scope and evidence

List each product area, including uncovered and blocked areas. Split a row when two paths need different evidence.

| Area and promise | Card and entry point | Check actually run and observed result | Evidence or gap |
| --- | --- | --- | --- |
| _behavior and source_ | _card and path_ | _case, profile, observed value, or reason it could not run_ | _report or missing boundary_ |

## What changed in verification

For each critical guarantee whose check changed, record the baseline revision and result, candidate command and result, comparable inputs, and the failure the check detects. Summarize any controlled fault and the result after restoring the correct input. Identify pre-existing failures and any old checks retained pending equivalent evidence.

## Trial results

Record the historical diffs or proposed changes used to try the map, the paths selected, any misses, and the outcome after correction. List unresolved product decisions and the evidence or access needed for each blocked boundary.

## Try, refine, or return

Give commands using the actual candidate, trial, and starting branch names. Account for the checkout in which each command runs. Explain where to apply feedback, how to return to the original checkout with trial work saved, and how to revert a separately merged migration under this project's merge policy.

## Example evidence entry

Illustrative entry from a fictional reporting service. Replace it with observations from the target project.

| Area and promise | Card and entry point | Check actually run and observed result | Evidence or gap |
| --- | --- | --- | --- |
| Export uses the requested category | Filtered exports, HTTP download | With category A selected, the response was 200 and both expected A rows appeared in the downloaded CSV. A controlled substitution of B still passed the old status check and failed the new row assertion. | Controlled HTTP run. Browser filter submission needs a separate form exercise. |
