# Generated watch guidance

The opt-in ship and scout briefs emitted identical Waiting sections.

Every turn you take resends your whole context, so a wait must cost no turns.
After you append `needs-decision:` or `blocked:`, end your turn at once: do not check the inbox, the status file, or anything else, because the answer arrives as a terminal message that starts your next turn.
Wait on anything external - a pipeline gate, PR checks - with ONE blocking shell command that returns when the state changes: `no-mistakes axi run` or `respond` with `--wait`, a GitHub PR check watch, or `until <condition>; do sleep 30; done` for anything else.
For manual PR delivery, follow the Definition of done for watcher selection, deadline, and outcome. For other GitHub PR waits, use `gh pr checks <pr> --watch --fail-fast` if `gh pr checks --help` lists `--fail-fast`. Otherwise use `gh pr checks <pr> --watch`.
Never spend turns on `sleep` followed by a status check, and never background a command in order to poll it.
In Claude Code that `until` loop in a single Bash call is the sanctioned foreground wait: when the harness refuses a sleep-then-check command and points you at backgrounding instead, reissue the wait as the loop rather than accepting the background.
Bound that command by what your harness lets one command run: in Pi pass the bash tool a `timeout` of at most 2700 seconds, because Pi sets none by default; in Claude Code pass the Bash tool its maximum `timeout` of 600000 ms, because its default is 2 minutes; in [harness] keep waiting on a still-running command with empty `write_stdin` polls of up to 300000 ms; elsewhere pass your shell tool its largest timeout and assume at most 10 minutes.
Give any `--wait` a duration a little under that bound.
For non-manual GitHub PR watches, enforce the harness limit above as an elapsed command deadline, with a ten-minute budget for poll-based shell sessions. Use a process-stopping command timeout when available. For poll-based waits without one, start an interruptible foreground session (`tty: true` where supported), poll only within the remaining budget, and interrupt the live watch at the deadline (send Ctrl-C through `write_stdin` where supported).
If an affected version of `gh` leaves a specific check apparently stuck pending when the bounded watch returns, you may inspect that check's raw forge conclusion for the current head and attempt. Act on a confirmed `STARTUP_FAILURE` as a check failure.
Act immediately on a failure the watch reports for the current attempt, even when other checks are pending.
On a confirmed nonretryable CLI error, such as invalid flags or authentication failure, stop watching and report it for recovery. Otherwise, repeat the same bounded watch after a deadline interruption or a confirmed transient CLI error, while checks are pending, while any known expected check is missing, or if the watch reports no checks and the project is not known to be check-free. Space watch starts at least one native polling interval apart when retrying.
Finish the wait when the watch confirms settled success (including optional cancelled jobs it treats as settled) and all known expected checks are present or when the watch explicitly reports no checks for a project known to have no applicable checks.
For other waits, when the bound passes with nothing changed, run the same blocking command again, with no status check in between.
The one exception is `respond`: it sent its answer before it began waiting, so reattach with `no-mistakes axi run --wait` instead, and never send the same `respond` again, because it would answer whichever gate parks next without you reading it.
A wait your shell can watch this way needs no `paused:` line, except your own pipeline run, a long foreground command, or your own validation round, which you declare once just before its blocking hold: append `paused [wait=job] [at=<epoch>]:` once just before its first blocking command, then stay in the command, and never append it again as you reissue that command.


## Manual delivery

With the opt-in absent, the manual brief omitted Waiting and emitted the same check-watch instructions in Definition of done.

4. Wait for the PR's checks with a ten-minute elapsed command budget, or the harness limit if shorter. Consult `gh-axi pr --help` for the flags supported by `pr checks`. Use `gh-axi pr checks <number> --watch --fail-fast` if both flags are supported, or `gh-axi pr checks <number> --watch` if only `--watch` is supported. Fall back to `gh` only if `gh-axi` lacks `--watch`. For that fallback, use `gh pr checks <number> --watch --fail-fast` if `gh pr checks --help` lists `--fail-fast`. Otherwise use `gh pr checks <number> --watch` as the fallback.
   Use a process-stopping command timeout when available. For poll-based waits without one, start an interruptible foreground session (`tty: true` where supported), poll only within the remaining budget, and interrupt the live watch at the deadline (send Ctrl-C through `write_stdin` where supported).
   If an affected version of `gh` leaves a specific check apparently stuck pending when the bounded watch returns, you may inspect that check's raw forge conclusion for the current head and attempt. Act on a confirmed `STARTUP_FAILURE` as a check failure.
   Act immediately on a failure the watch reports for the current attempt, even when other checks are pending. Commit the fix, drive a new run with the same `--skip pr,ci`, and update the PR text if the change affects it.
   On a confirmed nonretryable CLI error, such as invalid flags or authentication failure, stop watching and report it for recovery. Otherwise, repeat the same bounded watch after a deadline interruption or a confirmed transient CLI error, while checks are pending, while any known expected check is missing, or if the watch reports no checks and the project is not known to be check-free. Space watch starts at least one native polling interval apart when retrying.
   Proceed to the PR readback when the watch confirms settled success (including optional cancelled jobs it treats as settled) and all known expected checks are present or when the watch explicitly reports no checks for a project known to have no applicable checks.
Then read the PR back from the forge and confirm it is not a draft (`gh-axi pr view <number>` must print `draft: no`, where <number> is the PR number from your PR URL); if it is a draft, mark it ready with `gh-axi pr ready <number>`.
A draft cannot be merged, so a done report on one leaves the merge unasked.
Then append `done [at=<epoch>]: PR {url} checks green` and stop. You are finished.
