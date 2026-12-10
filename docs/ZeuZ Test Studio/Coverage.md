---
sidebar_position: 17.1
id: coverage
title: Coverage
---

import MetaCard from '@site/src/components/MetaCard/';
import DocScreenshot from '@site/src/components/DocScreenshot/';

**Coverage** shows what your product must do, one sentence per line, and which lines have tests that pass reliably and have been verified by a person. Use it to find must-work behaviors that still need a test, a fresh run, a fix, or human verification.

<MetaCard difficulty="🟢 Easy" lastUpdated="8 Dec, 2026" />

## Why it matters / Use cases

- **Prioritize testing**: Use the **Must work** filter to see which essential behaviors still need a test, a published result, or verification.
- **Investigate a release gap**: Open a failing line to see what failed, or open a passing line to see whether its current test has been verified.
- **Agree on what to test**: Review proposed lines with the team and decide which behaviors belong on the list and which must work.
- **Hand off a specific task to an AI agent**: Copy a request from a line that needs a test or a run so the agent knows exactly which behavior to check.

## Prerequisites

- Sign in to Test Studio and select a workspace with a test repository. Check that you're on the branch you want to review.
- For populated coverage, the selected branch needs a `features.toml` feature map and a `coverage.toml` list for each feature you want to track. If those files are missing, you can still open Coverage and use its setup prompt.
- To create or update lists with an AI agent, connect the agent to the ZeuZ test repository and give it access to the application code. [Onboarding option](./Onboarding%20option.md)
- For a line to reach **Covered**, a person must accept it in **Coverage**, its linked test must have reliably passing published results, and a person must verify the current test in **Reviews**.

## Open Coverage

1. Sign in to Test Studio and select the workspace and branch you want to review.
2. Open **Quality** in the top navigation and select **Coverage**.
3. Check the branch below the page title. Coverage reads the feature map and lists from the selected branch of the workspace's test repository.

If the branch has no feature map or lists, use **Start your must-work list** to copy a prompt for your AI agent. If a single feature shows **No list yet**, use its copy prompt to ask for a list for that feature.

### How this works

Select **How this works** in the top right of the Coverage page to expand the help panel. Select it again to collapse the panel.

<DocScreenshot src="/img/zeuz-test-studio/coverage/how-this-works.png" alt="Expanded How this works panel showing where the list comes from, what each status means, and three prompts under Ask your agent" />

- **Where the list comes from** walks through the workflow. An agent reads the application code and writes a list for each feature in the test repository. A person answers **Yes** or **No** on Coverage. The agent writes and runs tests for accepted lines, and a person verifies the tests in **Reviews**.
- **What each status means** gives a quick reference for **Covered**, **Not verified**, **Failing**, **Not tested**, and **New** while you read the list.
- **Ask your agent** provides three ready-to-copy prompts. Use the first to map the product and start a list for its most-used feature, the second to build and publish tests for accepted lines that need them, or the third to investigate failing tests and identify application problems.

Select **Copy prompt** on the relevant card and paste it into your AI agent conversation. If your agent is new to ZeuZ, select **Set up your AI agent** from the panel.

## Read the summary and find a gap

The screenshots use Test Studio's sample bookshop data.

<DocScreenshot src="/img/zeuz-test-studio/coverage/overview.png" alt="Coverage on the main branch of the sample bookshop, showing one of five must-work lines covered, two lines waiting for an answer, and coverage by feature" />

- **Must work** shows the priority lines. **Everything** includes accepted lines across the list. The summary counts accepted lines in the selected scope. New proposals are visible while they wait for a decision and stay out of the total.
- Choose a status in the summary to filter the list. If the feature strip is visible, select a feature to jump to its section. Expand the feature to see its lines and subfeatures.
- Expand a line to see **Has a test**, **Passed last run**, **Passes reliably**, and **Verified**. The available action depends on what is missing.

| Status | What it means | What to do |
| --- | --- | --- |
| **Covered** | The linked test evidence passes reliably and a person verified the current test content. | Expand the line to see its evidence. |
| **Not verified** | The test passes, and the current version still needs a person's verification. | Select **Review** when available. If a fresh run is needed, ask your agent to run the test and publish the result. |
| **Failing** | A linked test failed or has a history of unreliable results. A recent failure can keep a line here even after a passing run. | Select **See what failed** when available to open the evidence. |
| **Not tested** | There is no linked test, or the linked test has no recorded run. | Use **Copy request for your agent** to request the missing test or a run. |
| **New** | A proposed line is waiting for a person's answer. | Read the sentence and choose **Yes** or **No**. |

<DocScreenshot src="/img/zeuz-test-studio/coverage/status-examples.png" alt="Bookshop Coverage list with five status examples. The expanded lines show Review for Not verified, See what failed for Failing, a Waiting badge for New, four completed checks for Covered, and Copy request for your agent for Not tested." />

In the bookshop example, adding a book to the cart is **Covered**. Buying a book is **Not verified** even though the test passed. The Dashboard's **Coverage & speed** view answers a different question by counting which cases ran during its selected period. [Dashboard](./Dashboard.md)

## Decide which lines belong on the list

1. Find the lines waiting for your answer. Choose **Decide one by one** to go through them, or answer on an individual row.
2. Read the behavior and check its **Must work** designation. For a changed line, compare the previous wording or priority with the proposal.
3. Choose **Yes** to accept the proposal or **No** to decline it. Use **Yes to all** on a feature after reviewing all of its pending lines.

<DocScreenshot src="/img/zeuz-test-studio/coverage/decisions.png" alt="Decide one by one on the Coverage page, showing a proposed bookshop behavior and Yes and No controls" />

An accepted line counts with its accepted priority. If an agent changes an accepted sentence or its **Must work** flag, Test Studio asks you to look again. The accepted priority stays in effect until you accept the change.

## Verify the test in Reviews

Accepting a line confirms the behavior belongs on the list. Verifying a test confirms that the code and run evidence check that behavior.

Open **Review** from the line when available, or open **Quality → Reviews**. Inspect the test and its run evidence against the sentence. Verify it if the evidence supports the behavior. Request changes if the test needs work, and describe what is missing. After the agent revises the test, ask for a fresh published run before reviewing it again. A change to previously verified test content can require verification again.

See [Reviews](./Reviews.md) for what to inspect and how to record a decision.

## Use Coverage as an AI agent

Work from the bound ZeuZ test repository. Confirm the workspace and branch before reading server status or publishing results.

1. Use `python -m zeuz coverage show` to inspect local lists and test folders. Use `python -m zeuz coverage status` for server-side status, decisions, and review feedback. Use `python -m zeuz next` to find pending work.
2. For a new list, read the application code named in `features.toml`. Start with the feature's main user journey. Write a short, observable statement for each behavior in that feature's `coverage.toml`.
3. Run `python -m zeuz check` and push the list to the bound branch. Tell the user which proposed lines need their answers.
4. For an accepted line that needs a test, use its exact line name as the case folder. Run that folder with `python -m zeuz run tests/<feature path>/<line name>` (substitute the actual path and quote it if needed). Use `python -m zeuz why` to inspect failures and `python -m zeuz publish --summary summary.md` with a summary of what ran and what happened.
5. Report which lines are covered, failing, not tested, or waiting for verification. Leave line decisions and test verification to a person in Test Studio.

### Example coverage list

```toml
# tests/shop/checkout/coverage.toml
version = 1
read_at = "4f9947b6e0c1"

[buy_a_book]
says = "A shopper can buy a book"
must_work = true
found_in = ["shop/checkout.py"]

[declined_card]
says = "A declined card is refused with a clear message"
kind = "mistakes"
```

`buy_a_book` links to a case file directly inside `tests/shop/checkout/buy_a_book/`. Use an application commit you actually inspected for `read_at` and application-relative paths for `found_in`. Keep line names stable because renaming a line changes the folder Test Studio uses to find its test. Write one behavior per line, up to 200 characters. The default kind is `works` and `must_work` defaults to `false`.

### Keep the list current

If `python -m zeuz next` reports that a list is out of date, review the changed application files and revise the lines they affect. Set `read_at` to the application commit you reviewed. For an existing case marked **Not on the coverage list**, read what the case checks and add a line named after its existing folder. When someone declines a proposal, remove it from the list. When someone requests test changes, use the review note to fix the test and publish a fresh run for another look.

## Related guides

- [Onboarding option](./Onboarding%20option.md) for connecting an AI agent and getting to the first test.
- [Test Cases](./Test%20Cases.md) for exploring cases and their source.
- [Run History](./Run%20History.md) for inspecting published runs and failure evidence.
