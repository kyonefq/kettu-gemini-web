## Image generation and editing

Use this workflow when the request explicitly asks Gemini to generate or edit
an image. Generic image requests without Gemini remain on the existing Kettu
image route. Use one retained Gemini conversation for the task so the media
state and original URL remain available during recovery.

Before entering the image-generation mode for a new run, complete Heavy-run
confirmation.

1. Confirm that the request is an image request and decide whether it is a new
   generation or an edit using a reference image. Do not enter a normal chat
   workflow when the user requests Gemini image generation.
2. Take a fresh `browser_snapshot` and open the visible Gemini `Create image`
   entry or its localized equivalent. Take another snapshot and require a
   persistent visible image-generation mode label, heading, or equivalent
   page state. A normal composer, a text-only response, or a preview card is
   not mode confirmation. If the entry or mode cannot be found or confirmed,
   report `unverified`, preserve the tab, and do not submit.
3. For an edit or any request with a local reference image, apply the Local
   file attachment workflow. Before upload, report every resolved absolute
   path, file name, and its purpose. Require a visible attachment chip or
   equivalent dedicated attachment region naming every expected image before
   continuing. Do not put the image contents or a guessed path in the prompt.
4. If `browser_upload_file` reports that the builtin browser cannot access the
   workspace because it is running on another computer, report that exact
   cross-host limitation with `browser_ask_user` using step `other`. Ask the
   user to attach the named file through Gemini's visible upload entry and wait
   for Done. The tool failure and the handoff are never upload confirmation.
   Take a new snapshot after the handoff and continue only when Gemini visibly
   names the expected attachment. Rejected, missing, unexpected, or ambiguous
   attachment state returns `needs_user` or `unverified`, keeps the page open,
   and sends no image request.
5. Confirm that Temporary Chat is not active. If it is active, use its visible
   control to leave it and verify a retained conversation state. Build the
   complete image prompt from the user's request and explicitly supplied
   constraints, including the edit instruction when a reference image is
   attached. Type it with the Shared turn rules and verify the complete value.
6. Immediately before submission, take a snapshot and confirm that the image
   mode remains visible, every expected attachment chip remains visible, and
   no unexpected attachment is present. Submit once through the visible send
   control. A new visible user turn and a stable conversation-specific
   `https://gemini.google.com/app/<id>` URL are required submission evidence.
   If either is uncertain, create no task record and apply the recovery
   contract as `unverified` while preserving the best available URL.
7. After submission evidence is visible, create or update
   `.scratch/gemini-web/tasks/<task-slug>/state.md` with task type `image`,
   the complete original request, canonical URL, timestamps, status
   `submitted`, latest visible evidence, empty artifact paths, next step, and
   confirmed failure count. Update the same record during every later
   observation. Use `running` with the visible phase and wait reason while
   Gemini is generating.
8. Wait for final image evidence. Accept only a page-provided completed image
   control or equivalent final media surface whose image can be opened or
   downloaded. Do not accept a prompt preview, template, thumbnail
   placeholder, loading surface, alt text alone, or ordinary text response.
   Keep the task `running` until that evidence is visible and stable.
9. Use the page's visible image download or save control to write the result
   under `gemini-output/<slug>/`, creating only that task directory when
   needed. If the browser cannot transfer the download to the workspace, or
   the download control fails, preserve the original conversation URL, leave
   the tab open, record the visible evidence, and mark the task `unverified`.
   Never report a guessed, preview, or remote-only path as a completed file.
10. Validate the downloaded artifact before reporting success. Require that
    the path is inside the task's `gemini-output/<slug>/` directory, resolves
    to a regular file, exists, has a size greater than zero, has an image MIME
    type detected from its contents, and has an extension matching that type.
    Accept common matching pairs such as PNG with `image/png`, JPEG or JPG
    with `image/jpeg`, GIF with `image/gif`, WebP with `image/webp`, and AVIF
    with `image/avif`. A filename extension alone is not type evidence.
11. Only after the final media surface, local file validation, stable URL, and
    state update all succeed, set the task to `completed` and return the
    verified absolute path and canonical conversation URL. If download or
    validation fails, set `unverified` unless Gemini also visibly reports a
    failure with no artifact. Return the URL, task record path, latest evidence,
    and an explicit incomplete result. Do not claim image success.
12. If the task is resumed, read the named state record first, open only its
    canonical URL in a fresh owned builtin-browser tab, and verify the visible
    image task before acting. Observe the existing task and continue download
    or validation. Never submit the original image request again. Apply the
    existing quota, user-handoff, uncertain-state, and confirmed no-submission
    retry rules.

## Video generation

Use this workflow when the request explicitly asks Gemini or Veo to generate
a video. Generic video requests without an explicit Gemini request remain on
the existing Kettu video route. Use one retained Gemini conversation and the
shared long-task record so the original task URL remains available for
recovery.

Before entering the video-generation mode for a new run, complete Heavy-run
confirmation.

1. Confirm that the request is video generation and identify any explicitly
   supplied reference images. Take a fresh `browser_snapshot` and open the
   visible Gemini video-generation entry. This may be labeled `Create video`,
   `Veo`, or exposed as a video option in Gemini's media creation interface.
   Take another snapshot and require a persistent visible video-generation
   selection or equivalent page state. An image-generation selection, ordinary
   chat composer, text-only response, or preview card does not confirm video
   mode. If the video entry or selection cannot be confirmed, report
   `unverified`, preserve the tab, and do not submit.
2. For each local reference image, apply the Local file attachment workflow.
   Before upload, report its resolved absolute path, file name, and purpose.
   Require a visible attachment chip or equivalent dedicated attachment region
   naming every expected image. The cross-host upload handoff and unavailable
   upload result are not confirmation. If upload is cross-host, use
   `browser_ask_user` with step `other`, then take a fresh snapshot and
   continue only after the expected attachment is visibly named. Missing,
   rejected, unexpected, or ambiguous attachment state returns `needs_user` or
   `unverified`, leaves the page open, and sends no video request.
3. Confirm that Temporary Chat is not active. If it is active, use its visible
   control to leave it and verify a retained conversation. Build the complete
   video prompt from the user's request and supplied constraints. Type it with
   the Shared turn rules and verify the complete value.
4. Immediately before submission, take a snapshot and confirm that video
   generation remains visibly selected, every expected reference attachment
   remains visible, and no unexpected attachment is present. Submit once
   through the visible send control. Require a new visible user turn and a
   stable conversation-specific `https://gemini.google.com/app/<id>` URL as
   submission evidence. If submission or conversation identity is uncertain,
   preserve the best available URL, report `unverified`, and do not submit
   again.
5. After submission evidence is visible, create or update
   `.scratch/gemini-web/tasks/<task-slug>/state.md` with task type `video`, the
   complete original request, canonical URL, timestamps, status `submitted`,
   latest visible evidence, empty artifact paths, next step, and confirmed
   failure count. Update the same record during every observation. Use
   `running` with the visible generation phase and wait reason while the video
   is pending. If Gemini visibly reports quota or capacity limits, record
   `quota_limited`, preserve the same URL and next step, and stop submitting.
6. Wait for stable final video evidence, such as a completed video surface
   with a working open or download control. Text that describes a video, a
   prompt preview, thumbnail, loading placeholder, or image alone is not a
   completed video. Keep the task `running` until final video evidence is
   visible and stable. If the page shows only text or preview, preserve the
   conversation URL, record the observation, and report the media as
   incomplete.
7. Use the page's visible video download or save control to write the result
   under `gemini-output/<slug>/`, creating only that task directory when
   needed. If the browser cannot transfer the download to the workspace or the
   control fails, preserve the original URL, leave the tab open, record the
   evidence, and mark the task `unverified`. Never report a guessed, preview,
   or remote-only path as a completed file.
8. Validate the downloaded artifact before reporting success. Require that the
   resolved regular file is inside the task's `gemini-output/<slug>/`
   directory, exists, has a size greater than zero, has a video MIME type
   detected from its contents, and has an extension matching that type. Accept
   common matching video types such as MP4 (`video/mp4`), WebM (`video/webm`),
   and QuickTime (`video/quicktime`). An extension alone is not type evidence.
9. Only after final video evidence, local file validation, a stable URL, and a
   successful state update, set the task to `completed` and return the
   verified absolute path and canonical conversation URL. If download or
   validation fails, set `unverified` unless Gemini visibly confirms a failure
   with no artifact. Return the URL, task record path, latest evidence, and an
   explicit incomplete result. Do not claim video success.
10. To resume, read the identified task record first, open only its canonical
    URL in a fresh owned builtin-browser tab, and verify the visible video task
    before acting. Continue observing, downloading, or validating the existing
    result without submitting the original request again. Apply the shared
    quota, user-handoff, uncertain-state, and confirmed no-submission retry
    rules.

## Music generation

Use this workflow only when the user explicitly requests music generation with
Gemini. Generic music requests remain on the existing Kettu route. Keep one
retained Gemini conversation for the task so its status and original URL remain
available for recovery.

Before entering the music-generation mode for a new run, complete Heavy-run
confirmation.

1. Confirm that the request is music generation. Take a fresh
   `browser_snapshot`, open Gemini's visible music-generation entry, then take
   another snapshot. Require a persistent visible music-generation mode label,
   heading, or equivalent page state before entering or submitting the request.
   A normal chat composer, prose response, or playback preview does not confirm
   the generation mode. If the entry or mode cannot be confirmed, preserve the
   page and report `unverified` without submitting.
2. Inspect the current music-generation page for its actual controls and
   choices. Use only visible options and exact visible values. When the user
   specifies duration, vocals, genre, or another setting, select and verify it
   only if the page exposes that setting and value. If a requested choice is
   unavailable or ambiguous, report the complete relevant visible choices and
   stop before submission. Do not invent controls or silently substitute an
   option. Leave unspecified options at the page's current defaults.
3. Confirm that Temporary Chat is not active. If it is, leave it using the
   visible control and verify retained conversation state. Build the complete
   music request from the user's instructions and confirmed visible choices.
   Immediately before submission, take a snapshot and verify the music mode
   and selected options remain visible. Submit once. A new visible user turn
   and stable conversation-specific `https://gemini.google.com/app/<id>` URL
   are required submission evidence. If either is uncertain, preserve the best
   available URL and apply the recovery contract as `unverified` without
   submitting again.
4. After visible submission, create or update
   `.scratch/gemini-web/tasks/<task-slug>/state.md` with task type `music`, the
   complete original request, canonical URL, timestamps, status `submitted`,
   latest visible evidence, empty artifact paths, next step, and confirmed
   failure count. Persist every later observation to the same record. Report
   `running` with the visible phase and wait reason while generation proceeds.
   Follow the long-task quota, handoff, recovery, and confirmed no-submission
   retry rules. Never duplicate a request whose submission state is uncertain.
5. Extract result evidence from the visible generation result, keeping prose,
   playback controls or previews, and final downloadable audio distinct. Text
   that describes a song is prose. A playback preview demonstrates playback
   only. Accept an audio artifact only when Gemini visibly presents a completed
   audio result and a page-provided control that can download or save that
   result. Keep the task `running` until the final audio evidence is stable.
6. Use the visible download or save control for the final audio result and save
   it under `gemini-output/<slug>/`, creating only that task directory when
   needed. If the control fails or the browser cannot transfer the download to
   the workspace, retain the original conversation URL and open page, record
   the evidence, set the task to `unverified`, and report the audio as
   incomplete. Never report a remote-only or guessed local path as an artifact.
7. Validate every downloaded audio artifact before reporting success. Require
   that its resolved path is inside the task's `gemini-output/<slug>/`
   directory, is an existing regular file, has non-zero size, and has an audio
   type detected from its contents that matches its filename extension. Accept
   a type only when the detected MIME type and extension agree, such as
   `audio/mpeg` with `.mp3`, `audio/wav` or `audio/x-wav` with `.wav`,
   `audio/ogg` with `.ogg` or `.oga`, `audio/flac` with `.flac`,
   `audio/aac` with `.aac`, `audio/mp4` with `.m4a`, or `audio/webm` with
   `.webm`. An extension alone is not type evidence. If detection is missing,
   ambiguous, non-audio, or mismatched, do not report success.
8. Only after stable final-audio evidence, successful local validation, a stable
   canonical conversation URL, and a successful state update set the task to
   `completed`. Return the verified absolute artifact path, task record path,
   and original conversation URL. On download or validation failure, keep the
   task incomplete as `unverified` unless visible evidence supports another
   status, and return the URL, task record path, latest evidence, and explicit
   incomplete status. Never treat prose or a playback-only preview as a saved
   audio artifact.
9. On resume, read the named task record first, open only its canonical URL in
   a fresh owned builtin-browser tab, and verify the visible music task before
   acting. Observe that same task and continue download or validation. Never
   submit the original request again.

