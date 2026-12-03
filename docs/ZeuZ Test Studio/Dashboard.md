---
sidebar_position: 17
id: dashboard
title: Dashboard
---

import MetaCard from '@site/src/components/MetaCard/';

The **Dashboard** shows how testing is going in the selected workspace. It has five views: **Overview**, **Release readiness**, **Stability & failures**, **Coverage & speed**, and **Team**. Each view arranges its numbers, charts, tables, and lists in cards.

<MetaCard
difficulty="🟢 Easy"
lastUpdated="3 Dec, 2026"
/>

## Why it matters / Use cases

- **Decide whether a release is ready**: See how many test cases pass, fail, or have never run.
- **Find what broke**: See which tests started failing, which were fixed, and which keep changing result.
- **Plan test maintenance**: Find features with gaps in coverage and tests that are getting slower.
- **Share results**: Export a view, or create a health report for people who don't use Test Studio.

## Prerequisites

- Sign in to Test Studio and select the workspace you want to review.
- The workspace needs at least one test run. Without one, the Dashboard shows **No test runs yet** and a link to go to your tests.

## Open the Dashboard

1. Select the workspace you want to review.
2. Open **Quality** in the top navigation and select **Dashboard**.
3. Check the dates and run count under the page title.
4. Select a view.

Test Studio opens on the Dashboard unless you choose a different start page in **Settings → Appearance**.

## Choose what the Dashboard covers

| Control | What it does |
| --- | --- |
| **Branch** (top bar) | Limits the results to the selected branch. |
| **Period** | **Today**, **Last 7**, **14**, **30**, or **90 days**, **Last 6** or **12 months**, or **All time**. The default is **Last 30 days**. |
| Date range under the title | Opens a calendar. Pick a start and end date, then apply them to use custom dates. |
| **Select milestone** and **Select version** | Limit the **Release readiness** view to a release. These appear only in that view. |
| **Refresh** | Reloads the results. |

The period and branch apply to every view. The Dashboard remembers your period, view, milestone, and version on this device.

The icon buttons beside the period menu are **Refresh**, **Export report**, **Health report**, and **Customize**.

## Overview

![Dashboard Overview showing headline numbers, pass rate over time, and results over time](/img/zeuz-test-studio/dashboard/overview.jpg)

**Headline numbers** includes:

| Metric | What it measures |
| --- | --- |
| **Pass rate** | The share of passed results among fixed (scripted) test results. Results from tests that ran an AI agent step are not included. |
| **Runs** | Finished runs in the period. |
| **Failed runs** | Runs with at least one failing test. |
| **Flaky tests** | Fixed tests that both passed and failed in the period. |
| **Agent tests** | Test case executions that ran an AI agent step. |
| **Average run time** | How long a run takes on average. |
| **Tests exercised** | The share of test cases in the repository that ran in the period. This appears when the workspace has a test repository. |

Except with **All time**, the numbers are compared with the previous period.

Below the headline numbers:

| Cards | What they show |
| --- | --- |
| **Pass rate over time**, **Results over time** | How test results moved across the period. |
| **Results by feature**, **Run results** | Test results for each feature, and whole runs by outcome, such as passed, failed, or stopped. |
| **What changed** | Tests that started failing, were fixed, or still fail, and new tests. |
| **How the cases run**, **Where the cases are**, **Coverage by feature** | Test cases by latest result and by feature. |
| **Common failure reasons**, **Most failing tests** | Why tests fail and which fail most often. |
| **Speed changes**, **Slowest tests** | Tests that got slower or faster, and tests that take longest. |
| **Every test** | Every test case with its latest result. |
| **Recent runs** | The newest runs with their results. |

In **Where the cases are**, each block is a feature. Its size shows the number of test cases and its shade shows the pass rate. Select a block to list its test cases.

## Release readiness

![Release readiness view showing passing test cases over time and progress to 100 percent](/img/zeuz-test-studio/dashboard/release-readiness.jpg)

Use this view to see where every test case stands for a release. Select a milestone, a version, or both. The view shows:

- **Passing test cases over time** and a summary of passing, failing, and never-run test cases.
- A weekly comparison and **Progress to 100%**.
- What changed, coverage by feature, the most failing tests, and tests not run.

To see a projection, select a milestone that has an end date. A projection is an estimate, not a result.

## Stability & failures

![Stability and failures view showing tests failing on their latest result and common failure reasons](/img/zeuz-test-studio/dashboard/stability.jpg)

The view shows:

- **Tests failing on latest result**, with each test's recent results.
- **Common failure reasons**, **Status changes**, and **Failures by feature**.
- **Flaky tests** and **Most failing tests**, including each test's last error.
- **Pass rate by feature over time**: a heatmap. An empty cell had no result.

### App and service stability

Set the period to **All time** to see **Apps and services** at the bottom of the view. It marks apps and features with states such as **Unsteady**, **Stable**, **Not enough runs**, or **No tests**. **Needs attention** lists the features to look at first. This section reads the **last 10 runs** in each environment.

## Coverage & speed

![Coverage and speed view showing run time, slowest tests, speed changes, and execution coverage](/img/zeuz-test-studio/dashboard/coverage-speed.jpg)

Use this view to see how large the suite is, what ran, and how long it takes.

- **Average run time over time**, **Slowest tests**, and **Speed changes**.
- **Test execution coverage**: how many test cases ran at least once, and the average test time.
- **Coverage by feature**, **Suite growth**, and **Where the cases are**.

**All time** has no previous period, so there is nothing to compare test times with.

## Team

![Team view showing contributors, test ownership, and run results by person](/img/zeuz-test-studio/dashboard/team.jpg)

Use this view to see progress for each person.

- **Team progress**: contributors, test cases owned, passing cases, and failing cases that need attention.
- **Test ownership**: each owner's test cases, their latest results, and when the owner was last active.
- **Run outcomes by person** and **Run summary by person**.

## Export and share

### Export a view

1. Open the view you want to share.
2. Click **Export report**.
3. Select **Web page (HTML)** or **Download PDF**.

The button is unavailable while the results are loading. The export contains the view that is open.

### Create a health report

Click **Health report** to prepare a one-page summary of how each app and service is doing, for readers who don't use Test Studio. It starts with your workspace, branch, and dates. A person must approve the report before it can be shared.

### Customize a view

1. Open the view and set the period and branch.
2. Click **Customize**. Test Studio opens an unsaved copy in **Reports**.
3. Edit, add, remove, or reorder sections.
4. Click **Save** to keep the report.

See [Reports](./Reports.md) for editing options.

## Guidance for AI agents

State the workspace, branch, period, and view you used. Report test pass rates separately from run results, and note that the pass rate leaves out agent test results. Treat a release projection as an estimate. Confirm the cause of a failure in Run History before drawing a conclusion.

> In Testing Workspace, review the Dashboard Stability & failures view for main over the last 30 days. List the status changes and the flaky tests, then inspect the most recent failed run. Keep the review read-only.

## FAQs / Troubleshooting

<details>
<summary>Why is a run missing from the Dashboard?</summary>

Check in **Run History** that the run has finished. Then confirm the workspace, the branch in the top bar, and the period. In **Release readiness**, also check the milestone and version. Click **Refresh**.

</details>

<details>
<summary>Why does the pass rate differ from the run results?</summary>

**Pass rate** counts individual fixed test results. Run results count whole runs, and one failing test makes the run a failed run.

</details>

<details>
<summary>Where is Apps and services?</summary>

Open **Stability & failures**, set the period to **All time**, and scroll to the bottom of the view.

</details>

<details>
<summary>Why did my customized report disappear?</summary>

**Customize** opens an unsaved copy. Click **Save** before you leave the editor.

</details>
