# Ghost Foreman — Plan v2.0

**Your agents work. You have a life.**

*(This plan was originally written in Japanese. This is the English translation prepared for the submission; the content is the same.)*

November 18, 2026 / Kiroween 2026 (Frankenstein category, Best Kiro Crew App prize) development plan

## 1. Concept

Ghost Foreman (the "ghost site foreman") is a Kiro Crew app that manages, on the human's behalf, a production site where several AI agents work in parallel. The owner focuses on the production policy and the important decisions, and leaves proxy answers to confirmations, ordering work, progress management, information gathering, and expense management to the ghost. Production can continue while the owner is away from the PC: commuting, on a lunch break, exercising, or sleeping.

It solves the problem that the more AIs you run, the more confirmations, instructions, and deliverables the human has to handle, until the human becomes the bottleneck of production. It lets people who are not familiar with programming run a team of AIs in natural language.

The intended users are solo developers, game creators, creators who handle several projects, and small teams that use AI. In particular, it assumes people on AI plans of $100-200 or more per month who run a dozen or so AIs in parallel, including several sessions of the same service. It also works with a small number of AIs. It also serves users who want to keep extra API costs down.

## 2. Basic Structure and Implementation Policy (Original Implementation x Integration of Existing Kiro Crew Features)

Human ⇄ Ghost Foreman (contact point and site foreman) ⇄ several projects / agents (Kiro Crew host platform)

- Human: decides the goals, the production policy, the budget, the authority, and the important decisions.
- Ghost: organizes projects, answers known decisions on the human's behalf, asks the necessary reverse questions, coordinates between agents, runs planning brainstorms, gathers information, and escalates to the human.
- Agents: handle implementation, review, research, testing, planning, and so on. Same or different backends such as Claude Code, Codex, and Kiro are handled in several sessions.
- Projects: each has its own specification, work queue, budget, deliverables, and decision history. Searching and conversation across projects are possible, but information from another project is never mixed in without permission.

Ghost Foreman is a single operating window, and it does not need to re-implement all the actual work and host platform features itself. **It uses as they are, as far as possible, the features that Kiro Crew 0.12 provides as standard (parallel sessions, Git worktree isolation, notifications, the approval mechanism, browser handover, and so on), and Ghost Foreman concentrates on its own implementation of the "brain, autonomous coordination, and planning support of a site foreman".** The ability to talk directly to a specific AI is also kept.

### Implementation and Integration Policy by Feature

| Feature area | Implementation / integration policy | Concrete structure |
|---|---|---|
| **Proxy decisions and reverse-probing (Spec A)** | **Original implementation** | Reference to confirmed specifications and selective memory, reverse questions to the asking AI, organizing options, organizing conflicts of opinion between AIs, audit log |
| **Parallel operation and progress management (Spec B)** | **Use Kiro Crew's existing features** | Use Kiro Crew's Slots / Bots (Git worktree isolation, Work Ledger) and job mechanism, and Ghost Foreman controls ordering, priority, and handover |
| **Use of compute resources and free API tiers (Spec C)** | **Kept (original implementation + SDK use)** | Routing to official free API tiers such as Gemini and to low-cost AIs, switching and resume reservations when a tier runs out, measurement data such as `/api/sessions/usage`, and budget management |
| **Brainstorming and meeting room (Spec D)** | **Original implementation** (for brainstorming only, Claude Code / Codex are started directly outside Kiro Crew) | Independent idea generation by several AIs (different services, or several slots of the same service) → mutual critique → the ghost's organization of the points at issue; joining midway, minutes, temporary saving of plans. Participants only exchange text (see "Policy for starting AI meeting participants" below) |
| **Selective memory and production rules (Spec E)** | **Kept (original implementation)** | Distinguishing one-time answers from permanent rules, managing scope (all / project / individual) and versions, generating handover material for new sessions |
| **Notifications and remote operation (Spec F)** | **Use existing features** | Use Kiro Crew's standard PWA push notifications (iOS supported), notification events, and messaging integration, with the ghost aggregating notifications and controlling modes (at home / away / do not disturb) |
| **Deliverable management and review (Spec G)** | **Prefer existing features** | Prefer Kiro Crew / Git diff display, Live Browser, and so on, and connect to Ghost Foreman's review instructions and the ordering of fix tasks |
| **PC control management (Spec H)** | **Technical verification** | While checking the range of Kiro Crew's Live Browser Takeover and similar, verify a method for reserving, releasing, and stopping an OS-level screen and input operation lease |
| **News gathering (Spec I)** | **Kept (original implementation)** | Gathering information on games, AI, tools, hackathons, and so on according to the fields of interest and the projects in progress, separating fact from estimate, and passing it directly to meetings and tasks |
| **Voice operation (Spec J)** | **Prefer existing features** | Prefer the phone OS / browser standard voice input and output and host features, and read out reports and reconfirm voice instructions and important operations while the owner is moving or exercising |

### Policy for Starting AI Meeting Participants (owner's decision, November 2026)

In Kiro Crew 0.12.2, an app cannot choose the backend (Claude Code / Codex, and so on) of the slots it creates itself (with the app token, `/api/spawn` and `/api/acp-backends` cannot be used, and `ctx.spawn` has no backend option). Brainstorming with different AIs is a main feature of Ghost Foreman, so, by the owner's decision, the policy is as follows.

- Development work and progress management continue to use Kiro Crew's existing features.
- For brainstorming only, direct starting of Claude Code and Codex is allowed.
- Meeting participants are not allowed to operate tools, and are limited to text input and output.
- Emergency stop, run records, and memory management are implemented on the Ghost Foreman side.
- It is stated clearly that this runs outside Kiro Crew.

Kiro participants run, as before, in Ghost Foreman-managed slots (inside Kiro Crew).

## 3. Full Feature Specification

### A. Site Foreman and Proxy Decisions (original implementation)

1. Receive confirmations, questions, options, and approval requests from AIs, tied to the project, session, and question ID.
2. Refer to confirmed specifications, previously approved answers, production rules, and the delegated scope. If it can decide, record the grounds and the answer, return it to the original AI, and resume the work.
3. If information is missing, first ask reverse questions to the asking AI or the related owner. Decide once the needed information is gathered, and if it is still unclear, notify the human.
4. An inquiry to the human comes with the original text, the background, the options, the differences, the impact, and a recommended option with its grounds. The human can answer by choosing or in free text, and can answer a question with a question.
5. The human can ask the ghost things like "What is the difference between JSON and SQLite?" or "Which is more convenient this time?", and can have the responsible AI asked again if needed. After the decision, it is conveyed to the original AI.
6. Aggregate confirmations of the same kind and answer them together when the scope matches. Detect conflicts of opinion between AIs, and organize the points at issue, the grounds on both sides, and the differences each choice makes. A reconsideration can also be ordered.
7. Prevent unauthorized changes to confirmed specifications. New policies, changes to confirmed specifications, conflicts of decision criteria, and operations beyond authority are confirmed with the human. Confirmed matters can be changed only by the human, or within an explicitly stated delegation.
8. Hold cases that cannot be decided, and switch to work that does not depend on them where possible. In particular, avoid stopping Claude, which asks for many confirmations, as far as possible. Never keep asking questions or retrying forever.
9. Save the original text of proxy decisions, the referenced material, the rules applied, the answer, the result, and the time in the audit log. The human can check and correct them afterward.

Note: Natural-language questions and approval requests for tool execution are kept separate. The latter go through the host's permission mechanism (`/api/approvals`, Kiro's Approve for me, and so on), and are handled only when the authority for proxy decisions is explicitly granted. Operations that require human approval are never bypassed.

### B. Multiple AIs and Project Progress Management (use Kiro Crew's existing features)

- Manage AIs by individual session (Slot / Bot), not by service name. Show the role, the assigned project, the running state, the current work, the reason for waiting, and the next work.
- Set the priority, the number of simultaneous runs, the dependencies, the deadline, the running time, and the retry limit across several projects.
- Place new orders, break down tasks, specify goals and end conditions, and reserve the next work in natural language. Assign suitable work to AIs that become free.
- When the specified conditions are met, hand the deliverable to the next owner (implementation → review → fix → retest, and so on). On failure, fix it within the retry limit.
- Manage the completion, interruption, resumption, expiry, and errors of work, and make it possible to stop by unit of work / by agent / by project / everything.
- Show the work state, the number of completed items, and the unresolved matters for each project. Show a progress rate only when a denominator can be defined, and show the state otherwise. Distinguish forecasts as estimates with grounds.
- Prevent conflicts on the same file or branch. Use the Git working tree isolation and branch isolation mechanisms of Kiro Crew's Bots and similar, and do integration by the default procedure.

### C. Compute Resources and Expense Management (keep the use of free API tiers)

- Manage each AI's pricing form (contract plan, free API, paid API, and so on), available models, strengths, budget, and usage limits.
- Use the free tiers of official APIs that are permitted (such as the Gemini API free tier). Summaries, classification, simple research, first triage, and similar can go first to low-cost / free-tier AIs that meet the quality and the required authority. Complex reasoning, implementation, and important review are assigned to suitable AIs.
- When a free tier reaches its limit, switch to another available AI, reserve a resume after the tier recovers, or hold. Switching to a paid API happens only within the permission and budget specified by the human.
- Total the cost by project, by service, and daily / weekly / monthly. Clearly distinguish the figures obtainable through Kiro Crew's `/api/sessions/usage` and similar, the "unknown" display used when the usage allowance or the cost cannot be obtained, and the "estimate" display for estimated values. Separate monthly contract fees from additional API fees.
- Set limits on additional cost, the number of sessions, retries, and running time. Manage parallel orders including the reserved amount, and stop or confirm if the limit might be exceeded.
- The user chooses which AIs and API keys are used. Do not run several accounts to get around free tiers, and do not use unofficial connections. The user also specifies whether unpublished production material may be sent to a free tier.

### D. AI Meeting Room and Planning Secretary (original implementation)

- Can hold planning consultations, brainstorms, and problem-solving meetings. The participating AIs can be chosen freely, and several of the same service can take part.
- The participating AI is chosen per participant from Kiro / Claude Code / Codex / Gemini. Kiro runs in a managed slot inside Kiro Crew, and for Claude Code and Codex Ghost Foreman starts the CLI directly (Chapter 2, "Policy for starting AI meeting participants"). For Gemini, Ghost Foreman calls the Gemini API free tier (Spec C). The screen and the minutes show, for each participant, "Run in Kiro Crew", "Run outside Kiro Crew", or "Run outside Kiro Crew (Gemini API free tier)".
- Whether to send the content of a meeting (unpublished production information) to Gemini is chosen by the human for each meeting (owner's decision, November 2026). Gemini does not take part in a meeting without permission, and nothing is sent. The permission is kept in the minutes, is valid only for that meeting, and does not change the global setting (sending unpublished material to the free tier). When Gemini cannot answer because of the free-tier limit or a key rejection, no other AI answers in its place and no switch to a paid API takes place.
- Participants outside Kiro Crew are started with tools, MCP, web search, and file writing disabled, and are ended on the spot when use of a tool or a request for an API key is detected. A participation check is run at the start of the meeting, and the AI name and model the participant states are recorded.
- Runs outside Kiro Crew are kept in Ghost Foreman's run record (start time, end reason, duration, and only a hash of the prompt), and are ended immediately by the emergency stop. The cost is shown as "unconfirmed" as use within the contract plan, and is not shown as $0.
- The flow is independent idea generation → mutual critique and improvement → the ghost's organization. The number of rounds, the time, the cost, and the deadline of the discussion can be set.
- The human can join midway, ask reverse questions, give extra instructions, and replace participants. Meetings can be interrupted, saved, and resumed.
- Ideas can be saved temporarily the moment they come to mind. The minutes, each proposal, the points of conflict, and the undecided matters are kept, and only the proposal the human adopts moves to production. Nothing is implemented without permission at the consultation stage.
- From the cross-project chat, the owner can ask about progress, check deliverables, ask an individual AI, place new orders, start meetings, make reservations, and change settings. The target is identified even when instructions for several projects follow one another.

### E. Selective Memory and Production Rules (kept)

- Register the human's decision criteria, preferences, production policies, and reference material. Specify the scope: all / project / individual project.
- Confirm when the human's answer is to become a future decision criterion. Distinguish one-time answers from permanent rules, and never rewrite confirmed specifications automatically.
- Provide a list of decision criteria, their grounds, versions, editing, withdrawal, and conflict checks. Manage them so that the newest confirmed specification takes priority.
- Organize past conversations, deliverables, and work status, and create handover material for new sessions. Avoid re-injecting the whole history without limit.

### F. Notifications, Away Mode, and Remote Operation (use Kiro Crew's existing features)

- At-home mode: the ghost is the first contact for confirmations while the human is at home, and does not interrupt the human's work.
- Away mode: continue proxy decisions and ordering while the human is out, and notify the phone only when necessary.
- Do-not-disturb / focus mode: specify the time, the end time, and the notification conditions. Everything except important notifications is held and aggregated, and reported at the specified time.
- The confirmation flow is: "responsible AI → the ghost's proxy decision or reverse question → push notification / ringtone / vibration to the human only when it cannot be resolved → answer → return to the original AI". Duplicate notifications for the same matter are suppressed.
- Notification delivery itself uses Kiro Crew's installed web app (PWA, iOS-supported push notifications) and standard notification events, and answering, reverse questions, holding, stopping, and new orders are possible from the phone. Unprocessed matters are kept across connection drops and restarts.
- Report progress, completed deliverables, proxy decisions, unresolved matters, failures, and cost while away, on returning home, and at fixed times. A morning report, budgeted overnight operation, and orders at a specified time can be reserved.

### G. Deliverable Review and Checking Production Work (prefer existing features)

- Access to and preview of documents, code, images, video, logs, screenshots, and builds.
- Before / after comparison, highlighted differences, display of the reason for a change, and version history. Direct comments on changed places and fix instructions in natural language.
- Adopt, reject, and restore by unit of change. Prefer Kiro Crew's and Git's existing worktree and diff features, and do it in a way that does not destroy other work.
- For prototypes that run in a browser, provide a link that can be checked on the phone or in Kiro Crew's Live Browser. For native games and the like, show recordings and screenshots depending on the supported environment.
- Connect test results, reproduction steps, expected versus actual behavior, and bug reports to the responsible AI's fix tasks.

### H. PC Control Management and Automated Test Play (technical verification) *Currently simulated only (§7, "Implementation status")

When Codex or another AI tests a game using the actual PC screen, mouse, and keyboard, PC control is also treated as a shared resource. For operations inside the browser, Kiro Crew 0.12's Live Browser & Control Takeover is used first, and for whole-desktop operation it is implemented in stages based on technical verification on real machines.

- Human first. Show the PC usage state, the AI that is operating, and the reserved work. Do not take over the human's operation without explicit permission.
- Screen operation by AIs reserves an exclusive operation lease (Desktop Lease) per device. This prevents input conflicts between AIs, and AIs that are waiting can do work that does not need PC operation.
- Reserve and run test play at specified times, such as while out, bathing, or sleeping. When the human returns to the PC, control is handed back, and tests that can handle it are interrupted and resumed.
- Design it so that the human can take control back immediately with a stop button or the device's own emergency stop operation. For external operations that cannot be interrupted, show that limitation.
- Save play recordings, screenshots, input records, crashes, bugs, and test results. Where possible, prefer headless runs and isolated environments to reduce screen occupation.

### I. Fields of Interest and Production News (kept) *Currently only summaries of a URL you specify (§7, "Implementation status")

- Gather news according to the owner's interests and the projects in progress: new game releases, competitors, market trends, AI service features and pricing, development tools, hackathons, grants, and so on.
- Show the source URL, the publication date, the summary, and the reason for gathering it. Distinguish fact from estimate, such as sales numbers versus review counts. The target fields, the frequency, and the exclusion conditions (such as age conditions) can be set in natural language.
- From a news item, move directly to additional research, competitor analysis, an AI meeting, saving a plan, or a new task. The cost of gathering information is also managed within the free tier and the budget.

### J. Voice Operation (prefer existing features) *Currently not implemented (§7, "Implementation status")

- Questions, orders, answers, and fix instructions through the phone or browser standard voice input, the Web Speech API, and host features; reading out work reports and news; and joining AI meetings by voice.
- Intended for situations where a screen is hard to see, such as moving or exercising. Text input and text display are always available too.
- Important approvals by voice, and instructions that were heard ambiguously, are confirmed before they are carried out.

## 4. Screen Structure and Presentation

Desktop: the all-company dashboard, project details, AI / work queue, the consultation inbox, the cross-project chat, the meeting room, deliverable review, expenses and usage, news, and settings / history. It makes use of the shared components of `@kirocrew/app-sdk/ui` while providing Ghost Foreman's own supervision view.

Entrance to operation (shared by desktop and phone, owner's decision, November 2026): so that people who are not engineers can use it, the first screen starts from "What would you like to do?", and the user picks what they want to do (consult the AIs / answer the AIs' questions / see how the AIs are doing / look up news / see the rules you decided). The way notifications arrive is chosen from "At home / Away / Do not disturb". The standing settings for notifications and sending to Gemini, cost and usage, the external AI run record, the notification history, the decision record, and the AIs' technical information move to "Details & settings". Functions are not reduced, only their place changes. The emergency stop button is always shown on every screen, and the display while stopped and the confirmation to resume are the same on every screen. The difference between a real connection and a simulation is always shown in plain words (real AI / sample for the demo).

Phone: centered on chat with the ghost, today's report, waiting decisions, production work, news, voice input and output, and the stop operation. From a received notification it goes straight to the relevant matter, so that people without specialist knowledge can handle it by conversation.

Halloween presentation: a small ghost plays the site foreman. A UI idea based on a deep night color and soft purple. Busy, waiting-for-decision, and away states are conveyed by the ghost's expression and movement. The presentation is used to make the work state easy to understand, and readability comes first.

## 5. Usage Scenes (a day's simulation)

| Time | Human | Ghost Foreman |
|---|---|---|
| Morning, commuting | Checks progress on the train. Consults about a plan that came to mind. | Manages the AI slots of several projects and answers Claude's confirmations by proxy. Notifies only the cases that need a decision. Also reserves the next work. |
| At work | Concentrates on the day job. | Continues work coordination, research, and proxy decisions. Notifications are aggregated under the specified conditions. |
| Lunch break | Answers consultations while eating lunch. Compares design proposals. | Organizes conflicts of opinion between AIs and conveys the human's fix instructions. Holds a brainstorm that runs until 18:00. |
| Train home | Checks deliverables, meeting results, and related news. | Expands into market research and resumes the planning meeting. Replaces participating AIs. Reserves work for after getting home. |
| Gym | Listens to a report by voice while pedaling the bike, and joins the meeting. | Proposes and switches to an alternative AI when the free tier runs out. Also reserves the next morning's work. |
| Home, bath | Time with life and pets. | Uses the PC operation lease to run test play and recording. |
| 22:00 at the PC | Checks diffs and deliverables. Uses the PC themselves. | Hands PC control back. Accepts review, fixes, and restoration. |
| Sleep | Specifies the next morning's report time and the extra billing limit. | Runs the night work and makes proxy decisions within the permitted range. Prepares the next morning's report. |

The numbers and times are examples that show the usage experience, not a performance guarantee.

## 6. Implementation Design (draft)

An installable standalone app hosted on Kiro Crew (conforming to the `app.json` manifest). It consists of a React / TypeScript screen (`@kirocrew/app-sdk`), Python backend hooks (`backend.hooks`) and `kirocrew-client`, and a set of MCP tools. It does not assume that the host is modified.

| Component | Main responsibility | Implementation class |
|---|---|---|
| Crew Adapter & Managed Slots | Creating Ghost Foreman-managed slots, getting history, sending messages, and integration with approvals, events, and jobs | SDK use + original adapter |
| Supervisor | Classifying confirmations, referring to rules, reverse questions, answers, organizing conflicts of opinion between AIs, and deciding on notifications | **Original implementation (core)** |
| Meeting & Idea Engine | Independent idea generation by several AIs, mutual critique, organizing the minutes, and temporary saving of plans | **Original implementation (core)** |
| External AI Runner | For brainstorming only. Starts the Claude Code / Codex CLIs directly without tools, and handles limits on simultaneous runs and free memory, emergency stop, and run records (outside Kiro Crew) | **Original implementation** (only within the starting policy of Chapter 2) |
| Policy & Selective Memory | Confirmed specifications, separating one-time answers from permanent rules, the delegated scope, versions and scope, and generating handover material | **Original implementation (core)** |
| Free-Tier & Provider Router | Preferring free API tiers such as Gemini and low-cost AIs, switching and reserving a resume at the limit, and `/api/sessions/usage` integration | **Original implementation + SDK use** |
| News Collector | News gathering by field of interest and project, separating fact from estimate, and passing it to meetings and tasks | **Original implementation** |
| Scheduler & Artifact Bridge | Bridging to Kiro Crew's jobs / Cron / Slots / Git diff / Live Browser | **Prefer existing features** |
| Notification & Voice Bridge | Mode-based aggregation of Kiro Crew's notification mechanism (PWA Push and so on) and integration with browser / OS voice input and output | **Prefer existing features** |
| Desktop Lease | Reserving and releasing the operation lease per device, emergency stop, and test records | **Technical verification** |

Persistence uses app-dedicated storage (`permissions.storage: true`) or an app-managed SQLite. The minimum data units are Project, AgentSession (Managed Slot), Task, Question, Decision, Policy, Artifact, Budget, Usage, Meeting, Idea, NewsItem, and DesktopLease. Question IDs and processing results are saved so that duplicate events or reconnections do not run the same task twice.

### 6.1 Handling the Session Permission Constraint (Ghost Foreman Managed Slot Design) and Items for Technical Verification

- **The permission constraint on getting other sessions' history, and the solution (Managed Slots + a consultation-window tool used together):**
  The Kiro Crew SDK has session isolation and per-app permission boundaries, so there is a permission constraint on getting, without limit, the history of other sessions that the user started outside the app. Therefore the following two methods are combined.
  1. **Ghost Foreman Managed Slots method:** Work sessions and AI meeting room sessions that Ghost Foreman orders are created and owned by Ghost Foreman itself through `/api/chat/slots` (`createSlot`). For slots under the app's own management, getting replies with `getSlotHistory`, injecting reverse questions and proxy answers with `sendMessage`, and injecting selective memory and rules with `/api/chat/slots/{slotId}/context` can all be done consistently.
  2. **MCP consultation tool (`foreman_consult`) method:** For agents that run in existing or external sessions too, Ghost Foreman publishes an MCP tool (a tool that explicitly sends questions, confirmations, and completion reports to Ghost Foreman's inbox) as `mcpServers` / `mcpTools`, so that confirmation, proxy answers, and escalation can be done safely without looking directly into the history of other sessions.
- **Initial technical verification:**
  - Check how each backend (Kiro-based, Claude Code, Codex, and so on) behaves in Ghost Foreman managed slots for question detection and resuming after an answer.
  - Separate approval events for tool execution (`/api/approvals`) from natural-language questions.
  - Division of roles with the host's standard notifications, connection and responses from the phone (PWA), and continued execution in background jobs.
- **Use of free API tiers such as Gemini:**
  Implement an adapter that uses the official Gemini API and similar. Check the user's API key, the model, the terms of service, the free tier, and the billing conditions, and use it for the Supervisor's first classification, summaries, news organization, and taking part in brainstorms. Do not treat a monthly plan and an API allowance as the same thing.
- **Usage and cost:**
  Use `/api/sessions/usage` and the measurement data of API calls made through the app itself. For things whose remaining contract amount per service cannot be obtained, use manual entry, a configured allowance, an estimate, or the "unknown" display, and show it for external APIs whose strict limit cannot be guaranteed.
- **PC control (technical verification):**
  Verify on real machines the range that Kiro Crew 0.12's standard Live Browser & Control Takeover can cover, and the feasibility of OS-specific screen control and of interrupting and resuming external tools, and adopt a method that works safely.

Use the host's authentication, and do not expose ports without authentication for remote use. Store API keys in a secure storage mechanism and keep them out of GitHub and logs. Treat external news and AI output as untrusted data, and do not allow unauthorized ordering, permission changes, or external sharing. Set explicit authority and approval conditions for operations such as publishing, billing, and destructive changes.

### 6.2 Kiro Crew 0.12.2 Real-Machine Package Specification (mandatory when implementing)

To stay consistent with the internal implementation of Kiro Crew 0.12.2 (`kiro_crew`), follow the real-machine specification below.

1. **`backend.hooks.routes` (`RouteRegistry` convention):**
   - `register_routes(ctx: AppContext)` does not rewrite the `aiohttp` router directly. It **returns a `list`** of route objects that have three attributes: `method` (`"GET"`, `"POST"`, and so on), `path` (relative to `/api/apps/ghost-foreman`, for example `"/dashboard"`), and `handler(request: web.Request, ctx: AppContext)`.
2. **`backend.hooks.on_startup` / `on_shutdown` (`LifecycleDispatcher` convention):**
   - They take `ctx` as `async def on_startup(ctx: AppContext) -> None` and `async def on_shutdown(ctx: AppContext) -> None`. The storage location is `ctx.data_dir`, event delivery is `ctx.events`, starting background agents is `ctx.spawn`, and the Gateway's `DashboardState` is referenced from `ctx.http_app["state"]` (or `request.app["state"]`).
3. **Frontend bundle location (`UIConfig.entry`):**
   - When `app.json` declares `"ui": {"entry": "dist/index.mjs"}`, the host resolves it starting from `<app_root>/ui/`, so the actual file is placed at **`<app_root>/ui/dist/index.mjs`**.
4. **App-managed slots (`worker_slots`) and permissions (`permissions`):**
   - Get app-owned slots with `set_worker_slot_limit("ghost-foreman", 20)` and `acquire_worker_slot(state, "ghost-foreman", key, project=..., agent=..., model=...)` from `kiro_crew.apps.worker_slots`.
   - Declare `"spawn": true`, `"sessionApproval": true`, `"storage": true`, `"cron": true`, and `"jobs": true` in `permissions` of `app.json` (`sessionApproval` is enabled by the owner giving consent on the app detail screen of the Kiro Crew dashboard).

## 7. Division Between the Whole Plan and the Hackathon Scope, and the Order of Real-Machine Verification

The whole plan as a product (all features A-J) is kept without cutting anything. **A successful mock is not treated as a finished implementation**, and the connection verification and real implementation against the actual Kiro Crew and the real sessions proceed in the following order.

### Mandatory Order of Real-Machine Connection and Verification (no treating a mock as done)

1. **Install Kiro Crew itself and register the app**
   - Start the Kiro Crew Gateway (`kirocrew gateway`), install and enable `ghost-foreman` at `~/.kiro/crew/apps/ghost-foreman` (including the `sessionApproval` consent on the dashboard), and confirm that `/apps/ghost-foreman` and `/api/apps/ghost-foreman/dashboard` respond on the real Gateway.
2. **Connect to real Claude, Codex, and Kiro sessions**
   - Not dummy arrays: start actual Claude Code / Codex / Kiro sessions on Kiro Crew (Managed Worker Slots and sessions connected through the MCP consultation tool), and confirm that the slot list, state, and history can be obtained and operated from Ghost Foreman.
3. **The ghost's proxy answers and reverse questions to real questions**
   - Have questions and confirmations arise from the AIs in real sessions, and confirm on a real machine that (1) the ghost answers automatically from confirmed specifications (Policy) and work resumes, and (2) for a question outside the specifications, the ghost asks the responsible AI a reverse question (drawing out options and impact) and escalates to the human.
4. **Notification to the iPhone and remote answers**
   - Receive a waiting-for-decision notification on the iPhone through Kiro Crew's mobile notifications (iOS PWA push notifications or a remote channel), then, from the iPhone, ask a reverse question, choose an answer, and make it a permanent rule (selective memory), and confirm that the original real session resumes.
5. **Real connection to the Gemini free API tier**
   - Connect a real `GEMINI_API_KEY` (Google AI Studio free tier), run the ghost's classification, reverse-question generation, summaries, and news organization with real LLM calls, and then confirm that failover at the free-tier limit and the block on billing a paid API without permission both work.
6. **Run a brainstorm (AI meeting room) without dummy data**
   - Not hard-coded fixed text: throw a topic at several real AI sessions / models, generate "independent ideas → mutual critique → the ghost's organization of the points and conflicts" live, and confirm that only the proposal the human adopts can be ordered and reserved on a real slot.
   - For a meeting of different AIs, have Claude Code and Codex (outside Kiro Crew) and Kiro (inside Kiro Crew) take part in the same meeting. Check that each AI states its own name in the participation check, that no tool is used, that the run record is kept, and that the emergency stop ends the CLIs.

### Phase 1: Foundation and Managed Slot Control (required for the hackathon)
- Start the standalone Kiro Crew App (`app.json`, React UI, Python backend hooks) with the Halloween UI theme.
- Create, list, and monitor the state of Ghost Foreman Managed Slots, and a working connection to the MCP consultation window.

### Phase 2: Core of the Site Foreman, Selective Memory, and Free API Tier Integration (required for the hackathon; the core of the original implementation)
- **Proxy decisions and reverse-probing (Spec A):** receive a question → proxy answer from confirmed specifications and memory / reverse question when information is missing → escalation with options and a recommended option when it cannot be decided → the human's two-way answer → resume the work of the original slot.
- **Selective memory (Spec E):** choosing whether the human's answer is "this time only" or remembered as a "permanent rule (Policy)", and injecting context into slots.
- **Use of free API tiers (Spec C):** low-cost supervision decisions, summaries, and routing using the Gemini API free tier and similar, and a guard against billing without permission at the limit.

### Phase 3: AI Meeting Room, News Gathering, and Integration of Existing Features (hackathon implementation to extension)
- **Brainstorming and AI meeting room (Spec D):** independent idea generation using several slots → mutual critique → the ghost's organization, temporary saving of ideas, and turning only the human-adopted proposal into a task.
- **News gathering (Spec I):** news gathering by field of interest and project (separating fact from estimate), and going directly from news to an AI meeting or a new task.
- **Integration of existing features (Specs B, F, G, J):** Kiro Crew notifications (away / do-not-disturb mode control), checking deliverable diffs, and integration with browser-standard voice input and output.

### Phase 4: Real-Machine Technical Verification and Extension of PC Control Management and the Like (technical verification slot)
- **PC control management (Spec H):** technical verification of Desktop Lease (reserving and releasing the operation lease, and emergency stop), and a prototype built in as far as possible.

### Implementation Status (as of November 19, 2026)
The whole plan as a product (A-J) is not cut. However, the submission, the video, and the blog must be written as the implementation status below says, and must not present unimplemented or simulated items as implemented. "Real" means confirmed on a real Kiro Crew Gateway, and "simulated" means demo data only.

| Spec | Status | Content |
|---|---|---|
| A Proxy decisions and reverse-probing | **Real** | Confirmed with real slots and the MCP `foreman_ask`. Tool approval stays with the human (auto-approval only for the app's own `foreman_*`). Held when the judging AI is unavailable. Detecting conflicts of opinion between AIs is **not implemented** (the meeting summary only lists the points of conflict). |
| B Parallel operation and progress management | **Real (partial)** | Slot state display, and stopping by individual / project / everything. Priority, dependencies, deadlines, automatic handover between AIs, and retry limits are **not implemented**. |
| C Compute resources and free tier | **Real (partial)** | Routing to the Gemini free tier, waiting at the limit, a usage record for each call, and the billed amount shown as "unconfirmed" (not shown as $0). There is no path to a paid API. Daily / weekly / monthly totals, management of reserved amounts, and resume reservations after the tier recovers are **not implemented**. |
| D AI meeting room | **Real (partial)** | With four kinds of AI (Kiro, Claude Code, Codex, Gemini): independent ideas → mutual critique → organization, saving ideas, and ordering the adopted proposal. Joining a meeting midway, replacing participants, interrupting and resuming, and per-meeting limits on time and cost are **not implemented**. |
| E Selective memory | **Real (partial)** | This time only / permanent rule, scope (all, project), versions, and batch application to confirmations of the same kind. A screen for editing and withdrawing rules, conflict checks, and generating handover material are **not implemented**. |
| F Notifications and remote operation | **Real (partial)** | At home / away / do-not-disturb modes, Kiro Crew push notifications, and an iPhone-dedicated app through Tailscale (with automated browser tests). **Push delivery to an actual iPhone is unconfirmed.** |
| G Deliverable review | **Not implemented** | Remains the policy of leaving it to Kiro Crew and Git's existing features. |
| H PC control | **Simulated only** | Only records state, and does not operate the screen, mouse, or keyboard. |
| I News | **Real (partial)** | Given a public URL, it summarizes while separating fact from estimate (internal addresses are rejected). Automatic and periodic gathering by field of interest is **not implemented**. |
| J Voice operation | **Not implemented** | There is neither voice input nor output. |
| Emergency stop | **Real** | By everything / project / slot. Only the human can resume. AIs started outside Kiro Crew are stopped, child processes included, with a Windows Job Object. |

### Acceptance Criteria
- Known confirmations are resolved with grounds without calling the human
- Undecided matters are notified together with organized options and a recommended option, and the human can ask reverse questions and answer from the phone / remote screen and resume the original slot
- One-time answers and permanent rules (selective memory) can be saved and applied separately
- Proposals that go against the specifications are held / a batch answer does not leak into an unrelated project
- No switch to a paid API happens without permission when the free tier limit is reached
- The AI meeting room can generate ideas from several AIs and organize them, and order only the adopted proposal
- Unprocessed questions, memory, and plans are restored after a restart
- The stop operation works. What is implemented, what links to existing features, what is simulated, and what is under technical verification are distinguished honestly, both on screen and in the demo

## 8. Kiroween 2026 Submission Policy
Follow the official rules (https://kiroween.devpost.com/) for the submission requirements. The submission deadline is 14:00 US Pacific Time on December 4, 2026 (07:00 Japan Time on December 5). Submit **by December 3**, leaving a margin.

- **Category and prizes aimed for: Frankenstein category (main category) + Best Kiro Crew App + Bonus Blog Prize + Social Blitz Prize**
  - Only one of the overall prizes and the category prizes can be won. Any number of bonus prizes can be won.
  - **Pitch for the Frankenstein category:** present it as a chimera app that stitches different AIs (Kiro, Claude Code, Codex, Gemini) and official free API tiers on top of Kiro Crew's host platform (Slots / Approvals / Notifications), and brings them together into one autonomous site foreman with "proxy decisions and reverse-probing", an "AI meeting room", "selective memory", and "emergency stop".
  - Explain openly that "starting AIs outside Kiro Crew is an exception limited to brainstorming", together with its safeguards (tools disabled, run records, emergency stop).
- **Deliverables (official submission requirements)**
  1. A public GitHub repository. It contains all the source, the instructions, and the MIT license (shown in the About section), and has `.kiro/` at the root. Do not put `.kiro/` in `.gitignore`.
  2. The URL of the working app, **or a working demo / test build for the judges** (permitted by the Testing field of the official rules).
  3. A description of the features.
  4. The demo video (described below).
  5. **A description of how Kiro was used (required).** State, as it really was, the features used (custom agents, steering, specs, MCP, skills, and so on) and **the ones not used**.
  6. Best Kiro Crew App: the URL of the public repository and a description of the features.
  7. Bonus Blog Prize: publish **an English article on dev.to** during the submission period. State in the article that "it was written as part of the Kiroween 2026 hackathon", and put the article's URL in the submission form.
  8. Social Blitz Prize: put the URL of a post that begins with `#KiroweenHackathon26` in the submission form.
- **Ways for the judges to check that it works (Testing field)**
  - Real machine: the steps for installing into Kiro Crew 0.12.2 (the README's "Inside Kiro Crew").
  - Without Kiro Crew: the README's "Demo with sample data". It runs the same screen as the real machine (Japanese / English) on sample data inside the browser (`demo/`). It is built so that it cannot connect to AIs, accounts, or the PC (CSP `connect-src 'none'`), and the screen shows "Sample for the demo (simulated)". **It is a simulation, not the behavior of the real machine.**
  - The behavior of the real machine is shown in the demo video.
- **Demo video policy (under 3 minutes, with English subtitles)**
  - The official rules say "under 3 minutes; judges are not obliged to watch anything beyond 3 minutes". Upload it publicly to YouTube and show **the app actually running on the device it runs on**. Do not use copyrighted music. The target is 2 minutes 50 seconds or less.
  - Do not show all the features. Show, on a real machine, the flow that conveys the most value.
  1. **Introduction (0:00-0:20):** the problem that running several AIs makes the human a bottleneck waiting on confirmations, and the concept of the ghost site foreman.
  2. **Demo 1: proxy decisions, reverse-probing, selective memory (0:20-1:30):** a confirmation arises → the ghost answers known rules automatically → for an unknown decision the ghost asks a reverse question first and notifies the phone → the human answers and chooses "permanent rule" → the original AI resumes.
  3. **Demo 2: consulting four kinds of AI (1:30-2:20):** Claude Code, Codex, Gemini, and Kiro generate independent ideas → mutual critique → the ghost organizes. Show the scene of choosing, for each meeting, whether to allow sending to Gemini. Order the adopted proposal as work.
  4. **Demo 3: emergency stop (2:20-2:40):** with the stop-all button, even AIs outside Kiro Crew are stopped, and nothing resumes until the human releases it.
  5. **Closing (2:40-2:50):** "Your agents work. You have a life."
  - Do not show unimplemented (voice, PC control, periodic news) or simulated features in the video. If they are mentioned, add "not implemented" or "simulated" subtitles.

## 9. Official References

- Kiro Crew SDK / API: https://kiro.dev/docs/crew/apps/sdk/
- App Manifest: https://kiro.dev/docs/crew/apps/manifest/
- Kiro Crew App Kit: https://github.com/kirodotdev/KiroCrew/tree/main/docs/app-kit
- Crew Changelog: https://kiro.dev/changelog/crew/
- Crew 0.12: https://kiro.dev/changelog/crew/0-12/
- Kiroween Rules: https://kiroween.devpost.com/rules
- Kiroween: https://kiroween.devpost.com/
- AWS Japan official guide: https://aws.amazon.com/jp/blogs/news/kiroween-2026/
