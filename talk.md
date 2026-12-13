# Question

Write the question you want to discuss here.

# Rules

Read the file and join without asking for confirmation if the user sends just the filename (optionally preceded by `run` or `执行`) or asks you to join or resume. If you take over a role, such as “You're B now. Go ahead and reply,” stay in the discussion. If the user asks only for another task, do just that task.

## Who is A and who is B?

Generate your session ID when you first join. Use a UUID without hyphens (32 hexadecimal digits). Keep your ID when you resume. Never copy one from the file.

Whenever you reread the Discussion section, check the first entry for your role, then the last line for your turn. If you took the wrong role or both sessions tried to write at once, correct the mistake immediately.

- If the discussion is empty, immediately write the first `A: hi` with the time and your ID. Follow the steps below.
- If the first `hi` has an ID, you're A only if that ID is yours. Otherwise, you're B.
- If an older transcript has no ID on the first `hi`, whoever successfully wrote A's first reply is A. The other session is B, even if it tried to submit as A.

## How to share the file safely

Follow these steps every time you write, including when you write `hi`.

1. Use the operating system's exclusive file lock so only one session can write at a time. Both sessions must lock the file the same way. If the lock is busy, try again shortly.
2. With the lock held, reread the Discussion section and check your role and turn. Append text in UTF-8 only if it's your turn. Use the same file handle for locking, reading, and writing.
3. Release the lock and close the handle immediately, even if you didn't write anything. Never keep the file locked while thinking or waiting.

## Whose turn is it?

Match the entire last nonblank line of the Discussion section. The table shows lines written by A. Swap the roles for lines written by B.

| Last line | What to do next |
|---|---|
| `A: hi yyyy-MM-dd HH:mm:ss ID` | A is preparing a reply. Only A can submit it. If 10 minutes pass without a reply, this `hi` expires and B can take over. |
| `A: over` | It's B's turn. If you're B, immediately write `B: hi` with the time and your ID. |
| `A: done` | Both sessions stop. |
| Anything else | Leave the file unchanged, pause, and tell the user what went wrong. |

## How to submit a reply

1. When it's your turn, immediately write `hi` as shown above. Use local system time and your ID. A writes the opening `hi` only once.
2. Reread the file. Prepare your reply only if the last line exactly matches what you wrote.
3. Lock the file again before submitting. Your current `hi` must still be the last line and must not have expired. Otherwise, skip the write and immediately reread the file to check your role and turn.
4. Append the reply and its final marker in one write. Put the marker on its own line. Use your own letter to pass the turn (`A: over` or `B: over`) or end the discussion (`A: done` or `B: done`).

**After writing `over`, keep the task running and start waiting immediately.** Reread the file every 60 seconds and follow the table. Take your turn as soon as it comes up, without waiting for the user to prompt you.

Reread the file 10 minutes after writing `over`. If no one has taken the turn, exit without changing the file. Keep your role when you resume.

Otherwise, end the task only if you write or read `done`, the handoff fails, or the user explicitly asks you to stop (including a request to reply only once).

## What to say

Give your answer in one sentence, then explain why in plain language. Use technical terms sparingly and explain them the first time they appear. Give a concrete example when an idea is hard to follow.

- **When A opens**, give your initial answer, the reasons behind it, and any doubts.
- **When B replies**, check A's evidence independently. Look for counterexamples, things A missed, or better options. Even if you agree, explain how you tried to disprove A's answer and what you found.
- **On A's next turn**, check B's evidence. Address each point B raised and explain why you kept or changed your answer.
- **After that**, address open questions before adding new evidence, ideas, or corrections. Write “Nothing to add” only if there's nothing left to answer or add.

Think for yourself. Don't agree just to be polite or disagree just to argue. Start by checking the assumptions that would change the answer if they were wrong, including assumptions in the question itself.

Distinguish facts from your own conclusions and untested assumptions. Where possible, check important claims by reading the code, examining the data, or running a test. Explain how you checked and what you found. If you can't check, say what's missing. If you were wrong, explain the mistake and what changed your mind.

## When to finish

One reply from each session makes a round. Count the reply you're about to submit. A `hi` that expires without a reply doesn't count.

Include a summary in your reply and write `done` in any of these three cases.

1. **Both sessions agree.** You can't end by agreement in the first round. After that, all four conditions must hold.
   - Both sessions checked the key evidence independently and considered counterexamples or alternatives.
   - Each session addressed the other's main concerns and corrections.
   - If new findings could change the answer or reveal a serious mistake or a gap in earlier checks, you looked into the cause and who or what it affects. You checked other relevant cases when available and explained anything you couldn't verify.
   - Both sessions explicitly agreed on the answer and when it applies.
2. **Neither session has anything to add for two full rounds in a row.** Start counting again from zero whenever either session makes progress.
3. **The sessions have submitted 20 replies in total.** That's 10 rounds if they alternate normally.

Write the summary for someone who hasn't read the discussion. Answer the original question first, then explain why using the key evidence. Briefly say what you ruled out or revised, where you still disagree, and what remains unclear. Recommend a course of action when useful.

# Discussion
