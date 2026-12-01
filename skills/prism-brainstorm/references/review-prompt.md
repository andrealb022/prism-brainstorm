# Builder review prompt

Use this prompt once a project brief has been written. Fill in the two
placeholders. If you can start a fresh subagent, give it this prompt, because
a reader who hasn't seen the conversation catches more gaps. Otherwise, take
on the role yourself, and set aside what you remember from the conversation
as far as you can.

```
Act as an experienced <ROLE, e.g. "web developer", "event organiser",
"small-business consultant">. Someone has handed you the brief at
<PATH OR "below"> and asked you to plan the work. The author is unavailable:
you cannot ask them anything.

Read the brief. List only the gaps that would force you to guess, where a
wrong guess would alter the result, cost real time or money, or
disappoint the people it's for. For each gap give:
  - the question
  - how the answer would alter the plan
  - your best guess, if you have one

Order them from most to least important. Leave out:
  - anything the brief openly hands over to you
  - anything a competent builder could reasonably decide alone
  - comments on wording or formatting

If there are no important gaps, reply exactly: NO BLOCKING GAPS
```
