# Story: book a meeting room

## Goal

An employee can book a free meeting room for a time slot, so that two teams never get the same room at the same time.

## Business rules

1. A booking has a room, a person, a start time and an end time.
2. The end time must be after the start time.
3. A booking cannot start in the past.
4. A booking can last at most 4 hours.
5. Two bookings for the same room cannot overlap.
6. A booking may start exactly when another one ends.
7. Only the person who made a booking can cancel it.

## Not included

- Login (the API takes a user ID in a header)
- Recurring bookings
- Email or calendar invites
- A user interface

## Rules for the AI

- Use TypeScript in strict mode, Node.js and Express. Use Jest for tests.
- Keep three layers: routes, service, repository.
- Business rules live only in the service. Routes only read the request and send the response.
- The service must not know how data is stored. Start with an in-memory repository.
- Pass the current time in, so that tests do not depend on the real clock.
- Store and compare all times in UTC.
- Do not add a library without asking me first.
- Do not start the next phase until I say so.
- Read `decision-log.md` before changing any code.

## Phases

### Phase 1: booking rules

Build the service and the in-memory repository. No API yet.

Done when every business rule for creating a booking has a passing test.

### Phase 2: API

| Request | Success | Errors |
|---|---|---|
| `POST /bookings` | 201 with the booking | 400 for a broken rule, 409 for an overlap |
| `GET /rooms/:id/bookings?date=YYYY-MM-DD` | 200 with a list | 400 for a bad date |

Done when API tests cover each row.

### Phase 3: cancel

| Request | Success | Errors |
|---|---|---|
| `DELETE /bookings/:id` | 204 | 403 if it is not your booking, 404 if it does not exist |

Done when a cancelled slot can be booked again.

## Test cases that must pass

An existing booking runs from 10:00 to 11:00.

| New booking | Expected |
|---|---|
| 09:00 to 10:00 | Accepted |
| 11:00 to 12:00 | Accepted |
| 10:30 to 11:30 | Rejected: overlap |
| 09:30 to 10:30 | Rejected: overlap |
| 10:15 to 10:45 | Rejected: overlap |
| 09:00 to 12:00 | Rejected: overlap |
| 10:00 to 11:00, different room | Accepted |
| 15:00 to 15:00 | Rejected: end must be after start |
| 13:00 to 17:30 | Rejected: longer than 4 hours |

## Open question

Two people could book the same room at the same moment. How should this be prevented once a real database is used?
