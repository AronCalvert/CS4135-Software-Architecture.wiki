# Backend API Reference

All endpoints are prefixed with `/api` (configured via `spring.mvc.servlet.path`).

---

## Authentication — `/api/auth`

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/api/auth/login` | Public | Authenticate and receive a JWT |
| `POST` | `/api/auth/register/student` | Public | Register a new student account |
| `POST` | `/api/auth/register/staff` | Public | Register a new staff account |
| `POST` | `/api/auth/register/admin` | Public | Register an admin (requires `adminSecret`) |

### `POST /api/auth/login`

**Request:**
```json
{
  "email": "student@example.com",
  "password": "securepassword"
}
```

**Response `200`:**
```json
{
  "accessToken": "<jwt>",
  "tokenType": "Bearer"
}
```

### `POST /api/auth/register/student`

**Request:**
```json
{
  "name": "Jane Doe",
  "email": "jane@example.com",
  "password": "securepassword",
  "studentId": 12345678,
  "course": "Computer Science",
  "year": 3,
  "department": "CSIS"
}
```

**Response `200`:** `StudentResponseDTO`

### `POST /api/auth/register/staff`

**Request:**
```json
{
  "name": "Dr. Smith",
  "email": "smith@example.com",
  "password": "securepassword",
  "department": "CSIS",
  "title": "Lecturer",
  "officeLocation": "CS4-001"
}
```

**Response `200`:** `StaffResponseDTO`

### `POST /api/auth/register/admin`

**Request:**
```json
{
  "name": "Admin User",
  "email": "admin@example.com",
  "password": "securepassword",
  "adminSecret": "<ADMIN_SECRET value>"
}
```

**Response `200`:** `AdminResponseDTO`

---

## Users — `/api/user`

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/api/user/` | ADMIN | Get all users |
| `GET` | `/api/user/id/{id}` | ADMIN | Get user by ID |
| `GET` | `/api/user/email/{email}` | Authenticated | Get user by email |
| `DELETE` | `/api/user/delete/{id}` | ADMIN | Delete a user |

**Response shape (`UserResponseDTO`):**
```json
{
  "id": 1,
  "name": "Jane Doe",
  "email": "jane@example.com",
  "createdAt": "2026-01-15T10:30:00"
}
```

---

## Staff — `/api/staff`

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/api/staff/` | Authenticated | Get all staff |
| `GET` | `/api/staff/id/{id}` | Authenticated | Get staff member by ID |
| `GET` | `/api/staff/my-department` | STUDENT | Get staff in the authenticated student's department |
| `GET` | `/api/staff/department/{department}` | ADMIN, STAFF | Get staff in a given department |
| `GET` | `/api/staff/me/{id}` | ADMIN, STAFF | Get own staff profile by ID |

**Response shape (`StaffResponseDTO`):**
```json
{
  "id": 5,
  "name": "Dr. Smith",
  "email": "smith@ul.ie",
  "officeLocation": "CS4-001",
  "title": "Lecturer",
  "department": "CSIS"
}
```

---

## Students — `/api/student`

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/api/student/dashboard` | STUDENT | Health-check / dashboard greeting |
| `GET` | `/api/student/me/{id}` | ADMIN, STUDENT | Get student profile by ID |

**Response shape (`StudentResponseDTO`):**
```json
{
  "id": 10,
  "name": "Jane Doe",
  "email": "jane@ul.ie",
  "studentId": 12345678,
  "course": "Computer Science",
  "year": 3,
  "department": "CSIS"
}
```

---

## Admin — `/api/admin`

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/api/admin/dashboard` | ADMIN | Health-check / dashboard greeting |

---

## Availability — `/api/Availability`

Staff create availability windows that automatically generate `TimeSlot` records.

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/api/Availability/?date={date}` | STAFF | Create availability windows and generate time slots |
| `GET` | `/api/Availability/staff/{staffId}` | Authenticated | Get all availability windows for a staff member |
| `PUT` | `/api/Availability/{id}` | STAFF, ADMIN | Update an availability window |
| `DELETE` | `/api/Availability/{id}` | STAFF, ADMIN | Delete an availability window and its time slots |

The `date` query parameter is an ISO-8601 date (e.g. `2026-06-02`).

### `POST /api/Availability/?date=2026-06-02`

Accepts a **list** of availability objects. Each window generates time slots automatically from `startTime` to `endTime` in increments of `timeSlotLength`.

**Request:**
```json
[
  {
    "staffId": 5,
    "day": "MONDAY",
    "startTime": "09:00:00",
    "endTime": "12:00:00",
    "endDate": "2026-08-01",
    "timeSlotLength": "PT30M"
  }
]
```

> `timeSlotLength` is an ISO-8601 duration string (e.g. `PT30M` = 30 minutes, `PT1H` = 1 hour).

**Response `200`:** Array of `AvailabilityResponseDTO`

```json
[
  {
    "id": 1,
    "staffId": 5,
    "day": "MONDAY",
    "startTime": "09:00:00",
    "endTime": "12:00:00",
    "endDate": "2026-08-01"
  }
]
```

---

## Time Slots — `/api/timeslots`

Individual bookable slots generated from an availability window.

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/api/timeslots/staff/{staffId}` | Authenticated | Get all time slots for a staff member |
| `PATCH` | `/api/timeslots/book/{slotId}` | Authenticated | Mark a slot as booked (with optional note) |
| `PATCH` | `/api/timeslots/free/{slotId}` | Authenticated | Mark a slot as free |

### `PATCH /api/timeslots/book/{slotId}`

**Request (optional):**
```json
{
  "note": "Regarding assignment submission"
}
```

**Response shape (`TimeSlotResponseDTO`):**
```json
{
  "id": 42,
  "availabilityId": 1,
  "startTime": "2026-06-02T09:00:00",
  "endTime": "2026-06-02T09:30:00",
  "isBooked": true,
  "studentId": 10,
  "studentName": "Jane Doe",
  "studentEmail": "jane@ul.ie",
  "note": "Regarding assignment submission"
}
```

---

## Meetings — `/api/meetings`

A meeting is created when a student formally books a time slot.

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/api/meetings/` | STUDENT | Book a meeting by time slot ID |
| `GET` | `/api/meetings/{id}` | ADMIN | Get a meeting by ID |
| `PUT` | `/api/meetings/{id}/status` | ADMIN | Update meeting status |
| `GET` | `/api/meetings/student/{studentId}` | ADMIN | Get all meetings for a student |
| `GET` | `/api/meetings/staff/{staffId}` | ADMIN, STAFF | Get all meetings for a staff member |

### `POST /api/meetings/`

**Request:**
```json
{
  "timeslotId": 42,
  "notes": "Discussing my final year project"
}
```

**Response `201`:**
```json
{
  "id": 7,
  "staffId": 5,
  "studentId": 10,
  "timeslotId": 42,
  "startTime": "2026-06-02T09:00:00",
  "endTime": "2026-06-02T09:30:00",
  "status": "SCHEDULED",
  "notes": "Discussing my final year project",
  "createdAt": "2026-05-18T14:00:00"
}
```

### `PUT /api/meetings/{id}/status`

**Query parameter:** `?status=COMPLETED` (values: `SCHEDULED`, `CANCELLED`, `COMPLETED`)

**Response `200`:** Updated `MeetingResponseDTO`

---

## Conversations — `/api/conversations`

Conversations are persistent message threads between a staff member and a student. A conversation is unique per staff-student pair.

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/api/conversations` | STAFF | Create or retrieve an existing conversation with a student |
| `GET` | `/api/conversations` | STAFF, STUDENT | Get all conversations for the authenticated user |
| `POST` | `/api/conversations/notify` | STAFF, STUDENT | Send a notification message to a staff member |
| `GET` | `/api/conversations/{id}/messages` | STAFF, STUDENT | Get all messages in a conversation |
| `POST` | `/api/conversations/{id}/messages` | STAFF, STUDENT | Send a message in a conversation |

### `POST /api/conversations`

**Request:**
```json
{
  "studentId": 10
}
```

**Response `201` (`ConversationResponseDTO`):**
```json
{
  "id": 3,
  "staffId": 5,
  "staffName": "Dr. Smith",
  "staffEmail": "smith@ul.ie",
  "studentId": 10,
  "studentName": "Jane Doe",
  "studentEmail": "jane@ul.ie"
}
```

### `POST /api/conversations/notify`

Sends a notification message directly to a staff member without needing a conversation ID.

**Request:**
```json
{
  "staffId": 5,
  "content": "I have submitted my assignment."
}
```

**Response `201`:** `MessageResponseDTO`

### `POST /api/conversations/{id}/messages`

**Request:**
```json
{
  "content": "Hello, I had a question about the lecture."
}
```

**Response `201` (`MessageResponseDTO`):**
```json
{
  "id": 15,
  "conversationId": 3,
  "senderId": 10,
  "senderName": "Jane Doe",
  "senderEmail": "jane@ul.ie",
  "content": "Hello, I had a question about the lecture.",
  "sentAt": "2026-05-18T14:05:00"
}
```
