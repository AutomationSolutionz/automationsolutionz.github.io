---
sidebar_position: 8
id: test cases
title: Test Cases
---

import MetaCard from '@site/src/components/MetaCard/';
import DocScreenshot from '@site/src/components/DocScreenshot/';

A **test case** is a sequence of steps designed to verify that a specific application feature or behavior works as expected. The **Test Cases** feature in Test Studio allows users to browse, organize, execute, and review test cases from a connected test repository. Users can also inspect test steps, view and edit source code, track execution history, and investigate test failures.

<MetaCard
availableFrom="202605"
difficulty="🟢 Easy"
lastUpdated="21 Dec, 2026"
/>

## Why it matters / Use Cases

- **Verify application behavior**: Read **Steps** to see what the case does, then open **Code** to see how it checks the result.
- **Run targeted tests**: Rerun one case to confirm a fix, or select several related cases to check for regressions.
- **Find related tests**: Use **Groups** to browse cases by feature, set, or repository folder.
- **Track coverage**: Turn on **Checks** to see which requirement each case covers. Use **Not on the list** to find cases without a coverage link.
- **Monitor test stability**: Compare the **Last 10 runs** to spot inconsistent results. Filter by **Failing**, **Unsteady**, **Passing**, or **Never run** to narrow the list.
- **Prioritize reviews**: Use **Not verified** or **Changes requested** to find cases that need attention. Open **Reviews** to see previous feedback.
- **Investigate failures**: Open **Runs** to compare failed and passing executions. Inspect the report’s logs and screenshots, when available, to identify where the behavior changed.
- **Maintain test cases**: Edit the case or its steps when requirements change, then rerun the affected tests to confirm the update.

## Prerequisites

- **To view test cases**, open a workspace with a connected test repository. Choose a branch that contains at least one test case. You only need a runner when you want to run a test.
- **To run cases in Test Studio**, confirm that a runner subscribed to your run label is online and can reach the application under test. Check **Uses** for any required [variables](./Variables.md), [attachments](./Attachments.md), or [database connections](./Databases.md). For a login test, confirm that the URL and test account belong to the same environment.
- **To investigate a previous run**, have the report link or the run name and approximate start time so you can find it in [Run History](./Run%20History.md).
- **To save code changes**, make sure you have permission to edit the test repository and confirm which branch should receive the change.

## Features

### Find a test case

Select **Test Cases** in the left sidebar. If you see only icons, click the sidebar button next to the ZeuZ logo to show the menu labels.

<DocScreenshot src="/img/zeuz-test-studio/test-cases/sidebar.png" alt="Expanded sidebar with Test Cases highlighted between Your AI agent and Sets" />

Check the upper-right corner to make sure you’re viewing the right workspace and branch. In this example, the workspace is **Testing Workspace** and the branch is **main**.

<DocScreenshot src="/img/zeuz-test-studio/test-cases/workspace-branch.png" alt="Upper-right toolbar showing Testing Workspace and the main branch" />

Choose **List** and enter a name or ID in **Search tests**. This walkthrough follows case **483**, which checks that the ZeuZ demo homepage loads without a server error.

<DocScreenshot src="/img/zeuz-test-studio/test-cases/catalog.png" alt="List view with Checks enabled, status filters and case 483 above two AcmeDesk access cases" />

With **Checks** turned on, case 4142 shows its linked check beneath the name. Case 483 says **Not on the coverage list**.

### Read the last 10 runs

In **List**, find **Last 10 runs** beside the feature name. Each vertical mark represents one run of that case on the selected branch. Read from left to right, with the **newest result on the far right**. Hover over a mark to see the result, date, and time.

<DocScreenshot src="/img/zeuz-test-studio/test-cases/last-ten-runs.png" alt="List view showing a red mark followed by a green mark for case 483 and an empty history with Never for case 4142" />

| Mark | Meaning |
| --- | --- |
| **Green** | The case passed in that run. |
| **Red** | The case failed or encountered an error in that run. |
| **Gray** | The run included the case, but the case did not run. |
| **Faint empty slot** | There are fewer than 10 runs to display. Empty slots fill the space on the left. |

**Last run** tells you when the case last ran. For example, **1w 2d ago** means one week and two days ago. **Never** means there is no recorded run for the case on this branch.

In **Groups**, expand a row to see the same vertical marks beside each case. The horizontal bar on the group row summarizes the cases in that group.

<DocScreenshot src="/img/zeuz-test-studio/test-cases/grouped-runs.png" alt="Expanded groups showing one green mark for the TodoMVC case and a red mark followed by a green mark for the ZeuZ homepage case" />

- **TodoMVC** has one green mark. Its only recorded run passed.
- **ZeuZ demo homepage** has a red mark followed by a green mark. The earlier run failed and the latest run passed. The amber dot beside the name means **Unsteady** because the recent results differ.

To investigate a result, click the case name, open **Runs**, and choose **Open report** for the date and time you want to inspect.

### Filter test cases by status

Use the filters below **Search tests** to narrow the cases shown in **List** or **Groups**. The number beside each filter shows how many test cases on the selected branch match that status before you search.

<DocScreenshot src="/img/zeuz-test-studio/test-cases/status-filters.png" alt="Filter bar showing counts for run results, reviews, and coverage" />

#### All

**All** shows cases regardless of their run, review, or coverage status. Select it to clear the other status filters. If you still see fewer cases than expected, clear **Search tests** as well.

Select a filter once to apply it and again to remove it. When you select several filters, Test Studio shows cases that match **any** of them. For example, choose **Failing** and **Unsteady** to investigate both groups together.

#### Run results

Each case has one run status.

| Filter | What it means |
| --- | --- |
| **Failing** | The latest result was a failure or an error, or Test Studio’s stability check flagged the case as failing or blocked. |
| **Unsteady** | The latest result passed, but a recent run failed or the results have been inconsistent. |
| **Passing** | The latest result passed, with no failure in the last 10 runs and no stability warning. |
| **Never run** | This branch has no recorded pass, failure, or error for the case. A skipped test or a manual test still waiting for a result does not count. |

#### Review status

A case can appear under both **Verified** and **Never run** because verification records a person’s review, while **Never run** describes the results available on the selected branch.

| Filter | What it means |
| --- | --- |
| **Verified** | A person has reviewed and verified the current version of the test. |
| **Not verified** | The current version still needs verification. This includes tests that have never been verified, changed since verification, or have changes requested. |
| **Changes requested** | A reviewer asked for updates. Open **Reviews** to read the feedback. These cases also count toward **Not verified**. |

#### Coverage

**Not on the list** shows cases that exist in the repository but have no matching item on the [coverage list](./Coverage.md). This filter appears only when the repository has a coverage list. A passing or verified case can still appear here.

Turn on **Checks** to see the coverage link beneath each case name. For an unlinked case, choose **Copy prompt to add it** to prepare a request for an AI agent. Copying the prompt alone leaves the coverage list unchanged.

<DocScreenshot src="/img/zeuz-test-studio/test-cases/copy-prompt.png" alt="Case 483 with Copy prompt to add it beside Not on the coverage list, directly below the case name" />

### Browse test cases in Groups

Choose **Groups** beside **List** to see related test cases together. Three options appear next to the view switch. Changing the grouping only changes how you browse the cases. It leaves the test files and saved sets unchanged.

Click the arrow beside a group to see what it contains. The checkbox selects the group for a run. To select just one case, expand the group and check the box beside that case.

#### Feature

Choose **Feature** when you know which part of the application you want to check. For example, expand `acmedesk/access` to see two sign-in scenarios. One checks that the application rejects an incorrect verification code. The other checks that a support agent can sign in successfully.

<DocScreenshot src="/img/zeuz-test-studio/test-cases/groups.png" alt="Feature view with acmedesk/access expanded to show both sign-in cases and their group total on the far right" />

**How to read a group’s results**

Start with the **number at the far right**. It tells you how many test cases in the group match your current filters. Running the same case several times still counts as one case.

The **colored bar** shows how those cases are doing. Red means failing, amber means unsteady, gray means never run, and green means passing. If the bar has several colors, each segment shows the share of cases with that status. Hover over the bar to see the exact counts.

The **label beside the bar** lists only the cases that aren’t passing. For example, if the total is **5** and the label says **1 unsteady**, the other four cases are passing. When every case passes, the label says **all passing**.

<DocScreenshot src="/img/zeuz-test-studio/test-cases/groups-run-status.png" alt="Feature groups with amber, gray, and green status bars. The last row shows all passing for both shopping cart cases." />

| Group in the screenshot | Total cases | What the status means |
| --- | --- | --- |
| `level_one_scenarios` | 1 | **1 unsteady** means the only case passed its latest run but failed a recent one. |
| `automation_exercise_home` | 2 | **2 never run** means neither case has a recorded result on this branch. |
| `automation_exercise_cart` | 2 | **All passing** means both shopping cart cases are passing. |

#### Set

Choose **Set** to browse saved [sets](./Sets.md). A set can contain individual cases and other sets. In this example, expand **OBS Tutorial - Parent-Suite**, then expand **OBS Tutorial - Browser Smoke** to see its two cases. Expand **Not in a set** to see test cases that are not part of any saved set.

<DocScreenshot src="/img/zeuz-test-studio/test-cases/groups-set.png" alt="Set view showing a parent suite, its Browser Smoke child set, and two test cases inside the child set" />

##### Set actions

In **Groups → Set**, click the **three-dot menu (…)** on the right side of a saved set’s row, just before the status bar. Check the set name at the top of the menu to confirm which set you’re working with. You can also right-click the set row to open the same menu.

<DocScreenshot src="/img/zeuz-test-studio/test-cases/set-actions-context.png" alt="The seven actions for OBS Tutorial - Parent-Suite appear beneath its three-dot button. The expanded Sets Tutorial suite shows its Live Smoke child set and two test cases." />

| Menu option | What it does |
| --- | --- |
| **Expand all** | Shows the cases in this set and expands its nested sets. |
| **Collapse all** | Hides the cases and nested sets without changing your selection. |
| **Select all in [set name]** | Selects the cases in this set, including its nested sets. This option is disabled when all are selected. |
| **Clear selection** | Deselects the cases in this set. It’s disabled in the screenshot because no cases in the set are selected. |
| **Run set** | Opens the run settings for the saved set. To run only a few cases, select them individually and choose **Run** in the selection toolbar. |
| **Edit set** | Opens the set editor. This option appears only if you have permission to edit the set. |
| **Open set [set name]** | Takes you to the saved set on the [Sets](./Sets.md) page. |

#### Folder

Choose **Folder** when you know where the test files are stored in the repository. Expand `tests/acmedesk/access` to find the same two sign-in cases shown under **Feature**. A folder describes where the files are stored. A feature describes what they test.

<DocScreenshot src="/img/zeuz-test-studio/test-cases/groups-folder.png" alt="Folder view with tests/acmedesk/access expanded to show the two sign-in cases stored there" />

### Inspect the steps and code

Click a case name in **List** or **Groups**. The header shows the test title, case ID, feature, and repository file path. Use the copy icon beside the path to share the exact file location with a teammate or AI agent.

#### Steps

Read **What this test does** from top to bottom. Case **483** first launches a browser, then checks that the ZeuZ demo homepage loads without a server error.

<DocScreenshot src="/img/zeuz-test-studio/test-cases/case-steps.png" alt="Case 483 with separate Steps, Code, Runs, and Reviews tabs. Steps shows two green check marks beneath an Unsteady header." />

- **Green check marks** show that both steps passed in the latest run. **Unsteady** summarizes recent runs. One of the last two runs failed, so choose **Open failed run** to investigate it.
- **Not on the coverage list** means the case has no linked coverage item. The test can still run.
- **Uses** lists the variables, attachments, and database connections the case needs. This example uses none.

The right panel shows **Last 10 runs**, the latest **Review**, and **Details**. Check the feature, branch, step count, and last update here. In this example, the case has two steps on the `main` branch.

<DocScreenshot src="/img/zeuz-test-studio/test-cases/case-details.png" alt="Run test button and side panel showing one pass in two runs, the review badge, feature, branch, step count, and last update" />

#### Code

1. Open **Code**. The **Source file** field above the code shows the file or step you’re viewing. The case file lists the steps in execution order.

<DocScreenshot src="/img/zeuz-test-studio/test-cases/case-code.png" alt="Code tab with the Source file dropdown, Python definition for case 483, and Edit test code button" />

2. Click the down arrow at the right end of **Source file**, just before **Edit test code**. The dropdown lists the case file first, followed by its numbered steps.
3. Click **2. Verify the Welcome page loads without server error workflow**, highlighted in blue below.

<DocScreenshot src="/img/zeuz-test-studio/test-cases/case-source-options.png" alt="Open Source file dropdown with step 2 highlighted in blue directly below 1. Launch browser" />

4. Check that **Source file** now shows the step name. The code below shows how the step opens the homepage and checks that it receives a successful HTTP response.

<DocScreenshot src="/img/zeuz-test-studio/test-cases/case-step-two.png" alt="Step 2 selected in Source file with its homepage request and response checks visible below" />

To return to the case definition, open **Source file** again and select the file path at the top of the list.

#### Runs

Compare **Date**, **Result**, **Duration**, and **Environment** for each execution. The newest run appears first. To investigate why case 483 failed, click **Open report** at the far right of the **1:19 PM** row.

<DocScreenshot src="/img/zeuz-test-studio/test-cases/case-runs.png" alt="Runs tab showing a passing run above an earlier failure, each with its own Open report link" />

##### Read the execution report

**Open report** takes you to the report for the execution you selected. Check the result and time at the top to confirm you opened the right run. In this example, the red **Failed** label and **Run summary** show that the browser launched, but the welcome page returned an HTTP 500 error.

<DocScreenshot src="/img/zeuz-test-studio/test-cases/case-failed-report.png" alt="Failed execution report showing the run summary, the selected homepage test under Tests, and the Server Error (500) page captured during the run" />

Under **Tests**, select the case to see its details on the right. Scroll down in that panel to find the first red **×**. Here, **Launch browser** passed. Step **2** failed when action **2.1** tried to open the welcome page.

<DocScreenshot src="/img/zeuz-test-studio/test-cases/case-failed-step.png" alt="Failed action 2.1 with the message Welcome page returned HTTP 500 and buttons for Screenshots, View logs, and View trace" />

Use **Screenshots** to see what appeared on screen, **View logs** to read the recorded messages, or **View trace** to follow the actions leading up to the failure. These options depend on the evidence captured during the run.

Click **View logs** under the error message. In this run, the entry for **Step 2** shows the time, the page address, and the **HTTP 500** response. This tells you which request failed. You can use the timestamp and address to look for the corresponding error in the application logs.

<DocScreenshot src="/img/zeuz-test-studio/test-cases/case-failed-logs.png" alt="View logs dialog showing that Step 2 received HTTP 500 when opening the level one welcome page" />

To compare results, return to **Runs** and choose **Open report** for **1:24 PM**. Both steps now have green check marks. This confirms that the homepage loaded on the later attempt. The earlier report still preserves the HTTP 500 error for investigation.

<DocScreenshot src="/img/zeuz-test-studio/test-cases/case-passed-steps.png" alt="Later report for case 483 showing page measurements and green check marks for both steps" />

#### Reviews

Choose a run from the dropdown at the top of **Reviews**. **Passed** describes the execution result. **Verified** means a person reviewed and approved the test.

<DocScreenshot src="/img/zeuz-test-studio/test-cases/case-reviews.png" alt="Reviews tab showing a passed, verified run with a step list, earlier reviews, and a screenshot of the ZeuZ demo homepage" />

Select a step on the left to inspect its **Evidence** on the right. In this example, **Screenshots** shows the homepage captured during the passing run. Select a thumbnail to view the corresponding image.

##### View run report

Use **View run report** to open the full execution report for the run selected in **Reviews**. This opens an existing report without running the test again.

1. Check the date and time in the run dropdown on the left. In this example, the selected run is **Dec 13, 1:24 PM**.
2. Click **View run report** at the far right of the same row, beside the **Verified** badge.

<DocScreenshot src="/img/zeuz-test-studio/test-cases/case-view-run-report.png" alt="Reviews tab with the Dec 13, 1:24 PM run selected on the left and View run report beside Verified on the right" />

The report opens with the case selected under **Tests**. Check the overall result at the top and read **Run summary**. In this example, the homepage loaded successfully and both steps passed in a total of **3.74 seconds**.

<DocScreenshot src="/img/zeuz-test-studio/test-cases/case-review-run-report.png" alt="Passing report for the Dec 13, 1:24 PM execution with case 483 selected, its screenshot button, page measurements, and two passing steps" />

**Read the run overview**

| Report field | What it tells you |
| --- | --- |
| **Result and title** | **Passed** is the overall outcome. **Level one scenarios** is the run title. The single test in this run passed. |
| **Timeline** | The times at either end mark the start and finish of the run. Select a colored segment to inspect the corresponding test. |
| **Branch, date, and run label** | This run used the `main` branch. The date and time identify the execution. The tag `ayesha` is the label used to route the run to a runner. |
| **Tests, steps, and duration** | The report shows how many cases and steps ran and how long execution took. Here, one test containing two steps took 3.74 seconds. |
| **Application code** | When available, this identifies the recorded application revision. The example also flags uncommitted changes, which may matter when reproducing the result. |
| **Run summary** | A short description of what happened. In this run, the browser loaded the demo homepage successfully. |

**Inspect the test results**

Use **Tests** to select an individual case, **Features** to compare results by feature, or **Page speed** to explore recorded page measurements. The available tabs depend on the run.

The right panel shows the selected case’s name, ID, duration, and step results. Click **Screenshots** to see what the browser displayed. Expand a step with an arrow to inspect its actions. In this example, the green check marks confirm that both launching the browser and checking the homepage succeeded.

**Page speed**

Select **Page speed** beside **Features** to see the measurements recorded during this run. In the example below, **Page: /** identifies the homepage. Read the **Now** column for each measurement’s value. Expand a row to see which test recorded it, then select **History** to explore earlier results.

<DocScreenshot src="/img/zeuz-test-studio/test-cases/case-page-speed.png" alt="Page speed tab for the ZeuZ demo homepage showing all five measurements, their current values, ratings, and History links" />

| Measurement | What it tells you |
| --- | --- |
| **Page load** | How long the page took to load. The homepage loaded in about 1.76 seconds. The full test took longer because it also launched the browser and checked the response. |
| **Largest content shown** | How long it took for the largest visible image or block of text to appear. |
| **Layout shift** | How much visible content moved unexpectedly as the page loaded. A lower score means less movement. |
| **Page size** | The recorded size of the page resources, shown here in bytes. |
| **Failed files** | How many page resources failed to load. A value of zero means the browser recorded no failed resource loads. |

To compare this result with another execution, go back to **Reviews**, select a different run, and click **View run report** again. See [Run History](./Run%20History.md) for more ways to investigate a run.

##### Source

Select **Source** to read the code for the selected step. Use **Source file** to switch files. In this example, the step opens the ZeuZ demo homepage and checks that it receives a successful HTTP response.

<DocScreenshot src="/img/zeuz-test-studio/test-cases/case-review-source.png" alt="Source tab showing Current branch code on main, the Source file dropdown, and the homepage response checks" />

Check the label above **Source file**. **Current branch code** means you’re reading the code currently on the selected branch. It may have changed since the run. When investigating an earlier failure, compare the address in the code with the address recorded in that run’s log.

##### Log

Select **Log** to read messages saved for the test during the selected run. The passing run shown below says **This run kept no log for the test.** The measurements below it still show how long the homepage took to load and whether any files failed to load.

<DocScreenshot src="/img/zeuz-test-studio/test-cases/case-review-log.png" alt="Log tab for the passing run showing that no log was kept, followed by homepage measurements" />

If no log is available, check **Screenshots** for visual evidence or use the run dropdown to inspect a different execution. Expand **Earlier reviews** to see previous decisions and feedback. Learn more about [reviewing tests](./Reviews.md).

### Run one or more cases

#### Run test and the three-dot menu

When you open a case, look in the upper-right corner for **Run test** and **More actions (…)**.

<DocScreenshot src="/img/zeuz-test-studio/test-cases/case-more-actions.png" alt="Run test beside the open three-dot menu showing Copy file path" />

- **Run test** opens the **Run 1 test** dialog for the current case. Check the case name and branch at the top. Execution starts only after you choose **Run** in the dialog.
- **More actions (…) → Copy file path** copies the path of the case’s source file to your clipboard. Share it with a teammate or AI agent along with the branch name so they can find the same file. The copy icon beside the path in the case header does the same thing.

#### Select cases from the list

1. In **List** or **Groups**, check the cases you want to run. The selection toolbar appears in the upper-right corner.
2. Confirm the count. In the example, **1 test selected** means only the homepage case is selected. Use **×** to clear the selection.
3. Choose **Run** to open the run settings for your selection.

<DocScreenshot src="/img/zeuz-test-studio/test-cases/selection.png" alt="Selection toolbar showing 1 test selected, clear selection, Create video and Run" />

#### Configure and start the run

<DocScreenshot src="/img/zeuz-test-studio/test-cases/run-one-test-full.png" alt="Run 1 test dialog for the homepage case on main showing Variables, Environment, Run overrides, and a warning that no computer is connected" />

1. **Check the runner**: If you see **No computer is connected**, choose **Connect a computer** to set up a runner. If a runner is already configured, check that it’s online under **More options → Run on**.
2. **Choose the environment**: Keep **Workspace defaults** or select an environment. Under **Variables**, check the values your case needs. The dialog lists workspace variables, so use **Steps → Uses** to identify which ones apply.
3. **Set optional overrides**: In **Run overrides**, enter one `name = value` per line. For example, `zeuz:browser = chromium, firefox` requests a separate run for each browser. Check the run count at the bottom before continuing.
4. **Review More options**: Give the run a recognizable **Run title** and select an online runner under **Run on**. Leave **Splits** at **1** for a single case. Extra splits require available workers. You can also enable **Record video** or associate the run with a **Version** and **Milestone**.

<DocScreenshot src="/img/zeuz-test-studio/test-cases/case-run-options.png" alt="More options expanded with the selected runner marked Offline, one split, Record video, Version, and Milestone" />

Choose **Run** to submit the run, **Copy as command** to copy the equivalent command, or **Cancel** to close the dialog without starting a run. Check [Run History](./Run%20History.md) for the result.

### Edit a test case

1. Open **Code**, select the relevant **Source file**, and click **Edit test code**.
2. In **Test case workspace**, check the branch in **Explorer** and the file path above the editor. Open the case file to change the step order or the relevant step file to change the check.
3. Review any other cases that use a shared step. Choose **Save changes** when finished, then rerun the affected cases on the updated branch.

<DocScreenshot src="/img/zeuz-test-studio/test-cases/editor.png" alt="Test case workspace on main with the Explorer, steps and tests folders, and the homepage case open in the editor" />

## Guide for AI agents

You can ask an AI agent to explain a test, run it, or help you understand why it failed. Share the **case ID** and **branch** shown below the test name. If you’re asking about a past run, include the report link. For a new run, specify the environment to use.

**Example request**

> On the `main` branch, compare the failed and passing runs of case 483. Which step failed, and what did the logs show? Please leave the code unchanged.

The agent should link to the evidence and flag anything it couldn’t confirm. A person makes the final verification in [Reviews](./Reviews.md).

## FAQs / Troubleshooting

<details>
<summary>Why is the case missing?</summary>

Confirm the workspace and branch, clear active filters, and search by ID. If the case exists only in a local working copy, confirm that its file reached the selected repository branch under `tests/`.

</details>

<details>
<summary>Why can’t I start a run, or why is it still queued?</summary>

Before starting, check the selection, branch, run name, label, and split count. If the report already says **Queued**, check whether a runner listening on that label is online and free before submitting another run.

</details>

<details>
<summary>Why is a step missing from the Steps tab?</summary>

Open **Code** and check that the referenced step file and class exist on the selected branch. A shared step may have moved or may be available only on another branch.

</details>

<details>
<summary>Why does the last result still show a failure after I saved a fix?</summary>

Saving changes updates the definition. The earlier report still describes the code that ran at the time. Start a new run on the updated branch and compare the same step in both reports.

</details>
