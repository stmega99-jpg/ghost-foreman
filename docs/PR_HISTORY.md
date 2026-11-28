# Pull request history (#1-#18)

This repository was re-created on 2026-11-20. The pull-request pages of the earlier repository do not exist here. The history keeps their merge commits ("Merge pull request #N ..."), and the titles and descriptions below were saved from those pull requests, so the order and the reasons of the work stay readable.

The titles and descriptions were originally written in Japanese. They are translated into English here. Commit messages and branch names in the git history are unchanged.

The history was cleaned when the repository was re-created: private information (personal details and the names of unrelated projects) was removed or replaced with made-up samples, every author name is "SW", and every e-mail address is a GitHub no-reply address. The code is otherwise unchanged. Where a pull-request description below mentioned removed information, that part was replaced in the same way.

| # | Merged (UTC) | Branch | Changed files | + / - | Title |
|---|---|---|---|---|---|
| 1 | 2026-11-18 13:50 | `fix/relative-imports-for-gateway-loader` | 5 | +8 / -8 | fix: switch to relative imports (for the Kiro Crew loader) |
| 2 | 2026-11-18 13:50 | `feat/live-gateway-slots` | 10 | +1102 / -196 | feat: real slot integration on the real Gateway, real reverse questions, foreman_ask (MCP) |
| 3 | 2026-11-18 14:44 | `feat/gemini-routing` | 9 | +1010 / -13 | feat: real Gemini free-tier connection, switching guard, LLM judging, news summaries |
| 4 | 2026-11-18 15:15 | `feat/notifications-mobile-ui` | 24 | +3222 / -111 | feat: notifications, no resuming after an emergency stop until a human allows it, stopping real slots, React screen |
| 5 | 2026-11-19 06:30 | `docs/tailnet-setup` | 4 | +83 / -7 | docs: add dashboard.tailscale.enabled to the Tailscale Serve steps |
| 6 | 2026-11-19 06:30 | `feat/standalone-phone-app` | 17 | +645 / -8 | feat: open Ghost Foreman directly from the iPhone Home Screen |
| 7 | 2026-11-19 11:06 | `feat/meeting-participants` | 17 | +1985 / -146 | AI meeting: three-party meeting of Claude Code, Codex, and Kiro (Claude/Codex run outside Kiro Crew) |
| 8 | 2026-11-19 11:45 | `feat/meeting-gemini` | 11 | +534 / -51 | AI meeting: add Gemini as a participant (sending unpublished information is allowed per meeting) |
| 9 | 2026-11-19 12:24 | `feat/gemini-self-report` | 4 | +109 / -4 | AI meeting: tell Gemini its name, and show self-introduction mismatches in the minutes |
| 10 | 2026-11-19 12:25 | `feat/simple-ui` | 3 | +560 / -300 | UI: new screen that starts from what you want to do (technical settings moved to Details & settings) |
| 11 | 2026-11-19 12:39 | `fix/dashboard-own-api` | 2 | +68 / -0 | fix: the PC dashboard screen shows a connection error (declare permission for the app's own API) |
| 12 | 2026-11-19 13:12 | `docs/honest-status` | 2 | +147 / -111 | docs: correct the README and plan to the actual state (state what is not implemented, video under 3 minutes) |
| 13 | 2026-11-19 13:43 | `feat/i18n` | 10 | +792 / -217 | feat: Japanese/English switch |
| 14 | 2026-11-19 14:17 | `fix/en-minutes` | 6 | +15 / -4 | fix: missed items in the English minutes |
| 15 | 2026-11-19 15:30 | `feat/demo` | 10 | +823 / -26 | feat: align the judging demo with the new screen (Japanese/English, no external connection) |
| 16 | 2026-11-19 15:30 | `docs/kiro-specs` | 7 | +404 / -0 | docs: restructure the .kiro specs, Kiro usage description, video script, blog draft |
| 17 | 2026-11-19 15:36 | `feat/pages` | 4 | +163 / -0 | ci: publish the demo on GitHub Pages (only the needed static files) |
| 18 | 2026-11-19 15:47 | `docs/pages-url` | 5 | +14 / -10 | docs: add the public demo URL to the README and others |

## #1 fix: switch to relative imports (for the Kiro Crew loader)

Kiro Crew loads backend.hooks as a synthesized package with spec_from_file_location, so `from backend.xxx import` is likely not to resolve inside the Gateway. Changed to relative imports, as the official manifest-reference instructs. All 8 items of verify_phase1_and_2.py still pass (but this is a result on the simulator, and verification on a real Gateway has not been done).

## #2 feat: real slot integration on the real Gateway, real reverse questions, foreman_ask (MCP)

## Overview
Replaces the slot integration, reverse questions, and brainstorming that ran on a simulator with real sessions on a real Kiro Crew 0.12.2 Gateway.
(Includes the relative-import fix of PR #1.)

## What was confirmed on a real machine (Gateway 0.12.2 / real Kiro agent)
**Steps 1-3**
- After the app is enabled, `/api/apps/ghost-foreman/dashboard` returns 200 on the real Gateway
- The app creates a real slot with `acquire_worker_slot`, sends a message with `session_deliver.deliver`, and can read the real agent's reply
- A real agent calls the MCP `foreman_ask` → approval is handled automatically (only the 3 foreman_* tools) → the ghost asks the real agent a reverse question → options and a recommendation are built from the actual JSON reply → waiting for the human
- The human answers with "permanent rule" → a question of the same kind becomes `auto_resolved` with the grounding rule, the answer reaches the real session, and the work resumes

**Step 6 (AI meeting room)**
- Started 3 participants + 1 organizer as real slots, and ran independent ideas → mutual critique and improvement → the ghost's organization of the points, using only the real agents' replies (about 45 seconds)
- Saved to the DB after each round, and the screen shows the state in progress. The meeting slots are deleted from the Gateway and the DB after the meeting ends
- Only the proposal the human adopts is ordered to a real slot (nothing is implemented at the consultation stage). Adopting as "save only" goes to the idea notebook. A second adoption is rejected with 400

## Changes
- `backend/live_gateway.py` (new): the bridge inside the Gateway. It does not generate fake replies
- `backend/meeting.py` (new): the meeting engine using real agents
- `backend/mcp_server.py`: a proper stdio MCP. Forwards to the Gateway's app API by exchanging the app secret key for a token
- `app.json`: start the MCP with `backend/mcp_server.py` (`-m backend...` failed to start because the cwd did not match, and was quarantined)
- `backend/crew_adapter.py`: `gateway_mode` is `live_gateway` only on a real connection. Sample slots are `simulated`
- `backend/supervisor.py`: reverse questions for real slots, automatic keyword extraction (the fixed demo words were removed), and a guard on adoption
- `ui/index.html`: **escape the real AI's output** (XSS protection). Display of real connection / simulation, display of meeting progress, and choosing the order target from real slots
- Added routes: `GET /policies`, `POST /slots/send`, `GET /slots/history`, `POST /slots/report`. Invalid input returns 400

## Not yet handled / known limits (an honest classification)
- Implemented (confirmed on a real machine): proxy decisions, reverse questions, selective memory, AI meeting room
- Still simulated: Gemini routing, news, Desktop Lease, sample projects and sample slots
- Not implemented: iPhone notification integration, real Gemini connection, merging duplicate `foreman_ask` questions
- Matching for proxy decisions is keyword-based, so it can wrongly auto-answer an unrelated question (1 case observed on a real machine). To be replaced by a first classification with an LLM (Gemini)
- All meeting participants use the Kiro backend (several slots of the same service). Claude/Codex participation is not supported
- The stop operation (`/stop`) only changes the state in the DB, and interrupting real slots is not connected
- Restarting the Gateway erases the conversation history of real slots (the slots themselves reconnect)

## #3 feat: real Gemini free-tier connection, switching guard, LLM judging, news summaries

## Overview
Step 5: real connection to the Gemini free API tier, switching at the free-tier limit, blocking unpermitted use of a paid API, using an LLM to judge questions from real sessions, and news summaries.

## What was confirmed on a real machine (Kiro Crew 0.12.2 / real key)
- Calling the real API succeeded with the `GEMINI_API_KEY` registered in the vault (`gemini-3.1-flash-lite` and others; the model is chosen dynamically from the list)
- `POST /news/summarize`: fetch a public page → Gemini summarizes it, separating "fact" from "estimate" → saved in `news_items`. Usage is measured in tokens (for example 1,296 in / 330 out, cost $0)
- Internal URLs (`127.0.0.1`, `169.254.169.254`, `file://`) are rejected with 422 (SSRF protection)
- Judging questions: a question whose answer is not decided is not answered automatically even if words are shared, and waits for the human. A question that a rule decides directly is answered automatically with the grounds (confidence 0.97)
- For judging that involves production content, unless permission is given it is not sent to Gemini, and Kiro's judging-role slot (separated per project) is used. The Gemini call is only the single one for news summaries, and it also appears on the usage screen

## What could not be reproduced on a real machine
- **Actual exhaustion of the free tier (HTTP 429)** cannot be caused safely, so it was checked with a unit test using an injected response (switching, waiting, no retry, and not going to a paid API). The behavior at an actual exhaustion is unverified
- Newer flash-series models sometimes return 503 (heavy load), and this also happened on the real machine. The fallback to the lightweight model is implemented and unit-tested

## Changes
- `backend/gemini.py`: the Gemini client (the key comes from the vault and goes only in headers. It is not put in logs or URLs)
- `backend/llm_router.py`: Gemini free tier → real Kiro session → hold. There is no path to a paid API. Measured values are recorded in `llm_usage`
- `backend/news.py`: news gathering (SSRF protection, size limit, processed as untrusted data)
- `backend/supervisor.py`: LLM-based question judging for real slots (simulated mode stays keyword-based)
- `backend/routes.py`: `GET /usage`, `POST /news/summarize`, and `allow_unpublished_to_free_tier` on `/mode`. Fixed the problem where handlers always returned status code 200
- `tests/test_llm_router.py`: 8 tests
- README: explanation of Gemini and cost safety

## Points that need a decision
- `allow_unpublished_to_free_tier` stays off by default. If turned on, the body of questions and confirmed rules is sent to the Gemini free tier (input to the free tier may be used by the provider). Changing it is treated as the human's decision
- Use a Gemini key from the AI Studio free tier with no billing attached (a key from a project with billing enabled cannot be detected by the app, and will be billed)

## #4 feat: notifications, no resuming after an emergency stop until a human allows it, stopping real slots, React screen

## Overview
Step 4: notifications and remote answers, a mechanism where **nothing resumes after an emergency stop until a human allows it**, and the steps for remote connection (Tailscale Serve). #3 is already merged, and this PR targets main.

## Emergency stop (addressing this review)
Stopping puts in a persistent "stopped state" (all / project / slot) that **lasts until a human releases it explicitly**. Restarting the Gateway does not release it.

What stops while stopped (all go through the check in `backend/halt.py`):
- Every message sent to a real session: automatic answers, reverse questions, meeting orders, calls to the judging role, and the human's direct sends (409)
- Creating new real slots and AI meetings (409)
- Auto-approval of `foreman_*` tools
- A confirmation that arrives while stopped is only recorded as `held_emergency_stop`. No judging, answering, reverse question, or notification is done. The AI is told "do not resume"
- The human's answers and meeting adoptions are rejected with 409 **before** changing any state (nothing is left half-changed)

When released:
- Confirmations that arrived while stopped become `needs_human`. **They are not answered automatically.** Slots that were stopped are `idle` and do not start moving on their own
- Releasing has a confirmation dialog. It can be released by all / project / slot. Stopping and releasing are recorded in the audit log

### A hole found and fixed on a real machine
A message queued in the Gateway just before the stop **started running after the stop, and work resumed** (observed in a real session: `turn` went 1→2). This is because the Gateway automatically starts the next item in the queue when the stopped turn ends. Changed the stop to "cancel the queue → stop → cancel again", and confirmed that the same procedure does not reproduce it (1 cancellation, `turn=1` stays after the stop, and the second message does not even enter the conversation).

### What was confirmed
- 10 unit tests (`tests/test_halt.py`). Also confirmed that 6 of them fail if the stop check is disabled
- Real machine: stop → restart → the stop is kept → release → the number of conversation lines does not grow, the question stays unanswered as `needs_human`, and the slot is `idle`
- Real machine: a direct send / meeting / answer while stopped returns 409, an AI question becomes `held_emergency_stop`, and there are 0 notifications
- 21 screen test items (red banner, the release confirmation dialog, release per slot)

## Removed the fake "verification result" (found separately)
When the human pressed "answer with a question", a made-up fixed reply from the responsible AI's recheck ("about 2,000 items", "about 8 times faster") was displayed. For real-connected slots, the explanation is now generated by an LLM, and the recheck is sent to the real agent and its actual reply is displayed. Only simulated slots keep the fixed text, marked clearly with "[Simulated]".

## Other changes in this PR so far
Notifications (away / at home / do not disturb), stopping real slots, the React screen (the Gateway serves only `index.mjs`), and a fix for app token expiry. See the first description of #4 for details.

## Not done yet
- **Actual notification delivery to the iPhone is unconfirmed.** Tailscale is installed and logged in. Enabling Serve on the tailnet side (an approval in the browser) and allowing notifications on the iPhone are needed
- Display of the screen in a real-machine browser is unconfirmed (only a rendering test with real data)
- The stop applies to real slots that this app created. It does not stop sessions that the user created directly in Kiro Crew

## #5 docs: add dashboard.tailscale.enabled to the Tailscale Serve steps

Confirmed on a real machine: just publishing with Serve makes the Gateway return 403 Host header not allowed. After enabling dashboard.tailscale.enabled and restarting, only the tailnet name is allowed, and a request without a token gets 403 and one with a token gets 200. Funnel is not used (tailscale serve status: tailnet only).

## #6 feat: open Ghost Foreman directly from the iPhone Home Screen

## Overview
Lets the iPhone open the Ghost Foreman screen directly, not the Kiro Crew admin screen, and launch it from an icon on the Home Screen. **This is stacked on top of #5** (re-target it to main once #5 is merged).

## How it works
- A dedicated page at `/api/apps/ghost-foreman/m/`. It has its own manifest, an icon (a ghost), and the name "Ghost Foreman"
- **iOS keeps the storage of a Home Screen app (cookies and Service Worker) separate from Safari.** So the Home Screen app signs in once with the URL it was added from (the login link), and after that extends itself automatically with the Gateway's **30-day refresh cookie** (this is why the manifest has no `start_url`)
- When the 20-hour access cookie expires the page itself gets 403, so a dedicated Service Worker (scope only `/api/apps/ghost-foreman/m/`) stores only the page and two modules. It does not store API data
- When everything has expired it shows a "Please sign in" screen. From a pasted link, only the token value is used, and it does not navigate to the pasted URL
- React is bundled (`ui/m/vendor/react.mjs`, 19.3.1). The Gateway's `/vendor/` was a part that works only inside the dashboard. No CDN is used
- Settings tab: turn on notifications for this iPhone / send a test notification. The notification link also opens the dedicated page

## What was confirmed
- **All 16 items passed on a real Gateway + a real Chrome (iPhone view)** (`tests/ui/phone_e2e.mjs`): direct display, the guidance for adding from Safari, the access + refresh cookies, the manifest and icon, the Service Worker scope and what it stores, **launching and extending automatically even when the access cookie has expired**, the sign-in screen when everything has expired (no data shown), signing in again by pasting the link, rejecting a URL without a token, and no JS errors
- The login link can be used several times within its validity (confirmed on a real machine). This is the premise for the first sign-in of the Home Screen app
- Unit tests and screen tests both pass

## Things that can be confirmed only on a real iPhone (unconfirmed)
- Whether iOS saves the link (a URL with a query) as it is when adding to the Home Screen
- Allowing notifications and actual delivery
- Even if it does not work, it can be used by pasting the link from the sign-in screen

## Security decision
Kiro Crew is designed not to issue a refresh cookie for the "phone QR on the tailnet". This PR uses the normal login link, so **a login that can be extended for 30 days remains on the iPhone**. This is a choice to avoid the trouble of re-reading the QR every day, and the scope is limited to inside the tailnet. If you lose the iPhone, log out in Kiro Crew (`/api/auth/logout`) to revoke it.

## #7 AI meeting: three-party meeting of Claude Code, Codex, and Kiro (Claude/Codex run outside Kiro Crew)

## Overview

The participants of an AI meeting can now be chosen per participant from **Kiro / Claude Code / Codex**.

- **Kiro** runs inside Kiro Crew (a Ghost Foreman managed slot, the app's `meeting-participant` agent).
- **Claude Code and Codex run outside Kiro Crew**, and Ghost Foreman starts the CLI directly. This is because in Kiro Crew 0.12.2 an app cannot choose the backend of its own slots (with the app token, `/api/spawn` and `/api/acp-backends` cannot be used, and `ctx.spawn` has no backend option).
- The owner's policy (added verbatim to Chapter 2 of the plan):
  - Development work and progress management continue to use Kiro Crew's existing features.
  - For brainstorming only, direct starting of Claude Code and Codex is allowed.
  - Meeting participants are not allowed to operate tools, and are limited to text input and output.
  - Emergency stop, run records, and memory management are implemented on the Ghost Foreman side.
  - It is stated clearly that this runs outside Kiro Crew.

## Changes

- `backend/external_ai.py` (new): starting Claude Code / Codex
  - Tools, MCP, web search, and hooks are disabled, and the CLI is started with only the environment variables that are allowed (no API key is passed).
  - If use of a tool or a request for an API key is detected, the process is ended.
  - At most 2 run at once, and a start is allowed only when free memory is 1.5 GB or more.
  - Every run is recorded in `external_runs` (the prompt only as a SHA-256). The cost is shown as "unconfirmed", not $0.
  - Emergency stop and app shutdown end every running CLI.
- `backend/meeting.py`: added the choice of AI per participant and a round-0 participation check (each AI states its name). Where it ran is shown in the minutes (`participants_detail`) and on the screen as "Run in Kiro Crew" or "Run outside Kiro Crew".
- UI: added the AI choice per participant, the display of whether each is available with a recheck button, and a note that they run outside Kiro Crew. The settings tab shows the record of external runs.
- Meeting agent `agents/meeting-participant.json`:
  - Kiro Crew does not start a Kiro session until the built-in `kirocrew-guide` / `kirocrew-mate` expose their tools. So only one read-only tool each (`search_docs`, `find_capabilities`) was made visible (approved by the owner). Neither is auto-approved, so using one waits for human approval.
  - The agent is specified by the name declared inside the file (`meeting-participant`), not by the file name. Kiro Crew cannot find it by the file name.
- Bug fixes:
  - Added a random suffix to the Gateway's slot key. Even if a slot ID is reused, the session or conversation of a deleted slot is not resumed. Before the fix, it could carry over the conversation of another meeting.
  - In the middle of an emergency stop, a slot that had already disappeared (404) is no longer counted as a "failure". Errors other than 404 are still treated as failures as before.
  - Fixed a miss when an emergency stop and a CLI start overlapped. If a stop came between the final check at start and the process entering management, that process was not stopped and kept running. Also, starting at the same time could exceed the limit (2) (with 6 started at once, 5 ran). Both are fixed. The start slot is reserved first inside the lock, and the stop is checked again inside the lock right after the process is created. Added 6 tests that fail on the code before the fix. With a real Windows process (a stand-in program that spawns child processes), 24 trials with varied stop timing left 0 stragglers.
  - On Windows, a Job Object is now used for each CLI (`backend/winjob.py`). The CLI is created in a suspended state and started after being put in the Job Object, so even the first child process is always born inside the Job Object. The emergency stop ends the whole Job Object, so a child process that was being created at the moment of the stop is not left behind either. Processes left over when the CLI ends are also ended. If a Job Object cannot be prepared, the CLI is not started. With the earlier stop by `taskkill /T` alone, 6 were left over for a stand-in program that spawns child processes one after another. The 9 real-process tests all fail if the Job Object is removed.
  - When a CLI exited and left a child process, that child held the output, and the meeting waited until the timeout and then discarded an answer that had already arrived. The remainder is now ended when the CLI ends (test duration: 60 seconds → under 1 second).
- Permissions: removed `/api/spawn`, `/api/tasks`, and `/api/acp-backends`, which could not be used, and added the two read-only tools above.
- Updated the plan (Chapters 2, 3D, 6, and 7) and the README.

## What was confirmed on a real machine (live_gateway)

- **Three-party meeting** `mtg-2138b20c`: with Claude Code (outside Kiro Crew, claude-sonnet-4-6), Codex (outside Kiro Crew), and Kiro (inside Kiro Crew), the participation check, independent ideas, mutual critique, and organization all ran to the end. Everyone was `verified=True`, and the result is waiting for the human to adopt. The earlier meeting `mtg-75b86de6` also ran to the end with three parties.
- There was no record in Kiro Crew's security events of a participant calling a tool during the meetings.
- **Emergency stop** `mtg-60e22649` (stopped while Claude Code and Codex were answering round 1):
  - The Claude Code that Ghost Foreman started ended within 4 seconds, and the record became `failed: ended by emergency stop`.
  - The meeting was aborted, and no Kiro slot for the meeting was left.
  - A new meeting while stopped was rejected with HTTP 409.
  - The stop was kept after the Gateway restarted.
  - A Claude Code that Ghost Foreman did not start (the human's interactive session) was not touched.
- Confirmed on a real machine after the restart that the slot key suffix is attached (for example `gf-proj-foreman-slot-23-a3fd8583`).
- 78 unit tests, 8 items of `verify_phase1_and_2.py`, and 20 UI rendering tests all passed.

- Confirmed on this PC (running outside the Gateway) that a real Claude Code (3.3 seconds) and a real Codex (6.5 seconds) start and answer through the Job Object.

## What was not confirmed

- The fix that does not count 404 as a failure was confirmed only by unit tests. The real-machine stop was done with the code before the fix, so the result then was `ok:false` (slot-23 was 404).
- Whether the **Codex** CLI ends at a stop: Codex's answer had already finished when the stop happened, so it was not checked on a real machine (unit tests only).
- Whether it waits for human approval when the meeting Kiro tries to use one of the two read-only tools (it was never called on the real machine).
- Whether the name fix alone was enough (whether Kiro starts even with a setting that shows no tool at all) was not isolated.
- A meeting with 5 participants, and a meeting where several of the same service take part.

## Operating notes

- Claude Code (`claude` → `/login`) and Codex (`codex login`) must be logged in with a flat-rate plan account.
- Updating a Kiro Crew app does not reload Python modules. A Gateway restart is needed after changing backend code.
- If a Kiro session is using the app's data folder, the Kiro Crew app update fails and `apps/.ghost-foreman-data-tmp` is left behind.

## #8 AI meeting: add Gemini as a participant (sending unpublished information is allowed per meeting)

## Overview

**Gemini** can now be chosen as a participant (or organizer) of an AI meeting. Ghost Foreman calls the Gemini API free tier. The screen and the minutes show "Run outside Kiro Crew (Gemini API free tier)". The API only returns text and cannot use tools.

The content of a meeting (the topic, each AI's proposals, and so on) is unpublished production information. So the human now chooses **per meeting whether it may be sent to Gemini** (the owner's decision).

## Per-meeting permission to send

- When Gemini is chosen in the meeting form, a checkbox "Allow sending the content of this meeting to the Gemini free tier (this meeting only)" appears. "Start" cannot be pressed until it is checked. After a meeting starts, the checkbox is cleared.
- It is also checked on the server side. A meeting that includes Gemini refuses to start unless the request has `allow_unpublished_to_gemini: true` (only the boolean true). When it refuses, no slot and no meeting record is created, and nothing is sent to any AI.
- The permission is kept in the minutes (`gemini_consent`) and disappears when the meeting ends. The global setting `allow_unpublished_to_free_tier` is neither read nor written.

## Protecting the free tier

- Gemini in a meeting uses the newly added `LlmRouter.gemini_only()`. It does not call anything other than Gemini.
- When it cannot answer because of the free-tier limit or a key rejection, that participant has no answer. Kiro does not answer in its place, and it does not switch to a paid API.
- When the limit is reached, a waiting time is set, and during it a meeting that includes Gemini is refused without sending anything.
- Reorganized so that the same Gemini call part as the judging `complete()` is shared. The behavior of `complete()` is unchanged.

## Emergency stop

- An HTTP communication to Gemini cannot be stopped midway. So **the stopped state is checked every time, just before sending one communication to the Gemini API** (fetching the model list, and each model tried). If it is stopped, nothing is sent after that (the owner's instruction).
  - Before the fix, even if a stop came while the first model was answering, if that model failed with 503 or similar, the same content was re-sent to the next model.
- An answer that arrives after the stop for a communication already sent is not used.
- A stop is not treated as a free-tier limit or a key problem. It does not set a waiting time, and does not treat the key as "rejected".

## Tests

- Added `tests/test_meeting_gemini.py` (16 tests). They connect a fake Gemini client to the real `LlmRouter` and check the following.
  - In a meeting with permission, Gemini takes part, and the identity check, the model name, and the usage record (cost "unconfirmed") are kept.
  - A meeting without permission is refused for any of `false`, `"true"`, `1`, and so on, and creates nothing and sends nothing.
  - Permission is also needed when the organizer is Gemini.
  - Permission is per meeting, and the global setting does not change.
  - Even at the free-tier limit no substitute AI answers, and the next meeting is refused before sending.
  - Nothing is sent while stopped. An answer that arrives after the stop is not used.
  - In the HTTP body, only the boolean true is treated as permission.
- The per-send stop check is verified by connecting a fake HTTP layer to the real `GeminiClient`.
  - Without the stop check, it sends to 3 models (this confirms the test can find the problem).
  - If a stop comes during the first send, only that one is sent.
  - If it is already stopped before sending, nothing is sent, including the model list.
  - Even if a stop comes while Gemini is answering inside a meeting, only one send happens.
  - If the stop check is removed from the meeting, the meeting test fails (the end of the error is the 503 of the third model).
- Added 10 screen tests. They check the Gemini display, the checkbox, disabling the start button, the request content, clearing the checkbox, a meeting without permission, and the minutes display.
- 94 unit tests, 8 acceptance tests, and 30 screen tests all passed.

## What was confirmed on a real machine (live_gateway, topics of public information permitted by the owner)

- **Without permission**: both when the permission value is missing and when it is the string `"true"`, it was refused with HTTP 400. No meeting was created, and there were 0 sends to Gemini.
- **Meeting with 4 kinds of AI** `mtg-c0ff1200` (Claude Code, Codex, Gemini, Kiro; organizer Kiro; 104 seconds):
  - It ran from the participation check to the organization, and all 5 became identity-verified (verified).
  - Gemini was called 3 times with `gemini-3.5-flash-lite`, and all succeeded. The cost is recorded as "unconfirmed".
  - The minutes kept `gemini_consent: allowed=True, scope=this meeting only`. After the meeting, the global setting `allow_unpublished_to_free_tier` stays False.
  - No meeting slot was left.
- **Emergency stop** `mtg-fc2a21d2` (Gemini and Kiro, stopped right after the participation check):
  - The stop was a "success" with no errors.
  - The reply to the round-1 communication sent to Gemini just before the stop arrived about 1 second after the stop, but was not used (no round-1 statement was recorded).
  - After the stop, there was no retry to another model and no round-2 send. No waiting time was set, and Gemini stays "available".

## Things noticed

- In the participation check, Gemini (`gemini-3.5-flash-lite`) introduced itself as "Claude, an AI assistant developed by Anthropic".
- Which AI answered is judged from the API and model name actually called, not the self-introduction. So the record, "Gemini, identity verified", is correct.
- However, someone reading the minutes may be confused. A feature that shows a warning when the stated name and the actual AI do not match has not been added yet.

## What was not confirmed

- A case where the stop check actually stopped a "send to the next model" did not happen on a real machine (Gemini did not return 503 at the stop). This case is confirmed by unit tests.

## #9 AI meeting: tell Gemini its name, and show self-introduction mismatches in the minutes

## Overview

In a real meeting, Gemini (`gemini-3.5-flash-lite`) answered the participation check with "I am not Google's Claude, I am Claude, an AI assistant developed by Anthropic". The record of which AI answered stayed correct (because it is judged by the API actually called), but reading the minutes makes it look as if Claude took part. Two measures were put in for this (the owner's instruction).

## Changes

1. **Tell Gemini "you are Gemini".** The start of the system instruction is now "You are Gemini, a large language model made by Google." Claude Code and Codex are told their own name by each CLI. Only Gemini, which calls the API directly, had not been told.
2. **Show a warning in the minutes when the self-introduction does not match the actual AI.** `check_self_report()` compares what was stated with the AI actually called.
   - `ok`: it states its own name.
   - `other_name`: the name of another AI is included (for example Claude for a Gemini).
   - `no_own_name`: its own name is missing.
   - If Kiro mentions the name Claude or Anthropic, it is not flagged. This is because Kiro's Auto model can be a Claude model.
   - A mismatch is shown with a "⚠" on the participation check line and under the participant. The minutes keep it as `self_report`, `self_report_check`, and `self_report_mismatch`.
   - **The "identity verified" judgment and the progress of the meeting are not changed.**

## Tests

- Added 4 Python tests and 2 screen tests. They check the actual reply seen on the real machine, boundary examples, and a meeting where Gemini says it is Claude (the meeting continues, it stays identity-verified, and the warning appears).
- 98 unit tests, 8 acceptance tests, and 32 screen tests all passed.

## What was confirmed on a real machine

- To the real Gemini API, I asked only the participation check sentence (no topic or production information) 3 times with the old instruction and 3 times with the new instruction. **Both times, all 3 answered "I am Gemini", and none said Claude.**

## What was not confirmed

- **It has not been shown that adding this instruction reduces the mix-up.** The mix-up did not reproduce in this trial, and I think it happens rarely. The warning display is there so that it can be noticed when it happens.
- It is not in the Gateway yet (the update and restart are done after the merge).

## #10 UI: new screen that starts from what you want to do (technical settings moved to Details & settings)

## Overview

Rebuilt the screen into a form that "starts from what you want to do", so that people who are not engineers can use it intuitively (the owner's instruction). Technical settings and run records moved to "Details & settings". **No function was reduced. Only the place and the wording changed.**

**This PR is stacked on top of PR #9** (because it rewrites a screen file that includes #9's changes). Please merge #9 first.

## Before and after

- Before: 7 tabs (waiting for decision / slots / AI meeting / memory & rules / news / settings & cost / audit log) were lined up, and in a meeting you chose the viewpoint and the AI for each participant.
- After: the first screen is "What would you like to do?".

## Home

- What is needed now (the number of decisions waiting and an "Answer" button, consultations in progress, and results waiting) is shown at the very top.
- 5 things you can do: consult the AIs / answer the AIs' questions / see how the AIs are doing / look up news / see the rules you decided.
- "What is your situation right now?" is now 3 buttons of equal width (At home / Away / Do not disturb). It changes how notifications arrive.
- **The stop-all button is shown in the header on every screen.** The display while stopped and the wording of the resume confirmation are unchanged.
- Each screen has "← Back to home" at the top.

## Consult the AIs

- You can start by just typing a topic and ticking the AIs you want to consult. AIs that are available are ticked from the start (Gemini is excluded, because it needs per-meeting permission). For AIs that cannot be used, the reason is shown and they cannot be chosen.
- The participants' viewpoints are assigned automatically. Deciding viewpoints yourself, including several of the same AI, and choosing the summarizer moved to "More settings".
- For results, the ghost's summary and "Which proposal do we go with?" come first. The exchange between the AIs and the per-participant records are collapsed. The ⚠ (self-introduction mismatch) and the display of the permission to send to Gemini are shown without collapsing.
- Finished consultations go under "Past consultations", failed consultations go in a separate collapsed section, and the counts are shown.

## Details & settings (the screens not normally used)

The standing settings for notifications and sending to Gemini / cost and usage / the external AI run record / the notification history / the decision record (audit log) / the list of AIs (technical information).

## Honest display

- The difference between a real connection and a simulation is always shown in plain words: "Real AI (real connection)" and "Sample for the demo (simulated)". Sample slots are not shown on the "how the AIs are doing" screen, and can be seen in the details.
- The note on "AIs that run outside Kiro Crew" stays on the consultation screen.
- The header's "Connected (Gateway real connection)" keeps its text because the phone's automated test uses it as a marker.

## Tests

- Rewrote the screen test `tests/ui/render_test.mjs` to match the new operation (**60 items, all passed**). It checks that the home has no technical terms, that you can go to each screen and come back, stop and resume, the Gemini permission, collapsing, and so on.
- With a real Chrome, I drew 5 screens at an iPhone screen width (390px) and confirmed that **no screen overflows sideways**. I also looked at the drawn images and fixed 2 points (the consultation list was too long, and the situation buttons were not the same width).

## What was not confirmed

- **It is not in the Gateway yet.** The display on the real Gateway, the display on the phone page (`ui/m/`), and its automated test (`phone_e2e.mjs`) will be confirmed after it is applied.
- How easy the screen is to understand is my own judgment from looking at it. If you use it and anything about the wording or the order catches you, please tell me.

## #11 fix: the PC dashboard screen shows a connection error (declare permission for the app's own API)

## Problem

When Ghost Foreman is opened in the PC's Kiro Crew dashboard, the following error appears and nothing is shown on the screen.

> `[app-sdk] App "ghost-foreman" not permitted to access /api/apps/ghost-foreman/dashboard. Declared: [/api/slots, /api/chat/slots, …]`

## Cause

- The dashboard screen communicates through the host's SDK. This SDK only lets it communicate with the paths declared in the app manifest (an exact match, a prefix match, or a trailing `*`).
- Ghost Foreman's screen calls its own API (`/api/apps/ghost-foreman/...`), but this declaration was **missing from the first template**. All the other apps declare their own paths.
- The cause is not the rebuild of the screen this time (the screen before the rebuild also stops at the same first communication). It was found now because the real dashboard was actually opened for the first time. The phone page uses its own way of communicating, so it is not affected.

## Change

Add only the app's own paths to `permissions.api`.

- `/api/apps/ghost-foreman`
- `/api/apps/ghost-foreman/*`

Other apps' APIs and unused ones such as `/api/spawn` are not added.

**This is a change of permissions.** When the app is updated, Kiro Crew asks the owner (you) for approval. Until you approve, the dashboard screen cannot be used.

## Tests

- Added `tests/test_manifest.py` (3 tests). They copy the host's judging rule and check the following.
  - Every path the screen calls is covered by the declaration.
  - Only the app's own paths were added.
  - The original manifest fails this rule.
- If the fix is removed, 2 of the 3 tests fail.

## What was not confirmed

- **Behavior on the real dashboard has not been confirmed yet.** It needs the approval operation, so after you approve I will reopen the PC screen and check.

## #12 docs: correct the README and plan to the actual state (state what is not implemented, video under 3 minutes)

## Overview

For submission to Kiroween, I corrected the README and the plan to **what actually works**. I also aligned the demo video policy with the official rules (the owner's instruction).

## README (rewritten throughout)

- Added a **table of implementation status** for each feature (real / partial / simulated / not implemented).
- The earlier README wrote the following 2 points as further along than they really were. I corrected them to the facts.
  - Reading out by voice: no code exists. It is **not implemented**.
  - PC control (Desktop Lease): only records state, so it is **simulated**.
- Added a section on safety design (emergency stop, protecting the free tier, per-meeting permission to send to Gemini, and the exception limited to brainstorming run outside Kiro Crew).
- Corrected the install steps to the actual command (`kirocrew app install`). I also wrote the steps for "trying it without Kiro Crew".
- Aligned the structure diagram with the actual files. Fixed a broken line in the phone connection steps where sentences were mixed up. Aligned screen names with the new screen.

## Plan

- Added a note on the current state to the headings of H, I, and J in Chapter 3. The specification itself was not reduced.
- Added the same "Implementation status" table to Chapter 7.
- Rewrote Chapter 8 to match the official rules.
  - **The demo video is under 3 minutes** (the plan said 4 minutes). Upload it publicly to YouTube and add English subtitles. The structure was reorganized to 2 minutes 50 seconds.
  - Stated the list of deliverables (the description of how Kiro was used is required), Best Kiro Crew App, Bonus Blog Prize (dev.to, English), Social Blitz Prize, the ways for the judges to check that it works, and submitting by December 3.

## What was confirmed

- With neither Kiro Crew nor aiohttp importable, I ran the README's "Without Kiro Crew" steps. All 101 unit tests passed, and `dev_server.py` produced the simulated data (18 slots, 0 real connections).
- I checked what the README says against the code (auto-approval is only `foreman_*`, hold when the judging role is unavailable, and so on).
- I confirmed that no personal information is included.

## What was not confirmed

- I have not re-run the README's "real-machine install steps" from the start on a clean Kiro Crew. I confirmed that the command names are ones that actually work.
- Actual push-notification delivery to a real iPhone is still unconfirmed (the table says so).
- The screen that `dev_server.py` shows is the old one from before the rebuild (the README says so). Whether to align it with the new screen for judging will be discussed separately.

## #13 feat: Japanese/English switch

## Overview
Added a Japanese/English switch to the screens (PC and phone). When English is chosen, the AI meeting statements are also made in English.

## Confirmed
- 103 Python unit tests OK
- 95 screen rendering tests and 11 translation dictionary tests (every text has an English translation, and the variables match) OK

## Not confirmed
- Display on a real machine (Gateway). After the merge I will deploy and check with the phone E2E and Chrome.

## Note
Because Python was changed, an update and `kirocrew restart` are needed to apply it.

## #14 fix: missed items in the English minutes

## Overview
A fix for items missed, found in a real-machine English meeting after PR #13.

## Changes
- In English meetings, the request text of the "participation check" is now English too (until now it was Japanese, and the AIs answered "ready")
- Fixed the point where the [Run outside Kiro Crew (Gemini API free tier)] in the minutes broke in the English display
- Stabilized the phone E2E waiting (wait until the sign-in field appears)

## Confirmed
- 103 Python tests, 95 screen tests, and the translation tests OK
- After deploying PR #13, ran an English AI meeting (Claude Code, Codex, Gemini, Kiro) on a real machine. Confirmed that all the fixed text in the minutes is translated into English (only the "ready" in an AI's self-introduction is resolved by this fix)

## Not confirmed
- A real-machine English meeting with this fix in place (to be rechecked after deployment)

## #15 feat: align the judging demo with the new screen (Japanese/English, no external connection)

## Overview
Aligned the simulated demo for judging with the same new screen as the real machine (Japanese/English). The sample data runs only inside the browser, and it is built so that it cannot connect to real AI contracts, API keys, or a personal PC.

## Changes
- `demo/index.html`: shows the same screen as the real machine (`ui/dist/index.mjs`) with sample data. The screen shows "Sample for the demo (simulated)"
- `demo/engine.mjs`: a simple engine for the sample data. Answering questions (this time only / a permanent rule only when stated explicitly), rechecking with the responsible AI only once, emergency stop and human-only release, consulting four AIs (Gemini is refused unless permission is `true`, with fixed sample statements), and the Japanese/English switch
- **The adopted proposal of a meeting can be handed to a sample AI** (this change). On a real machine the only counterparts are real AIs, but in simulated mode sample AIs can be chosen too. The screen shows "This is ordered from a sample AI. Nothing is sent to a real AI", and the sample AI only keeps a record that it "received" it
- The page's CSP is `connect-src 'none'`. Every connection to the outside, such as fetch and WebSocket, is blocked. It does not open a news URL that is typed in either
- `dev_server.py`: serves **only the files** of `demo/` and `ui/`, and every other file is 404. However, **the Python backend's simulated API (`/api/...`) also remains on 127.0.0.1** (for checking the API. The demo screen does not use it, and cannot call it because of the CSP. The news API can fetch a public URL that is entered, so treat it as a local-only tool). The public static copy has no `/api`
- Fixed the point where the initial "viewpoint" on the consultation screen was fixed Japanese text, so it stayed Japanese even when switched to English
- Rewrote the README's "Without Kiro Crew" as "Demo with sample data", and updated the plan's way for judges to check that it works

## Confirmed
- 107 Python tests OK
- `tests/demo/engine_test.mjs` OK (added a check that a sample AI receives the adopted proposal)
- `tests/demo/browser_test.mjs` (real Chrome) 21 items OK: switching English/Japanese, answering a question, consulting, **handing the adopted proposal to a sample AI**, emergency stop and release, that every request is only a GET to its own server, and that the page's own fetch/WebSocket are refused by the CSP
- 95 screen rendering tests and the translation tests OK

## Not done
- Publishing on GitHub Pages (a separate PR will publish only the static files the demo needs)

## #16 docs: restructure the .kiro specs, Kiro usage description, video script, blog draft

## Overview
Put together the documents needed for submission. There are no code changes.

## Content
- `.kiro/specs/ghost-foreman/{requirements,design,tasks}.md`: restructured from the actual PR history (#1-#14) and the code and tests. The start states clearly that "this was restructured after the fact on 2026-11-19", and each requirement is marked "real / partial / simulated / not implemented". The original 20-line specification moved to `original-spec.md`
- `docs/KIRO_USAGE.md`: how Kiro was used (the required submission text). It also honestly states what was not used (hooks, Powers, Kiro's spec workflow, property-based tests)
- `docs/DEMO_SCRIPT.md`: the storyboard and English subtitles of the video under 3 minutes (target 2:50), and a checklist before recording
- `docs/BLOG_DRAFT.md`: an English blog draft for dev.to (with items to confirm before publishing; published: false)

## Checked
- Search for personal information (the PC user name, tailnet name, device name, e-mail address): no matches
- The status table I wrote has the same content as the README / plan implementation status

## Note
- The specification was restructured afterward. It is not written as if "the specification was written first and development followed"
- Publishing the video and the blog, and submitting to Devpost, are the human's work

## #17 ci: publish the demo on GitHub Pages (only the needed static files)

## Overview
A mechanism for publishing the simulated demo on GitHub Pages. **What is published is only 5 static files the demo needs + a guide page.**

## Files published (the explicit list in `scripts/build_demo_site.py`)
- `demo/index.html`, `demo/engine.mjs`, `demo/sdk.mjs`
- `ui/dist/index.mjs` (the screen code), `ui/m/vendor/react.mjs` (React)
- `index.html` (the guide to the demo), `.nojekyll`

backend, data, tests, docs, agents, `.kiro`, and so on are **not included at all**. The setting that publishes the repository root as it is (branch publishing) is not used, and only the `_site` that GitHub Actions builds is uploaded.

## Confirmed
- `tests/test_demo_site.py` (5 tests): the published files exactly match the list / `.py`, `.db`, `.md`, `.json`, `backend/`, `data/`, `tests/`, `docs/`, `.kiro/`, and so on are not included / every file the demo loads is inside the site (no absolute paths) / CSP `connect-src 'none'` / the workflow uploads only `_site`
- Serving only the built site, I ran a real Chrome `tests/demo/browser_test.mjs`: 21 items OK (Japanese/English switch, a question, consulting, the adopted proposal to a sample AI, emergency stop, no outside communication)

## Not confirmed
- The publication itself on GitHub. After the merge I will enable Pages (the Actions method), get the public URL, and check the same items
- Writing the public URL into the README will be done in a separate PR after I confirm the publication

## #18 docs: add the public demo URL to the README and others

## Overview
Added the URL of the simulated demo published on GitHub Pages to the README, the video script, the blog draft, and the task table. There are no code changes (only a test script).

Public URL: https://stmega99-jpg.github.io/ghost-foreman/

## Changes
- Added the public URL and the scope of the published files (5 files) to the README's "Demo with sample data"
- `tests/demo/browser_test.mjs`: specifying `GF_URL` lets it test the published site as it is
- Updated the relevant parts of the video script, the blog draft, and `tasks.md`

## Confirmed in the public environment (after merging PR #17)
- The Actions deployment succeeded (the run triggered by the first push failed because Pages was not yet enabled, and succeeded after I enabled it and re-ran it manually)
- Ran a real Chrome `browser_test.mjs` at the public URL: 21 items OK (Japanese/English switch, a question, consulting, the adopted proposal to a sample AI, emergency stop and release, no outside communication, and the page's own fetch/WebSocket refused by the CSP)
- What is published is only `demo/index.html`, `engine.mjs`, `sdk.mjs`, `ui/dist/index.mjs`, `ui/m/vendor/react.mjs`, and the guide page. `app.json`, `LICENSE`, `backend/routes.py`, `ui/m/index.html`, `README.md`, `demo/nope`, and so on are 404
- Note: GitHub sometimes returns 503 on consecutive requests (404 when spaced out), which has nothing to do with what is published
