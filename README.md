# LudoDock Studio

Plan a game, coordinate your AI team and test a playable build on your Mac.

**0.25.0 Beta 1 (42)** · Apple silicon · macOS 14+ · English and Russian

[Русский](TESTING-RU.md) · [Report a problem](https://github.com/zirix79/LudoDock/issues/new?template=bug.yml) · [Suggest a change](https://github.com/zirix79/LudoDock/issues/new?template=feedback.yml) · [What's new](CHANGELOG.md)

> **Availability** · This is the beta guide and public feedback space. There is no public installer in this repository yet. GitHub’s **Download ZIP** contains documentation and feedback forms. The application source is private.

## What you can do

| Start with | Use Studio to |
| --- | --- |
| A sentence or script | Define the player’s goal, choose a genre, platform and engine, then break the first scene into tasks. |
| An existing project | Review its structure, find the source of a scene, and preview assets without moving the originals. |
| A team of AI agents | Choose a lead, assign models and instructions by role, review what each agent received and inspect its work. |
| A playable build | Compare the game against its settings. For example, turn the camera with the same input at two sensitivities and compare the measured angles. |

Studio organizes the work. Your chosen models, game code, assets and review decisions determine the result. Try the built-in browser arcade without an API key. Native games require their own editors. A tool in the catalog may require an account, a license or a paid API.

## First session with a developer-provided build

1. Use a verified installer from the developer. If none has been provided, this page alone cannot install the app. Stop if macOS cannot verify the developer. Do not disable system protections.
2. Choose **New Game**, a browser arcade and a folder you control. Start from a new test project. Use **Builds** to play, adjust and restart. The built-in arcade does not require a model key or a separate engine.
3. Optionally use **Settings → Assistant** to create a private connection file. Give it only to the intended assistant. Allow one project, ask the assistant to fetch the latest guide and check status. Never post that file in an issue. Cloud services can charge separately.
4. In **Workshop → Code**, describe one improvement. Inspect the prompt before sending. Compare the proposal with your source and approve only understood changes. For version checkpoints you need Git from Apple developer tools.
5. In **Tests**, verify one standalone HTML game, try a replay and build a ZIP. In **Versions**, preview the reverse change. Check the original still works. Back up the workspace and Studio library separately.

## Mac menu bar

| Menu | Try this |
| --- | --- |
| LudoDock Studio | Open Settings with ⌘, or see the build in About. |
| File | Create a game, add a project folder or reveal the selected project in Finder. |
| Edit | Edit the focused text field or find text with ⌘F. |
| View | Open Home (⌘1), All Projects (⌘2), Project Dashboard (⌘3), Game Script (⌘4) or Media Library (⇧⌘M). Change the theme with ⇧⌘L. |
| Window | Minimize, zoom or bring Studio back after closing its window. |
| Help | Open the guide, tour or shortcuts. Prepare a feedback draft and review it before sharing. |

## Feedback

Use the [bug form](https://github.com/zirix79/LudoDock/issues/new?template=bug.yml) for reproducible problems or the [suggestion form](https://github.com/zirix79/LudoDock/issues/new?template=feedback.yml) for ideas. English and Russian are both welcome. Anyone can read a public issue. Use invented data and omit keys, connection files, local paths, chat transcripts and unpublished assets.

<details>
<summary>More beta exercises</summary>

## Plan what the player sees

Open New game → How it plays → Player menu, or select Player menu in the project sidebar. Check genre defaults with Preview flow. Choose the intro, pre-game choices, in-game assistance and how to resume. Select Save menu in an existing project.

Use your own PNG, JPG or MP4 up to 30 seconds and 16 MB. Prefer H.264 for compatibility. Video starts muted and can be skipped. The three built-in templates apply options in the test and the next ZIP. Studio and browser progress are separate. For engine projects and Workshop code the team must implement the plan and demonstrate it in the build.

## From a script to a playable scene

New installations start in English. Change language under Settings → General or replay the tour under Settings → About.

Choose “New game → Idea or script” or open Game script in a project. Paste text from any chat or import UTF-8 TXT, MD, Ink, Yarn or Fountain up to 160,000 characters. Start each section with a heading like “# Harbor”. Review scope, scenes and assignments. Creating a game adds its first tasks. For revisions use Review plan or Plan with agent, then Add tasks. Planning alone does not run the team.

Choose a chapter or task to check the original text. Search Project map by name, scene or task number with #. In Reference sources, check local files first. Browser search sends the phrase you type to the selected site. Verify attribution and terms before linking a reference to a scene. For a game with a linked HQ, use its own approval and source records.

Start small. Ask for one playable scene. Use Work for drafts and Ready for accepted results in a Studio workspace. Review dependencies before changing the script.

## Find a tool

Open Catalog and find the product by its icon. Check the card status for availability. For AI, go to Settings → Models & APIs, then assign roles in Orchestrator. For MCP, open the card and verify the tool list. A custom server may display the shared MCP mark.

## Try a development strategy

In New Game or Quality → Strategy, choose a preset. Compare what changes for the same scene, then adjust script fidelity, key scenes, background work or limits. Balanced allows two revisions and two rechecks after the first delivery and review. The 70–80% guideline concerns polish only. Required checks still apply. A linked external team receives these instructions and its lead enforces them.

## Answer an agent

A connected assistant can post a question in Studio. Check the project and sender, pick a suggestion or type your answer. **Later** keeps the card in a queue while Studio stays open. **Reply and continue** calls a model again and may incur charges. A queued Codex message is still awaiting delivery. Use the provider app for system prompts. Keep keys and private data out of questions and feedback.

## Try the story profile

Open **Scope and audience** in New Game or Script. Set 2 h 30 min, four levels, six missions, Easy and Normal, ages 10–15, strict language limits and no violence. Check the estimate of 25 minutes per mission. Change the count to five, save and reopen. Expect 30 minutes with the rest unchanged. Leave unknowns blank. Zero missions means none. These choices guide writing and testing. Store ratings are separate.

</details>

## По-русски

LudoDock Studio помогает превратить сценарий в план, распределить задания между ИИ-агентами и проверить игру на Mac. Здесь размещены [инструкция](TESTING-RU.md) и формы для [сообщений об ошибках](https://github.com/zirix79/LudoDock/issues/new?template=bug.yml) и [предложений](https://github.com/zirix79/LudoDock/issues/new?template=feedback.yml). Установщик пока не опубликован. Исходный код студии закрыт.

[Evaluation license](LICENSE.txt) · [Privacy](PRIVACY.md) · [Private reporting](SECURITY.md)

© 2026 Zirix Studio. All rights reserved.
