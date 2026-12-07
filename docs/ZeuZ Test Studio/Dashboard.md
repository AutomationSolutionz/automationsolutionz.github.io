---
sidebar_position: 17
id: dashboard
title: Dashboard
---

import MetaCard from '@site/src/components/MetaCard/';
import DocScreenshot from '@site/src/components/DocScreenshot/';

The **Dashboard** summarizes testing in the selected workspace and branch. Its five views—**Overview**, **Release readiness**, **Stability & failures**, **Coverage & speed**, and **Team**—help you review results, check release readiness, investigate instability, find execution gaps and slow tests, and see who owns and runs the tests. Open the underlying run in **Run History** when you need the recorded steps and evidence.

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
2. Open **Quality** in the top navigation and select **Dashboard**. You can also select the ZeuZ logo in the top left, labeled **Go to Dashboard**.
3. Check the dates and run count under the page title.
4. Select a view.

Test Studio opens on the Dashboard unless you choose a different start page in **Settings → Appearance**.

## Choose what the Dashboard covers

The screenshot shows **main** in the top bar, the custom date range control under **Dashboard**, and the **Last 30 days** preset next to **Refresh**. **Release readiness** is selected, so the milestone and version selectors are also visible.

<DocScreenshot src="/img/zeuz-test-studio/dashboard/dashboard-filter-controls.png" alt="Dashboard header showing the main branch, clickable date range, milestone and version selectors, Last 30 days period, and Refresh button" />

| Control | What it does |
| --- | --- |
| **Branch** (top bar) | Limits the results to the selected branch. |
| **Period** | **Today**, **Last 7**, **14**, **30**, or **90 days**, **Last 6** or **12 months**, or **All time**. The default is **Last 30 days**. |
| Date range under the title | Opens a calendar. Pick a start and end date, then apply them to use custom dates. |
| **Select milestone** and **Select version** | Limit the **Release readiness** view to a release. These appear only in that view. |
| **Refresh** | Reloads the results. |

The period and branch apply to every view. The Dashboard remembers your period, view, milestone, and version on this device.

The icon buttons beside the period menu are **Refresh**, **Export report**, **Health report**, and **Customize**.

Read each card's scope before comparing numbers. **Results in the period**, **latest case results**, and **release-readiness snapshots** are different summaries. In particular, **Not run in this period** does not mean a test has **Never run**. A case may have an older result outside the chosen dates.

## Overview

<DocScreenshot src="/img/zeuz-test-studio/dashboard/overview-qa-20261203.png" alt="Current Dashboard Overview with five view tabs, seven headline metrics, period comparison, pass-rate trend, and stacked test-result chart" />

Start with the workspace, branch, and date range. **Overview** groups the results for that selection. Use the headline numbers to spot a change, the charts to see when and where it happened, and **Recent runs** to open the evidence.

### Read the headline numbers

| Metric | What it measures |
| --- | --- |
| **Pass rate** | The percentage of fixed (scripted) test results that passed. If a scripted case runs several times, it can contribute several results. Executions that ran an AI agent step are counted separately under **Agent tests**. |
| **Runs** | The number of finished runs in the period. A run can contain several test cases. |
| **Failed runs** | The number of runs with at least one failing test. A run with several failing tests still counts once here. |
| **Flaky tests** | The number of fixed test cases with both a pass and a failure in the period. Open the case's recent results to see the sequence. |
| **Agent tests** | The number of test case executions that ran an AI agent step. |
| **Average run time** | The average duration of a whole run. Use **Slowest tests** to inspect individual test timings. |
| **Tests exercised** | The percentage of repository test cases that ran at least once in the period. Passing and failing cases both count as exercised. |

The comparison dates appear below the cards when available. In the screenshot, **84.4%** is the current pass rate and **+11.7 pts** is its change in percentage points from the previous period. A percentage badge such as **+267%** on **Failed runs** shows a relative change in the count. Check **Runs** alongside **Failed runs** when the amount of testing changes between periods. **All time** has no previous period to compare.

### Find when and where results changed

| Cards | What they show |
| --- | --- |
| **Pass rate over time** | The passing share of fixed test results over the selected dates. Use the line to spot a dip, then check how many results contributed on that date. |
| **Results over time** | Counts of **Passed**, **Failed**, and **Not run** results by date. Use the red segments to see how many failures were recorded on dates when the pass rate dropped. |

Scroll below the trend charts to **Results by feature** and **Run results**.

<DocScreenshot src="/img/zeuz-test-studio/dashboard/overview-results-and-cases.png" alt="Results by feature with a red failure segment for login, beside Run results showing 49 passed, 11 failed, and 4 stopped runs" />

In **Results by feature**, each horizontal bar groups results for one feature. Green represents passed results, red represents failed results, and gray represents results marked **Not run**. The **login** bar has all three colors. Hover over a feature bar for exact counts.

In **Run results**, read the total at the center and the outcome counts beneath the chart. Of the **64 runs** shown, **49 passed (77%)**, **11 failed (17%)**, and **4 stopped (6%)**. A single run can include several test results, which is why the headline pass rate and the share of passed runs can differ.

### What changed

Scroll down to **What changed** to see which cases changed status and which are still failing. Select a tile to see the matching cases below it.

<DocScreenshot src="/img/zeuz-test-studio/dashboard/overview-what-changed.png" alt="What changed with Still failing selected, showing case 480, its previous error, and the Open run link" />

| Tile | What it shows |
| --- | --- |
| **Started failing** | Cases that went from passing to failing. |
| **Fixed** | Cases that went from failing to passing. |
| **Still failing** | Cases whose earlier failure remains unresolved in the recorded results. |
| **New, failing** | Cases that are new to the comparison and show a failing result. |
| **New, passing** | Cases that are new to the comparison and show a passing result. |

In the screenshot, **Still failing** has one case. Case **480** under **login** shows `max_attempts_exceeded` and **No result in this period**. The failure comes from an older run. Select **Open run** to inspect that execution.

### How the cases run

Continue down to **How the cases run** and **Where the cases are**.

<DocScreenshot src="/img/zeuz-test-studio/dashboard/overview-case-status-and-map.png" alt="Latest results for 56 test cases next to the complete feature map and its pass-rate legend" />

**How the cases run** shows the latest outcome for every case in the suite. Each case contributes to one group, and each percentage uses the total number of cases as its denominator. The example shows **56 cases**:

- **Passing** shows **37 of 56 (66.1%)**. The latest result for each of these cases in the selected period passed.
- **Failing** shows **6 of 56 (10.7%)**. The latest result for each of these cases in the selected period failed.
- **Not run in this period** shows **13 of 56 (23.2%)**. These cases have no result in the selected dates. They may have older results in Run History.

For example, if a case fails on Monday and passes on Tuesday within the selected period, it counts once under **Passing**. Open Run History to see both executions.

**Where the cases are** is a feature map. Larger blocks contain more test cases. Use the legend to read the pass rates. Green is **90% or more**, amber is **60–90%**, red is **under 60%**, and gray means **No result**. For example, the red **login** block shows **8 cases** and a **28.6% pass rate**. Select a block to list its cases below the map.

### Coverage by feature

Scroll below the feature map to see how often each feature’s test cases ran and how they performed during the selected period. Each tile shows the feature name and its total number of test cases. It may also flag failing or flaky cases.

<DocScreenshot src="/img/zeuz-test-studio/dashboard/overview-coverage-by-feature.png" alt="Coverage by feature tiles showing login with eight cases and 50 percent run, classic migration with no cases run, and AcmeDesk returns with 100 percent run and one flaky case" />

Read the two percentages separately. The **login** feature shows how they work:

| Metric | What it counts | Login example |
| --- | --- | --- |
| **% ran** | Test cases that ran at least once, divided by all test cases in the feature. Each case counts once even if it ran several times. | **4 of 8 cases** ran, so the tile shows **50% ran**. |
| **% pass** | Passed results divided by the total of passed and failed results. Each execution can contribute a result, and **Not run** entries are excluded. | The **Results by feature** chart shows **2 passed** and **5 failed** results for login. **2 out of 7** gives **28.6% pass**. |

If no cases ran, the tile can show **0% ran** and a dash for **% pass**, as with **classic_migration**. A feature can also show **100% ran** with failures. For example, both **acmedesk/returns** cases ran at least once, and **57.1%** of its results passed.

Use **Show all … features** below the tiles to expand the list. Start with **% ran** to find execution gaps, then use **% pass** and the failure or flaky counts to decide what to investigate.

### Investigate failures

Scroll below **Coverage by feature** to find **Common failure reasons** and **Most failing tests**.

**Common failure reasons** groups failures by the message recorded in the run. **Reason** shows the message, **Times** counts how often it appeared, and **Tests** counts the distinct test cases that reported it. In the screenshot, the locator timeout appeared **once** in **one test**. A single test can report the same message in more than one execution, so **Times** can exceed **Tests**.

<DocScreenshot src="/img/zeuz-test-studio/dashboard-common-failure-reasons.png" alt="Common failure reasons table showing the recorded error message, the number of times it appeared, and the number of affected tests" />

**Most failing tests** shows failures by test case. **Test** identifies the case by name and ID. **Failures** counts how often it failed in the selected period, **Failure rate** shows the share of its executions that failed, and **Last failed** shows when its most recent failure occurred. In the screenshot, **Verify home page visible (#2242)** shows **1 failure**, a **16.7% failure rate**, and a last failure on **Oct 27 at 1:47 PM**.

<DocScreenshot src="/img/zeuz-test-studio/dashboard-most-failing-tests.png" alt="Most failing tests table showing Verify home page visible with one failure, a 16.7 percent failure rate, and its last failure date" />

Start with **Common failure reasons** when several tests may be hitting the same problem. Start with **Most failing tests** when you want to find a case that keeps failing. Search for the case ID in **Every test** to see its recent outcomes, then open the relevant report in [Run History](<./Run History.md>) to inspect the error, steps, and available evidence. Matching error messages are a clue to investigate.

### Compare test timings and inspect recent results

Scroll past the failure cards to see **Speed changes** and **Slowest tests**. **Every test** is immediately below them.

<DocScreenshot src="/img/zeuz-test-studio/dashboard/overview-test-timings.png" alt="Speed changes showing the Before and Now timings beside Slowest tests with Average time and Longest columns" />

**Speed changes** compares the same test across the selected period and its previous period. **Before** is the earlier timing and **Now** is the current timing. A positive percentage means the test took longer. A negative percentage means it took less time. The card groups the comparisons as **slower**, **faster**, or **steady**. In the screenshot, the TodoMVC documentation walkthrough went from **3.5s** to **13s**, while **Manage unique tasks through filters and persistence** went from **11s** to **4.6s**. The header shows an average test time of **7.5s now** and **11s before**, alongside the individual changes.

**Slowest tests** shows which tests took the most time. **Average time** reflects the typical cost across the recorded executions included in the card. **Longest** is the maximum recorded duration for that test. For example, test **#3597** averaged **14s** and took **19s** at its longest. The footer **Showing 6 of 47** means the card is displaying six entries from a larger list.

<DocScreenshot src="/img/zeuz-test-studio/dashboard/overview-every-test.png" alt="Every test with the login feature filter applied, showing eight matching test cases with Failing, Not run, and Passing badges" />

**Every test** lets you search by name, ID, or feature and narrow the list with **Failing**, **Flaky**, **Not run**, or **Passing**. The counts beside the filters summarize the cases in each group. Each row shows the test ID, feature, recent result marks, time since the last recorded result, and a status badge.

In the screenshot, the **login** feature filter is active and the footer shows **8 of 8** matching cases. Select the **×** on the **login** chip to remove that filter, or select **Clear filters** to reset the list.

To see **Last 10 runs**, select the purple chevron immediately to the left of a test name, such as **Redirect to dashboard after valid login (#3704)**. The expanded row shows the dates and outcomes of the recorded executions.

### Recent runs

Scroll below **Every test** to find **Recent runs**. Each row represents one run in the selected workspace, branch, and period. If a run name appears more than once, use **Started** and **Result** to find the execution you want.

<DocScreenshot src="/img/zeuz-test-studio/dashboard/overview-recent-runs.png" alt="Recent runs table with eight rows, including a failed run with three passed tests and one failed test, and a footer reading Showing 8 of 64" />

| Column | How to read it |
| --- | --- |
| **Run** | The run name. Select it to open the run report. |
| **Result** | The outcome of the whole run, such as **Passed**, **Failed**, or **Stopped**. |
| **Passed**, **Failed**, **Not run** | How many tests passed, failed, or did not execute within that run. |
| **Duration** | How long the whole run took. |
| **Branch** | The branch used for the run. |
| **Started** | When the run began. The card can show a relative time such as **3d ago**. Open the report for the recorded date and time. |
| **Started by** | Who launched the run. |

In the screenshot, **Selecting Arabic switches the application layout to right-to-left. +3** shows **Failed**, with **3 passed**, **1 failed**, and **0 not run**. Select that run name, then open the failed test in its report to see its error, recorded steps, and any available screenshots or logs.

The footer **Showing 8 of 64** means the card displays eight of the runs in the current selection. For older runs, open [Run History](<./Run History.md>) and search by run name.

## Release readiness

Open **Quality → Dashboard → Release readiness** to see how many test cases are passing at each checkpoint and which cases need attention in the selected period.

1. Confirm the **workspace**, **branch**, and **period**.
2. Use **Select milestone** and **Select version** to narrow the view to the release you’re reviewing. Both selectors are unset in the example below.
3. Select a milestone with an end date to see an estimated projection on **Passing test cases over time**.

<DocScreenshot src="/img/zeuz-test-studio/dashboard/release-readiness-qa-20261203.png" alt="Release readiness with milestone and version selectors, the passing-case trend, and a snapshot showing 38 of 56 cases passing" />

### Read the readiness snapshot

Start with the **Release readiness** card on the right. It counts each case once. **Passing** and **Failing** reflect the case’s latest recorded outcome as of the snapshot. **Never run** counts cases with no recorded run as of that snapshot.

In the example, **38 cases are passing, 7 are failing, and 11 have never run**. The percentage in the center is **38 passing ÷ 56 total = 67.9%**. Use the **Failing** and **Never run** counts to see how much of the suite still needs attention.

### Compare weekly checkpoints

<DocScreenshot src="/img/zeuz-test-studio/dashboard/release-readiness-checkpoints.png" alt="November 15, November 22, November 29, and Today checkpoint buttons above a table of test case counts, beside the Progress to 100 percent bars" />

| Dashboard area | How to read it |
| --- | --- |
| **Passing test cases over time** | The line shows the number of passing cases at each checkpoint. |
| Checkpoint table | Use the date buttons above the table to highlight a checkpoint. Read down the date column for **Test cases**, **Passing**, **Failing**, **Never run**, and **% passing**. **Today** marks the latest checkpoint shown. |
| **Progress to 100%** | Each bar shows the share of all cases passing at that checkpoint. Check the total in the weekly table because the suite can grow between checkpoints. |

For example, the passing count rose from **34 of 52 (65.4%)** on Nov 29 to **38 of 56 (67.9%)** on Dec 3. Use the line chart to see the change in passing cases and **Progress to 100%** to see how their share changed as the suite grew.

### Review outcomes in the selected period

<DocScreenshot src="/img/zeuz-test-studio/dashboard/release-readiness-case-changes.png" alt="How the cases run showing 39 passing, 6 failing, and 11 not run in this period, beside What changed with Fixed selected and case 480 listed" />

**How the cases run** counts cases by their latest result within the selected period. This screenshot was taken after the checkpoint example above. It shows **39 passing**, **6 failing**, and **11 not run in this period**. If a case last ran before the selected dates, **How the cases run** counts it under **Not run in this period**, while the readiness snapshot can carry forward its earlier result.

**What changed** groups cases by changes in their recorded outcomes. Select a tile to list the matching cases. With **Fixed** selected in the example, case **480** under **login** appears because it went from failing to passing. Select **Open run** to inspect the execution behind the change. See the [What changed tile definitions](#what-changed) for the other groups.

### Find cases to investigate or run

Continue down the page to review failures and execution gaps.

| Card | What to look for |
| --- | --- |
| **Coverage by feature** | Use **% ran** to spot execution gaps and **% pass** to assess recorded results. Select a feature to explore its cases. |
| **Most failing tests** | Compare **Failures**, **Failure rate**, and **Last failed** to decide which cases to investigate. |
| **Tests not run** | Find cases with no result in the selected period. Use the case name, feature, or ID to locate the test. |

### Review Findings and Measurements

<DocScreenshot src="/img/zeuz-test-studio/dashboard/release-readiness-findings-measurements.png" alt="Release readiness showing zero open findings across all severity levels and 312 measurements, including a login page load flagged as slower than usual" />

**Findings** shows issues recorded by test checks in the selected period. The **Critical**, **High**, **Medium**, **Low**, and **Info** tiles count open findings by severity. The line below also shows the counts for findings marked **Set aside** or **Unconfirmed**. In this example, the card shows **0 findings**, **0 set aside**, and **0 unconfirmed**. Check the run report to see which checks ran.

**Measurements** shows values that tests collected, such as page load time and failed file counts. The card reports **312 measured**, **0 outside limits**, and **1 slower than usual**. **Outside limits** flags a result that crosses a configured limit. **Slower than usual** compares a timing with its usual value.

For example, **Page load /login** shows **421 ms**, compared with **usual 242 ms**, and lists **4 samples**. It is flagged **Slower than usual**, while the card reports zero measurements outside limits. **Failed files /tickets** shows **0**, meaning the recorded check counted zero failed files for that page.

### Inspect an individual case

In **Every test**, search by name, ID, or feature, or select **Failing**, **Flaky**, **Not run**, or **Passing** to narrow the list. Expand a case to check the dates and outcomes under **Last 10 runs**. Open the corresponding execution in [Run History](<./Run History.md>) for its recorded steps and evidence.

## Stability & failures

<DocScreenshot src="/img/zeuz-test-studio/dashboard/stability-qa-20261203.png" alt="Stability and failures showing latest failing tests with last-ten-result marks, common error counts, previous/current status changes, and failures by feature" />

Select **Stability & failures**, then check the workspace, branch, and period. Start with the latest failures to see which cases need attention. Use the other cards to find shared errors, track changes, and check whether a failure repeats.

### Find current failures and what changed

- **Tests failing on latest result** lists cases whose latest result failed. Read **Recent results, oldest first** from left to right to see up to 10 outcomes. Select the time under **Last run** to open the execution report and inspect the failing step.
- **Common failure reasons** groups recorded errors by message. **Times** counts occurrences and **Tests** counts distinct cases. In the screenshot, `fill in step 2280` occurred **3 times across 2 tests**, including both cart cases visible in the latest-failure list.
- **Status changes** compares **Previous** and **Current**. **Passed → Failed** shows a regression in the recorded outcomes, and **Failed → Passed** shows a recovery. A dash (**—**) means no previous result is shown for comparison. The returns case at the top of the screenshot shows **— → Passed**, so the table records a current pass with no previous comparison.

### Flaky tests

Use **Flaky tests** to find cases that have both passed and failed in the selected period.

<DocScreenshot src="/img/zeuz-test-studio/dashboard-flaky-tests.png" alt="Earlier Dashboard example of Flaky tests showing the number of changes, pass rates, and latest results" />

In this screenshot, **Verify home page visible (#2242)** shows **2** under **Changes**, **83.3%** under **Pass rate**, and **Passed** under **Last result**. **Changes** counts how often the result switched between passing and failing. **Pass rate** shows the share of results that passed, and **Last result** shows the most recent outcome. This case still appears under **Flaky tests** because its history includes both outcomes.

### Most failing tests

Use **Most failing tests** to see how often each listed case failed. **Failures** is the number of failed results and **Results** is the total used to calculate **Failure rate**. For example, the math-prompt sign-in case shows **3 failures out of 3 results (100%)** on one row. The returns filter case shows **3 failures out of 6 results (50%)**. Both rows show three failures, and the rate tells you how consistently each case failed. Use **Last failed** and **Last error** to locate the failure in [Run History](<./Run History.md>).

<DocScreenshot src="/img/zeuz-test-studio/dashboard-most-failing-tests.png" alt="Earlier Dashboard example of Most failing tests showing failure counts, failure rates, and the date each test last failed" />

### Pass rate by feature over time

Start with **Failures by feature** to see where failures are concentrated. The screenshot shows **5** failures for **login** and **3** for **acmedesk/returns**. Then scroll to **Pass rate by feature over time** and read across a feature’s row to compare its pass rate week by week. An empty cell means there was no result that week. **0%** means results were recorded and none passed.

For example, **login** shows **0% across 3 results** in the week of Nov 23. The **All** column at the end shows **28.6%** across the selected period. Use the weekly columns to narrow down when performance changed, then check the matching runs for evidence.

The screenshot below shows the same heatmap in **Reports**, using a different period. The **automation_exercise_cart** row shows a red **0** for Nov 16 and empty cells in weeks with no results.

<DocScreenshot src="/img/zeuz-test-studio/reports/feature-heatmap.png" alt="Pass rate by feature over time heatmap in Reports showing weekly results, gray cells with no result, and a red zero for the cart feature" />

### Apps and services

At the bottom of **Stability & failures**, set **Period** to **All time** to show the **Apps and services** breakdown. It uses the last 10 runs in each environment. Check the environment before comparing two apps or services.

| State | How to read it |
| --- | --- |
| **Stable** | The recent run history shows steady results. |
| **Unsteady** | The recent results indicate instability. Check **Needs attention** to see which features to investigate first. |
| **Not enough runs** | There is too little run history to assess stability. |
| **No tests** | No tests are listed for that item. |

## Coverage & speed

<DocScreenshot src="/img/zeuz-test-studio/dashboard/coverage-speed-qa-20261203.png" alt="Coverage and speed with average run duration, slowest tests, before/now speed comparisons, and 43 of 56 cases exercised" />

The screenshot covers **November 4 to December 3, 2026** and shows **64 runs**. The four panels answer different questions about those runs and the cases they exercised.

### Average run time over time

Read the date along the bottom and the duration on the left. The graph shows how average run duration changed during the period. The two points near the start are several minutes high, while most later points sit close to the bottom. The **25s** summary is the average duration of a whole run during the selected period. Each run can contain multiple test cases.

### Slowest tests

Read **Average time** to see how long a test case typically took across its timed executions in the period. Read **Longest** for its slowest recorded execution. For example, the TodoMVC task lifecycle test shown in the third row averaged **14s** and reached **19s**. Use the two columns together to see whether a test generally takes longer or had a particularly slow execution. **Showing 8 of 47** refers to the number of tests listed in this panel.

### Speed changes

**Before** is the test's average time in the previous period, and **Now** is its average in the selected period. A positive **Change** means it took longer, and a negative change means it took less time. The overall average fell from **11s to 7.5s**, but the TodoMVC documentation walkthrough rose from **3.5s to 13s**. Check individual rows even when the overall average improves. The **slower**, **faster**, and **steady** counts summarize the comparisons. Choose a bounded **Period** to use this panel, since **All time** has no previous period.

### Test execution coverage

Of the **56** test cases in the suite, **43** ran at least once and **13** did not run during the selected period. Dividing **43 by 56** gives the **76.8%** shown in the panel. A case counts once toward coverage even if it ran several times, and a failed execution counts as having run. The **7.5s average test time** below the bar is measured per timed test execution. The **25s** in the run-time panel measures whole runs.

### Coverage by feature

The screenshots from **Coverage by feature** through **Every test** show the November 8 to December 7 period.

<DocScreenshot src="/img/zeuz-test-studio/dashboard/coverage-speed-by-feature.jpg" alt="Test Studio Coverage by feature table showing login with eight test cases, 75 percent coverage, and a 44.4 percent pass rate" />

**Coverage by feature** lists each feature's total test cases, execution coverage, and pass rate. **Coverage** counts each case that ran at least once in the selected period. For **login**, 6 of 8 cases ran, giving **75% coverage**. **Pass rate** uses recorded pass and fail results, so repeated runs can contribute multiple results. Login shows a **44.4% pass rate**. **classic_migration** shows **0% coverage** and a dash for pass rate because none of its five cases ran.

### Suite growth

<DocScreenshot src="/img/zeuz-test-studio/dashboard/coverage-speed-suite-growth.jpg" alt="Test Studio Suite growth chart showing an increase from 18 to 56 test cases between November 8 and December 7, with 39 passing on their latest result" />

**Suite growth** plots **Test cases** in gray and **Passing** in blue. The gray line shows the size of the suite over time, and the blue line counts cases whose latest result was a pass. The suite grew from **18 to 56 cases**, and the passing count rose from **9 to 39**. Compare the lines over time to see whether the number of passing cases is keeping pace with the size of the suite.

### Where the cases are

<DocScreenshot src="/img/zeuz-test-studio/dashboard/coverage-speed-case-map.png" alt="Where the cases are feature map with a red login block for eight cases and a 44.4 percent pass rate, and a gray classic_migration block for five cases with no result" />

Each rectangle represents a feature. Its **size** shows how many test cases belong to that feature, and its **color** shows the pass rate for the selected period. Green means **90% or more**, amber means **60% up to 90%**, red means **under 60%**, and gray means **no result**. The **login** block is the largest because it has **8 cases**. It is red because its pass rate is **44.4%**. The gray **classic_migration** block shows that the feature has **5 cases** and no results in this period.

Select a block to jump to **Every test** with that feature already selected. The screenshot below shows what happens after selecting **login**.

### Every test

<DocScreenshot src="/img/zeuz-test-studio/dashboard/coverage-speed-every-test.png" alt="Every test list filtered to login, with the search box, status filters, and eight login cases showing recent runs and current statuses" />

Use the search box to find a case by **name**, **ID**, or **feature**. Use **Failing**, **Flaky**, **Not run**, or **Passing** to narrow the list by status. The **login** chip shows the active feature filter, and **8 of 8** at the bottom shows how many cases match. Select **Clear filters** to return to the full list.

Each row shows the case ID, name, feature, recent outcomes, time since its latest run, and status. The small marks show up to the **last 10 runs** for that case. For example, case **3673** has four red marks for four failed runs. Case **2354** shows **Not run** because it has no result in the selected period.

### Measurements and Findings

<DocScreenshot src="/img/zeuz-test-studio/dashboard/measurements-findings-qa-20261203.png" alt="Measurements card showing observed values, usual values, sample counts and a slowdown, beside Findings grouped by severity with no recorded findings" />

**Measurements** summarizes recorded observations, including the number measured, those **outside limits**, and those **slower than usual**. Each row identifies the metric and test, its value and units, and available baseline/sample information. For example, **421 ms**, **usual 242 ms**, and **4 samples** describe the displayed page-load comparison. A slowdown against a baseline is different from exceeding a configured limit. Missing baseline information does not mean zero.

**Findings** groups recorded open findings by **Critical**, **High**, **Medium**, **Low**, and **Info**, with separate totals for **set aside** and **unconfirmed** findings. **No findings in this period yet** means none were recorded for this scope; it does not prove the application has no defects or that security checks ran.

For the exact measurement, failure, and supporting artifacts, open the relevant execution in [Run History](<./Run History.md>).

## Team

<DocScreenshot src="/img/zeuz-test-studio/dashboard/team-qa-20261203.png" alt="Team view with contributor and owned-case counts, latest results by owner, run outcomes by person, and per-person run summaries" />

Use this view to see progress for each person.

- **Team progress**: contributors, test cases owned, passing cases, and failing cases that need attention.
- **Test ownership**: each owner's test cases, their latest results, and when the owner was last active.
- **Run outcomes by person** and **Run summary by person**.

For example, if one teammate starts a run and a test case owned by another teammate fails, **Test ownership** shows the failing case under its owner. **Run outcomes by person** groups the run under the teammate who started it, and the **Started by** column in **Run summary by person** identifies that teammate.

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

Distinguish execution coverage from verified requirements coverage, period-based outcomes from release snapshots, and recorded findings from proven absence of problems. Include missing baseline or evidence information. Keep a read-only review read-only: opening the Dashboard does not require executing tests, changing statuses, or saving a report.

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
<summary>Why do readiness and period-based case counts differ?</summary>

Readiness shows case states at its release checkpoints. **How the cases run** explicitly uses each case's latest result in the selected period. A case can have an older result but no execution in that period. Check dates, milestone/version filters, and each card's scope before comparing them.

</details>

<details>
<summary>Does 100% execution coverage mean every requirement is verified?</summary>

No. It means the listed cases ran at least once in the scope, even if some failed. Use the **Coverage** and **Reviews** pages to examine requirement coverage and human verification.

</details>

<details>
<summary>Why is a passing test listed among failures or flaky tests?</summary>

A later pass does not erase earlier failures in the selected history. **Most failing tests** counts failures; **Flaky tests** identifies mixed outcomes; **Tests failing on latest result** focuses on the latest outcome. Open the dated run for the evidence.

</details>

<details>
<summary>Why did my customized report disappear?</summary>

**Customize** opens an unsaved copy. Click **Save** before you leave the editor.

</details>
