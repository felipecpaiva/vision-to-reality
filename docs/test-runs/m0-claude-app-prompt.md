# M0: the "Book a call" Claude app

This is the input for the end-to-end test in [../testing.md](../testing.md). Anyone can make the
same app by pasting the prompt below into a new claude.ai chat.

## Before you start

- A paid claude.ai plan, with code execution turned on (Settings > Capabilities).
- The Google Calendar connector turned on in claude.ai (Settings > Connectors).
- Make the app in a new chat. Do not mention Vision to Reality, GitHub or deploying: the point is
  to make the app the way anyone would.

## The prompt

Paste this as one message:

```
Build me a "Book a call" app as an artifact.

Who uses it:
- Visitors who want a 30 minute call with me.
- Me, to handle their requests.

Visitor screen:
- Show my free 30 minute slots for the next 14 days, from my Google Calendar.
  Only weekdays, 9:00 to 17:00 in my time zone. Hide anything that overlaps an event.
- Show only the times. Never show my event names or details.
- The visitor picks a slot and fills in name, email and a short note (max 500 characters).
  Check that the email looks valid.
- Save the request and show a "Request sent" confirmation.

My screen (a separate tab called "Requests"):
- List all requests, newest first, with status: pending, approved or declined.
- Approve: create the event in my Google Calendar at that slot, titled
  "[V2R test] Call with <name>", with the visitor's email as a guest and the note in the
  description. Then mark the request approved.
- Decline: mark it declined. Do not touch my calendar.
- Once a slot is approved, it must no longer show as free on the visitor screen.

Data:
- Keep requests saved so they are still there after I close and reopen the app.

Look:
- Clean and simple, works well on a phone.
```

## Check it works inside Claude

Do these in the artifact itself and note pass or fail:

| # | Check | Pass when |
|---|---|---|
| 1 | Slots | Free slots show, and match your calendar for two days you check |
| 2 | Privacy | No event names appear anywhere on the visitor screen |
| 3 | Request | A request with a `+test` email shows "Request sent" |
| 4 | Saved | Close and reopen the artifact: the request is still in Requests |
| 5 | Approve | The event appears in Google Calendar with the `[V2R test]` title and the guest |
| 6 | Slot gone | That slot no longer shows as free |
| 7 | Decline | A second test request, declined, leaves the calendar unchanged |

If a check fails, ask Claude to fix it in the same chat, then check again. Two or three rounds
is normal. Write down how many rounds it took: it shows how much work went into the app before
it ever reached Vision to Reality.

## What to record

When all 7 checks pass:

1. Publish the artifact and copy its link.
2. Note the date, the number of fix rounds, and anything Claude refused or changed.
3. Delete the `[V2R test]` events from your calendar.

The link is the only thing M2 needs. The skill reads the code from it.
