## Canvas

Use this workflow when the user explicitly asks to create, edit, inspect, or
export a Gemini Canvas. Canvas work uses Retained Chat, never Temporary Chat.
Confirm Temporary Chat is inactive, submit the requested work once, verify the
retained `/app/<id>` identity, and save or update the usual conversation state
record before attempting content extraction. Keep that canonical URL and the
latest visible state available throughout the Canvas workflow.

Treat a result as Canvas only when the page visibly presents an editable
Canvas surface together with identifiable Canvas editing or export evidence.
A model response that mentions Canvas, offers to create one, or contains a
preview without an editable surface does not establish Canvas. Continue with
ordinary response semantics when an ordinary completed response is visible.
Otherwise report Canvas as unavailable or unverified, retain the original URL,
and do not submit a replacement request or create another conversation.

Prefer Gemini's page-native copy or export control. Use only controls visibly
associated with the verified Canvas, without relying on guessed selectors or
unverified page structure.

- For copy, capture the entire selected Canvas content in one result. Verify
  that it is non-empty and corresponds to the visible Canvas sufficiently to
  exclude UI chrome, placeholder text, and a partial preview. If completeness
  or correspondence is uncertain, report copy as unverified and do not present
  the text as complete Canvas content.
- For export, use the page's native export flow and its intended destination.
  When the flow produces a local artifact, verify that the file exists, is
  non-empty, resolves to the intended destination, and is readable or
  parseable for its format. Report the verified path only after all checks
  pass. If the export flow does not establish a destination, do not invent one
  or claim a local file was created.
- If a native action is unavailable, fails, or cannot be verified, name the
  incomplete action and its observable reason. Preserve the canonical URL,
  conversation state, and owned tab. Do not fabricate an artifact, discard the
  thread, resubmit the request, or create a second conversation.

Return copied content or a validated artifact location, the canonical
conversation URL, and a concise status for each requested copy/export action.
Leave the retained conversation open for inspection and follow-up.

## Drive, Workspace, Library, and template resources

Use this workflow when the user explicitly asks Gemini to select, read, or use
a resource from Drive, Workspace, Library, or a template entry. The explicit
resource request owns one primary route. Do not silently turn it into plain
text, a local-file upload, or another capability. Keep follow-up work in the
same retained conversation and state, carrying forward the confirmed resource
identity.

1. In the owned Gemini tab, take a fresh snapshot and identify the matching
   visible Gemini-native entry or resource selector from the current page.
   Open only the matching entry. If it is absent or cannot be identified,
   preserve the current tab and URL, report the path `unavailable` or
   `unverified` as supported by the visible evidence, and stop without
   substituting another path.
2. Select only from resource choices visible in the current account and only
   according to the user's explicit request. For an unambiguous user-named
   resource, select the matching visible choice. If the name is ambiguous,
   present the visible candidates and wait for the user's choice. Do not infer
   availability, access, or identity from a title alone, sidebar cache, a
   guessed resource ID, a shared snippet, a URL pattern, or hidden metadata.
3. Read the selected resource identity from the visible current-account UI.
   Keep the confirmed identity as workflow state. Preserve the native selected
   resource as part of the Gemini turn context, and compose the prompt so the
   request refers to that selected resource. Do not treat typing its name as a
   substitute for selecting it through the native UI. When selection or access
   is ambiguous, require a fresh visible confirmation of the resource and
   account state immediately before submission. If that confirmation is
   missing or changed, stop and preserve the page.
4. For account selection, OAuth, authorization, or external sharing, call
   `browser_ask_user` and explain the visible action the user must complete in
   the open tab. The user performs the action. Wait for Done, take a fresh
   snapshot in the same tab, and verify the chosen resource and account state
   from visible UI before continuing. If the user skips, cancels, or the state
   remains unclear, report `needs_user` or `unverified` and preserve the tab
   and URL. Never select an account, grant authorization, or share externally
   on the user's behalf.
5. Never read, copy, request, or expose Cookies or credentials. Never access
   resources through constructed APIs or guessed IDs. Use only the visible
   Gemini-native UI and visible current-account choices.
6. Preserve the selected resource identity across prompt composition,
   submission, and any follow-up state. Before submission, recheck the visible
   selection and, when required, its account confirmation. If selection,
   access, or submission is uncertain, keep the tab open, preserve the current
   URL and latest observable state, and do not resubmit. Apply the existing
   bounded retry contract only after visible confirmation of failure with no
   submission.

## Gemini Scheduled actions

Use this workflow only when the user explicitly asks to inspect, create, or
modify Gemini Scheduled actions.

1. In the owned builtin-browser tab, use Gemini's visible navigation controls
   to open the native Scheduled actions area. Do not infer the destination from
   a hidden route, sidebar title, or account data.
2. For a read request, report the schedules currently visible on the page. For
   each visible item, preserve its displayed name, content, timing, and status
   closely enough for the user to compare them with Gemini. Do not invent
   hidden schedules, omitted prompt text, execution history, or timezone
   meaning. If the area or any requested detail is unavailable or ambiguous,
   report `unverified` or `needs_user` with the observed gap and retain the tab
   at the relevant URL.
3. Before creating or modifying a schedule, require the user to have supplied
   the exact action or content, an unambiguous date/time expression, and a
   timezone. A visibly confirmed, unambiguous choice on the page may satisfy a
   detail. Ask the user before writing when any detail is missing. Never guess
   what a timezone expression means.
4. Build the visible draft from those inputs, show or verify the exact action
   or content, date/time expression, and timezone, and stop if any value is
   missing, changed, or ambiguous. Use only the page's visible create or edit
   control after the draft matches the inputs.
5. Report a schedule as created or updated only after Gemini visibly confirms
   the saved schedule and its identity, timing, content, and status. A clicked
   button, closed dialog, or optimistic navigation is not success evidence.
   When submission, save result, or schedule identity is uncertain, retain the
   tab and do not retry or create a duplicate.
6. Account challenges, permissions, and authorization prompts remain
   `needs_user` handoffs. Leave the page open and re-observe the same schedule
   after the user handles the visible step.

Reliable cross-session or background scheduling belongs to Kettu Routine. Route
that requirement to Kettu Routine and explain the boundary. Do not implement a
Gemini sleep, polling loop, daemon, or second scheduler, and do not mix Routine
behavior with Gemini Scheduled actions.

## Custom Gemini entries

Use this workflow only when the user explicitly asks to save or recall a custom
Gemini entry.

1. A saved entry may contain only a non-secret reusable Gemini page URL, an
   exact prompt or prompt template, and variables the user supplied for reuse.
   On save, require HTTPS and an expected Gemini web origin visible for the
   current workflow. Reject HTTP, unexpected-origin, malformed, or
   credential-bearing URLs without writing the entry or exposing the secret.
2. Store the entry as a no-credential Markdown record at
   `.scratch/gemini-web/entries/<slug>.md`. Preserve the exact validated URL,
   exact prompt or template, and exact user-supplied variable names or values.
   Never store account data, passwords, cookies, tokens, session identifiers,
   browser state, or authorization material.
3. On recall, require an explicit entry name or path. Read that record, resolve
   every requested variable from the current user request, and stop with
   `needs_user` when a variable is missing or ambiguous. Open only the recorded
   page in a fresh owned builtin-browser tab and verify the current Gemini mode
   and URL before composing.
4. Apply the normal mode, prompt, attachment, submission, and completion
   safeguards. Verify the resolved prompt and current mode visibly before one
   submission. Do not submit when the record is missing, the URL changed, the
   mode is wrong or ambiguous, or the page is an account challenge. Retain the
   tab and report `unverified` or `needs_user` with the observable reason.
5. A custom entry is a reusable page-and-prompt record. It does not create a
   built-in scheduler or replace Kettu Routine.

## Notebook and sources

Use this workflow only when the user explicitly asks for Gemini Notebook,
including a request to create or use a named Notebook, add a source to a
Notebook, or continue a Notebook conversation. Notebook work has one primary
route and stays in the visible Notebook project view after that route is
verified.

### Select the Notebook

1. In the owned builtin-browser tab, take a fresh snapshot and use Gemini's
   visible Notebook-native entry or Notebook selector. Open or activate only
   the matching visible control. Do not infer a Notebook from a sidebar title,
   a guessed URL, a guessed ID, hidden metadata, or a prompt mentioning its
   name.
2. Create a Notebook only when the user explicitly requests creation. For a
   request to use an existing Notebook, select the requested Notebook from
   visible choices in the current account. Reuse the Drive, Workspace,
   Library, and template resource-selection boundaries for visible choices,
   duplicate names, account state, OAuth, authorization, and external
   sharing.
3. Read the selected Notebook identity from the visible page or selector, then
   take another snapshot and verify that the project view visibly identifies
   that same Notebook before adding sources or composing a conversation. If
   the entry or selector is absent, the selection is ambiguous, or the project
   view does not visibly identify the selected Notebook, report `unverified` or
   `needs_user` as supported by the evidence, preserve the tab and URL, and
   stop without creating a Notebook or using ordinary chat.
4. For duplicate or ambiguous visible names, show the complete visible
   candidates and wait for the user's choice. Never guess an ID or continue
   from stale selection state. If the user requests creation and the visible
   create flow is absent or ambiguous, preserve the page and stop.

### Add and verify sources

1. Add a source only when the user explicitly requests that source for the
   current Notebook. Use only the current-account visible native selectors or
   page controls. A Drive, Workspace, Library, or template source follows the
   native resource-selection workflow above, including its visible identity
   and account checks. A local file follows the Local file analysis workflow,
   including path validation, purpose confirmation, visible attachment
   confirmation, and the cross-host `browser_ask_user` handoff when needed.
2. After each source-add action, take a fresh snapshot. Read the visible
   source identity or name and the visible indexing status from that snapshot.
   Preserve those values as Notebook workflow state. A source is usable only
   when its visible identity matches the expected explicitly requested source
   and its visible status confirms indexed, ready, or an equivalent completed
   state.
3. Pending indexing, failed indexing, an absent status, a mismatched identity,
   or an ambiguous identity is not usable. Report the evidence-supported
   incomplete state, preserve the Notebook page and current URL, and do not
   start a Notebook conversation using that source. Retry only under the
   existing confirmed-failure-with-no-submission rules. Never infer a source
   from a guessed link, guessed ID, sidebar cache, or hidden metadata, and do
   not add a duplicate source while state is uncertain.
4. Account selection, sign-in, source authorization, OAuth, external sharing,
   and permission prompts are `browser_ask_user` handoffs. After the user
   completes a handoff, take a fresh snapshot in the same tab and verify the
   same Notebook, relevant source identity, and account state before
   continuing. Never read, copy, request, or expose Cookies or credentials.

### Notebook conversation and recovery

1. Start a Notebook conversation only while the project view visibly
   identifies the selected Notebook and every requested source is visibly
   usable. Immediately before submission, take a fresh snapshot and recheck
   the Notebook identity, source identities, visible indexing statuses, and
   complete composer content. Apply the normal Shared turn, submission,
   completion, and recovery contracts. Submit once only when the required
   evidence is present.
2. Capture the current stable canonical Notebook URL from the current URL.
   Strip its query and fragment components and derive the Notebook identity
   from the resulting current origin and path. Do not derive Notebook identity
   from the title, sidebar, or a hidden identifier. If the URL is absent,
   generic, or does not visibly correspond to the selected Notebook project
   view, preserve the page and report `unverified` without resubmitting.
3. Keep the conversation in the verified Notebook project view. Retain the
   canonical Notebook URL, the retained conversation URL when applicable,
   every verified source identity, and each source's visible readiness or
   indexing status in workflow state. Keep the owned Notebook tab open for
   retained work and follow the normal completion stability checks.
4. Persist a no-credential Markdown record at
   `.scratch/gemini-web/notebooks/<id>.md`, using an ID derived from the
   canonical Notebook URL path. The record must contain the canonical
   Notebook URL, visible Notebook identity, retained conversation URL when
   applicable, verified source identities and visible indexing statuses,
   latest project view or status, observation time, and next step. If the
   visible identity makes that path impossible, use a defensible equivalent
   and explain the reason in the response and record. If the record cannot be
   written or updated, preserve the Notebook page and URL, report
   `unverified`, and do not claim durable recovery.
5. To resume, read the selected Notebook record first and open only its
   canonical Notebook URL in a fresh owned builtin-browser tab. Verify the
   same visible Notebook identity, project view, and retained source
   identities and statuses before observing or continuing. Never submit the
   original request again when submission, identity, indexing, or completion
   state is uncertain. Apply the existing confirmed no-submission retry limit
   only when the page visibly confirms that no submission occurred.

## Gems and account entry points

Open Gems, public or shared Gemini links, and other account-level entry points
only when the user explicitly requests that destination. Use visible Gemini
navigation controls, preserve the owned tab and URL, and report the visible
page state. Do not open these destinations during unrelated chat, Scheduled
actions, or custom-entry work.

Leave Personal Intelligence, memory, Gems, theme, account settings,
authorization, and sharing changes to the user unless the explicit request is a
supported action and the existing safety boundaries permit it. Account
selection, sign-in, challenges, permissions, and external writes remain
`needs_user` handoffs.

