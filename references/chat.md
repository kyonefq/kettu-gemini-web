## Model and thinking selection

Perform this selection after entering the chat mode and before building the
prompt. Use only labels and options visible in the current Gemini page. A model
menu is not required during preflight, but it becomes required when the user
explicitly asks to use, select, or switch to a model or thinking level. A model
mentioned only as the subject or context of the request does not change the
selector.

1. Read the current selected model label from the composer with
   `browser_snapshot`. If the page exposes a separate thinking-level label, read
   that too. When one control visibly combines model and thinking strength,
   capture its complete selected label and treat that full label as the
   observable model and thinking selection. Keep these as the current selection.
2. When the user does not explicitly request a model or thinking level, do not
   open or change either selector. Keep the visible current selection for the
   turn.
3. When the user explicitly requests a model, open the page's native model
   selector and read every visible option. Match the requested model to an
   exact visible model name or to an alias clearly shown in the same option. Do
   not treat a description, product family, or approximate name as a match.
4. When the user explicitly requests a thinking level and the page exposes a
   separate thinking selector, repeat the exact-match rule against every
   visible thinking option. If the page combines model and thinking strength in
   one selector, accept the combined option only when its visible label clearly
   represents both requested values.
5. When the requested option is absent or more than one visible option supports
   the same interpretation, stop before typing or submission. List the complete
   visible option set for the relevant selector and report `needs_user`. Do not
   substitute a similar, newer, default, or nearby model. Do not silently keep a
   different thinking level. An earlier model name is not automatically mapped
   to a newer visible model.
6. Click only the selected exact option. Take a new snapshot rather than
   reusing an old ref. Require the composer's selected model label, or the full
   combined model-and-thinking label, to show the requested selection before
   proceeding. A selected-option state and status announcement are supporting
   evidence and cannot replace the post-selection composer label.
7. When the user explicitly requests both model and thinking level, verify the
   model first, then reopen the selector and rediscover the thinking options
   because changing the model may change the available thinking levels. Verify
   both final labels before typing.
8. If selection cannot be changed or the post-selection label is ambiguous,
   list the complete visible option set, apply the recovery contract as
   `unverified`, and do not send the prompt.

Keep the verified model label, combined label, or separate thinking label as
workflow state. If the page resets the composer to a different default after
the response, that later value does not change the selection verified for the
submitted turn.

## Local file attachment

Use this workflow only when the user explicitly asks Gemini to read, analyze,
compare, summarize, edit, or otherwise use one or more local files. A path
mentioned only as background context does not authorize an upload.

1. Extract the explicitly supplied local paths. If the request needs a file but
   provides no usable path or leaves the intended path ambiguous, report
   `needs_user` before opening a file picker. Resolve relative paths against the
   current workspace and resolve symbolic links. Require every path to resolve
   to an existing, readable, regular, non-empty file. Stop before upload when a
   path is missing, ambiguous, a directory, a special file, unreadable, or
   empty. Never substitute another file.
2. Before calling the upload tool, tell the user each resolved absolute path,
   file name, and why Gemini needs that file for the request. Do not place file
   contents in the conversation, a prompt, or a URL.
3. In the owned Gemini tab, take a snapshot and use the page's visible
   attachment or file-upload entry to expose its native file input. Attach only
   the validated paths with Kettu's `browser_upload_file` tool. If the tool
   presents an approval or challenge, wait for the user's response. When the
   tool reports that it cannot access the browser computer's local files
   because the browser is cross-host, call `browser_ask_user` with step `other`.
   Name the exact resolved files and ask the user to attach them through the
   page's visible upload entry. Wait for Done before taking a new snapshot.
   Never treat an unavailable tool result as a successful upload. Never read
   Cookies, browser storage, or network headers, and never recreate an upload
   by pasting file contents into the prompt.
4. After the upload attempt, wait briefly and take a fresh snapshot. Require a
   visible attachment chip or equivalent dedicated Gemini attachment region
   that names every expected file. Text in the prompt that merely mentions a
   file name is not attachment evidence.
5. When the upload tool reports a failure, the page rejects the file, the
   visible file set is missing or has an unexpected extra item, or the result
   is ambiguous, do not type or send a prompt that depends on the files. Report
   `needs_user` for an approval or rejection and `unverified` for missing or
   ambiguous attachment confirmation. Preserve the current page and name the
   unresolved file. Do not retry automatically while attachment state is
   uncertain.
6. Keep the exact confirmed file set as workflow state. Recheck it immediately
   before submission under the Shared turn contract. If a confirmation
   disappears or changes, do not send.

## Shared turn

Use this contract inside every chat workflow after that workflow verifies its
mode and any applicable state record.

1. Apply Model and thinking selection. Preserve the verified labels as workflow
   state.
2. Apply Local file attachment when the request explicitly supplies local
   files. Preserve the exact confirmed attachment set as workflow state. A
   plain-text prompt without local files skips this step.
3. Build the complete prompt from the user's request and context the user
   explicitly supplied for this Gemini request. Preserve all requested
   constraints. This version supports plain-text prompts with optional,
   validated local file attachments, or the visibly selected resource state
   established by the Drive, Workspace, Library, and template workflow.
4. Enter the complete prompt with `browser_type`. Take a snapshot and verify
   that the composer contains the complete prompt. When the accessibility
   snapshot omits part of a long value, use `browser_evaluate` to read the
   composer's visible value or text without changing the page. Compare
   normalized line endings and insignificant editor whitespace. Correct the
   composer before submission when any requested text is missing.
5. Immediately before submission, after the composer contains the complete
   prompt, take another snapshot and confirm that the selected model label,
   combined label, and any separate thinking label still match the verified
   selection. When the user made no selection request, require them to match
   the selection captured for this workflow. If a label drifted, do not submit.
   Reapply an explicit selection when it still matches a visible option.
   Confirm that every expected local attachment chip is still visible and that
   no unexpected attachment is present. Otherwise report `unverified` and
   preserve the current page.
6. Submit once through the visible send control. Do not click send a second
   time while submission or generation state is uncertain.
7. Observe the page after submission and apply the mode-specific submission
   evidence required by the active workflow. If no evidence appears after a
   bounded wait, take another snapshot and apply the recovery contract as
   `unverified`. Do not resubmit.
8. Wait for page-visible generation to end. During generation, do not return
   partial response text. Treat generation as ended only when the stop-response
   control and busy indicator are absent, the composer is usable again, and at
   least one completion signal is visible, such as response-quality controls,
   an enabled copy action, or an equivalent page-provided completed state.
9. Once a non-empty Gemini response body and completion controls are visible,
   capture the normalized response text, every page-provided source link, and
   the current URL. Obtain the URL with a read-only `browser_evaluate` call
   using `location.href` when the snapshot does not expose it.
10. Wait several seconds and take one more snapshot. Capture the response,
   sources, completion state, and URL again. Return the answer only when all
   four remain stable across the two observations.

If generation stalls, the page loses its thread, or completion evidence
disappears, apply the recovery contract with the best-supported state.

## Temporary Chat

Use this workflow for one plain-text consultation that should not pollute
Gemini history.

1. Take a fresh `browser_snapshot` and find the page's visible temporary-chat
   control. Its accessible label may be localized, but it must clearly identify
   Temporary Chat or a temporary conversation.
2. If Temporary Chat is not already active, click the visible control. Take
   another snapshot and confirm active temporary mode through a persistent
   heading, banner, mode indicator, or equivalent visible state. The entry
   control may disappear after the first message, so confirm the mode before
   submitting.
3. If temporary mode cannot be enabled or confirmed, apply the recovery
   contract as `unverified` and do not enter or send the prompt.
4. Execute the Shared plain-text turn. Treat the prompt as submitted when one
   of these appears.

   - A new user turn contains the complete prompt.
   - A stable conversation-specific URL appears together with matching
     conversation content.
   - The page produces equivalent explicit submission evidence containing the
     prompt.

5. Temporary Chat may keep the generic `https://gemini.google.com/app` URL,
   which is stable when it does not change between observations.

## Retained Chat

Use this workflow for a new plain-text conversation that must remain available
for later turns or resume through its URL.

1. Confirm that Temporary Chat is not active. If it is active, use its visible
   disable or close control and take another snapshot. Do not type until the
   page shows a normal retained conversation state.
2. Execute the Shared plain-text turn. Treat the first turn as submitted only
   when a new visible user turn contains the prompt and the browser advances to
   a retained conversation URL whose path matches
   `https://gemini.google.com/app/<id>`. A generic `/app` URL is not sufficient
   for retained-chat submission evidence.
3. Capture the canonical URL and the complete visible latest user turn. Write
   the state record defined above after the response is stable.
4. Return the canonical conversation URL and its state record path after the
   Markdown response and source list. If no `/app/<id>` URL appears, the loaded
   URL changes away from that thread, or the state record cannot be written,
   apply the recovery contract with the best-supported state and do not claim
   session-independent recovery.

## Resume Retained Chat

Use this workflow only when the user supplies an `/app/<id>` URL and explicitly
asks to continue that conversation.

1. Read the state record whose canonical URL was already validated during
   preflight. The current browser URL must retain the same origin and
   `/app/<id>` path. Stop as `unverified` when the app redirects to a different
   thread, a generic `/app` page, or an unrelated authentication surface.
2. Confirm that the page is not in Temporary Chat and that conversation content
   is present. Compare the complete visible latest user turn with the value
   stored in the state record before changing the composer. Normalize line
   endings and insignificant whitespace only. When no prior user turn is
   visible or the value differs, do not submit and apply the recovery contract
   as `unverified`.
3. Execute the Shared plain-text turn. A new visible user turn whose content
   matches the follow-up, together with the unchanged `/app/<id>` thread
   identity, is the required submission evidence.
4. Capture the final Markdown response, sources, unchanged canonical URL, and
   updated latest user turn. Update the same state record with the new latest
   user turn, current state, observation time, and next step.
5. If the URL, state record, latest user turn, submission evidence, or
   completion state is uncertain, apply the recovery contract with the
   best-supported state. Do not resubmit the follow-up and do not create a
   second conversation.

If the user asks to continue an earlier conversation but does not provide its
`/app/<id>` URL or a readable state record, report `needs_user`. Do not infer
the thread from Gemini's sidebar.

### Result extraction

Return the complete visible response as Markdown. Preserve headings, ordered
and unordered lists, emphasis, links, code fences, tables, caveats, and
conclusions. Do not summarize the answer or substitute a short excerpt.

List page-provided sources separately after the response. Include each source
title, URL, and verification status that the Gemini response visibly supplies.
Mark a source `Gemini-claimed` by default. Mark it `verified` only after this run
actually opens or compares it, and use `unverified` when verification was
attempted but remained inconclusive. Never claim that every source was verified
unless that is true. When the response supplies no source links, state that
none were visible.

Preserve Google Docs, Google Sheets, Google Slides, and other export links in a
separate export-links list when the Gemini response visibly supplies them.

Include the final Gemini browser URL separately from the response and source
list, and label whether it is resumable. A retained conversation requires a
stable `/app/<id>` URL. Temporary Chat may keep the generic
`https://gemini.google.com/app` URL because that mode is not retained in
history. When temporary mode, the complete user turn, a non-empty response,
and stable completion evidence are visible, accept that generic URL and label
it as a generic Temporary Chat URL that is not resumable. Do not apply the
recovery contract solely because a Temporary Chat URL lacks a thread
identifier.

After the response Markdown, source list, and final URL have been captured,
close only the builtin-browser tab this run created for a successful one-shot
Temporary Chat workflow. Keep retained conversations and long-running task tabs
open so the user can inspect or resume them. Leave all user tabs open.

