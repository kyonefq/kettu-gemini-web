## Deep Research

Use this workflow when the user explicitly asks Gemini to perform Deep Research.
A research request always uses a retained conversation and the long-task state
record. Do not treat ordinary web search or a request for a quick answer as Deep
Research.

Before entering the mode for a new run, complete Heavy-run confirmation.

### Start research

1. Complete Preflight and select the Deep Research capability path. Use a fresh
   retained Gemini conversation unless the user asks to resume a named task.
   Apply Model and thinking selection before composing the request. Do not
   change the visible selection unless the user explicitly requested a change.
2. Take a fresh snapshot and locate the page's visible Deep Research entry or
   mode selector. Activate it, then take another snapshot and verify that the
   composer or page visibly identifies Deep Research as the active mode. Use
   only visible page controls. If the mode is absent, ambiguous, or cannot be
   verified, report `unverified`, preserve the page URL, and do not submit the
   research question as ordinary chat.
3. Build the complete research prompt from the user's request and explicitly
   supplied context. Use the Shared turn checks for complete composer content,
   current model and thinking labels, and one submission. Require visible
   evidence that the research request was accepted, such as the complete user
   turn together with a research plan or a page-visible research task state.
4. Once submission and a canonical retained `/app/<id>` URL are both visible,
   create the shared long-task record at
   `.scratch/gemini-web/tasks/<task-slug>/state.md`. Record task type
   `Deep Research`, the complete original request, canonical URL, start and
   observation times, visible phase and evidence, status, failure count `0`,
   and next step. Use a stable short slug derived from the research topic. If
   submission or thread identity is uncertain, record `unverified` with the
   best available evidence and do not submit again.

### Observe plan and progress

1. Report only page-visible research phases, including planning, searching,
   synthesis, confirmation requested, and completion. Use the page's own phase
   wording when available. Record `running` for visible progress and include
   elapsed time and a visible wait reason when available. Do not return interim
   research notes as the final report.
2. When Gemini presents a research plan, review card, or other explicit
   confirmation request, summarize the requested decision and report
   `needs_user`. Preserve the same task record and page. Wait for the user's
   decision. Do not accept, edit, or advance a confirmation card on the user's
   behalf. After the user responds Done, take a fresh snapshot in the same
   conversation, verify the same research task is present, and continue
   observing it. Update the same state record.
3. For sign-in, account, CAPTCHA, permission, or external-action challenges,
   follow the existing user handoff and long-task recovery contract. After the
   user handles a challenge, re-observe the original task. Record visible
   quota or rate limits as `quota_limited` and stop submitting. For uncertain
   submission or task identity, record `unverified` and observe without
   resubmitting.
4. To resume after interruption, read the identified task record before
   opening Gemini. Open only its canonical URL in a fresh owned builtin-browser
   tab. Verify that visible conversation content and research status match the
   recorded task. Continue observing that task and update the same record.
   Never submit the original research question again as a resume action. If
   the record or task identity cannot be verified, report `unverified` or
   `needs_user` and preserve the URL.

### Deliver completed research

1. Mark the task `completed` only when Gemini visibly indicates that Deep
   Research has finished, a non-empty report is available, and a second
   observation confirms the report and completion state remain stable. Save
   the complete visible report as Markdown at
   `.scratch/gemini-web/tasks/<task-slug>/report.md` when the workspace permits
   file creation. Preserve its headings, lists, tables, caveats, and
   conclusions. Do not substitute a summary for the full report unless the
   user explicitly requests a summary.
2. Capture every visible source title and URL. Preserve a publication date,
   posted date, or access date when the page visibly supplies one, and label
   which date type it is. Do not infer or fabricate dates. Save the source list
   at `.scratch/gemini-web/tasks/<task-slug>/links.md` when the workspace
   permits. Capture visible Google Docs and other export links separately and
   include them in the report response and task record.
3. For each key conclusion, use `verified` only when this run opened or
   compared a supporting source and the observed source supports the
   conclusion. Use `unverified` when a source check was attempted but remained
   inconclusive. Use `Gemini-claimed` when the conclusion is supported only by
   Gemini's response or the source was not opened. State the evidence basis
   briefly. Do not imply that every source or conclusion was checked when it
   was not.
4. Return the complete report in Markdown, then the source list with visible
   dates and evidence labels, export links, the canonical resumable Gemini URL,
   and the state-record path. Update the record with `completed`, the final
   observation time, completion evidence, validated artifact paths, and next
   step. Keep the owned browser tab open with the completed research so the
   user can inspect it. If report or record persistence fails, do not claim
   that artifact or durable recovery succeeded. Report the available URL and
   unresolved state and keep the tab open.

## Task and remote browser

Use this workflow for a continuing delegated task, a request to operate a
website, or an explicit Gemini Task request. A normal question that does not
require ongoing observation or website operation stays in Chat.

Before entering the mode for a new run, complete Heavy-run confirmation.

1. In the owned Gemini tab, open the page's native capability selector and
   choose the visible Task option only when it exactly identifies Task. Take a
   fresh snapshot and require the composer or page heading to show Task mode
   before typing. If Task is absent, ambiguous, or cannot be verified, report
   `unverified` or `needs_user`, leave the tab open, and stop before submission.
2. Use the Shared turn contract to preserve the complete prompt and verify the
   Task label immediately before submission. Submit only once through the
   visible control. Treat the request as submitted only after a new visible
   user turn, a stable retained `/app/<id>` URL with matching content, or an
   equivalent explicit Task submission state appears.
3. After submission evidence and a canonical retained URL are visible, create
   the long-task record before claiming durable recovery. Set the task type to
   `Task`, include the complete original request, and record the visible phase
   as `submitted` or `running`. Return the record path and URL with the
   observable status. Keep the owned tab open for the lifetime of the Task.
4. On every observation, update the same record with the latest timestamp,
   status, visible phase, wait reason, result evidence, artifact paths only
   after validation, and next step. Report only visible progress. Do not treat
   hidden reasoning, a transient answer, or Gemini's statement that it plans
   an action as completion.
5. When the page shows a remote-browser permission, site login, account
   challenge, permission grant, form submission, payment, deletion, publishing,
   or any other action with an external effect, pause the Task with
   `needs_user`. Explain the visible action and call `browser_ask_user` with
   `sign_in` for site login, `check` for an account or security challenge, or
   `other` for remote-browser permission and external-write decisions. The
   user performs the action in the open page. Never approve permission, enter
   credentials, submit a form, pay, delete, publish, or otherwise write to an
   external site on the user's behalf.
6. After the user reports Done, take a fresh snapshot in the same tab and
   verify that the current page still identifies the same Task conversation.
   Update the existing record and continue observing that Task. Do not enter
   the original request again, submit another prompt, or create a second Task.
   If the user declines or the page no longer identifies the same Task, keep
   the record and report `needs_user` or `unverified` with the available URL.
7. Report `completed` only when the Task page shows stable completion evidence
   and the requested result is readable. State explicitly that the Task was
   submitted or completed when supported, and report any external operation as
   completed only when the page visibly confirms that operation itself. A Task
   submission, plan, queued action, or permission approval is not evidence that
   the external operation succeeded.
8. If the result cannot be read, the Task URL changes, completion evidence is
   unstable, or the page loses Task identity, keep the original URL and tab,
   update the record as `unverified` or another evidence-supported incomplete
   state, and do not claim success or resubmit. Apply the long-task retry rule
   only to an explicit failure that also confirms no Task was submitted.

