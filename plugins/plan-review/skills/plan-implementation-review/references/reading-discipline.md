# Reading discipline + completion marker (embeddable, every prompt)

The skill embeds the two blocks below in **every** generated prompt, whatever the mode. Block A goes right after the Onboarding section and Block B goes at the very end of the Output format. Copy both verbatim.

**Why they exist:** Codex caps what one shell command can return to the model (`tool_output_token_limit` in its config). It keeps the head and the tail and drops the middle. A reviewer that runs `cat PHASE-0*.md`, or reads one long phase file in a single call, loses whole sections without noticing and goes on to review a plan it never fully saw. The same happens to a large `git diff` printed in one call: the hunks in the middle of the changeset disappear. Long interface and signature lines make a file much heavier than its line count suggests. Each chunk also stays in the reviewer's context for the rest of the run, so a reviewer that reads too much at once can fill its context before it writes the report, and the run ends without a verdict. Block A stops the silent loss. Block B makes a review that was cut off easy to spot.

---

## Block A — Reading discipline

```
# How to read (mandatory — your tools truncate large outputs)

Every command you run returns only a capped amount of output; past the cap the
middle is silently dropped. A review built on a truncated read is wrong in ways
you cannot see. So:

- ONE file per command. Never `cat`, `head` or `sed` several files at once, and
  never use a glob (`PHASE-*.md`) in a read command.
- Run `wc -l <file>` first. A file of 200 lines or fewer can be read whole; read a
  longer one in consecutive ranges of at most 200 lines
  (`sed -n '1,200p' <file>`, then `'201,400p'`, …) until you reach the end.
- If an output shows any truncation marker (e.g. "…truncated…", "tokens omitted"),
  or ends before the range you asked for, re-read the missing range in smaller
  pieces before relying on that file.
- Never print the whole changeset in one call. Run `git diff <base> --stat`
  first, then `git diff <base> -- <one path>` per file. A single file's diff
  that is still too long is read in ranges like any other file
  (`git diff <base> -- <path> | sed -n '1,200p'`).
- To find something, search first (`grep -n` or the Tooling block) and then read
  only the range around the hit. Do not dump whole files to search them.
- Read only what the review needs: the plan files and every changed file in
  full, the rest of the reading list as far as checking the change requires.
- Keep your final report self-contained and concise. Long quotations of the
  plan or the code waste the output budget the verdict needs.
```

## Block B — Reading log and completion marker (last item of the Output format)

```
N. **Reading log** — every file from the onboarding list, marked `full`,
   `partial (lines read)` or `not read`, with the reason for anything not read
   in full. Any finding that depends on a file you did not read in full must
   say so.

End the report with this exact line, and only once everything above is
written:

REVIEW COMPLETE
```

Replace `N` with the next number in the output format being assembled. The marker line is what the run step checks: a report without it was cut off, whatever it contains.
