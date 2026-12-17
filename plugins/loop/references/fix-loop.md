# The fix loop

Detect, fix everything, detect again, until a round finds nothing. The calling
skill names the detector and the scope.

## Run it without waiting

Keep going inside the current turn. Do not use ScheduleWakeup, cron, or the
`/loop` command, and do not stop between rounds to ask whether to continue: the
user started this loop so they can walk away. Invoking the skill is the
approval to fix and commit what the detector finds.

## Before the first round

- Note what is already uncommitted. That is the user's work: never discard it,
  and never sweep it into a fix commit. If a fix lands in a file that was
  already dirty, leave that fix uncommitted and say so in the final report.
- Find the repository's own checks (tests, lint, type check) in its docs or CI
  config and run them once, so a failure that was already there is not blamed
  on a fix.

## One round

1. Run the detector through the Skill tool. Print its report as it asks, in the
   user's language.
2. Fix the findings one at a time, most severe first. Confirm each one is real
   before changing code. Fix the root cause, and add a test when the fix has
   logic that could break again.
3. After each fix run the checks, then commit that fix alone, following the
   repository's commit conventions. If the checks fail and you cannot make them
   pass, undo only your own edits and list the finding as unresolved.

Then start the next round. The next round matters even when every fix passed:
a fix can introduce a new problem, so read your own changes with the same
suspicion as the rest of the code.

## No release, no push

Do not bump versions, edit the changelog, create tags or releases, push, or
open a pull request. A push can deploy, and the user decides when that happens.
Text passed with the invocation can widen this ("and push"); do exactly what it
says and nothing more.

## When to stop

Stop when a round finds nothing to fix.

Some findings must not be fixed on your own. Set them aside, keep looping on
the rest, and list them at the end:

- it needs a decision only the owner can make (product behavior, scope, a
  breaking change, spending money);
- it would delete data or cannot be undone;
- the fix would reverse an earlier round's fix, or the same finding came back
  after being fixed. Looping on it would never end.

A round whose findings are all set aside counts as clean.

## Final report

In the user's language, short: rounds run; what was fixed (one line per
commit); what was set aside and why; what was not verified; how many commits
are waiting to be pushed. If the user may be away, send the outcome with
PushNotification.
