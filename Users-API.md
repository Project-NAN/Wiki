# Users API

## Architecture

```mermaid
graph TD
    Client["Client (HTTP)"]
    Express["Express Server\n(server.js :3000)"]
    Router["Users Router\n(/users)"]
    Model["User Model\n(user.js)"]
    Enums["Enums\n(enums.js)"]
    MongoDB[("MongoDB")]

    Client -->|HTTP Request| Express
    Express -->|mounts at /users| Router
    Router -->|creates / validates| Model
    Model -->|reads| Enums
    Router -->|CRUD| MongoDB
    Express -->|db via app.locals.db| MongoDB
```

---

## User Schema

```mermaid
classDiagram
    class User {
        +String  display_name   ✱ required
        +String  user_type      default: regular
        +Number  user_rating    default: 0
        +String  status         default: active
        +Date    created_at     auto-set
        +Date    updated_at     auto-set
        +Date    last_login_at  null on create
        +ObjectId _id           auto-generated
        +toDocument()
        +changeUserType(newType)
    }
```

### Field Rules

| Field | Required | Accepted Values | Default |
|---|---|---|---|
| `display_name` | ✅ | Non-empty string | — |
| `user_type` | ❌ | `regular` · `trusted` · `business` | `regular` |
| `user_rating` | ❌ | Non-negative number | `0` |
| `status` | ❌ | `active` · `inactive` · `banned` | `active` |

---

## User Status Lifecycle

```mermaid
stateDiagram-v2
    [*] --> active : POST /users (created)
    active --> inactive : PATCH status=inactive
    active --> banned : PATCH status=banned
    inactive --> active : PATCH status=active
    inactive --> banned : PATCH status=banned
    banned --> active : PATCH status=active
    banned --> inactive : PATCH status=inactive
    active --> [*] : DELETE /users/:id
    inactive --> [*] : DELETE /users/:id
    banned --> [*] : DELETE /users/:id
```

---

## API Endpoints

```mermaid
graph LR
    subgraph Users API
        P["POST /users\nCreate user"]
        GL["GET /users/listusers\nList all"]
        GI["GET /users/:id\nGet one"]
        PA["PATCH /users/:id\nUpdate fields"]
        D["DELETE /users/:id\nDelete"]
    end
```

---

## POST /users — Create User

```mermaid
sequenceDiagram
    participant C as Client
    participant R as Router
    participant M as User Model
    participant DB as MongoDB

    C->>R: POST /users {display_name, user_type?, user_rating?, status?}
    R->>R: Validate display_name (required)
    R->>R: Validate user_type (default: regular)
    R->>R: Validate status (default: active)
    R->>M: new User({...}).toDocument()
    M->>M: Set created_at, updated_at = now
    M->>M: Set last_login_at = null
    M-->>R: plain document object
    R->>DB: insertOne(doc)
    DB-->>R: insertedId
    R-->>C: 201 { _id, ...doc }
```

### Example

```bash
# Minimal (only required field)
curl -X POST http://localhost:3000/users \
  -H "Content-Type: application/json" \
  -d '{"display_name": "Sam"}'

# Full payload
curl -X POST http://localhost:3000/users \
  -H "Content-Type: application/json" \
  -d '{"display_name": "John", "user_type": "business", "user_rating": 4, "status": "active"}'
```

---

## GET /users/listusers — List All Users

```mermaid
sequenceDiagram
    participant C as Client
    participant R as Router
    participant DB as MongoDB

    C->>R: GET /users/listusers
    R->>DB: find().toArray()
    DB-->>R: users[]
    R-->>C: 200 [{ user }, ...]
```

### Example

```bash
curl http://localhost:3000/users/listusers
```

---

## GET /users/:id — Get Single User

```mermaid
sequenceDiagram
    participant C as Client
    participant R as Router
    participant DB as MongoDB

    C->>R: GET /users/:id
    R->>DB: findOne({ _id: ObjectId(id) })
    alt found
        DB-->>R: user document
        R-->>C: 200 { user }
    else not found
        DB-->>R: null
        R-->>C: 404 { error }
    end
```

### Example

```bash
curl http://localhost:3000/users/<id>
```

> Replace `<id>` with the MongoDB ObjectId returned from the POST or GET responses.

---

## PATCH /users/:id — Update User

```mermaid
sequenceDiagram
    participant C as Client
    participant R as Router
    participant DB as MongoDB

    C->>R: PATCH /users/:id { field: value, ... }
    R->>R: Validate user_type (if provided)
    R->>R: Validate status (if provided)
    R->>R: Build updates object + updated_at = now
    R->>DB: findOneAndUpdate($set updates, returnDocument: after)
    alt found
        DB-->>R: updated document
        R-->>C: 200 { updated user }
    else not found
        DB-->>R: null
        R-->>C: 404 { error }
    end
```

### Example

```bash
# Update status
curl -X PATCH http://localhost:3000/users/<id> \
  -H "Content-Type: application/json" \
  -d '{"status": "banned"}'

# Update multiple fields
curl -X PATCH http://localhost:3000/users/<id> \
  -H "Content-Type: application/json" \
  -d '{"user_type": "trusted", "user_rating": 5}'
```

> Replace `<id>` with the MongoDB ObjectId returned from the POST or GET responses.

---

## DELETE /users/:id — Delete User

```mermaid
sequenceDiagram
    participant C as Client
    participant R as Router
    participant DB as MongoDB

    C->>R: DELETE /users/:id
    R->>DB: deleteOne({ _id: ObjectId(id) })
    alt deletedCount > 0
        DB-->>R: { deletedCount: 1 }
        R-->>C: 200 { message: "User deleted successfully" }
    else not found
        DB-->>R: { deletedCount: 0 }
        R-->>C: 404 { error }
    end
```

### Example

```bash
curl -X DELETE http://localhost:3000/users/<id>
```

> Replace `<id>` with the MongoDB ObjectId returned from the POST or GET responses.

---

## Error Responses

```mermaid
graph TD
    E400["400 Bad Request"]
    E404["404 Not Found"]
    E201["201 Created"]
    E200["200 OK"]

    POST --> |invalid fields| E400
    POST --> |success| E201
    GET_ID --> |id not found| E404
    GET_ID --> |success| E200
    PATCH --> |invalid fields| E400
    PATCH --> |id not found| E404
    PATCH --> |success| E200
    DELETE --> |id not found| E404
    DELETE --> |success| E200
```

---

## Auth — Future Integration

```mermaid
sequenceDiagram
    participant C as Client
    participant MW as Auth Middleware
    participant R as Router
    participant DB as MongoDB

    Note over MW,R: Not yet implemented
    C->>MW: Request + JWT/token
    MW->>MW: Verify token (Firebase / Auth0)
    MW->>R: req with authUid
    R->>DB: insertOne({ _id: authUid, ... })
```

> Currently `_id` is auto-generated by MongoDB. When auth is added, pass the provider UID as `_id`.
