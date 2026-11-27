# MIFID_PocketMonitor — Developer Playbook & Skill Rules

## 1. Project Context
- **Project Name:** MIFID_PocketMonitor
- **Project Index:** #4 in Central Home Lab DIY Workspace
- **Local Path:** F:\Android\WorkSpace\Running\MIFID_PocketMonitor
- **Technology Stack:** Native Java / Android XML Layouts (minSdk 19, compileSdk 33, targetSdk 33, 128x128 160dpi Display)

## 2. Standard Agent Playbook

### Step 1: Inspect Before Modifying
- Always inspect existing code, layouts, configuration, and dependencies before making any changes.
- Understand how this component interacts with other Home Lab DIY projects.
- Check callers, consumers, database schemas, and API contracts.
- Review Git status before and after any changes (git status -s).

### Step 2: Architecture & Preservation Boundaries
- Preserve existing application functionality and business logic.
- Follow existing architecture and coding conventions.
- Do not refactor unrelated code.
- Protect database schemas, table definitions, and stored data.
- Never hardcode secrets, tokens, or credentials into source code or documentation.

### Step 3: Coordinated Task & Project Tracking
- **Asana:** Check the dedicated Asana board before beginning work. Update task status when work starts, becomes blocked, or completes.
- **Notion:** When architectural decisions, requirements, or verified milestones change, update the corresponding Notion project page.
- **OneDrive:** Reference and update project notes and detailed technical specifications in OneDrive.

### Step 4: Build, Test & Evidence
- Build affected projects using existing build tools (gradlew, dotnet build, or rduino-cli).
- Never claim builds or tests passed unless verified with actual execution logs.
- Never claim hardware verification when only software or build testing was performed.

### Step 5: Identification of Next Logical Activity
- Every development session must leave the project in a clean, reproducible state.
- Clearly identify the next prioritized, actionable task with testable acceptance criteria.

### Asana Task Synchronization Playbook

- **Dedicated Board GID:** `1220077989069255`
- **Board URL:** https://app.asana.com/1/1200830185862869/project/1220077989069255/list/1220078193642132
- **Task Search & Duplication Check:** Run `POST /v1/asana/get-project-tasks` with `projectGid: "1220077989069255"` before creating tasks.
- **Task Creation:** Call `POST /tasks` with `data: {"projects": ["1220077989069255"], "name": "<Title>", "notes": "<Technical Details & Acceptance Criteria>"}`.
- **Task State Transitions:** Keep task state updated through `Inbox` -> `Next` -> `In Progress` -> `Waiting` -> `Completed`.
- **Local Reference Logging:** Record all active tasks in `ASANA_TASKS.md` immediately upon creation.

## Central Platform Links
- **Notion Master Page:** https://app.notion.com/p/DIY-Home-Projects-4078643627db800890a8e03ff8e66348
- **Dedicated Project Notion Page:** https://app.notion.com/p/4-MIFID_PocketMonitor-40a8643627db807fa074f3547f0f74e0?source=copy_link
- **Dedicated Asana Board:** https://app.asana.com/1/1200830185862869/project/1220077989069255/list/1220078193642132
- **Asana Notes:** https://app.asana.com/1/1200830185862869/project/1220077989069255/note/1220078193642138
- **Asana Files:** https://app.asana.com/1/1200830185862869/project/1220077989069255/files/1220078193642139
- **GitHub Repository:** https://github.com/Chidambaramvalathappan/MIFID_Pocket_Monitor.git
- **OneDrive Technical Documentation:** https://1drv.ms/w/c/e35b2247afc5684f/IQD6eRZjEwBNQoUKLOAsGwx_AXKDUzDTqFojVG7wpcGHjRE?e=85Q1qY
- **Google Drive Storage:** https://drive.google.com/drive/folders/1T0W9qO_hZ9YF3aC2_ZfLp9nN8m4_kX1_
