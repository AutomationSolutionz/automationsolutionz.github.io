---
sidebar_position: 0
id: onboarding
title: Onboarding
---

import MetaCard from '@site/src/components/MetaCard';
import DocScreenshot from '@site/src/components/DocScreenshot';

## Overview

**Onboarding** helps you start ZeuZ testing from the coding agent you already use. Choose a Test Studio workspace and a coding agent, copy the generated setup prompt, and send it from your application's repository. The coding agent sets up ZeuZ, asking you to approve sign-in in your browser if needed. It then helps you choose a test, builds and runs it, and saves it to your workspace. Test Studio also receives the published results.

<MetaCard
difficulty="🟢 Easy"
lastUpdated="30 Nov, 2026"
/>

## Why it matters / Use cases

- Start testing an application from your usual coding agent.
- Bind the setup request to the correct Test Studio workspace.
- Get a focused first-test recommendation before expanding coverage.
- Continue testing in an existing workspace without repeating initial discovery.

## Prerequisites

- Sign in to the intended ZeuZ server with access to a workspace, or permission to create one.
- Have your coding agent configured and able to open the application's code repository.
- Have permission to prepare ZeuZ in that repository and run tests against the intended environment. The agent follows the SDK setup guide linked in the generated prompt.

Opening onboarding, choosing an agent, or copying the prompt does not run a test. Execution begins through the conversation in your coding agent.

## Open onboarding and begin

Open [QA onboarding](https://qa.zeuz.ai/test-studio/Onboarding?restart=true). The welcome screen displays the ZeuZ logo and **Begin**. Select **Begin** and allow the welcome animation to advance to the workspace screen.

<DocScreenshot src="/img/zeuz-test-studio/onboarding/welcome-current.png" alt="Current QA onboarding welcome screen with ZeuZ branding and Begin" />

| Control | What it does |
| --- | --- |
| **Sound on / Sound off** | Toggles the onboarding audio. |
| **Back** | Returns to the previous stage when available. It does not undo work performed by your coding agent. |
| **Sign out** | Leaves the current ZeuZ account when the control is available. |

The current QA flow is **welcome → workspace → coding agent → setup prompt → paste guide → first run**. It does not use the previous eight-stage setup wizard. SDK and execution prerequisites are addressed through the coding agent's setup instructions.

## Choose or create a workspace

### Use an existing workspace

On **Where do you want to start?**, select the workspace you intend to use. The cards show the available workspace names; **Created by you** and **YOURS** identify workspaces you own. Selecting a card advances to the coding-agent choice.

<DocScreenshot src="/img/zeuz-test-studio/onboarding/workspaces-current.png" alt="Where do you want to start workspace chooser, ownership labels, and Start a new workspace instead" />

### Start a new workspace

1. Select **Start a new workspace instead**.
2. On **What should we call your workspace?**, enter a product or application name in **Workspace name**.
3. Select **Continue** to create it and proceed.

**Example Books** is the field's placeholder, not an entered name. **Continue** remains inactive while the name is empty. Use **Back** to return to the workspace chooser.

<DocScreenshot src="/img/zeuz-test-studio/onboarding/create-workspace-current.png" alt="New-workspace form with Workspace name placeholder Example Books and inactive Continue" />

## Choose your coding agent

On **Which coding agent do you use?**, select the agent where you will work on the application.

The current choices are **Claude Code**, **ChatGPT / Codex**, **GitHub Copilot**, **Cursor**, **Grok**, **DeepSeek**, **Z Code / GLM**, **Kimi**, and **Other**. Selecting a card opens its setup-prompt screen. **Other** provides the generic **Give this to your agent** handoff.

<DocScreenshot src="/img/zeuz-test-studio/onboarding/coding-agent-current.png" alt="Coding-agent chooser with nine options including ChatGPT and Codex, Claude Code, and Other" />

This selects the destination for the instructions. It does not sign you in to that provider or connect the external application automatically.

## Review and copy the setup prompt

For the illustrated choice, the next screen is **Give this to ChatGPT / Codex**.

1. Review the prompt. Scroll inside its panel to read all instructions.
2. Check the workspace name and ID embedded in it.
3. Select **Copy**.

<DocScreenshot src="/img/zeuz-test-studio/onboarding/setup-prompt-current.png" alt="Give this to ChatGPT and Codex with the workspace-specific setup prompt, scrollable instructions, and Copy" />

Use the prompt generated for your own workspace. Do not copy a workspace ID from a documentation screenshot. To change the selection, use **Back** to return through the agent and workspace choices, then generate the prompt again.

### What the prompt asks the agent to do

The current prompt requests setup or upgrade of ZeuZ testing in the application repository. Review the requested work, repository, workspace, and intended test environment before sending it.

| Situation or stage | Requested behavior |
| --- | --- |
| **SDK setup** | Follow the server's ZeuZ SDK setup guide; upgrade ZeuZ if it is already installed. |
| **Workspace connection** | Help with sign-in if needed and use the workspace already named in the prompt. |
| **Workspace already has tests** | Skip the initial discovery and first-test creation steps, and report what `python -m zeuz next` suggests. |
| **Initial discovery** | Spend at most five minutes reading code, identify one to three frequently used features and a few requirements for each, then write and push the feature map and list. |
| **Test selection** | Suggest tests, put the recommendation first, and ask where the tests should run. |
| **First execution** | Build the test you pick, run it, and publish the report when it passes. |
| **Broader coverage** | Offer a fuller application map and requirements list afterward. Explain that it takes longer and start only after you agree. |

The five-minute limit concerns the initial code survey. It is not a time limit for SDK installation, test authoring, or execution.

## Paste the prompt into your project

After copying, the page displays **Copied. Paste it into ChatGPT / Codex.**, **Show prompt**, a paste guide, and **I've pasted it**.

1. Open the selected coding agent and the application's repository.
2. Paste the copied prompt into the conversation and send it.
3. Return to onboarding and select **I've pasted it** when available.

Use **Show prompt** to review the setup text again. The embedded guide illustrates the handoff; it does not operate your coding agent or send the request for you.

<DocScreenshot src="/img/zeuz-test-studio/onboarding/paste-guide-current.png" alt="Copied confirmation, Show prompt, embedded ChatGPT and Codex paste guide, and I've pasted it" />

**I've pasted it** is your confirmation to continue. It is not evidence that the SDK was installed, a test was created, or an execution passed.

## Continue until a run is published

The next screen displays **Waiting for your first run**. Answer the agent's questions in the coding-agent conversation, including which test to build and where it should run.

The page says it changes automatically when the run arrives. Keep the selected server and workspace consistent with the generated prompt. Judge the result from the actual execution report, rather than the welcome animation or copy confirmation.

<DocScreenshot src="/img/zeuz-test-studio/onboarding/waiting-current.png" alt="Waiting for your first run with instructions to answer the agent's questions and Open Test Studio instead" />

Select **Open Test Studio instead** if you want to leave the waiting screen and use the application. For execution evidence and results, see [Run History](<./Run History.md>). For a view across recorded results, see [Reports](./Reports.md).

## Guidance for AI agents

- Use the server, workspace name, and workspace ID supplied in the setup prompt. Do not substitute IDs from screenshots or examples.
- Follow the linked SDK setup guide from the application's repository.
- Respect the existing-tests branch: report the recommended next work instead of automatically repeating initial discovery.
- Keep the initial survey focused. Ask which suggested test to build and where to execute it.
- Obtain the user's agreement before the longer full-coverage task.
- Distinguish copied instructions, completed setup, authored tests, and actual execution results. Publish and report the observed outcome.

## FAQs / Troubleshooting

<details>
<summary>Why can't I find Run setup again or the old Dependencies step?</summary>

The QA onboarding flow has changed. Open the onboarding link above and follow **Begin**, workspace selection, and the coding-agent handoff. The current QA Account settings do not show the former **Run setup again** card. The generated prompt directs the coding agent through SDK setup.

</details>

<details>
<summary>Why is Continue inactive when I create a workspace?</summary>

Enter a workspace name. **Example Books** is only a placeholder. If you already have the workspace you need, use **Back** and select its existing card.

</details>

<details>
<summary>Does Copy install ZeuZ or start a test?</summary>

No. It copies the setup instructions. Open your application's repository in the selected coding agent, paste the request, and send it. Follow that conversation to complete setup and select the test.

</details>

<details>
<summary>The prompt names the wrong workspace. What should I do?</summary>

Use **Back** to return to workspace selection. Choose the correct workspace, select the agent again, and copy the newly generated prompt. Check both its name and ID before sending.

</details>

<details>
<summary>Why is onboarding still Waiting for your first run?</summary>

Check the coding-agent conversation. The agent may be waiting for sign-in, your test selection, an execution location, or completion of setup or a run. Confirm the same ZeuZ server and workspace are in use and that the execution report has been published. The waiting screen does not execute the copied request itself.

If the workspace already has tests, the generated prompt asks for the next-work recommendation rather than automatically creating and running another test. Review that recommendation and instruct the agent to proceed with the work you choose.

Use **Open Test Studio instead** if you want to inspect the application while continuing the conversation.

</details>

<details>
<summary>Why is the work taking longer than five minutes?</summary>

The prompt limits the initial code-reading stage to five minutes. Installation, authentication, test creation, execution, and any separately approved coverage work can take additional time. Check the current stage in the coding-agent conversation.

</details>

<details>
<summary>Can I use onboarding without sound?</summary>

Yes. Use the sound control at the top right to turn audio off. Follow the visible text and controls. Audio or an illustrated paste guide does not establish that a real test has run.

</details>
