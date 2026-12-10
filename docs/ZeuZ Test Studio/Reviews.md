---
sidebar_position: 17.2
id: reviews
title: Reviews
---

import MetaCard from '@site/src/components/MetaCard/';
import DocScreenshot from '@site/src/components/DocScreenshot/';

**Reviews** is where a person checks that a test proves the behavior it claims to check. Open a test to read its steps alongside the evidence from its latest published run, then mark it verified or send it back with a note. A test can be verified only when that run passed on the current version of the test, and verification applies to that version and the steps and data it uses.

<MetaCard difficulty="🟢 Easy" lastUpdated="9 Dec, 2026" />

## Why it matters / Use cases

- **Check a new test** by comparing its steps and run evidence with the behavior it should prove.
- **Recheck a changed test** when someone edits the test, a shared step it uses, or its data.
- **Send actionable feedback** so a teammate or an AI agent knows what to fix before publishing another run.
- **See where reviews are needed** using the Queue and Insights for your branch.

## Prerequisites

- Sign in to Test Studio and select a workspace with a test repository. Check the branch before reviewing.
- To mark a test verified, its latest published run must pass, match the current test files, and record which versions of those files it ran. Publish a fresh run with the current ZeuZ SDK if the latest one is missing, failed, or out of date.
- Review decisions require a signed-in person with workspace write access and permission to manage reports. AI agents can read review status and notes, revise tests, and publish evidence.

## Open the review queue

1. Open **Quality → Reviews** and check the branch below the page title.
2. In **Queue**, use **To review** for suggested work or **All tests** to find a verified test or one still waiting for a fix. Filter by feature or choose **Reviewed by me before** to narrow the list.
3. Select a test to open it. **Start review** starts with the first eligible test in the filtered queue. If the summary shows that a shared file changed, **Review these** opens the affected tests.

The screenshots show sample bookshop data.

<DocScreenshot src="/img/zeuz-test-studio/reviews/queue.png" alt="Reviews queue for the main branch of the sample bookshop, showing feature filters, suggested tests, and Start review" />

In **All tests**, each row shows its current review status. In the bookshop example, **Sign in** is verified and **Pay at checkout** has changes requested.

<DocScreenshot src="/img/zeuz-test-studio/reviews/all-tests.png" alt="All tests selected in the Reviews queue, showing five sample tests with Verified, Changes requested, Changed since verified, and Not verified statuses" />

| Queue label or status | What it means |
| --- | --- |
| **Fixed after a note** | The test changed after someone requested changes. Read the note and check whether the new run addresses it. |
| **Changed since verified** | The test or a file it depends on changed since verification. Review the changed version with a current run. |
| **Never reviewed** | The test is new to the review queue. |
| **Changes requested** | A person sent the test back with a note. Use **All tests** to find it while the requested changes are pending. |
| **Needs a run first** | The test has no published run yet. A failed run, an older run, or a run without file information can also block verification. Read the reason on the row or in the review. |
| **Verified** | A person verified the version of the test currently on the branch. |

You can also open **Review** from an eligible line in **Coverage** or use the review status control on a test case or in **Run History**. [Coverage](./Coverage.md) · [Test Cases](./Test%20Cases.md) · [Run History](./Run%20History.md)

### How this works

Select **How this works** in the upper-right corner of **Reviews** to expand the help panel. Select it again to collapse the panel.

<DocScreenshot src="/img/zeuz-test-studio/reviews/how-this-works.png" alt="The expanded How this works panel on Reviews, showing How a review works, Why a test is in the queue, and two copyable prompts under Ask your agent." />

- **How a review works** explains how to inspect a test beside its run evidence, verify it or request changes, and recognize when a test needs another review.
- **Why a test is in the queue** explains common labels, including **Never reviewed**, **Changed since verified**, and **Needs a run first**.
- **Ask your agent** offers two copyable prompts. Select a prompt to ask your agent to address review notes or publish fresh runs for tests waiting on evidence. Use **Set up your AI agent** if you still need to connect one.

## Inspect the test and run evidence

1. Read **This test checks** when the test is linked to a Coverage line. If there is no line, use the test's intended behavior as your reference.
2. Select steps in the timeline. **This step** shows the selected step's screenshot or logged output when available. Use **Log** for the test log, **Recording** for a saved recording, or **Files** for artifacts when those tabs are available. Select the dated run result to open its report.
3. Check that the steps exercise the behavior and assert the expected result. For a changed test, inspect the steps marked **Changed** and use **Show what changed** where available. For a test sent back earlier, check the previous note against the new evidence. Use **Earlier reviews** to see past decisions.
4. Choose **Full page** if you want to open the review outside the dialog.

<DocScreenshot src="/img/zeuz-test-studio/reviews/evidence.png" alt="Catalog test review with the Coverage statement, passing run, step timeline, logged API response, and decision buttons" />

In this example, **List the books** logged a successful response containing 12 books. Before verifying, check that the test asserts the expected catalog content and that the evidence fits the claim. A passing API call can support a catalog API check. A claim about what shoppers see on the page also needs evidence from the shopper's view.

## Record your decision

- **Mark verified** appears when the latest published run passed and recorded the current versions of the test files. Select it once you have checked that the test and its evidence support the claimed behavior. Changes to the test, its shared steps, or its data can return it to the queue for another review.
- Select **Request changes** when the test needs work. You can send it back even if its latest run failed or it has never run. In **What needs to change**, name the step or assertion and describe the result you expect. Select **Send** to save the note.

<DocScreenshot src="/img/zeuz-test-studio/reviews/request-changes.png" alt="Request changes form with a note asking the author to verify that catalog titles are visible to the shopper, plus Cancel and Send buttons" />

When working through the queue, a saved decision moves you to the next review if one remains. Use **Previous** and **Next** to move between tests. Outside text fields, press **V** to verify, **C** to open the request form, and **N** to go to the next test.

If a newer run arrives while you are reviewing, read the refreshed evidence before submitting a decision. If **Mark verified** is unavailable, read the reason in the review and arrange a fresh published run of the current test.

## Track review progress

Open **Insights** and select **30 days**, **90 days**, or **1 year** to set the history window. The **Verified** and **Waiting for review** cards show the current counts for the selected branch. **Review time waiting** estimates how much active review work remains. **Typical review** is the median time reviewers spent verifying a test during the selected window.

### Tests in total and tests verified

<DocScreenshot src="/img/zeuz-test-studio/reviews/insights.png" alt="Reviews Insights with the 90-day window selected. The chart ends at 9 total tests and 5 verified tests, and the summary shows 4 waiting for review." />

- **Tests** (blue) counts all tests on the branch at each point, including tests without a published run.
- **Verified** (green) counts tests whose versions at that point had been verified by a person. A test can leave this count if the test, a shared step, or its data changes.

Each past point shows the last recorded count for that week. The point for the current week shows the latest counts. The gap between the lines is how many tests still need verification, including any that need a passing run first. In the bookshop example, the last point shows **9 tests** and **5 verified**, leaving **4 waiting for review**.

### Features

Use **Features** to see which product areas still need verification and who has reviewed them. Switch between **Treemap**, **Tree**, and **Grid**.

#### Treemap

Each block shows verified tests out of the feature's total. For example, Checkout has **1 of 3 verified**, so two tests still need verification. Set **Size by** to **Tests** or **Time to verify**. Set **Colour by** to **Verified share** to compare progress or **Main reviewer** to see who reviewed each feature most in the selected window. Select a block and choose **Review these** to open its filtered queue.

<DocScreenshot src="/img/zeuz-test-studio/reviews/features.png" alt="Treemap overview of several sample apps, with blocks sized by test count and coloured by verified share. The legend ranges from None verified to All verified." />

#### Tree

Expand a feature to see its subfeatures and tests. Compare **Verified**, **To verify all**, **Waiting now**, and **Reviewers** across rows. Select an individual test to open its review.

<DocScreenshot src="/img/zeuz-test-studio/reviews/features-tree.png" alt="Tree selected in Features, showing several sample apps and their verification counts, review times, and reviewers. The Bookshop Shop row is expanded to show Cart and Checkout." />

#### Grid

Read across a feature's row to see how many reviews each listed reviewer recorded in the selected window. Darker cells show more reviews. In the example, two people reviewed Cart, while one person recorded all three Checkout reviews.

<DocScreenshot src="/img/zeuz-test-studio/reviews/features-grid.png" alt="Grid with features as rows and reviewers as columns. Checkout shows three reviews by demo.tester and the Only one reviewer label." />

### Reviewers

Below **Features**, **Reviewers** shows who recorded review decisions in the workspace during the selected time window. Each row shows the person's total reviews, how many of those decisions requested changes, and when they last reviewed a test. If they verified any tests during that window, the row also shows their typical active time per verification.

<DocScreenshot src="/img/zeuz-test-studio/reviews/insights-reviewers.png" alt="Reviewers panel with three sample reviewers, showing review counts, change requests, typical verification times, last review dates, and the Never asked for changes and Not active lately badges." />

For example, **6 reviews · asked for changes on 2 · about 4 min each** means the person recorded six decisions, requested changes twice, and typically spent about four minutes on a verification. **Never asked for changes** appears after five or more reviews with no change requests in the selected window. **Not active lately** means the person's last review was more than 28 days ago.

## Work with an AI agent

On **Reviews**, expand **How this works**. Under **Ask your agent**, copy the prompt to fix tests with review notes or the prompt to run and publish tests that need fresh evidence. Paste it into your connected agent. [Onboarding option](./Onboarding%20option.md)

If you are the agent, work from the bound ZeuZ test repository:

1. Confirm the workspace and branch. Run `python -m zeuz coverage status` to refresh the server status and review notes. Then run `python -m zeuz next` to find work such as `changes-requested` or `needs-run`.
2. Read the review note, the behavior the test is meant to prove, and the relevant test code. Fix the named step or assertion, checking whether edits to shared steps affect other tests.
3. Make the revised test available on the branch being reviewed. Run the current version with `python -m zeuz run <test path>` and publish its evidence with `python -m zeuz publish --summary summary.md`. Substitute the real test path and summarize the behavior checked and the result. If it fails, use `python -m zeuz why` to inspect the evidence and report the blocker.
4. Tell the reviewer which test changed, how you addressed their note, and where to find the published run. The person records the next decision in **Reviews**.

## FAQs / Troubleshooting

<details>
<summary>Why does Reviews still say “Needs a run first” after I ran the test?</summary>

Publish the local result to Test Studio. Check that the report appears in **Run History** for the same workspace and branch, then reopen the review. If you use an AI agent, ask it to run and publish the specific test. [Run History](./Run%20History.md)

</details>

<details>
<summary>What if the latest run did not record the test's files, or ran an older version?</summary>

Run the current version from the bound test repository on the branch you are reviewing. Use the current ZeuZ SDK so the new run records which files it used. Publish the new run and reopen the review to check its evidence.

</details>

<details>
<summary>Why is Mark verified missing after a failed run?</summary>

Verification requires a passing latest run of the current test. Open the linked report to find the first failed step and its evidence. Use **Request changes** to describe what the author needs to address, then review a fresh passing run once it is published.

</details>

<details>
<summary>What does “This test is not on the list yet” mean?</summary>

The test has no linked Coverage line. You can still review and verify it when its latest run meets the requirements. To track the behavior in Coverage, link it to a line in the test repository's coverage list. [Coverage](./Coverage.md)

</details>

<details>
<summary>Why did a verified test come back to the queue?</summary>

A change to the test, a shared step, or its data can invalidate verification. Look for **Changed since verified**, inspect the changed files, and review a passing run of the updated version.

</details>

<details>
<summary>What should I do if the review says a newer run exists?</summary>

Reload the review, inspect the newer run's evidence, and then record your decision. If the newer run failed, use **Request changes** to describe the problem.

</details>

<details>
<summary>Why can I see a review but cannot save a decision?</summary>

Sign in interactively with workspace write access and permission to manage reports. An AI agent can read review status and notes, but a signed-in person records the decision in Test Studio.

</details>

## Related guides

- [Coverage](./Coverage.md) for deciding which behaviors belong on the list and seeing which have reliable, verified tests.
- [Test Cases](./Test%20Cases.md) for finding test definitions and source.
- [Run History](./Run%20History.md) for opening published results and their evidence.
