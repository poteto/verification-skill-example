---
name: migrate-verification
description: Migrate an existing project's verification workflow to a behavior-level feature map across the whole application. Use when a developer asks for a full, reversible migration and a branch they can trial.
---

# Migrate verification

Work in the target application. Deliver a committed trial branch with a feature map, runnable checks, everyday agent instructions, and evidence. Investigate the whole agreed scope autonomously. A history sample is useful for testing the finished map. It cannot establish the scope of the migration.

## Establish the baseline

Read the target's contributor instructions and determine its current branch, exact commit, and working-tree state. Create a separate candidate branch from that commit. Use an isolated checkout if the current tree contains user work. On a requested follow-up, inspect and update the existing candidate. Keep the starting revision and any user edits intact.

Locate the verification entry points, CI selectors, fixtures, build profiles, and recent reports. Identify what checks actually ran on which revision. For critical guarantees whose verification path will change, capture comparable baseline observations. Reuse recorded results when the revision, inputs, and cases match. Record pre-existing failures and missing prerequisites.

## Account for the whole product

Follow actors and outcomes across the product docs, acceptance criteria, public entry points, contracts, and operational procedures. Cross-check the inventory against routes, clients, background jobs, persistence, integration adapters, and existing tests. Include only surfaces the project actually has. For a library, for example, the public API may be the entire user interface.

Walk back from each documented promise and supported entry point to the inventory. This catches omissions a review of the inventory alone will miss. A full migration accounts for each discovered area with a card or an explicit gap. Link the authority for each expected outcome. If sources disagree or leave an outcome unspecified, record what the system does today, which expectation needs a product decision, and any competing interpretations. Keep that question open while migrating the other areas.

## Build the map and wire it into daily work

Use the project's documentation conventions. Create one short index that maps typical changes to relevant cards. Group related behavior and use the [scenario card template](assets/scenario-card.md) where it helps. Include the normal entry point, prerequisites, reproducible commands or manual steps, and an observation that distinguishes success from a plausible failure.

For a shared contract, document the common check and the client-specific paths that could fail independently. For example, an HTTP read can prove which bytes a service returns. A change to the filter a browser submits also requires driving the form. Name the changes that warrant a broad regression and the cross-surface journeys to run for those changes.

Add a short pointer and usage instructions at the target's normal agent entry point. Tell future agents to select cards from the diff, exercise the affected paths, record actual outcomes, and update the card alongside changes to behavior. Reuse the project's established development and test commands.

## Audit the evidence in both directions

1. Start with each important promise. Find the test assertion, manual observation, or external acceptance step that would detect a violation. Trace it through the real entry point. A fixture can replace an external dependency at its boundary. Record what that leaves untested.
2. Start with the checks cited by the map and the existing verification suites. Identify the distinct failure each protects against. Check the cases actually executed, including parameters and skips where they matter. A passing job can omit a decisive test.
3. Repair demonstrated gaps in test selection, fixtures, or assertions. When sensitivity is uncertain, introduce a controlled wrong result in a disposable test environment. Observe the weak check pass, the stronger check fail for the intended reason, and the corrected case pass. Keep deliberate faults out of the candidate. Preserve distinct existing guarantees when consolidating checks.
4. Compare the old and new paths for critical guarantees whose verification changed. Use comparable inputs and name the decisive cases and outcomes. Keep the old path available where equivalent evidence is missing. Report any product defect exposed by the migration separately so that adopting or reverting the workflow stays independent of product fixes.

## Exercise the candidate and hand it over

From the normal agent entry point, replay verification selection against several contrasting real diffs from project history when available. Include a shared boundary and a narrow change if the project supports both. Compare the selected paths with the effects visible in each diff, run the relevant checks, fix routing misses, and retry. If history is sparse, use representative proposed changes and label them as such.

Commit the candidate and keep durable evidence using the [migration report template](assets/migration-report.md). Record the tested revision separately from any later report-only commit. Distinguish inspection, controlled execution, and live acceptance. For an unavailable boundary, report the nearest observation, its limits, and what would close the gap. Use only authorized environments and operations.

Give the developer the candidate checkout or branch, the starting branch and commit, the daily entry point, the report, and exact trial and return instructions for their checkout. Keep trial product changes on a branch off the candidate. Leave merging to the developer unless separately requested. If adopted, recommend keeping the migration in a separately revertible change and using the repository's ordinary revert process.
