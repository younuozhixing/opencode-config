# Recent session lessons — December 2026

Distilled 2026-12-22 from recent Claude sessions collected by the UnoAI transcript
learner (company knowledge store) and the code changes those sessions landed.
Suggested checks are validation criteria, not claims that they ran against other
product systems. Earlier knowledge lives in the
[September survey](2026-09-evidence.md).

## D1. A budgeted digest must fill its budget, not stop at the first record that overflows

When a fixed-size digest packs records and stops at the first one that does not fit,
a tiny record ahead of a large one can leave the digest below the consumer's minimum
length. The consumer rejects it, nothing is acknowledged, and the queue head never
advances — the transcript learner ran over a hundred passes with zero progress this
way. Fill the remaining budget with a truncated prefix of the overflowing record
(the same truncation a lone oversized record already receives), count it as packed,
and stop.

Check: pack `[tiny, huge]` under budget B — the digest uses exactly B chars and both
records count as packed; a queue whose head is `[tiny, huge]` acknowledges both rows.

Evidence: `unoai@e71284a3`, `crates/unoai-webd/src/transcriptlearn.rs` (`pack_digest`),
tests `pack_digest_fills_the_budget_when_a_large_row_follows_a_small_one` and
`learn_company_acknowledges_a_small_exchange_followed_by_a_huge_one`.

## D2. Learn newest-first and acknowledge exactly the rows that were packed

Row ids follow insertion order, not event time. Pending work ordered by id is neither
oldest-first nor newest-first; order by timestamp instead so recent work is learned
first. Once the order is not id-ascending, "acknowledge everything with id <= last"
would mark rows that were never packed — acknowledge the packed ids explicitly.

Check: mixed-timestamp pending rows pack newest-first; a batch that fills up marks
only its packed leading ids and leaves older rows pending.

Evidence: `unoai@e71284a3`, `crates/unoai-webd/src/transcriptlearn.rs`
(`pending_rows_recent`, `mark_ids`), tests
`learn_company_learns_the_newest_exchanges_first`,
`learn_company_acknowledges_only_the_rows_it_packed`.

## D3. A utility completion must not leave a session transcript

A worker that shells out to an agent CLI for one-shot completions in `/tmp`
(`claude --bare -p`) writes a session transcript under `~/.claude/projects/-private-tmp/`.
A transcript learner that ingests those projects then reads its own distillation
prompts and replies back as "exchanges" — a self-feeding queue. Pass the CLI's
no-session-persistence option for utility completions and remove the utility
transcripts from the ingest corpus.

Check: run a completion with a fake CLI that echoes its argv — the argv contains
`--no-session-persistence`; a real completion leaves no new transcript file.

Evidence: `unoai@e71284a3`, `crates/unoai-workerd/src/complete.rs`,
test `a_completion_never_persists_a_session_transcript`.

## D4. A pipe-holding descendant is not a completion result

Killing the direct child, or the child exiting, does not close stdout while a
descendant still holds the pipe. `reader.join()` then blocks the handler past its
timeout (a completion handler here waited ~50 minutes during a network stall). Wait
on the reader with a bounded grace after the child exits and return an error if the
pipe has not closed; on timeout, kill and reap without joining the reader.

Check: a fake CLI that backgrounds a sleeper holding stdout returns an error within
the grace instead of a success after the sleeper ends.

Evidence: `unoai@8e3cacca` and `e71284a3`, `crates/unoai-workerd/src/complete.rs`,
test `a_descendant_holding_stdout_does_not_block_the_handler`.

## D5. Consume the upstream gateway's authoritative fields instead of re-deriving them

When a client holds state owned by an upstream gateway, read the gateway's own
response fields — recommendation, resolution target, live availability, protocol
eligibility, channel membership — instead of re-deriving defaults and eligibility
with local heuristics. Roll the new read out additively: try the new endpoint first
and fall back to the old contract on 404/405/501 or a non-catalog 200, and revalidate
warm snapshots against a cheap revision/epoch signal rather than a blind TTL.

Check: the snapshot carries channels, recommendation and resolution; a served id
without a static prefix rides the family of its channel siblings; the gateway's
recommendation is the default and is never collapsed away; an older gateway falls
back to the plain models list; the sync follows the revision stamp.

Evidence: `unoai@34a12a0b`, `crates/unoai-webd/src/catalog.rs`, `docs/unotoken.md`;
`unotoken@e400f9f`, `app/routers/me.py` (`GET /api/me/catalog`),
`tests/account_catalog_contract.py`.

## D6. Verify the live build, not the deploy command's output

A committed fix does not take effect on a remote host until the bundle is rebuilt
and deployed. After a deploy, read the service's version/health endpoint and compare
its reported commit and build hash with what you expected to ship (here:
`/unoai/api/version` → commit, bundle, tools_ok; `/token/api/healthz` → version,
build).

Check: the live version endpoint reports the expected commit hash and build.

Evidence: 2026-12-22 runtime check of `unoai@34a12a0b` at `/unoai/api/version` and
`unotoken@e400f9f` (release 2.64.59) at `/token/api/healthz`.
