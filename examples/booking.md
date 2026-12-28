# What happens when you click Book twice?

You book a meeting room. The connection drops just as the server saves the booking. You try again and see “This room is already booked.” By whom? It might be you.

This fictional example follows a feature from the first design question through verification and review. The tables give expected outcomes established before coding.

## 1. What counts as the same request?

> **User** · Use the `rat-design` skill to design meeting room bookings. If the reply never arrives and they try again, they should only have one booking.
>
> **Agent** · Rejecting a second request would prevent a duplicate, but the user would still have no idea whether the first booking succeeded. Should a retry return the original booking ID?
>
> **User** · Yes. Tell them whether we created a booking or found the original. If they start a new booking for the same room and time, treat that as a separate request.

The client generates a request key for each new booking attempt and reuses it for network retries. The server looks up prior successful bookings by user and key. One case is still open.

> **Agent** · Suppose a morning booking succeeded and the client then sends an afternoon time with the same key. Returning the original ID could make it look like the afternoon is booked. Should we report a key reuse error?
>
> **User** · Yes. Keep the original booking intact.

### Record the guarantees

- For a previously successful user and key, return the existing ID if the room, start, and end match. Otherwise report a key reuse error. Each success says whether the booking was created or replayed.
- New bookings include the start time and exclude the end time. Reject overlapping bookings in the same room. A booking can start the moment the previous one ends.
- Save the booking and its request key atomically. The server must recover the original result after a lost reply or restart.
- The first task covers creation and retries of successful requests. Defer edits, cancellations, and replay of failed responses.

Capture these rules and their rationale in the design. Put scope and acceptance criteria in the first task. The concurrency mechanism can depend on the language and database.

### A reviewer reads only the design

> **Reviewer** · A retry overlaps its own successful booking. Which rule takes priority?

The existing agreement settles it. The main agent clarifies the design without reopening the question. Resolve a previously successful user and key first. Apply the overlap rule only to new requests.

## 2. Establish the answers before coding

Run these steps in order. Room A starts empty. All times are on the same day in the same time zone. `R1` and `R2` stand for distinct booking IDs of any format.

| Step | User and key | Request for room A | Expected outcome | Bookings stored |
| --- | --- | --- | --- | ---: |
| 1 | Mia · k1 | 10:00–11:00, reply lost just after commit | Server stores R1. Mia receives no reply. | 1 |
| 2 | Mia · k1 | 10:00–11:00 after restart | Replayed R1 | 1 |
| 3 | Mia · k2 | 10:00–11:00 | Time conflict | 1 |
| 4 | Mia · k1 | 11:00–12:00 | Key reuse error. R1 stays intact. | 1 |
| 5 | Sam · k1 | 11:00–12:00 | Created R2 | 2 |
| 6 | Mia · k3 | 10:30–11:30 | Time conflict. R1 and R2 stay intact. | 2 |

Give a fresh reviewer just the design and inputs. Wait for the reviewer to derive the results independently, then compare them with the table. Reveal the full table and plan. Ask which guarantees could still fail even if every row passes.

> **Reviewer** · These requests arrive one at a time. Two people trying to book an empty room concurrently could both see it as available and both save a booking.

Start each concurrent case with an empty room.

| Two simultaneous requests for the same room and time | Allowed outcome |
| --- | --- |
| Identical user, key, and details | One creation and one replay, both returning the same ID. One booking stored. |
| Different users, each with a fresh key | One success and one time conflict. Either user can win. One booking stored. |

The plan specifies how to send real booking requests and check the stored user, times, and ID through a new connection. These tables are the verification cases. The first skill stops here.

## 3. Check that the tests catch the right failures

> **User** · Use the `rat-implement` skill to build booking creation and retries. Run our cases against the real database and show me the results.

Start with creation and retrieval. Then check lost replies, restart, key conflicts, and time boundaries. For concurrent requests, use separate connections and capture evidence that the operations actually overlapped.

Introduce each fault separately in an isolated working copy.

| Deliberate fault | What the check should catch |
| --- | --- |
| Check for overlaps before looking up the successful request | Step 2 returns a time conflict instead of R1. |
| Match the key alone, ignoring the user | Step 5 rejects Sam's request with a key reuse error because Mia used k1. |
| Treat the end of a booking as occupied | Step 5 rejects the 11:00 booking with a time conflict. |

The last two faults break the same row for different reasons. Inspect the actual response and stored state to distinguish them. Confirm that the correct implementation passes again.

## 4. Find a design flaw even when every check passes

After checking the results, `rat-implement` automatically invokes `rat-review` for the booking change. An independent reviewer first reads only the design and task scope and identifies the necessary state and decisions. The reviewer then reads the change, callers, and tests. A possible finding follows.

> **Reviewer** · The booking handler already decides whether it created or replayed a booking. The response formatter queries the request history again and repeats the decision just to choose a message.

The main agent checks the callers to confirm that the message is the only use of the second lookup. Let the handler return the outcome alongside the booking ID. The formatter can display it directly. Remove the lookup and duplicate decision, then check the ID and message for both creation and replay.

If the formatter no longer has access to storage, the structure already prevents this mistake. A custom lint rule would add little. The test that independently checks saved bookings still needs its own lookup.

## 5. Hand off to the next session

Report the commands run, differences from expected outcomes, evidence of fault detection, changes in ownership after review, and anything left unverified. The next task starts with the design and existing checks. Only new policy questions need discussion.

> **User** · Use the `rat-design` skill to design cancellations.
>
> **Agent** · A delayed retry of the original booking request could arrive after cancellation. Should we return the canceled booking's status or report an expired key? Either way, I recommend that a retry never silently recreate a canceled booking.
