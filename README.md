# Feature Map Migration

Give your coding agent one assignment to migrate an existing project to scenario-based verification. You get a trial branch with a feature map for the whole application, checks tied to product behavior, and a report of what the agent could verify.

A **feature map** tells the next agent which user journeys a change can affect, how to exercise them through the application's normal entry points, and what outcome to observe. For example, a report download can succeed while its CSV contains the wrong category. A card for filtered exports tells the agent to read the downloaded rows and compare them with the requested filter.

## Start from your application's repository

Open the project you want to migrate in your coding agent. Give it the following assignment. The agent needs access to this skill and its two linked templates, plus a writable Git checkout of your project. If it works offline, give it a local copy of the [skill directory](skills/migrate-verification) and substitute its path for the URL.

```text
Use the migration skill at https://github.com/ruslanovich/verification-skill-example/blob/e153b41446616869133fc798198280190a8d7cd7/skills/migrate-verification/SKILL.md and its linked templates.
Migrate this entire project to scenario-based verification on a separate branch.
Inspect the product, build its feature map, check that the tests detect the failures they claim to cover, and connect the map to the instructions agents already use.
Give me the branch, the evidence, any unresolved product decisions, and instructions for trying or undoing the migration. Leave adoption to me.
```

## What arrives on the branch

- **A project-specific feature map.** A short index routes a change to the relevant cards. Cards cover the project's actual clients, APIs, workers, storage, and integrations where applicable.
- **An entry point for everyday work.** The project's existing agent instructions direct future agents to the map. A change to a shared contract also leads them to the affected client paths.
- **Checks and a migration report.** The report identifies the baseline, lists the checks that ran, shows which guarantees they protect, and names any untested boundaries. A missing integration or an unresolved product expectation stays visible.

## Try it, refine it, or roll it back

Start a trial branch from the migration candidate and give an agent an ordinary development task. Let it find the checks from the repository instructions. Inspect which path it exercised and whether the evidence answers the user's question. If it missed a boundary, describe the miss and have the agent correct the migration branch and repeat that case.

To adopt the workflow, merge the migration separately from trial feature work. To decline it, return to your original checkout. After adoption, the migration can be reverted through your project's usual revert workflow. The handoff includes the actual branch names and base commit.

## Where the approach comes from

Lauren Tan's [verification-skill-example](https://github.com/poteto/verification-skill-example) shows how to drive a running desktop build through user-visible paths and collect evidence. The fictional [Atlas skill](.cursor/skills/verify-atlas/SKILL.md) and its [large feature map](.cursor/skills/verify-atlas/references/features/README.md) are preserved here. The upstream example documents its driver commands and omits the driver implementation.

This fork adds the migration procedure for an existing application, including server-side and cross-client behavior, checks of the test suite itself, and a reversible trial.
