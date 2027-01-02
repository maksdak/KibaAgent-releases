<div align="center">

# KibaAgent

**Your own AI workspace on your own computer.**
Projects, chats, code, notes, mail and automations in one window, with local models and tools you install by a link.

[Download for Windows](https://github.com/maksdak/KibaAgent-releases/releases/latest) ·
[Download for Mac (Apple silicon)](https://github.com/maksdak/KibaAgent-releases/releases/tag/v0.1.38) ·
[Talk to us in KibaChat](https://chat.kibachat.app)

</div>

![Home: projects, models and limits](pictures/home.png)

---

## What it does

- **Projects in one place.** Every project keeps its own chats, plan, notes, files and memory, so the agent remembers what you did yesterday.
- **Agents that work for you.** Hand a task to an agent, watch it run, approve what matters, and get a clear report.
- **Code.** The agent reads, writes and tests code in a separate copy of your repository; every change is there for you to see.
- **Notes.** A notes vault with links between pages, backlinks and quick search.
- **Mail and documents.** Your mailboxes and documents next to the work they belong to.
- **Automations.** Agents and tools can become n8n automations for your project.
- **Install by link.** Paste a link to a local model or a tool from GitHub or a model hub; it installs into its own folder and never touches the app's code.
- **Work together.** Invite up to 10 people to a project by a link, with a role and rights for every folder and a chat of your own. The files live on the members' computers and travel encrypted.
- **From your phone.** Talk to your agent through the KibaChat bot when you are away from your desk.

| Code | Calendar | Automations |
|---|---|---|
| ![Code](pictures/code.png) | ![Calendar](pictures/calendar.png) | ![Automations](pictures/automations.png) |

The pictures show sample data.

## KibaChat: where KibaAgent lives with you

[**KibaChat**](https://chat.kibachat.app) is our messenger: chats, video meetings, a planner and an AI assistant,
on the web, Windows, macOS and phones. Connect KibaAgent to KibaChat and your agent answers you there, sends you its
reports and asks before it does anything important.

[Open KibaChat](https://chat.kibachat.app)

## What is new

**0.1.38** (2027-01-02, Windows and Mac)

- One honest model picker: Home shows the provider's whole model list, and a local row shows the models it really serves. A model you switched off is no longer offered unless you saved it.
- Under the Autopilot, the project's own checks run through npx (biome, eslint, tsc, jest, vitest, prettier) no longer ask for permission.

**0.1.37** (2027-01-02, Windows and Mac)

- The Autopilot no longer asks at every step of an older item: an item with steps that are not code goes back to the Brain, which plans it again and carries it through.
- Background reading and summaries use only the models you chose. A paid key is no longer spent when the Brain and the Hands run on local models.
- The Brain closes items that are out of date by itself.
- Harmless looks at files, folders and logs are no longer refused, and the check behind them is stricter about commands that only look harmless.
- A file another program holds for a moment no longer stops the whole queue.
- The winter background is off until you turn it on.
- The Mac version also gets everything from 0.1.35 and 0.1.36.

**0.1.36** (2027-01-02, Windows)

- With the Autopilot on, the Brain asks what it needs to know, shows you the plan and takes one yes. The same work no longer raises a second card.
- Questions from the coding agent go to the Brain first. You are called only when the answer is yours to give.
- Under the Autopilot, an item's own tests run by themselves. If a check needs your trust, giving it later resumes the work, and a result nobody checked is said to be unchecked.
- When an item is ready, tell the Brain to put it in: it copies the changes into the project and closes the item.
- Harmless looks at files and logs no longer ask for permission.
- Finished branches are joined after one yes; a conflict between them becomes a task.
- Lists that failed to load with "server unavailable" are now asked for again by themselves.
- The Brain no longer suggests installing models you did not ask for.
- Less processor use when a project has many finished logs.

**0.1.35** (2027-01-01, Windows)

- A local model chosen for the Hands now starts by itself when the Brain hands over work, even when its own server is switched off. The first time, KibaAgent asks you to confirm the program it will run.
- The model it starts leaves the graphics card after ten minutes without work and loads again with the next task. A server you started yourself is left alone.

**0.1.34** (2027-01-01, Windows and Mac)

- Fixed extra space under outgoing messages and the agent's status while it prepares an answer. Short messages keep their size when saved, including with longer translated timestamps.
- The Mac version also gets the recent Mail contrast, project-specific model settings and chat improvements.

**0.1.33** (2027-01-01, Windows)

- Mail is easier to read in both themes. Folder names, subjects, previews, addresses and attachments have stronger contrast. Plain-text messages use larger type, and unread subjects are bold.
- Fixed a Windows startup failure in the optional Ghidra integration on high-memory PCs. The Java runtime now has room to start within the per-process limit.

**0.1.32** (2027-01-01, Windows)

- Projects remember their own model choices, routing and backups.
- Improved project creation, folder favorites, message layout and progress colors.
- Added optional static analysis for trusted test builds.

**0.1.31** (2027-01-01, Windows)

- Fixed: the side chat sends your message from every tab, and on a running task it talks about that task's project.
- Fixed: the Hands no longer stop on a step that truthfully found nothing to change.
- Changed: the Brain is told to say a warning once, not in every answer.
- Changed: the line of what is running has an eye, not a play sign: it opens the work to watch.

**0.1.30** (2027-01-01, Windows)

- Added: models that other programs on your computer already hold are offered to the Brain and the Hands, and start when you choose them.
- Fixed: the Hands reach the models you connected in the installed app.
- Fixed: a stopped local model server is named at once when the Hands start.

**0.1.29** (2027-01-01, Windows and Mac with Apple silicon)

- Changed: work in a project no longer starts by itself. The Autopilot is off until you turn it on.
- Fixed: Stop is final. Work you stopped starts again only when you say so.
- Fixed: the Hands offer only models that can run on your computer.
- Fixed on the Mac: the restart of an update ends by itself.

**0.1.28** (2026-12-31, Windows and Mac with Apple silicon)

- Added: a board for a shared project: its parts, who works on which one, notes and links, seen by everyone in the project.
- Added: a person who joins later gets the earlier chat and the board of the project.
- Added: one ID for you in every team, and an invitation made for one person only.
- Added: a folder of a shared project can stay on your computer only.
- Added: ask the agent to add a website with events or a calendar feed, and it goes into your calendar. It asks you before removing one.
- Fixed: in Mail the agent has its own conversation again, with the message field in sight.
- Fixed: the licence is shown in Settings only, not in the menu.
- Fixed: the head of a project fits the window in every language.
- Added on the Mac: KibaAgent offers new versions and installs them itself.

**0.1.27** (2026-12-31, Windows)

- Added: KibaAgent finds your files by name on every drive of your computer, and says so when a search did not reach everything.
- Added: it can tell which programs are installed, what starts together with Windows, and how your printers and network are set up.
- Fixed: when the coding model you chose is gone, KibaAgent takes a working one by itself and says so in the chat.

**0.1.26** (2026-12-31, Windows)

- Added: KibaAgent looks for local models on every drive of your computer, in more formats, and sees model servers that already run. A model it can start runs from where it lies, after your yes; one it cannot start is listed with the reason.
- Fixed: when something is refused, a translated page now tells the reason instead of "Something went wrong".
- Fixed: the agent's list of upcoming events no longer stops at the end of the month.

**0.1.25** (2026-12-31, Windows)

- Added: "Share this project" on Home and in the head of a project, so the people you work with are one press away.
- Changed: models are chosen once, for the whole agent. A model you picked works in every project, whether it runs on your computer, by a key or by a subscription.
- Fixed: a chosen model is no longer lost when Windows holds the settings file for a moment.
- Fixed: a finished run of the Hands opens in the Code tab.

**0.1.24** (2026-12-30)

- Added: shared projects. Invite up to 10 people to a project by a link; each has a role and rights for every folder, and a folder can be closed to some of them. The files live on the members' own computers and travel encrypted; the members have a chat of their own.
- Added: every project keeps its records complete and in order: what is planned, what is done, which bugs are open and which are fixed.
- Changed: the winter background is fainter, so the text over it is easy to read.
- Changed: the menu of limits in the Project tab is clearer, and the Agent button counts what waits in the place you are in.
- Fixed: the built-in Hands work with every model you connected.
- Fixed: the KibaChat bot no longer stays "busy", and says so when it cannot read something you sent.
- Fixed: renaming, moving, deleting and undoing files is safer.
- Fixed: the installer closes only KibaAgent, never a program with a similar name.

**0.1.23** (2026-12-30)

- Added: the first version for Mac with Apple silicon.
- Added: a winter background behind the window's glass, with a switch in Settings, Appearance.
- Added: an empty Project tab offers to open a project or start a new one.
- Changed: the answers of a question card are one compact bar.
- Changed: old cards in "Waiting for you" fold by themselves into "Perhaps outdated" when their work was already done elsewhere.
- Fixed: the Programs page goes by the Hands chosen for the open project, not by the common choice.
- Fixed: programs you install while the app is open are found without starting it again.
- Fixed: moving and saving files is safer: a move to another drive checks every file before the original is removed.

**0.1.22** (2026-12-29)

- Added: small updates. From the next version on, an update that changes little is downloaded in seconds and installed without restarting the app.
- Added: the Overview of a project shows all of its work, also what was done in a terminal.
- Changed: new versions are looked for every 15 minutes and when you return to the window.
- Changed: the answers in the cards of "Waiting for you" take less room.

**0.1.21** (2026-12-29)

- Added: every card in "Waiting for you" has a cross that closes it, and an old card says when its work already looks done.
- Added: the project page and Home show work on the project that goes on in another program.
- Added: the description of a project is shown in the language of the app.
- Fixed: every project keeps its own Brain, Hands and models; some screens showed and changed the choice of all projects instead.
- Fixed: "compact" on Home always failed.
- Fixed: with "local only", cloud models that Ollama passes on to the internet no longer count as models of this computer.

**0.1.20** (2026-12-29)

- Added: Help, the 11 how-to guides and the privacy text in every language of the app.
- Fixed: button names that were half translated or wrong in some languages.
- Fixed: the n8n guide called the title of a row a button.
- Changed: after an update the app tells the licence server its new version at once, not up to a day later.

**0.1.19** (2026-12-29)

- Fixed: one lost connection no longer stops the KibaChat sign-in after you pressed "Allow" on the site.
- Fixed: "Download" of an update always takes the newest version.
- Fixed: the likely cause of the window blinking while you drag it. If you still see it, please tell us.
- Added: "A free model in 3 steps", a short guide in the first-run window and in Help, in every language of the app.

**0.1.18** (2026-12-29)

- Fixed: the notice about a new letter says who it is from.
- Fixed: Stop ends a running command too.
- Added: a new version shows its own window with one "Update" button.
- Added: "Show me where": ask how to find something in the app, and it opens the place and marks it.
- Added: the KibaChat bot sends a long answer as a file, and asks before it remembers a correction you sent from the phone.

**0.1.17** (2026-12-28)

- Fixed: signing in with KibaChat, which did not work in 0.1.16, and the commands in the bot's menu.
- Added: your agent's bot starts by itself in KibaChat after the sign-in.
- Changed: one licence is one computer; a reinstall on the same computer stays the same licence.

All versions: [releases](https://github.com/maksdak/KibaAgent-releases/releases).

## Install

1. Open the [latest release](https://github.com/maksdak/KibaAgent-releases/releases/latest).
2. Download `KibaAgent-<version>-setup.exe` and run it. It installs for your user only and needs no administrator rights.
3. The installer has no code signing certificate yet, so Windows may show "Windows protected your PC". Press
   **More info**, then **Run anyway**, only if you downloaded it from this page.
4. On the first start choose a model: a subscription you already have, an API key, or a local model on your computer.

**On a Mac:** download `KibaAgent-0.1.38-arm64.dmg` from the [release 0.1.38](https://github.com/maksdak/KibaAgent-releases/releases/tag/v0.1.38),
open it and drag KibaAgent to Applications. It is signed and notarized by Apple. The Mac version is new and little
tested. It offers new versions by itself; if you still have 0.1.24 and its restart does not finish, quit KibaAgent once from its
menu bar icon and the new version installs.

Requirements: Windows 10 or 11, 64-bit, or a Mac with Apple silicon (M1 or later). There is no version for Intel Macs.

## Your data stays yours

KibaAgent runs on your computer. Your projects, notes and mail stay on it; they go to a model or a service only when
you connect one yourself. The app collects no usage data. It contacts our server to activate and refresh its free
licence, to look for updates, and to report if its own program files were changed (never file names or contents).
If you share a project, its changes pass through our server encrypted, and the server cannot read them.
The complete list of requests is in [PRIVACY](docs/PRIVACY.md).

## Questions and problems

This is a test version. If something breaks, open an [issue](https://github.com/maksdak/KibaAgent-releases/issues) or write
to us in [KibaChat](https://chat.kibachat.app).

---

KibaAgent is free for everyone, for personal and commercial work. Its source code is closed; this repository holds only
the installers. See [LICENSE](LICENSE.md) and the [third-party notices](THIRD_PARTY_NOTICES.md). © 2026 Kiba Team.
