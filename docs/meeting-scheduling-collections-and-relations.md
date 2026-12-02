# Collections and Relations — Meeting Scheduling Management System

> **Assignment:** FSD-19 — Meeting Scheduling Management System  
> **User roles:** `ORGANIZER`, `PARTICIPANT`

## 1. Purpose

This document describes the MongoDB collections and their relationships for the Meeting Scheduling Management System.

The system allows organizers to create meetings, assign participants, and view scheduled meetings. Participants can view the meetings to which they are invited.

The most important business rule is that **a participant must not be scheduled for overlapping meetings**. The backend must reject any assignment that creates a time conflict.

## 2. Database overview

The recommended design uses three primary collections:

| Collection | Purpose |
|---|---|
| `users` | Stores organizer and participant accounts |
| `meetings` | Stores meeting details and the organizer who created each meeting |
| `meeting_participants` | Stores participant assignments for meetings |

A separate assignment collection is used instead of storing all participant details directly inside a meeting document. This makes participant assignments easier to query and allows the database to enforce that the same participant is not added twice to the same meeting.

## 3. `users` collection

Stores the accounts of both organizers and participants.

### Fields

| Field | MongoDB type | Required | Description |
|---|---|---:|---|
| `_id` | ObjectId | Yes | Unique user identifier |
| `name` | String | Yes | User's display name |
| `email` | String | Yes | Login email; store normalized lowercase value |
| `passwordHash` | String | Yes | BCrypt password hash; never store a plain-text password |
| `role` | String | Yes | `ORGANIZER` or `PARTICIPANT` |
| `createdAt` | Date | Yes | Account creation timestamp |
| `updatedAt` | Date | No | Last account update timestamp |

### Example document

```json
{
  "_id": "ObjectId(...)",
  "name": "Ananya",
  "email": "ananya@example.com",
  "passwordHash": "$2a$...",
  "role": "PARTICIPANT",
  "createdAt": "2026-12-02T09:00:00Z"
}
```

### Rules

- Email addresses must be unique.
- Normalize email addresses before saving and looking them up.
- Hash passwords using BCrypt.
- Validate the role on the backend. A user must not be able to register themselves as an `ORGANIZER` simply by changing a request field.
- Use the authenticated JWT identity to identify the current user; do not trust a user ID supplied by the browser.

## 4. `meetings` collection

Stores the details of meetings created by organizers.

### Fields

| Field | MongoDB type | Required | Description |
|---|---|---:|---|
| `_id` | ObjectId | Yes | Unique meeting identifier |
| `title` | String | Yes | Meeting title |
| `description` | String | No | Meeting agenda or description |
| `organizerId` | ObjectId | Yes | Reference to `users._id` of the organizer |
| `startTime` | Date | Yes | Meeting start date and time |
| `endTime` | Date | Yes | Meeting end date and time |
| `createdAt` | Date | Yes | Meeting creation timestamp |
| `updatedAt` | Date | No | Last meeting update timestamp |

### Example document

```json
{
  "_id": "ObjectId(...)",
  "title": "Project Review",
  "description": "Review the current project progress",
  "organizerId": "ObjectId(...)",
  "startTime": "2026-12-05T10:00:00Z",
  "endTime": "2026-12-05T11:00:00Z",
  "createdAt": "2026-12-02T09:30:00Z"
}
```

### Rules

- Only an authenticated user with the `ORGANIZER` role can create meetings.
- `startTime` must be earlier than `endTime`.
- Store date-time values as MongoDB BSON `Date` values, not as unvalidated display strings.
- The organizer identity must come from the validated JWT, not from a client-supplied `organizerId`.

## 5. `meeting_participants` collection

Stores the assignment of participants to meetings. Each document represents one participant's assignment to one meeting.

### Fields

| Field | MongoDB type | Required | Description |
|---|---|---:|---|
| `_id` | ObjectId | Yes | Unique assignment identifier |
| `meetingId` | ObjectId | Yes | Reference to `meetings._id` |
| `participantId` | ObjectId | Yes | Reference to `users._id` for the participant |
| `assignedAt` | Date | Yes | Time the participant was assigned |

### Example document

```json
{
  "_id": "ObjectId(...)",
  "meetingId": "ObjectId(...)",
  "participantId": "ObjectId(...)",
  "assignedAt": "2026-12-02T10:00:00Z"
}
```

### Rules

- Only an authenticated `ORGANIZER` can assign participants.
- The selected account must have the `PARTICIPANT` role.
- The referenced meeting and participant must exist.
- A participant must not be assigned to the same meeting more than once.
- Before saving an assignment, the backend must check whether that participant already has another meeting that overlaps the requested meeting's time range.
- Participants can retrieve only meetings assigned to their authenticated account.

## 6. Relationships

The system uses references between collections.

```mermaid
erDiagram
    USERS ||--o{ MEETINGS : organizes
    USERS ||--o{ MEETING_PARTICIPANTS : receives
    MEETINGS ||--o{ MEETING_PARTICIPANTS : has

    USERS {
        ObjectId _id PK
        string name
        string email UK
        string passwordHash
        string role
        date createdAt
    }

    MEETINGS {
        ObjectId _id PK
        string title
        string description
        ObjectId organizerId FK
        date startTime
        date endTime
        date createdAt
    }

    MEETING_PARTICIPANTS {
        ObjectId _id PK
        ObjectId meetingId FK
        ObjectId participantId FK
        date assignedAt
    }
```

### Relationship explanation

1. **User → Meetings (organizer):** One organizer can create many meetings. Each meeting has one organizer.
2. **Meeting → Meeting Participants:** One meeting can have many participant assignment records.
3. **User → Meeting Participants (participant):** One participant can be assigned to many meetings, provided none of those meetings overlap.
4. **Meeting ↔ Participant:** This is a many-to-many relationship implemented through the `meeting_participants` collection.

## 7. Critical business rule — overlapping meeting prevention

A participant must not be scheduled for overlapping meetings.

For a proposed meeting with start time `newStart` and end time `newEnd`, an existing meeting conflicts when:

```text
existingStart < newEnd
AND
existingEnd > newStart
```

The intervals are treated as half-open time ranges: a meeting ending at 11:00 and another starting at 11:00 do not overlap.

### Backend conflict-check flow

1. Receive the meeting ID and participant ID for the assignment.
2. Load the requested meeting and verify that it exists.
3. Verify that the target user exists and has the `PARTICIPANT` role.
4. Find the participant's existing assignment records.
5. Load the corresponding meetings and check the overlap condition.
6. If any overlapping meeting is found, reject the assignment with a clear conflict response.
7. If no conflict exists, create the `meeting_participants` document.

**Important:** Perform this validation in the backend for every assignment request. Frontend checks alone are not sufficient. If simultaneous assignment requests are possible, protect the check-and-create operation against race conditions using an appropriate transaction/locking strategy supported by the chosen MongoDB deployment.

## 8. Indexes and constraints

Recommended indexes:

| Collection | Index | Purpose |
|---|---|---|
| `users` | `{ email: 1 }` — unique | Prevent duplicate accounts |
| `meetings` | `{ organizerId: 1, startTime: 1 }` | Find meetings created by an organizer and sort/filter by start time |
| `meetings` | `{ startTime: 1, endTime: 1 }` | Support meeting time-range queries |
| `meeting_participants` | `{ participantId: 1, meetingId: 1 }` — unique | Prevent duplicate assignment of the same participant to the same meeting |
| `meeting_participants` | `{ meetingId: 1 }` | List participants assigned to a meeting |
| `meeting_participants` | `{ participantId: 1 }` | Find all assignments for a participant |

The unique compound index on `meeting_participants` prevents duplicate assignment records. It does **not** by itself prevent overlapping meetings; the backend conflict check is still required.

## 9. Role-based data access

| Operation | ORGANIZER | PARTICIPANT |
|---|---:|---:|
| Register / log in | Yes | Yes |
| Create a meeting | Yes | No |
| Assign participants | Yes | No |
| View all meetings they organize | Yes | No |
| View meetings assigned to them | Not required by the brief | Yes |

Enforce these permissions in backend APIs using JWT authentication and role validation. Hiding a frontend page or button is not a substitute for backend authorization.

## 10. Main application operations

### Organizer workflow

1. Register or log in.
2. Create a meeting with a title and start/end date-time.
3. Select participants to invite.
4. Backend validates each participant and checks for time conflicts.
5. Save valid participant assignments.
6. Retrieve and display the organizer's scheduled meetings.

### Participant workflow

1. Register or log in.
2. Open the participant dashboard.
3. Backend identifies the participant from the validated JWT.
4. Retrieve the participant's assignment records and corresponding meetings.
5. Display the meetings to which the participant is invited.

## 11. Scope notes and implementation guidance

- The three collections above cover the core entities and relationships required by the FSD-19 brief.
- A separate `rooms`, `calendar_events`, `notifications`, or `audit_logs` collection is not required by the supplied assignment.
- The brief does not specify meeting cancellation, recurring meetings, time zones, or invitation responses. Add those features only if the project requirements are expanded.
- Use environment variables for sensitive configuration such as the JWT secret and database connection string.
- Update this document if the implemented model field names, indexes, or business rules change.

## 12. Requirement coverage summary

| Assignment requirement | Database / backend support |
|---|---|
| Organizer and participant accounts | `users` collection with role field |
| Organizer creates meetings | `meetings` collection with `organizerId` |
| Organizer assigns participants | `meeting_participants` collection |
| Participant views invited meetings | Query assignments by authenticated `participantId` |
| Meeting data persists | MongoDB collections |
| Participant assignment persists | `meeting_participants` collection |
| Prevent overlapping meetings | Backend time-range conflict validation |
| JWT and role-based access | Backend authentication and authorization |

---

**Design note:** This is a proposed database design based on the supplied FSD-19 assignment brief. The brief requires persistent meeting and participant data and conflict prevention, but it does not prescribe exact collection names or field names.
