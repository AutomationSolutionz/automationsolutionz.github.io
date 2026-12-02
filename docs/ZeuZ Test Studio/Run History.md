---
id: run-history
title: Run History
sidebar_position: 13
---

import MetaCard from '@site/src/components/MetaCard/';
import DocScreenshot from '@site/src/components/DocScreenshot/';

**Run History** lets you review test executions in Test Studio. Open a run to check its outcome and timeline, select a test to inspect its steps and evidence, or switch to **Features** and **Page speed** to explore grouped results and recorded measurements. Each report preserves the context of that execution; a later run has its own report.

<MetaCard
difficulty="🟢 Easy"
lastUpdated="1 Dec, 2026"
/>

## Why it matters / Use cases

- **Confirm a run's outcome:** Separate passed tests from failures, errors, and unfinished work.
- **Investigate a problem:** Read the failing step, reason, screenshot, logs, and trace together.
- **Explore feature results:** See which application areas passed in this execution.
- **Investigate performance changes:** Compare page measurements across tests and earlier runs.
- **Keep context for a review:** Use the run summary, notes, and pin control.

The [Dashboard](./Dashboard.md) summarizes many runs. Run History shows the details of one execution. [Reports](./Reports.md) provides configurable reports built from run data.

## Prerequisites

- Sign in and select the intended workspace and branch.
- Have a recorded run. You can start tests from [Test Cases](<./Test Cases.md>) or [Sets](./Sets.md), or publish results from a connected coding agent.
- Evidence and measurements must have been recorded and uploaded. Opening history cannot create missing screenshots or logs.

## Open Run History

Use **Runs → Run History** in the top navigation. You can also select **Run History** in the main sidebar when that shortcut is visible. On entering, the sidebar becomes a list of runs.

<DocScreenshot src="/img/zeuz-test-studio/run-history/entry-qa.png" alt="Runs menu containing Run History, Automations, Releases, and Videos" />

Use **Toggle sidebar** to show or hide the run list. The top navigation remains the way to move to other Test Studio areas; returning to a chat is not required.

## Find the right execution

Use **Search runs** in the left sidebar. Entries are grouped by date, and the selected run is highlighted. A multi-test entry can also show a passed/total count, such as **5/5**. Scroll to reach older runs.

The **Show runs** filter beside the search field has four options:

| Filter | Shows |
| --- | --- |
| **All** | Runs of all outcomes. |
| **Passed** | Passing runs. |
| **Failed** | Failing runs. |
| **Running** | Runs still marked as running. |

<DocScreenshot src="/img/zeuz-test-studio/run-history/filters-qa.png" alt="Search runs and the Show runs menu with All, Passed, Failed, and Running" />

Hover over a run to preview its status, branch, date, label, duration, and test counts. **Hovering previews; clicking opens.** Repeated names may belong to different executions. Check the date and branch as well as the name. Search and the outcome filter work together.

## Read the overview and timeline

<DocScreenshot src="/img/zeuz-test-studio/run-history/overview-qa.png" alt="Acmedesk five-test report showing five passed tests, segmented timeline, execution metadata, run summary, and Tests, Features, and Page speed tabs" />

The example report is titled **Acmedesk · 5 tests** and shows **5 passed**, **18 Steps**, and **45.36s**. The sidebar entry retains the original execution name. Use the report identity and metadata to distinguish runs when their displayed names differ.

| Area | How to use it |
| --- | --- |
| **Outcome and headline** | Check the overall result and any failed-step or error summary. Then inspect the individual cases. |
| **Run timeline** | The colored segments represent test executions. Select a segment to inspect its test. The time labels mark the run's start and end. |
| **Metadata** | Read the branch, date/time, execution label, test count, recorded step count, and duration. A label such as **ayesha** is execution-routing metadata, not an author field. |
| **Application code** | When recorded, identifies the application revision and whether uncommitted changes were present. It does not prove that a deployed site matches that local revision. |
| **Run summary** | Describes what ran, what happened, and any limitations. **Show more** expands the text. **Add run summary** or **Edit** lets an authorized user write or update it. |
| **Result tabs** | **Tests** lists cases; **Features** groups outcomes; **Page speed** displays recorded measurements. Available tabs and counts depend on the run. |

The close-up below shows these areas together. From top to bottom, locate **Passed · Acmedesk · 5 tests**, the segmented timeline, the metadata line (including **main**, **ayesha**, **18 Steps**, and **Application code**), the **Run summary** box, and the **Tests / Features / Page speed** tabs. Select the image to read it at full resolution.

<DocScreenshot src="/img/zeuz-test-studio/run-history/summary-areas-qa.png" alt="Close-up of the report outcome and headline, run timeline, execution metadata and application revision, Run summary with Edit and Show more, and Tests, Features, and Page speed tabs" />

A summary is an explanation, not a substitute for the recorded results. Queued, running, cancelled, and incomplete work must not be reported as passed. Step counts, test counts, and measurement counts describe different things.

## Select a test and inspect its steps

1. Open the **Tests** tab.
2. Use **Search test cases…** or a result filter such as **All**, **Passed**, or **Failed**. These filter tests inside this report, independently of the sidebar's run search.
3. Select a test row. Its recorded details open in a separate panel: alongside the table on a wide screen, or below it in a narrower layout.
4. Read the case name, ID, duration, and steps. Expand a step that has nested actions. A failed test may initially group successful setup as **Steps 1 to 3 passed**; expand that group to inspect it.
5. Close the detail panel with its **×**, or select another row or timeline segment.

<DocScreenshot src="/img/zeuz-test-studio/run-history/steps-qa.png" alt="Selected dashboard test detail panel with Screenshots (3), View logs, measurements, four steps, and expanded actions 4.1, 4.2, and 4.3" />

This test has **4 top-level steps** and **3 screenshots** attached to actions **4.1–4.3**. Its launch and sign-in steps have no image in this run. A parent step's duration includes its nested work; adding parent and child times would count that work twice.

### Screenshots, logs, and traces

Evidence controls appear in the **selected test's detail panel** when the relevant artifacts are available:

| Control | What it opens |
| --- | --- |
| **Screenshots (n)** | The case's saved-image gallery. The number counts images, not steps. Inline thumbnails open the corresponding capture. |
| **View logs** | The saved execution output for this case. |
| **View trace** | A recorded trace, when one was uploaded. |
| **The page when it failed** | A preview of available failure evidence. Select it to inspect the image. |

<DocScreenshot src="/img/zeuz-test-studio/run-history/screenshot-viewer-qa.png" alt="Screenshot viewer with the selected action, passed status, duration, download and details icons, zoom controls, and three image thumbnails" />

In the screenshot viewer, use the arrows or thumbnail strip to browse, **Fit** or **100%** to change scale, scroll to zoom, and drag to pan. The download icon saves the image; the information icon shows its details. Use **←/→** to browse and **Esc** or **×** to close. These are recorded images, not an interactive application.

The viewer reports step/action timing and states that the **exact screenshot capture time is not available**. Do not describe an action's start time as the precise moment its screenshot was taken.

<DocScreenshot src="/img/zeuz-test-studio/run-history/logs-qa.png" alt="View logs dialog with timestamped messages showing the steps that read ACMEDESK_BASE_URL" />

This log example records variable reads with timestamps and step names. Other tests may record different messages. Check timezone information and review logs for sensitive data before sharing them.

### Investigate a failure

Select the failed row and read **Why it failed**, the identified step, and the available evidence. **Copy the reason** copies the displayed error. A test assertion failure, an execution error, and a missing artifact are different problems.

In the return-filter example, the recorded reason is **No seeded returns to test rejected**. The run summary explains that the new test assumed every status had sample data. This historical result records that test-data assumption; it does not establish an AcmeDesk defect, and a later passing execution does not erase it.

<DocScreenshot src="/img/zeuz-test-studio/run-history/failure-investigation-qa.png" alt="Failed return-filter test detail showing the recorded page, successful steps 1 to 3, failed step 4, and the reason No seeded returns to test rejected with its copy icon" />

In this panel, **Steps 1 to 3 passed** groups the successful setup. The red **×** identifies failed **step 4**; the red-bordered box below contains its recorded reason. Use the copy icon on the right of that box for **Copy the reason**. The image above the steps is **The page when it failed**; select it or the step's thumbnail to inspect the saved evidence.

## Explore Features

Select **Features** to inspect the feature hierarchy represented in this run. If passing groups are collapsed, use **Show all**, then expand the feature rows.

<DocScreenshot src="/img/zeuz-test-studio/run-history/features-qa.png" alt="Features tab expanded from Acmedesk into Access with two passing tests, Customers with two, and Dashboard with one" />

Here, **Acmedesk** contains five passing tests: **Access 2/2**, **Customers 2/2**, and **Dashboard 1/1**. **Features 1** refers to the top-level group shown here, not to five tests or three child groups. These are outcomes for this execution; they do not mean every requirement in that feature has verified coverage.

## Explore Page speed

Select **Page speed** when the run includes measurements. Use **Search measurements** to narrow the table. Measurements are grouped by page, such as `/login` or `/customers`.

<DocScreenshot src="/img/zeuz-test-studio/run-history/page-speed-qa.png" alt="Page speed tab showing slowdown summaries, measurement search, page groups, Now, Change, Last 10 runs, Across tests, and Rating columns" />

| Measurement | What it describes |
| --- | --- |
| **Page load** | Recorded page-load duration, in milliseconds. |
| **Largest content shown** | Timing for the page's largest visible content, when captured. |
| **Layout shift** | Recorded visual movement during loading; a unitless value. |
| **Page size** | Recorded resource size, displayed in bytes, KB, or MB. |
| **Failed files** | Recorded failed resource loads; this is not the number of failed test cases. |

Read the columns together:

- **Now:** The current run's value or displayed range.
- **Change:** The difference from the available comparison baseline, with **better**, **worse**, or **no change** indicators. This is not necessarily a comparison with the immediately preceding sidebar entry.
- **Last 10 runs:** A compact trend from available historical observations. Fewer than ten may exist.
- **Across tests:** The spread of measurements from tests that visited the same page. **1 test differs** highlights a difference worth inspecting.
- **Rating:** A rating such as **good** when applicable. **No rating** is not a failing test result.

The summary cards highlight the **Biggest slowdown** and counts of **Slower** and **Faster** measurements. A passing functional test can still have a performance regression or failed resource loads.

### Inspect a measurement's history

Expand a measurement to see **Each test** and its value. Select **History** beside a test to open its recorded values across runs, including run names and dates.

<DocScreenshot src="/img/zeuz-test-studio/run-history/measurement-history-qa.png" alt="Expanded Page load measurement showing values for each test and the selected dashboard test's history across three runs" />

In this example, the dashboard test's `/login` page-load value is **504 ms**, with earlier recorded values of **443 ms** and **302 ms**. The combined page row shows **458 ms** across the current run's tests. A combined improvement can therefore coexist with an individual test's slowdown. Compare the same test, page, environment, and conditions before drawing conclusions.

## Notes, review, and status controls

The selected test includes a **Notes** area. Enter an observation, optionally use **Attach file**, and select **Add note** to save it against that execution. Opening the field or selecting a file alone does not submit a note.

The case name links to its test definition. **Not verified · Review** links to its review page; a passing result does not automatically mean a person has verified the test. The status icon also exposes **Change status**. Treat a manual status change as an explicit result edit, never as evidence that the test was executed again.

## Pin, repeat, stop, or record

| Action | Use |
| --- | --- |
| **Pin report** | Keeps the report easy to find in the run list. Unpinning does not change its results. |
| **Re-run failed (n)** | Starts a separate execution of eligible failed cases; `n` counts cases, not failed steps. |
| **More actions → Re-run all** | Starts another execution of the report's tests, including previously passed cases. |
| **Copy prompt** | Copies the available follow-up prompt from a failed report. Review it before sending it to a coding agent. |
| **Stop run** | When offered on an unfinished execution, requests that execution stop. Recheck its final state and unexecuted cases. |
| **Create video from run** | Opens the video workflow from the report toolbar. Available recordings determine what can be used. |
| **Run and record** | Starts a new execution/recording workflow for the selected case; it does not create footage of the past execution. |

<DocScreenshot src="/img/zeuz-test-studio/run-history/failed-run-qa.png" alt="Failed Acmedesk report header with three passed tests, the failed-step headline, Re-run failed (1), Copy prompt, and Pin report" />

<DocScreenshot src="/img/zeuz-test-studio/run-history/rerun-menu-qa.png" alt="Completed report toolbar with More actions expanded to show Re-run all" />

Before a re-run or recording, confirm the workspace, branch, runner, and test data. Controls depend on the report and available execution context. A new execution creates a new report; the original report remains historical evidence. Merely reviewing Run History does not require starting or stopping tests.

## Guidance for AI agents

- Identify the intended run by workspace, branch, date, and report ID. Do not rely on a repeated or automatically generated name alone.
- Report run-level and case-level outcomes separately. Include errors, skipped work, and incomplete execution.
- Identify the failed step, explain the recorded failure reason, and reference any available screenshots, logs, or traces. Clearly state which supporting evidence is unavailable.
- Keep measured performance, functional outcomes, and human verification separate.
- Summaries and notes explain results; they do not prove execution. Do not change statuses, submit notes, start re-runs, or stop work during a read-only review.

Example request:

> Review the AcmeDesk run in Testing Workspace on main. Confirm its date and report ID, summarize each test's result, inspect the dashboard screenshots, and explain the available Page speed history. Keep this review read-only.

## FAQs / Troubleshooting

<details>
<summary>Why can I not find a run or test?</summary>

Confirm the workspace and branch. Clear **Search runs** and set **Show runs → All**. For a missing case inside a report, open **Tests**, clear **Search test cases…**, and select **All**. A local execution must be published to the same server before it appears here.

</details>

<details>
<summary>Where did the expanded test details go?</summary>

Select a test row in **Tests**. The current interface uses a separate detail panel instead of expanding the whole case inline. On a wide screen it appears beside the table; on a narrower screen look below it. The run timeline can also select a test.

</details>

<details>
<summary>Why does a passed step have no screenshot?</summary>

Passing does not require an image. Expand nested actions and check **Screenshots (n)** in the selected test. Only recorded and uploaded images can be shown. Additional evidence requires another execution with capture configured.

</details>

<details>
<summary>Why are Page speed, history, or other evidence missing?</summary>

The run may not include those measurements or artifacts, or their upload/loading may be incomplete. History needs earlier comparable observations. Check the server connection and retry artifact loading where offered. Missing evidence is not itself proof of a failed assertion.

</details>

<details>
<summary>Why is the run passing while Page speed says worse?</summary>

Functional assertions and performance comparisons are separate. Read the metric, units, test-level values, and baseline context. A relative slowdown or failed resource count does not automatically mean a test assertion failed.

</details>

<details>
<summary>Why does a run show No steps recorded, Queued, or Running?</summary>

It may not have started, may have stopped during setup, or may not yet have published step results. Check the recorded error and the intended execution controller/runner. A running label alone does not prove a test is actively executing or passing.

</details>

<details>
<summary>Is this the same as an Automation's Run History tab?</summary>

No. This page contains test-execution reports. **Automation → Run History** contains that automation's trigger/activity history, including skipped activity that may not create a test run. See [Automations](./Automations.md).

</details>
