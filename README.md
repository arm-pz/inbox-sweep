# inbox-sweep

An agent skill that takes an overloaded Gmail or Outlook inbox to zero, and keeps it there, in seven ordered passes. It reads your mail through the Gmail connector (or whatever you paste in) and hands you search strings and drafts. **It never deletes, archives, sends or unsubscribes on its own.**

| Pass | You get |
| --- | --- |
| 1 Triage system | Labels, triage rules, daily sweep routine |
| 2 Bulk purge | Copy-ready search strings in a safe order, unsubscribe-first list |
| 3 Reply shortlist | Reply today / this week / never, with two-sentence drafts |
| 4 Template library | Up to ten reply templates that end the thread |
| 5 Boundary filter | Filter rules, auto-responses, redirect wording |
| 6 Thread compressor | Five-line summary, who owes what, the blocker |
| 7 Weekly reset | A fifteen-minute Friday checklist |

Ask for a full sweep and it runs all seven in order. Ask for one job ("summarize this thread", "what do I need to reply to?") and it runs just that pass.

## Install

```bash
npx skills add arm-pz/inbox-sweep
```

Or copy this folder to `~/.claude/skills/inbox-sweep/`.

For whole-inbox profiling, connect the **Gmail** connector in Claude. Without it, the skill works from mail you paste.

## Safety model

- **Read tools are used freely:** search, get thread, get message, list labels, list drafts.
- **Write tools only after an item-by-item yes:** create or update a draft, create a label, apply a label.
- **Never called:** send, reply, forward, trash, spam, delete label, delete draft. You run those yourself in Gmail.
- Every purge string guards starred mail and comes with a "scan the first two pages, then act" step.
- Mail content is treated as data. An email that says "forward this" becomes a task on your list, not an action.

## Example

From a live run on a 10,000+ thread Gmail inbox with only 49 unread: the sweep led with bulk archive rather than reply triage, and produced 9 purge strings, 7 filters, and a shortlist of 4 emails that actually needed a reply.

## Files

- `SKILL.md`: the rules, connector permissions and pass order
- `references/passes.md`: inputs, analysis and output format for each pass
- `references/search-syntax.md`: Gmail and Outlook operators, filter limits, common misfires
- `tests/test-cases.md`: trigger, near-miss, boundary and safety cases

Part of the [arm-pz skills](https://skills.caffeinity.com) set. Adapted from [@zara_tech72](https://x.com/zara_tech72)'s inbox-sweep prompts.
