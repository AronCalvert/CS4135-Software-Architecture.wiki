# Backend Architecture

## Package Structure

```
com.cs4135.Backend
├── controller/        # REST endpoints
├── service/           # Service interfaces
├── serviceimpl/       # Service implementations
├── repository/        # Spring Data JPA repositories
├── entity/            # JPA entities (database tables)
├── dto/
│   ├── request/       # Incoming request bodies
│   └── response/      # Outgoing response bodies
├── mapper/            # Entity ↔ DTO converters
├── security/          # JWT filter, SecurityConfig, UserDetailsService
├── enums/             # Role, Status
└── exception/         # Global exception handler
```

---

## Data Model

```
User (abstract, table: users)
 ├── Student           (joined table)
 ├── Staff             (joined table)
 └── Admin             (joined table)

Staff ──< Availability ──< TimeSlot ──0..1── Meeting >── Student
                                              
Staff ──< Conversation >── Student
Conversation ──< Message >── User (sender)
```

### Entity Relationships

| Relationship | Cardinality |
|---|---|
| Staff → Availabilities | One-to-many |
| Availability → TimeSlots | One-to-many |
| TimeSlot → Meeting | One-to-one (optional) |
| Staff → Meetings | One-to-many |
| Student → Meetings | One-to-many |
| Staff → Conversations | One-to-many |
| Student → Conversations | One-to-many |
| Conversation → Messages | One-to-many |
| User → Messages (sent) | One-to-many |

---

## Inheritance Strategy

`User` uses `InheritanceType.JOINED` — each subtype (`Student`, `Staff`, `Admin`) has its own table joined to the `users` table via a foreign key on `id`. This allows polymorphic queries while keeping schema clean.
