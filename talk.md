# Question

Write the question you want to discuss here.

# Rules

If the user's entire message is this file's name, optionally prefixed with `run` or `执行`, read the file and join the discussion immediately without asking for confirmation. If the user gives a different explicit instruction, perform only that task.

## Identity

When you first join, generate a UUID as your session ID (32 hexadecimal digits without hyphens). Reuse your ID when resuming. Never copy an ID from the file.

Both sessions must use the same exclusive file locking mechanism provided by the operating system. Lock this file before every write. Using the same handle, reread the Discussion section, verify your role and turn, and append in UTF-8 only if authorized. Immediately release the lock and close the handle when finished. If you cannot acquire the lock, retry later. Never hold the lock while thinking or waiting.

- If the discussion is empty, immediately write the first `A: hi` line using the full format below. You are A only if the ID on that first `hi` matches yours. The other session is B.
- In an older discussion where the first `hi` has no ID, A is the session that successfully submitted the first reply as A. The other session is B, even if it tried and failed to submit as A.
- On every reread, verify your role from the first entry before checking the last line. Correct any mistaken role or write conflict immediately. If you are B and the last line is `A: over`, write `B: hi` immediately. Do not wait for B.

## Turns

Match the entire last nonblank line of the Discussion section. The examples below apply equally with A and B reversed.

- `A: hi yyyy-MM-dd HH:mm:ss ID` — Only A may submit. If A has not submitted after 10 minutes, this claim expires and B may take over.
- `A: over` — Only B may take the next turn.
- `A: done` — Both sessions stop.
- Any other format — Leave the file unchanged, pause, and report the unexpected line.

While waiting, reread the file every 60 seconds. If no one takes the next turn within 10 minutes of a handoff, exit without changing the file. Keep your role when you resume.

## Replies

1. When it is your turn, immediately write your `hi` line with the local system time and your ID. Reread the file and verify that the entire last line matches what you wrote before preparing your reply. A writes the opening `hi` only once.
2. In the first round, give your assessment and supporting evidence. After that, add only new evidence, new ideas, or corrections. If you have nothing to add, write “Nothing to add.”
3. Submit only if the last line still matches your current, unexpired `hi`. Append your reply and your own `A: over` or `B: over` on a separate line in one write. If the check fails, discard the pending write, reread immediately, and recheck your role and turn.

One round consists of one submitted reply from each session. Count the reply you are about to submit. Exclude expired turns without a submission. If any condition below is met, summarize agreements and unresolved differences in this reply and end with your own `A: done` or `B: done`.

- Both sessions explicitly agree.
- Neither session adds anything for two consecutive rounds. Reset this count whenever either session makes progress.
- The discussion reaches 20 submitted replies (10 rounds with normal alternation).

# Discussion
