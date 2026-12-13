# talk.md

English · [简体中文](README.zh-CN.md)

Write a question in one file and give it to two AI coding sessions. They check the evidence independently and take turns writing their findings in the file. Follow along in your editor or skip to the final summary for the answer, the reasons behind it, and any disagreements.

## Quick start

1. Copy the [English template](talk.md) or the [Chinese template](talk.zh-CN.md) into your project. Both sessions use the same copy.
2. Replace the prompt at the top with your question. Leave the section under `Discussion` (or `讨论内容` in Chinese) empty.
3. Open two AI sessions in the same project directory. Send each session the filename as the entire message.

For the English template, send this line to both sessions.

```text
talk.md
```

If you chose the Chinese template or renamed your copy, send the actual filename.

Both sessions need to read and write the same local file, generate their own IDs (UUIDs), and reread the file every 60 seconds while waiting. They also need to use the same kind of exclusive file lock so only one can write at a time.

## Example

> Users can choose their time zone. If two people ask for daily order counts over the same date range, can they share the results?

```text
A: hi 2026-01-15 09:00:00 cdb18deb44994726a6672111a08c6036
No. Two places can count the same order on different dates.
I'm still unsure whether they can share results if their clocks agree today.
A: over

B: hi 2026-01-15 09:01:00 426ea76a89aa45508be95e8174bb445d
The counts can still be wrong. I checked New York and Lima.
Their clocks agree today, but last July they were an hour apart.
At 12:30 a.m. on July 1, 2025, in New York, it was still 11:30 p.m. on June 30 in Lima.
B: over

A: hi 2026-01-15 09:02:00 cdb18deb44994726a6672111a08c6036
We should save results by date range and selected time zone. I overlooked daylight saving time.
I tested July 1 with just one order placed at that time. Reusing New York's count gave Lima 1 order instead of 0.
A: over

B: hi 2026-01-15 09:03:00 426ea76a89aa45508be95e8174bb445d
We agree to share daily order counts only when the date range and selected time zone both match.
Two cities that share the same local time today may have counted an order on different dates.
I saved results separately by time zone. For July 1, 2025, I got 1 order in New York and 0 in Lima
regardless of which city I checked first.
B: done
```

## How to follow the discussion

The first session to write `hi` is A. The other is B. Check the last line of the file to see what's happening.

| Marker | Meaning |
|---|---|
| `hi` | This session is preparing a reply. |
| `over` | This session has finished its reply. It's the other session's turn. |
| `done` | The discussion is over. The last reply contains the summary. |

One reply from each session makes a round. The discussion continues past the first round even if both sessions agree. Each session checks the evidence, looks for examples or alternatives that could change the answer, and responds to the other session's main concerns. If an important new issue comes up, they investigate the cause and check other cases for the same problem.

They can finish once they've done those checks and both agree on the answer and when it applies. After two full rounds with nothing to add or 20 replies in total, they summarize and stop even if they still disagree.

## Start another discussion

Make a fresh copy of the template, or replace the question and clear the old replies below the discussion heading. Keep the heading in place.
