# OrdreFlow API Contract

Status: **Draft**

This document proposes the HTTP and JSON contract for the M1 proof of concept. It is the shared reference for the Blazor frontend and ASP.NET Core backend. It should be updated when the project agrees on a different behavior.

## Scope

The M1 contract supports the first end-to-end employee flow:

- List seeded orders or cases available to the test employee.
- Create a time registration.
- Retrieve saved registrations for a date range.
- Return the total registered duration for that date range.
- Return validation failures in a stable format.

The following are outside this contract:

- Full Microsoft Entra ID authentication.
- Administration and order management.
- Editing or deleting time entries.
- Reports and exports.
- Offline synchronization.
- Start/stop time registration.
- Pagination and advanced filtering.

## M1 Request Flow

The POC flow connects the phone-first frontend to the API and PostgreSQL database:

```mermaid
sequenceDiagram
    actor Employee
    participant Frontend as Blazor WebAssembly
    participant API as ASP.NET Core API
    participant Database as PostgreSQL

    Employee->>Frontend: Open time registration
    Frontend->>API: GET /api/orders
    API->>Database: Load available orders
    Database-->>API: Seeded order summaries
    API-->>Frontend: 200 OrderCollection

    Employee->>Frontend: Enter date, order, duration, and note
    Frontend->>API: POST /api/timeEntries
    API->>API: Validate request

    alt Invalid request
        API-->>Frontend: 400 ErrorCollection
    else Valid request
        API->>Database: Save time entry
        Database-->>API: Generated time-entry ID
        API-->>Frontend: 201 TimeEntry
    end

    Frontend->>API: GET /api/timeEntries?fromDate=...&toDate=...
    API->>Database: Load entries and total duration
    Database-->>API: Entries and weekly total
    API-->>Frontend: 200 TimeEntryCollection
    Frontend-->>Employee: Show saved entries and weekly total
```

## Conventions

| Convention | Draft decision |
| --- | --- |
| Base path | `/api` |
| HTTP format | JSON over HTTP(S) |
| JSON property names | camelCase |
| Multi-word URL segments | camelCase |
| Query parameter names | camelCase |
| Date values | `YYYY-MM-DD` date-only strings |
| Duration values | Integer minutes |
| Identifiers | Positive integers for the POC |
| Employee identity | Determined by the authenticated or development user context |

The frontend must not send an `employeeId` when creating or retrieving time entries. The backend owns the employee context and must apply authorization independently of the frontend.

## Resources

### Order summary

An order summary is the minimum information needed to select an order on a phone:

```json
{
  "id": 1,
  "number": "ORD-1001",
  "title": "Example order"
}
```

### Time entry

```json
{
  "id": 42,
  "orderId": 1,
  "orderNumber": "ORD-1001",
  "date": "2026-09-03",
  "durationMinutes": 150,
  "note": "Development work"
}
```

`orderNumber` is included so a saved entry can be displayed without requiring the frontend to resolve the order separately.

## Endpoints

### Sign in

```http
POST /api/auth/login
Content-Type: application/json
```

Local sign-in for `UC-06` (`FR-06`, `SEC-01`, `SEC-04`). This is the only endpoint, besides `GET /api/health`, that does not require a token.

Request body:

```json
{
  "email": "employee@example.com",
  "password": "The user's password"
}
```

Successful response:

```http
200 OK
Content-Type: application/json
```

```json
{
  "accessToken": "eyJhbGciOi...",
  "tokenType": "Bearer",
  "expiresAt": "2026-11-17T13:00:00Z"
}
```

The frontend sends the token as `Authorization: Bearer <accessToken>` on every other request. Signing out is done by the client discarding the token; the token stops working at `expiresAt`.

Failures:

| Status | Code | When |
| --- | --- | --- |
| `401` | `InvalidCredentials` | The email or password is wrong, the account doesn't exist, or the account is locked. The same answer is used for all three, so it does not reveal whether an account exists or is locked. |
| `403` | `UserInactive` | The email and password are correct, but the user has been deactivated. It is only returned after a correct password. |
| `429` | `TooManyLoginAttempts` | Too many sign-in attempts from the same client IP. The `Retry-After` header gives the number of seconds to wait. |

Security rules:

- Passwords are stored only as salted, non-reversible hashes (ASP.NET Core Identity).
- An account is locked for 15 minutes after 5 wrong passwords in a row. While locked, even the correct password returns `401 InvalidCredentials`.
- Sign-in is rate-limited per client IP: 20 attempts per minute by default, counting successful and failed attempts. It can be changed with the `LoginRateLimit__PermitLimit` and `LoginRateLimit__Window` environment variables. Colleagues behind one public IP share the limit, so it is set to slow down attacks rather than individual users.
- The client IP and scheme are read from `X-Forwarded-For` and `X-Forwarded-Proto`, because the API runs behind the frontend's nginx and, in test, Caddy.
- Test and production are only reachable over HTTPS (Caddy). Outside development the API sends `Strict-Transport-Security` on HTTPS responses.
- Passwords and tokens are never written to logs.
- There is no self-service password recovery yet, so no endpoint can reveal credentials or whether an account exists.

### List available orders

```http
GET /api/orders
```

The endpoint returns the seeded orders available to the current POC user. The response is an envelope so pagination or additional collection metadata can be added later without changing the top-level response type.

Response:

```http
200 OK
```

```json
{
  "items": [
    {
      "id": 1,
      "number": "ORD-1001",
      "title": "Example order"
    }
  ]
}
```

### Create a time entry

```http
POST /api/timeEntries
Content-Type: application/json
```

Request body:

```json
{
  "orderId": 1,
  "date": "2026-09-03",
  "durationMinutes": 150,
  "note": "Development work"
}
```

The request body is intentionally flat. The `requestBody` wrapper in the current backend prototype is an implementation detail and is not part of this contract.

Successful response:

```http
201 Created
Content-Type: application/json
```

```json
{
  "id": 42,
  "orderId": 1,
  "orderNumber": "ORD-1001",
  "date": "2026-09-03",
  "durationMinutes": 150,
  "note": "Development work"
}
```

The response must contain the database-generated `id` of the new time entry.

### Retrieve time entries

```http
GET /api/timeEntries?fromDate=2026-09-01&toDate=2026-09-07
```

`fromDate` and `toDate` are inclusive. The frontend should send both values for the selected week. The endpoint returns entries belonging to the current POC user and the total duration for the requested period.

Response:

```http
200 OK
```

```json
{
  "fromDate": "2026-09-01",
  "toDate": "2026-09-07",
  "items": [
    {
      "id": 42,
      "orderId": 1,
      "orderNumber": "ORD-1001",
      "date": "2026-09-03",
      "durationMinutes": 150,
      "note": "Development work"
    }
  ],
  "totalDurationMinutes": 150
}
```

The backend should return entries ordered by `date` descending, then `id` descending, unless the frontend has a specific display requirement.

## Validation

The backend is the source of truth for validation. The frontend may provide early feedback, but invalid requests must still be rejected by the API.

| Field | Draft rule |
| --- | --- |
| `orderId` | Required and greater than zero. The order must exist and be available to the current user. |
| `date` | Required and must be a valid date-only value. |
| `durationMinutes` | Required integer from `1` through `1440`. |
| `note` | Optional; maximum length is 1000 characters. |
| `fromDate` | Required for the retrieval endpoint and must be a valid date-only value. |
| `toDate` | Required, must be a valid date-only value, and must not be before `fromDate`. |

The POC does not define whether future dates are allowed. That business rule should be decided before the employee MVP is finalized.

## Errors

Validation and other expected operation failures use HTTP status codes and an array of error objects:

```http
400 Bad Request
Content-Type: application/json
```

```json
[
  {
    "code": "INVALID_DURATION",
    "message": "Duration must be between 1 and 1440 minutes.",
    "type": "Validation"
  }
]
```

Expected status codes for the POC are:

| Status | Meaning |
| --- | --- |
| `200` | Successful retrieval |
| `201` | Time entry created |
| `400` | Invalid request or validation failure |
| `401` | Missing, invalid or expired token, or failed sign-in (see [Sign in](#sign-in)) |
| `403` | Signed in, but not allowed to do this, or the user is deactivated |
| `404` | Requested order or resource does not exist |
| `429` | Too many sign-in attempts; wait for the `Retry-After` seconds |
| `500` | Unexpected server failure; implementation details must not be exposed |

## Registration Period (UC-20)

These endpoints implement `UC-20` (`FR-25`, `SEC-03`, `OTH-01`). The registration period decides which work dates employees can create, edit, delete and resubmit time entries on. The backend checks it on every write, including offline synchronization.

### Rules

| Interval | Open work dates |
| --- | --- |
| `Daily` | Only today |
| `Weekly` | Monday to Sunday of the current week |
| `Monthly` | The current calendar month |
| `CustomMonthly` | From the day after the cutoff day in one month through the cutoff day in the next; `cutoffDay` is 1–28 |

- "Today" is the date in the configured company time zone, so a period locks right after its last day there, without a grace period.
- `cutoffDay` is required for `CustomMonthly` and not allowed for the other intervals.
- Each change is stored as a new setting; the newest applies and earlier settings are kept.
- Without a setting no work date is open, and `configured` is `false`.

### Endpoints

| Method and path | Who | Body | Success |
| --- | --- | --- | --- |
| `GET /api/registration-period` | Employee | – | `200` the current period |
| `PUT /api/registration-period` | Administrator | `{ "interval": "CustomMonthly", "cutoffDay": 18 }` | `200` the new period |

```json
{
  "configured": true,
  "interval": "CustomMonthly",
  "cutoffDay": 18,
  "today": "2026-12-06",
  "openFrom": "2026-11-19",
  "openThrough": "2026-12-18",
  "timeZone": "Europe/Copenhagen",
  "configuredAt": "2026-12-06T11:46:00Z"
}
```

### Errors

| Status | Code | When |
| --- | --- | --- |
| `400` | `InvalidInterval` | The interval is not `Daily`, `Weekly`, `Monthly` or `CustomMonthly`. |
| `400` | `InvalidDayInMonth` | The cutoff day is missing for `CustomMonthly`, outside 1–28, or given for another interval. |
| `400` | `WorkDateNotPermitted` | A time entry is created, edited, deleted or resubmitted for a work date outside the open period. |
| `403` | `AdministrationForbidden` | The caller is not an active administrator. |

## M2 Evolution

M2 is expected to add authenticated employee context, assigned orders or tasks, and editing of entries when allowed. Those changes should extend this contract rather than make the frontend provide employee identity or bypass backend authorization.

Possible future operations include:

```http
PUT /api/timeEntries/{id}
```

The exact update rules, locking behavior, and delete policy are not part of this draft.

## Accounts, Job Titles and Departments (UC-05)

These endpoints implement `UC-05` (`FR-05`, `FR-13`, `FR-14`, `SEC-01`). All of them require a signed-in user, and the backend checks every rule itself; hiding a button in the frontend is not a security boundary.

### Access model

| Concept | Meaning |
| --- | --- |
| Role (system access) | `Employee`, `Manager` or `Admin`. It is the only thing that grants access to protected operations. |
| Job title | Free text such as `Electrician` or `Project lead`, at most 100 characters. It is displayed only and never grants system, department, or category access. |
| Department | A named group of users. A user can be a member of several departments. |
| Department manager | A department member marked as manager. Only users with the `Manager` or `Admin` role can be department managers. If the role is later changed to `Employee` or the user is deactivated, the department scope stops immediately. |
| Managed employees | The active members of the departments a manager manages, excluding the manager. These are exactly the employees the manager may plan work for. |

Deactivating a user (`DELETE /api/users/{id}`) keeps the account, its department memberships and its time entries. A deactivated user cannot sign in and is no longer part of any manager's managed employees.

### Endpoints

| Method and path | Who | Body | Success |
| --- | --- | --- | --- |
| `POST /api/users` | Admin | `name`, `email`, `password`, `role`, optional `managerId`, optional `jobTitle` | `204` |
| `POST /api/users/{id}/jobTitle` | Admin | `{ "jobTitle": "Electrician" }`; empty or `null` clears the title | `204` |
| `GET /api/departments` | Any role | – | `200` |
| `POST /api/departments` | Admin | `{ "name": "Service" }` | `204` |
| `PUT /api/departments/{id}` | Admin | `{ "name": "Field service" }` | `204` |
| `PUT /api/departments/{id}/members/{userId}` | Admin | `{ "isManager": true }`; adds the user or changes the manager flag | `204` |
| `DELETE /api/departments/{id}/members/{userId}` | Admin | – | `204` |
| `GET /api/departments/managed-employees` | Manager or admin | – | `200` |

User responses (`GET /api/users`, `GET /api/users/{id}`, `GET /api/users/me`) include `jobTitle`, which is `null` when no title is set.

`GET /api/departments` returns every department to an admin. Other users receive only the departments they belong to; members are listed for departments the user manages, otherwise only the user is listed:

```json
{
  "items": [
    {
      "id": "6c1f…",
      "name": "Service",
      "createdAt": "2026-11-17T13:25:14Z",
      "isManagedByMe": true,
      "members": [
        {
          "userId": "a41e…",
          "name": "Morgan Manager",
          "email": "morgan.manager@example.com",
          "role": "Manager",
          "status": "Active",
          "jobTitle": "Project lead",
          "isManager": true
        }
      ]
    }
  ]
}
```

`GET /api/departments/managed-employees` returns the same envelope and user objects as `GET /api/users`.

### Errors

| Status | Code | When |
| --- | --- | --- |
| `400` | `DepartmentNameRequired`, `DepartmentNameTooLong` | The name is blank or longer than 100 characters. |
| `400` | `DepartmentNameTaken` | Another department already has the name. |
| `400` | `DepartmentManagerAccessRequired` | The user to be made department manager has the `Employee` role. |
| `400` | `DepartmentMemberInactive` | The user to be added is deactivated. |
| `400` | `JobTitleTooLong` | The job title is longer than 100 characters. |
| `403` | – | A manager or employee calls an admin-only endpoint, or an employee calls `managed-employees`. |
| `404` | `DepartmentNotFound`, `UserNotFound`, `DepartmentMemberNotFound` | The department or user does not exist, or the user is not a member. |

## Current Implementation Gaps

The current backend prototype differs from this draft in several areas:

- It exposes `POST /api/time_entries` instead of `/api/timeEntries`.
- Its request uses a `requestBody` wrapper.
- It uses `workItemId`, `hours`, `startTime`, `endTime`, and `comment`.
- It stores a `DateTime` and decimal hours rather than a date-only value and integer minutes.
- It does not yet expose the orders or time-entry retrieval endpoints.
- It currently returns `200 OK` after creation rather than `201 Created`.
- It does not copy the database-generated time-entry ID into the response command.

These differences are implementation work, not changes to the intended frontend contract.

## Open Decisions

- Whether the domain term should be `order`, `case`, or `workItem`.
- Whether the POC uses a development-only identity or a local authentication setup.
- Whether start/stop timing will be supported in addition to manual duration.
- Whether a common `ProblemDetails` error format should replace the POC error array.
- Whether order selection will later include tasks beneath an order.
