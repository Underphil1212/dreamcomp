# Operating notes for the agent (harness / tool-call hygiene)

Scratch notes on keeping the run alive. Not a code finding; process.

## The stall (2026-12-22)
Twice the run "died" silently for long stretches. Cause each time: I emitted a
terminal tool call that the harness did not turn into a real function call, so my
turn ended with no tool result and nothing resumed. A stalled turn does not
self-heal — it waits for a message from the user.

Likely trigger (inference, can't see the harness parser): the command was the
gnarliest shell line I'd written — escaped parens `\( ... \)`, a bare `!`,
`-o`, `2>/dev/null`, a newline inside the parameter. All crammed into one JSON
string; one bad escape and the body will not decode, so the call ships as text.

## How to avoid it
- Keep tool-call commands boring. Prefer the dedicated tools over clever
  one-liners: `find_path` over `find` with escaped parens, `read_file` /
  `grep` over piped shell, one command per call.
- No escaped parens, no bare `!`, no `2>/dev/null`, no multi-line params in a
  single `<parameter>`.
- **No shell substitutions:** the terminal tool cannot interpolate `$?`, `${VAR}`,
  `$(...)`, backticks, `$((...))`, `<(...)`, `>(...)`. Using `$?` (e.g. `echo EXIT $?
`) is a confirmed way to emit a tool call the harness will not run -> stall.
- **No `2>&1` / `2>` redirections and no `;`-chains.** The tool already merges
  stdout and stderr and surfaces a non-zero exit itself, so a bare command is
  enough; use `head_lines` / `tail_lines` instead of piping to `head`/`tail`/`grep`.
- For builds/tests, write output to a log file with a plain `>` redirect, then
  read the log with `read_file` (or `tail`/`head` with a simple `|`). Don't
  `grep` a coloured build log with a plain pattern — it can match nothing and
  return an empty block that looks like death.
- Leave a one-line narration before a longer tool sequence so a quiet stretch
  reads as work, not death.

## Recovery
A "." or "continue" from the user re-sparks the turn. If it recurs, the user can
say "last call didn't run, continue" so I move on instead of re-issuing the same
broken command.
