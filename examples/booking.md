# What happens when you click Book twice?

You book a meeting room. The connection drops just as the server saves the booking. You try again and see “This room is already booked.” By whom? It might be you.

This fictional example shows how to design and check one behavior. The outcomes below are expectations established before coding.

## Decide what a retry means

> **User** · Use `rat-design` to design room bookings. If the reply gets lost, a retry should leave me with one booking.
>
> **Agent** · Rejecting the retry leaves you unsure whether you got the room. I recommend returning the original ID and saying it was a replay. Does that fit?
>
> **User** · Yes. Treat a new attempt for the same room and time as a separate request.
>
> **Agent** · What if the same request key comes back with a different room? Returning the original ID could suggest the second room is booked. I recommend a key reuse error.
>
> **User** · Yes. Apply that to changed times too. Keep the original intact.

The client assigns a fresh key to each new attempt and reuses it for retries. The booking service owns the decision.

- Look up a successful request by user and key first. Matching room, start, and end means replay. A difference in any field means key reuse error.
- For a new request, reject overlaps in the same room. Intervals include the start and exclude the end. Adjacent bookings are valid.
- Commit the booking and its key together. Protect both rules under concurrent requests. Return the ID and whether the booking was created or replayed.

The first task covers creation and retries of successful requests. Edits, cancellations, and replay of failed responses can wait.

## Give one reviewer the rules and raw inputs

Start with empty rooms A and B. Mia sends `k1` for room A from 10:00 to 11:00. Lose the reply immediately after commit, restart the service, and retry the same request. All times are on the same day in one time zone.

Give a fresh reviewer the rules, this sequence, and only the input columns below. Ask for outcomes and the rules behind them before revealing the answers.

> **Reviewer** · The retry overlaps Mia's own booking. The successful key takes priority, so she gets the original ID back. Without a durable link between the key and the booking, a restart could turn a success into a conflict.

Expect one stored booking, R1, and a replay of R1 after restart.

## Reveal the answers and challenge coverage

**Reset each row to the same saved R1, with B empty.** A creation adds exactly one distinct booking with the requested details. Replays and errors leave all stored state unchanged. Check both the response and durable state through a fresh connection.

| User and key | Room | Time | Expected response |
| --- | --- | --- | --- |
| Mia · k1 | A | 10:00–11:00 | Replayed R1 |
| Mia · k1 | B | 10:00–11:00 | Key reuse error |
| Mia · k1 | A | 10:30–11:00 | Key reuse error |
| Mia · k1 | A | 10:00–11:30 | Key reuse error |
| Mia · k2 | A | 10:00–11:00 | Time conflict |
| Mia · k2 | B | 10:00–11:00 | Created |
| Sam · k1 | B | 10:00–11:00 | Created |
| Mia · k2 | A | 09:00–10:00 | Created |
| Mia · k2 | A | 09:00–12:00 | Time conflict |
| Mia · k2 | A | 09:30–10:30 | Time conflict |
| Mia · k2 | A | 10:30–11:30 | Time conflict |
| Mia · k2 | A | 11:00–12:00 | Created |

Why reset? If the 09:00 booking persists, a broken check that looks only at the new start time could reject 09:30 for overlapping that earlier booking. The wrong rule would appear to work.

The 09:00–12:00 request contains all of R1. Checking only whether either new endpoint falls inside R1 would miss the overlap.

> **Reviewer** · A service could pass every row and still let two simultaneous requests take the last slot. Losing a reply after commit also tells us nothing about an interruption during the write.

Start each case with both rooms empty. Use 10:00–11:00 in room A unless specified otherwise.

| Event | Allowed outcome |
| --- | --- |
| Two simultaneous identical requests | One creation and one replay with the same ID. One booking stored. |
| Two simultaneous requests from different users with fresh keys | One creation and one conflict. Either user can win. One booking stored. |
| Mia sends simultaneous requests for rooms A and B with the same key k1 | One creation and one key reuse error. Either room can win. Only the winning booking is stored. |
| Interrupt the write before commit, then restart | Neither booking nor key is visible. Retrying creates exactly one booking. |

The user and key must identify one booking across rooms. Separate room locks alone can let both requests claim the same key.

The design and cases are ready for implementation. The agent stops here.

## Draft the next issue

> **User** · Use `rat-implement` to draft the creation and retry issue.

The agent checks the current agreement and open work. It returns the following draft without publishing it.

### Create and retry bookings safely

A lost reply can make a successful booking look like a conflict. Use the rules from [Decide what a retry means](#decide-what-a-retry-means). Leave edits, cancellation and replay of failures for later.

> Look up a successful request by user and key first. Matching room, start, and end means replay. A difference in any field means key reuse error.

After restart, retry Mia's saved request. Expect R1 and one row. Change the room only and expect a key reuse error with R1 intact.

> For a new request, reject overlaps in the same room. Intervals include the start and exclude the end. Adjacent bookings are valid.

With R1 at 10:00–11:00, a fresh key for 09:00–12:00 conflicts. A fresh key for 11:00–12:00 succeeds. Reset between cases.

> Commit the booking and its key together. Protect both rules under concurrent requests. Return the ID and whether the booking was created or replayed.

Run the [race and interruption cases](#reveal-the-answers-and-challenge-coverage) through the public interface. Check the response and durable state independently. Interrupted before commit, neither key nor booking survives.

## Check behavior and structure on the final change

> **User** · Use `rat-implement` for creation and retries. Run the cases against our database.

Send requests through the public interface. For races, use separate connections and capture evidence that operations overlapped. For recovery, inspect saved state before retrying. Record the original ID then. Looking up a booking by the ID returned on retry could hide a replay of the wrong booking.

Show that the check detects a real error. If overlap is checked first, the retry should fail with a conflict. Capture that failure and the passing replay on the fixed code. If there is no prior failure to reuse, try the fault in a disposable copy.

After local checks, `rat-implement` invokes `rat-review`. A fresh reviewer derives responsibilities from the agreement, then traces the change and callers. Even a passing suite can hide a structural flaw.

> **Reviewer** · The booking service decides whether it created or replayed a booking. The formatter queries request history again to make the same decision for the message.

Confirm the lookup has no other purpose. Pass the service's outcome to the formatter and remove its access to storage. That boundary prevents a second lookup. Keep the test's independent read of saved bookings.

Recheck the ID and message on creation and replay. Have the reviewer trace the changed service and formatter boundary. Report the actual evidence, including any timing or recovery case the environment could not exercise.
