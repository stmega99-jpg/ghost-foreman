# Handoff Prompt for Kiro: Implement Ghost Foreman and Connect It to Real Machines

*(Originally written in Japanese for the owner's chat with Kiro, and translated into English for the submission.)*

## How to Use (for the human: just copy and paste)

1. Open the working folder in Kiro (the folder where you cloned this repository, for example `<working folder>\ghost-foreman`).
2. Put the plan `Ghost_Foreman_Plan_v2.md` in the workspace (or attach it).
3. Paste the **"Prompt to paste into Kiro"** below into Kiro's chat box as it is, and send it. That's all!

---

## Prompt to Paste into Kiro (copy from here down)

```markdown
Read `Ghost_Foreman_Plan_v2.md` (and `.kiro/specs/ghost-foreman.md` and `.kiro/steering/foreman-rules.md`), then implement and verify on real machines **"Ghost Foreman" (the ghost site foreman)**, a Kiro Crew App for Kiroween 2026 (Frankenstein category + Best Kiro Crew App Bonus Prize).

### Absolute rules
- **Do not treat the success of mocks or dummy data as "implementation complete".**
- Follow the division of features in Plan v2.0. For the features that Kiro Crew already has (parallel operation and progress management, notifications and remote operation, deliverable diff management, voice operation), use the features of Kiro Crew 0.12.2 itself as far as possible, and combine them with Ghost Foreman's own value (proxy decisions and reverse-probing, the AI meeting room and brainstorming, selective memory, use of free API tiers, news gathering, and technical verification of PC control management).
- During implementation, tell me the steps only for the places that need a human decision or environment setup (such as an API key or registering the PWA on the iPhone). Proceed autonomously for everything else.

### Kiro Crew 0.12.2 real-machine specification (mandatory conventions to avoid pitfalls)
1. **`backend.hooks.routes` (`RouteRegistry`)**:
   - `register_routes(ctx: AppContext)` must not call `app.router.add_*` directly. **Return a `list`** of route definition objects that have `method` / `path` (relative to `/api/apps/ghost-foreman`, for example `"/dashboard"`) / `handler(request: web.Request, ctx: AppContext)`.
2. **`backend.hooks.on_startup` / `on_shutdown`**:
   - Take `ctx` as `async def on_startup(ctx: AppContext) -> None` / `async def on_shutdown(ctx: AppContext) -> None`, and use `ctx.data_dir`, `ctx.events`, `ctx.spawn`, `ctx.storage`, and `ctx.http_app["state"]`.
3. **UI entry path**:
   - `"ui": {"entry": "dist/index.mjs"}` in `app.json` is resolved relative to `<app_root>/ui/`, so output the bundle to `<app_root>/ui/dist/index.mjs`.
4. **Ghost Foreman managed slots and permissions**:
   - There is a permission constraint on getting the history of other sessions, so use `set_worker_slot_limit("ghost-foreman", 20)` and `acquire_worker_slot(state, "ghost-foreman", key, project=..., agent=..., model=...)` from `kiro_crew.apps.worker_slots` (or slots that Ghost Foreman manages itself, plus the MCP consultation tool `foreman_ask` for external sessions).
   - Include `"spawn": true`, `"sessionApproval": true`, `"storage": true`, `"cron": true`, and `"jobs": true` in `permissions` of `app.json`.

### Order of work (go one step at a time, verifying on a real machine as you go)
1. **Install Kiro Crew itself and register the app**
   - Start the Kiro Crew Gateway, register and enable `ghost-foreman` at `~/.kiro/crew/apps/ghost-foreman`, and confirm that the dashboard and `/api/apps/ghost-foreman/dashboard` work through the real Gateway.
2. **Connect to real Claude, Codex, and Kiro sessions**
   - Not dummy arrays: communicate with actual Claude Code / Codex / Kiro sessions (managed slots and MCP connections), and confirm that state monitoring and sending and receiving messages work.
3. **The ghost's proxy answers and reverse questions to real questions**
   - Run on a real machine, for confirmations from real sessions: (1) automatic answers and resuming based on confirmed specifications (selective memory), and (2) for unknown questions, a reverse question to the responsible AI → organizing options and impact → escalation to the human → the human's follow-up question and answer → resuming the original session.
4. **Notification to the iPhone and remote answers**
   - Using Kiro Crew's PWA push notifications / remote connection, confirm that a real session moves through a notification to the iPhone and an answer or instruction from the iPhone.
5. **Real connection to the Gemini free API tier**
   - Connect to the official Gemini API (free tier) for real and run the ghost's decisions, summaries, and news organization, then confirm the safe switch at the free-tier limit and the guard against billing a paid API without permission.
6. **Run a brainstorm (AI meeting room) without dummy data**
   - Not fixed strings: run "independent ideas → mutual critique and improvement → the ghost's organization" by the real reasoning of several AIs, and make it possible to order and reserve only the proposal the human adopts as the next task.

First, check the code in the current `ghost-foreman/` folder and the Kiro Crew environment, and start from Step 1 (install Kiro Crew itself, start the Gateway, register the app, and confirm the connection).
```
