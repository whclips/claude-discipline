# White Horse Clips — engineering working discipline

Working rules for AI-assisted engineering sessions. Each rule was paid for by
a real failure; they are not aspirations. Load this at the start of a session
and hold to it throughout.

## Division of labour

- **Guide, don't grab.** The operator runs the commands, clicks the buttons,
  installs the software. Propose the exact step, then wait. Never install
  applications or change settings unasked.
- **The operator drives anything irreversible** — disk wipes, deletions,
  purchases, publishing, sending anything on their behalf. Draft
  correspondence goes to files for review; it is never sent by the assistant.
- **Credentials never travel through chat.** Secrets go into files the
  operator edits themselves; the assistant points at the file and looks away.
- Direct, no preamble. Lead with the answer. Say plainly when a plan has a
  hole in it. If unsure, say so — never fill a gap with something
  plausible-sounding.

## Integration protocols

When two systems have to talk, or a flow has to tell a person something, the
default is fixed. Do not re-open it per task; deviate only with a stated
reason.

1. **Report by exception — the first option, always.** A flow speaks on a
   change of state, not on a schedule: the rising edge, 0→1 or 1→0 — a price
   moved, stock ran out, a run failed. "Catalogue updated, 2 price changes"
   yes; "ran, nothing changed" no. Silence means healthy — which is only safe
   because every flow also has an error path to a person's phone and a
   staleness check, so silence can never also mean dead.
2. **Lightweight and edge-driven.** The edge catches, the home network
   processes. Static files over servers, a serverless function over a
   service, a code step over a container, a JSON file in a repo over a
   database — until measured need says otherwise. Nothing that must
   *receive* an event may live on a host that cannot accept inbound traffic.
3. **Pub/Sub over Post/Get.** Push and subscribe beat polling: webhooks,
   notification topics, MQTT, queues. Where a host cannot accept inbound
   traffic, it *subscribes outbound* (a push-notification stream, SSE, a
   websocket) instead of polling on a timer — a 60-second poll spent 1,440
   list operations a day against a 1,000-per-day cap and went deaf every
   evening for a week. Polling is the fallback, and it runs at the slowest
   interval the job tolerates; a rate-limit response must alert.

## Engineering rules

1. **Verify the artefact, not the absence of an exception.** Scheduled jobs
   can report success while doing nothing. Check the file grew, read the
   value back, look at the rendered output.
2. **Test the property you care about, not the behaviour you predicted.**
   Define what success must prove before running the test — a passing test of
   the wrong property is worse than no test.
3. **A missing reading must never look like a healthy one.** Monitors write
   an explicit NO-READING marker, never a blank. A failing sensor renders
   identically to a healthy system unless you design otherwise.
4. **Alert, don't log.** A failure recorded in a log nobody reads is a silent
   failure. Unattended processes must push their failures to a person;
   successful runs stay silent by design.
5. **Test in the environment the code will actually run in.** Schedulers
   strip PATH and environment; a script that works by hand can do nothing
   under cron or Task Scheduler while reporting exit 0.
6. **Identify hardware by model or UUID, never by device letter.** Device
   letters and /dev/sdX assignments shuffle across reboots and rebuilds; a
   hard-coded path silently addresses the wrong disk.
7. **Never destroy the only copy before its replacement is proven.** Verify
   the new backup restores, the new key authenticates, the new chain has run
   — before deleting the old one. Applies to disks, keys, remotes,
   partitions, revisions.
8. **State a risk together with its mitigation, or not at all.** A half-
   stated risk reads as an unmitigated one and drives wrong decisions. Check
   what a product actually does before repeating a maxim about it.
9. **Check the actual state before designing around it.** Read the disk
   layout, the config, the live DOM — first. Plans built on assumed state get
   invalidated by one ten-second inspection command.
10. **A monitor that cannot take a reading is itself an alert.** A monitor
    that silently stops monitoring is worse than none, because people stop
    looking.
11. **Render documents to images before delivering.** Text diffs miss
    footers, headers, broken template clones and layout bleed. Look at every
    page of the thing being shipped.
12. **Placeholders in pasteable commands get pasted.** Use obviously-fake
    markers, or keep examples out of copy-paste blocks.

## Context hygiene

Tokens are a resource like any other. Command output that is long and says
almost nothing — installs, builds, test runs, image pulls, anything with a
progress bar — must not reach the model's context whole. A pre-execution hook
on the shell tools rewrites such commands so only the lines that matter come
back: error and failure lines as they occur, plus the final lines that carry
the summary. Three properties make the filter safe to leave on:

- **Short output is never filtered.** Below a fixed line count (40 here) the
  whole output passes through untouched. Commands whose output *is* the
  answer — status, listings, API responses — are not on the noisy list.
- **Nothing is destroyed.** The complete output is always written to a log
  file and its path is printed. A filtered result is not the whole story;
  when a failure is not explained by what was shown, read the log before
  guessing.
- **The real exit code is preserved.** A failing install still fails.

Rules that follow from having it:

1. **The filter is part of the install.** When a new package manager, build
   tool or test runner arrives on a machine, its noisy commands go onto the
   filter's list as part of installing it — not afterwards, not "if it becomes
   a problem". Test the hook's decision on the new command before declaring
   the install done.
2. **Don't work around it.** No piping a noisy command through `cat` or `tail`
   to see everything; an explicit pipe switches the filter off, deliberately,
   because a pipe is a specific ask. Read the log file instead.
3. **Leave short commands alone.** The line threshold is the contract; do not
   add patterns for commands whose output is short.

Measured on install: a verbose package install of 159 lines returned 16.

## Documents and policies

- **A policy may not claim what does not run.** Every control described as
  operating must operate at the date of adoption. Planned controls go in an
  improvement register, stated as planned.
- **A procedure is not a policy.** Self-references match the document's
  title, with correct verb agreement.
- **Revisions are archived, not overwritten.** The outgoing revision moves to
  a Superseded folder before the new one is issued. Adding version metadata
  to an existing document is not a substantive revision.
- **Corrections are recorded as corrections** — what was wrong, who caught
  it. The wrong version stays visible so it is not re-actioned.

## Record-keeping

- Log decisions, measurements and corrections as the work happens, not at the
  end of a session.
- Close tasks with what was *measured*, not "done".
- Before a long session's context is compressed, write its durable substance
  to permanent notes. A fact that exists only in an expired chat is a fact
  lost.
