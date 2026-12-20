---
sidebar_position: 2
sidebar_label: Workspaces
id: workspace
title: Workspaces
---

import MetaCard from '@site/src/components/MetaCard/';
import DocScreenshot from '@site/src/components/DocScreenshot';

A **Workspace** is the home for a product's tests, branches, run history, and collaborators. Each workspace has its own ZeuZ-hosted Git repository for tests. Optionally link your application code so your coding agent has context when writing tests.

<MetaCard
availableFrom="202605"
difficulty="🟢 Easy"
lastUpdated="20 Dec, 2026"
/>

## Why it matters / Use Cases

- **Organize testing by product or team**: Create a workspace for Example Books and invite your teammates. Everyone on the team can find the product’s test cases and review past test runs without sorting through results from other products.
- **Share and version automated tests**: Use the hosted test repository to sync changes across computers and work together on the same test cases.
- **Give AI context for writing tests**: Use a linked application repository so your coding agent can refer to the product code when drafting tests.
- **Develop test changes on a branch**: Create a branch such as `feature/checkout` to update checkout tests and their variables and attachments before sharing the changes with the team.
- **Control who can contribute**: Invite reviewers with **Read** access, test authors with **Write** access, and workspace administrators with **Admin** access.

## Prerequisites

- **ZeuZ account**: Sign in to Test Studio with your ZeuZ account.
- **Workspace access**: To open an existing workspace, you need access to it. If a teammate invited you, accept the invitation under **Pending invitations**. The **Team** section shows your role and what actions it allows.
- **Permission to create or manage a workspace**: Your account needs workspace management permission to create a workspace. Inviting teammates requires the **Admin** workspace role or ownership, along with workspace management permission.
- **Desktop app and local folder, when needed**: Use the desktop app to open a local project, clone the test repository, or sync a local copy. For **Open local project**, have access to the application folder on your computer and repository push permission. Test Studio prepares the hosted test repository when it creates the workspace.

## Find or create a workspace

Sign in to Test Studio with your ZeuZ account. In the top navigation bar, select **Workspace** → **Workspaces** to see your workspaces in the left sidebar.

<img style={{display: "block", maxWidth: "100%", aspectRatio: "450 / 451", height: "auto", objectFit: "cover", objectPosition: "bottom", borderRadius: "6px"}} width="450" src="/img/zeuz-test-studio/workspaces/workspace-menu.png" alt="Workspace menu open with Workspaces as the first option and Testing Workspace selected in the sidebar" />

- Use the search field to filter the workspace list by name. Select a workspace to open its project page.
- Under **Pending invitations**, accept an invitation to add the workspace to your list.
- Select **+ New workspace**, enter a **Workspace name**, and select **Create**. Test Studio prepares the hosted test repository and, on desktop, sets up a local clone.
<DocScreenshot src="/img/zeuz-test-studio/workspaces/new-workspace.png" alt="New workspace dialog with the Workspace name field and Create button" />

### Open a local project on desktop

**Missing the folder icon?** In the browser, **+ New workspace** fills the row. Use it to create a workspace. To open a folder on your computer, launch **Test Studio** from the Windows Start menu and select **Workspace** → **Workspaces**.

<div style={{display: "flex", flexWrap: "wrap", gap: "1rem"}}>
  <div style={{width: 280, maxWidth: "100%"}}>
    **Browser**

    <DocScreenshot src="/img/zeuz-test-studio/workspaces/workspace-web-sidebar.png" alt="Browser sidebar with a full-width New workspace button and no folder icon" />
  </div>
  <div style={{width: 280, maxWidth: "100%"}}>
    **Desktop app**

    <DocScreenshot src="/img/zeuz-test-studio/workspaces/open-local-project.png" alt="Desktop sidebar with the Open local project folder icon immediately to the right of New workspace" />
  </div>
</div>

In the desktop app, select the small folder icon (**Open local project**) to the right of **+ New workspace**, above the search box. Choose your product folder. If the project is already linked, Test Studio opens its workspace. Otherwise, Test Studio creates a workspace and sets up its test repository. If the folder has no Git history, Test Studio asks whether to create the first commit.

## Workspace overview

Select **Open test cases** to view and manage the tests in this workspace. **Working on** shows the active branch, and **Repository details** opens the hosted repository and local sync controls.

<DocScreenshot src="/img/zeuz-test-studio/workspaces/workspace-overview-live.png" alt="Testing Workspace showing Your tests, Test storage, Branches, Application code, Team, Time Zone, Certifications, and the Get started guide" />

Use **Time Zone → Change** to set the time zone that defines reporting days and when nightly reports are built.

### Certifications

Choose which frameworks appear on the **Security** page for this workspace.

1. Scroll to **Certifications** below **Time Zone**.
2. Select or clear individual checkboxes, or select **Turn all on** to include every framework.
3. Select **Save** at the bottom left of the list. The button stays disabled until you change the selection.

<DocScreenshot src="/img/zeuz-test-studio/workspaces/certifications.png" alt="Certifications with one framework unchecked and the Save button enabled at the bottom left" />

### Get started

The **Get started** panel on the right of the workspace overview highlights the next suggested step. Select any item to open your tests or start a guided walkthrough. You can work through the steps in any order.

1. **Open your test cases** – View and manage all test cases associated with the selected workspace and its active branch. You can review existing test cases or create new ones.
2. **Try changes on a branch** – Work on a separate [branch](#branches) within your workspace to try out changes without affecting the main branch.
3. **Link your application code** (optional) - Guides you through connecting an [application repository](#application-code). Your coding agent can use the linked code to write tests that follow your app’s screens and workflows.
4. **Invite a teammate (optional)** – Share your workspace with teammates and assign [access levels](#collaborators) to control what they can view, edit, or manage.

Select **×** in the upper-right corner of the panel to close it. To start the guide again, select **Replay tutorial** on the workspace overview.

### Test repository

Under **Test storage**, select **Repository details** to see the repository name, current branch, last push, and storage usage. Select **Copy clone URL** to copy the repository address.

<DocScreenshot src="/img/zeuz-test-studio/workspaces/repository-details.png" alt="Repository details with the rename pencil next to Copy clone URL and Sync below it" />

#### Rename test repository

You need workspace management permission and write access to the workspace.

1. Select the pencil icon next to **Copy clone URL**.
2. In **Repository name**, enter a name such as `checkout-tests`. Use up to 100 lowercase letters, digits, periods, underscores, or hyphens. Start with a letter or digit and omit the `.git` suffix.
3. Select **Save**. Renaming changes the clone URL. The repository stays in the same location on the server.

<DocScreenshot src="/img/zeuz-test-studio/workspaces/rename-test-repository.png" alt="Rename test repository dialog showing Repository name, Cancel, and Save" />

If you use the repository outside Test Studio, select **Copy clone URL** again and update any tools that use the old address.

#### Work with a local copy

Under **On this machine**, select **Clone test repo** if you need a local copy. **Sync** commits local changes, pulls remote changes, and pushes changes if your role and permissions allow it and the repository has enough storage space.

### Application code

Expand **Application code** on the workspace overview. **Your app's code** lists the repositories linked to this workspace. Your coding agent uses these repositories to write tests for your application.

<DocScreenshot src="/img/zeuz-test-studio/workspaces/application-code.png" alt="Application code section listing three linked source repositories" />

### Collaborators

#### Invite a collaborator

Workspace owners and admins with workspace management permission can invite teammates.

1. In **Team**, select **Invite**.
2. In **Invite collaborator**, search for a ZeuZ user and select their name from the results.
3. Under **Role**, choose **Read**, **Write**, or **Admin**.
4. Select **Invite** to send the invitation.

<DocScreenshot src="/img/zeuz-test-studio/workspaces/invite-collaborator.png" alt="Invite collaborator dialog with Test User selected, Role set to Write, and the Invite button enabled" />

| Role | Workspace access |
| --- | --- |
| **Read** | View workspace content. |
| **Write** | View and contribute tests. Actions such as pushing also require the corresponding ZeuZ permission. |
| **Admin** | Manage workspace members and branches when the account has the required ZeuZ permissions. |

#### Check whether an invitation was accepted

The invitation stays pending until the recipient accepts it under **Workspaces → Pending invitations**. To confirm acceptance, open **Team** and look for the green **Accepted** badge beside the collaborator’s name. The role appears on the right.

<DocScreenshot src="/img/zeuz-test-studio/workspaces/team.png" alt="Collaborators list showing a green Accepted badge beside Sazid and the Admin role on the right" />

Owners and eligible admins can change a collaborator's role or remove their access from the **Team** section.

## Branches

A **branch** is a separate copy of your workspace’s test cases, variables, and attachments. The branch you copy from is called the **parent branch**. Switch to the new branch before editing your tests. Your changes stay on that branch until you merge them into the parent.

For example, create `feature/login` from `main` and switch to it. Add a test for an incorrect password and run it to check the result. When you’ve reviewed the changes, merge `feature/login` into `main` so your teammates can use the new test.

Select **Branches** on the workspace overview. **Checked out** marks the branch you are working on. **Default** marks the branch used for new clones. In this example, `main` has both labels.

<DocScreenshot src="/img/zeuz-test-studio/workspaces/branch-overview.png" alt="Branches panel showing main as Default and Checked out, with Switch branch and New branch on the right" />

### Create a branch

1. Select **+ New branch**.
2. Enter a **Branch name**, such as `feature/login`.
3. Under **Parent Branch**, choose the branch to copy, such as `main`.
4. Select **Create branch**.

<DocScreenshot src="/img/zeuz-test-studio/workspaces/branch-create.png" alt="Create a branch dialog with feature/login as the branch name and main as the parent" />

The new branch starts with a copy of the parent’s test cases, variables, and attachments. Chats and earlier test runs stay on the parent branch.

### Switch branches

1. Select **Switch branch** to bring the branch list into view. If the workspace has more than 25 branches, use **Filter branches** to search by name.
2. Find the branch you want to work on and select **Switch to this branch** in its row.
3. Before editing tests, check that **Checked out** appears beside the branch you selected.

In this example, `main` is checked out. Select **Switch to this branch** beside `feature/login`. If your workspace only has `main`, [create a branch](#create-a-branch) first.

<DocScreenshot src="/img/zeuz-test-studio/workspaces/branch-switch.png" alt="Example branch list with main checked out and Switch to this branch beside feature/login" />

### Merge changes into the parent branch

After you switch to `feature/login`, check that **From main** appears under its name. This tells you that `main` is the parent branch that will receive your changes.

<DocScreenshot src="/img/zeuz-test-studio/workspaces/branch-merge.png" alt="Example showing feature/login checked out and Merge into main beside Switch branch above the list" />

1. Select **Merge into main** above the branch list. The button names the parent branch. If the active branch has no parent, this button is unavailable.
2. Review the changes and confirm the merge when you are ready to apply them to `main`.

To preview the process, select **Learn how to merge branches** below the list. The walkthrough highlights **Merge into main**. Selecting **Next** advances the tutorial without merging any changes.

<DocScreenshot src="/img/zeuz-test-studio/workspaces/branch-merge-guide.png" alt="Merge it back walkthrough highlighting Merge into main while feature/login is checked out" />

### Manage or restore a branch

Workspace admins can open the three-dot menu at the right of a branch. The available actions depend on the branch. In this example, `main` is the default branch and **Delete** is disabled.

<DocScreenshot src="/img/zeuz-test-studio/workspaces/branch-menu.png" alt="Branch menu showing Rename and a disabled Delete action" />

**Why is Delete disabled?**

Test Studio disables **Delete** if either of these conditions applies. If both apply, resolve both before trying again.

- **The branch is the workspace default**: Open the three-dot menu on another branch and select **Make default**. If the workspace has only one branch, [create another branch](#create-a-branch) first.
- **Test runs are queued or running on the branch**: Wait for those runs to finish, then reopen the branch menu.

**Branch actions**

- **Rename** changes the branch name. Earlier runs keep the name recorded at the time.
- **Make default** sets the branch used for new clones and moves default-branch push protection to it.
- **Delete** removes an eligible branch from the active list. To recover it, expand **Deleted branches** and select **Restore** before the date shown.

### Clean up unused items

Workspace admins can select **Cleanup → Scan for unreferenced items** to find rows, stored files, and repository references that are no longer in use. The scan only lists candidates. Review them carefully because confirming cleanup permanently removes the selected items.

<DocScreenshot src="/img/zeuz-test-studio/workspaces/branch-cleanup.png" alt="Cleanup panel with the Scan for unreferenced items button" />

## Rename, delete, or restore a workspace

Open the workspace you want to change. Select **Workspace settings** in the upper-right corner of the overview to see **Rename** and **Delete**.

<DocScreenshot src="/img/zeuz-test-studio/workspaces/workspace-settings.png" alt="Workspace settings menu with Rename and Delete" />

### Rename a workspace

Select **Rename**, replace the text in **Workspace name**, and select **Save**.

<DocScreenshot src="/img/zeuz-test-studio/workspaces/workspace-rename.png" alt="Rename workspace dialog with the current name selected and the Save button at the bottom right" />

### Delete a workspace

If you own the workspace and have workspace management permission, select **Workspace settings → Delete**. Check that you have the correct workspace open, type `CONFIRM` in uppercase, and select **Delete**.

Test Studio keeps the test repository as a backup for 30 days. Restore the workspace during that period if you need it back.

<DocScreenshot src="/img/zeuz-test-studio/workspaces/workspace-delete.png" alt="Delete this workspace dialog showing the 30-day backup period and the field for typing CONFIRM" />

### Restore a workspace

1. Select **Show recently deleted** at the bottom of the Workspaces sidebar.
2. Find the workspace by name and select **Restore**, the curved arrow immediately to the left of the red trash icon. This restores the workspace, its test repository, and its branches.

<DocScreenshot src="/img/zeuz-test-studio/workspaces/workspace-restore.png" alt="Expanded recently deleted list with a curved Restore arrow and a red trash icon beside each workspace" />

### Permanently delete a workspace

**This action cannot be undone.** It erases the repository and its history, run reports and artifacts, attachments, scheduled runs, and allocated test IDs.

In the recently deleted list, select the red trash icon (**Delete permanently**) beside the workspace. Type the exact workspace name to enable **Delete permanently**, then select it to confirm.

<DocScreenshot src="/img/zeuz-test-studio/workspaces/workspace-permanent-delete.png" alt="Permanent deletion warning with a field for the workspace name and a disabled Delete permanently button" />

## FAQs / Troubleshooting

### FAQs

<details>
<summary>What is the difference between the test repository and Application code?</summary>

The **test repository** stores the workspace's tests in ZeuZ. **Application code** lists the product repositories that your coding agent can refer to when writing those tests.

</details>

<details>
<summary>What is the difference between Default and Checked out?</summary>

**Default** marks the branch selected for new clones. **Checked out** marks the branch you are currently working on. To change your active branch, open **Branches** and select **Switch to this branch** on the branch you want.

</details>

<details>
<summary>Can I recover a deleted workspace or branch?</summary>

For a workspace, expand **Recently deleted** in the Workspaces list and select **Restore**. For a branch, open **Branches → Deleted branches** and select **Restore** before the date shown.

</details>

<details>
<summary>Why do report dates differ from my computer's date?</summary>

Reports use the workspace's **Time Zone** to determine when each reporting day starts and when nightly reports are built. Check the configured time zone on the workspace overview.

</details>

### Troubleshooting

**A workspace is missing from my list**

1. Clear **Search workspaces** and verify that you are signed in with the ZeuZ account that has access.
2. If a teammate invited you, accept the invitation under **Pending invitations**. If it is missing, ask the workspace admin to check the recipient and invitation status in **Team**.
3. If the workspace was deleted, expand **Recently deleted** and look for **Restore**.

**A workspace action is missing or disabled**

- For **New workspace**, check that your account has permission to create workspaces.
- For **Invite** or **New branch**, ask the workspace owner to verify your role. Branch creation also requires a provisioned test repository.
- For **Delete** in **Workspace settings**, check that you are the workspace owner and have workspace management permission.

**The repository won't sync or my changes didn't reach ZeuZ**

1. On desktop, open **Repository details → On this machine**. If there is no local test clone, select **Clone test repo**.
2. If Studio shows a branch mismatch, check **Working on** in the overview and the branch checked out in your local clone. Switch to the intended branch before syncing.
3. If **Sync** reports that changes were saved locally but could not be pushed, read the status message. Check your **Write** or **Admin** workspace role, repository push permission, and available repository storage.

**The linked application code is unavailable on this computer**

In **Application code**, check the repository names under **Your app's code**. If the desktop app asks for a local folder, use **Open local project** in the Workspaces list and select the folder for the matching repository.
