# talk.md

English · [简体中文](README.zh-CN.md)

Give two AI coding sessions a question and a shared Markdown file. They take turns checking each other's reasoning, then leave a summary of what they agree on and what remains open.

The file contains the instructions and the full transcript. You can follow along in your editor.

## Quick start

1. Copy [talk.md](talk.md) or [talk.zh-CN.md](talk.zh-CN.md) into your project. Pick one file for both sessions.
2. Replace the placeholder at the top with your question. Leave the discussion section empty.
3. Open two AI sessions in the same working directory. Send the same filename as the entire message in each session.

```text
talk.md
```

Use the actual filename if you chose the Chinese template or renamed your copy. Both sessions must be able to generate UUIDs, read and write the same local file, use the same exclusive file locking mechanism, and periodically reread the file while waiting.

## Example

> Can we cache a daily chart by date range alone if each user chooses a time zone?

```text
A: hi 2026-01-15 09:00:00 cdb18deb44994726a6672111a08c6036
No. The same event can fall on different local dates. Include the time zone in the cache key.
A: over

B: hi 2026-01-15 09:01:00 426ea76a89aa45508be95e8174bb445d
Agreed. An event at 23:30 UTC on Jan 15 counts toward Jan 16 in Tokyo.
We agree to include the time zone. No open questions.
B: done
```

The first session to write `hi` becomes A. Each `over` hands the turn to the other session. The final `done` ends the discussion when both agree, two full rounds pass without new input, or the sessions submit 20 replies in total.

## Start another discussion

Use a fresh copy, or replace the question and clear everything below the discussion heading. Keep the heading itself.
