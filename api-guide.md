# APIs in Web Development: A Beginner's Guide

*By Nithish V — 3rd-year CSE student, Sri Ramakrishna Engineering College (SREC)*

If you have ever used a weather app, logged in with Google, or seen a map
inside another app, you have already used an API without knowing it. APIs are
the invisible bridges that let software talk to other software. In this blog,
I will explain what APIs are, how they work in web development, the
principles behind REST, how REST compares with GraphQL, and how APIs keep
data safe using authentication methods like JWT and OAuth. I will keep the
language simple and use small examples, because that is how I learned it too.

## 1. What Is an API?

API stands for **Application Programming Interface**. In simple words, an API
is a set of rules that allows one program to request data or services from
another program.

Think of a restaurant. You (the customer) do not go into the kitchen to cook
your food. Instead, you tell the waiter what you want. The waiter takes your
order to the kitchen, and brings back your food. In this example:

- **You** are the *client* (for example, a web app or mobile app).
- **The waiter** is the *API*.
- **The kitchen** is the *server* (where the data and logic live).

The client never needs to know how the kitchen works. It only needs to know
how to place an order (make a request) and how the food will arrive (the
response format). This separation is powerful: the same API can serve a
website, an Android app, and an iOS app at the same time.

## 2. How APIs Work in Web Development

Most modern web APIs work over **HTTP**, the same protocol your browser uses
to load web pages. The basic flow looks like this:

```
+------------+        HTTP Request         +------------+
|            |  ------------------------>  |            |
|   Client   |   GET /tasks                |   Server   |
| (Browser / |                             |  (API +    |
|  Mobile)   |  <------------------------  |  Database) |
|            |        HTTP Response        |            |
+------------+   200 OK + JSON data        +------------+
```

The same flow as a sequence:

```mermaid
sequenceDiagram
    participant C as Client (Browser/App)
    participant S as Server (API)
    participant D as Database
    C->>S: GET /tasks (HTTP request)
    S->>D: Fetch tasks
    D-->>S: Task records
    S-->>C: 200 OK + JSON response
```

### Requests

A request usually contains:

- **Method** — what you want to do: `GET` (read), `POST` (create),
  `PUT`/`PATCH` (update), `DELETE` (remove).
- **URL / Endpoint** — where the resource lives, e.g. `/tasks/2`.
- **Headers** — extra information, such as `Content-Type: application/json`
  or an authorization token.
- **Body** (for POST/PUT) — the data you are sending, usually JSON.

### Responses

A response contains:

- **Status code** — a number that says what happened: `200` OK,
  `201` Created, `400` Bad Request, `401` Unauthorized, `404` Not Found,
  `500` Server Error.
- **Body** — the actual data, most commonly in **JSON** format because it is
  lightweight and easy for both humans and machines to read.

Here is a small JavaScript example using the `fetch` API to get data from a
public API:

```javascript
// Fetch all countries from the REST Countries API
async function loadCountries() {
  try {
    const response = await fetch(
      "https://restcountries.com/v3.1/all?fields=name,capital,region"
    );

    if (!response.ok) {
      throw new Error(`Request failed: ${response.status}`);
    }

    const countries = await response.json();
    console.log(countries[0].name.common); // e.g. "India"
  } catch (error) {
    console.error("Could not load countries:", error);
  }
}

loadCountries();
```

And here is the same idea from the server side, using Python and Flask to
create a simple endpoint:

```python
from flask import Flask, jsonify

app = Flask(__name__)

@app.route("/tasks", methods=["GET"])
def get_tasks():
    tasks = [
        {"id": 1, "title": "Learn Flask basics", "completed": True},
        {"id": 2, "title": "Build a REST API", "completed": False},
    ]
    return jsonify({"tasks": tasks, "count": len(tasks)}), 200

if __name__ == "__main__":
    app.run(debug=True)
```

When a client sends `GET /tasks`, the server replies with JSON and a `200`
status code. That request–response cycle is the heart of almost every web
API.

## 3. RESTful Principles and Best Practices

**REST** (Representational State Transfer) is an architectural style for
building APIs. An API that follows REST principles is called a **RESTful
API**. The main principles are:

### 3.1 Resources and URLs

In REST, everything is a **resource**, and each resource is identified by a
URL. Use nouns, not verbs:

| Good (RESTful)        | Bad (not RESTful)        |
|-----------------------|--------------------------|
| `GET /tasks`          | `GET /getAllTasks`       |
| `GET /tasks/2`        | `GET /getTask?id=2`      |
| `POST /tasks`         | `POST /createTask`       |
| `DELETE /tasks/2`     | `DELETE /deleteTask/2`   |

The HTTP method already tells the server what action to perform, so the URL
only needs to name the resource.

### 3.2 Use HTTP Methods Correctly

| Method | Purpose              | Example          |
|--------|----------------------|------------------|
| GET    | Read data            | `GET /tasks`     |
| POST   | Create new data      | `POST /tasks`    |
| PUT    | Replace/update data  | `PUT /tasks/2`   |
| PATCH  | Partial update       | `PATCH /tasks/2` |
| DELETE | Delete data          | `DELETE /tasks/2`|

### 3.3 Statelessness

REST APIs are **stateless**: the server does not remember previous requests.
Every request must contain all the information needed to process it (for
example, an authentication token in the header). This makes APIs easier to
scale, because any server can handle any request.

### 3.4 Use Proper Status Codes

Do not return `200` for everything. Meaningful status codes help clients
understand results quickly:

- `200 OK` — request succeeded
- `201 Created` — a new resource was created (POST)
- `400 Bad Request` — the client sent invalid data
- `401 Unauthorized` — authentication is missing or wrong
- `403 Forbidden` — authenticated, but not allowed
- `404 Not Found` — the resource does not exist
- `500 Internal Server Error` — something broke on the server

### 3.5 More Best Practices

- **Return JSON** consistently, including for errors:
  `{"error": "Task with id 99 not found"}`.
- **Validate input** on the server. Never trust the client; check required
  fields and data types, and reply with `400` when something is wrong.
- **Version your API** (for example `/api/v1/tasks`) so future changes do not
  break existing clients.
- **Use plural nouns** for collections: `/tasks`, `/users`, `/products`.
- **Support filtering and pagination** for large lists:
  `GET /tasks?completed=true&page=2&limit=20`.
- **Document your API** with examples. Good documentation is part of a good
  API — tools like Swagger/OpenAPI can generate it automatically.
- **Use HTTPS** so data and tokens are encrypted in transit.

## 4. REST vs GraphQL

**GraphQL** is a query language for APIs, developed by Facebook. Instead of
many endpoints, a GraphQL API usually has a **single endpoint** (for example
`/graphql`), and the client describes exactly the data it needs in the
query.

A GraphQL query looks like this:

```graphql
query {
  task(id: 2) {
    title
    completed
  }
}
```

The server returns only the `title` and `completed` fields — nothing extra.

Here is a comparison of the two approaches:

| Feature              | REST                                   | GraphQL                                  |
|----------------------|----------------------------------------|------------------------------------------|
| Endpoints            | Many endpoints, one per resource       | Usually a single endpoint                |
| Data returned        | Fixed structure decided by the server  | Client asks for exactly the fields needed|
| Over-fetching        | Common (extra unused fields)           | Avoided by design                        |
| Under-fetching       | Common (need multiple requests)        | One request can fetch related data       |
| Caching              | Easy with standard HTTP caching        | Harder; needs extra tooling              |
| Learning curve       | Simple, widely understood              | Steeper; needs schema and resolvers      |
| Error handling       | HTTP status codes                      | Mostly `200` with an `errors` field      |
| Best for             | Simple CRUD apps, public APIs          | Complex, data-heavy apps with many views |

**Which one should you choose?** REST is a great default for most projects:
it is simple, well documented, and works everywhere. GraphQL shines when
clients need flexible, nested data and you want to avoid many round trips —
for example, a social media feed. Many companies use both: REST for public
APIs and GraphQL for their own apps. As a student, learning REST first gives
you a strong foundation, because its ideas (resources, methods, status
codes) appear everywhere.

## 5. Authentication: JWT and OAuth

Many APIs contain private data, so they must check **who** is making each
request. This is called **authentication**. Two very common methods are JWT
and OAuth.

### 5.1 JWT (JSON Web Token)

A **JWT** is a compact, signed token that the server gives to a client after
a successful login. The client then sends this token with every request,
usually in the header:

```
Authorization: Bearer <token>
```

A JWT has three parts separated by dots: **header.payload.signature**.

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.      <- header (algorithm, type)
eyJ1c2VyX2lkIjo0MiwibmFtZSI6Ik5pdGhpc2gifQ. <- payload (user data / claims)
SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c <- signature (tamper-proof seal)
```

**Simple JWT flow:**

```
1. Client sends username + password  ->  Server checks them
2. Server creates a signed JWT      ->  Client stores the token
3. Client sends token in header     ->  Server verifies the signature
4. Signature valid                  ->  Request is allowed
5. Token expired or invalid         ->  401 Unauthorized
```

Because the token is signed with a secret key, the server can verify it
without storing session data — which fits perfectly with REST's stateless
principle. JWTs usually expire after some time (for example 1 hour), after
which the user must log in again or use a refresh token.

```javascript
// Sending a JWT with a request
const response = await fetch("https://api.example.com/profile", {
  headers: {
    Authorization: `Bearer ${token}`,
  },
});
```

### 5.2 OAuth 2.0

**OAuth** solves a different problem: letting one app access your data in
another app **without sharing your password**. When you click "Login with
Google" on a website, OAuth is working behind the scenes.

**Simple OAuth flow (Authorization Code flow):**

```
1. User clicks "Login with Google" on App A
2. App A redirects the user to Google's login page
3. User logs in on Google and clicks "Allow"
4. Google redirects back to App A with a short-lived code
5. App A exchanges the code for an access token (server-to-server)
6. App A uses the token to call Google APIs (e.g. get profile info)
```

Notice the key benefit: App A never sees the user's Google password. The user
can also revoke access at any time from their Google account settings.

**JWT vs OAuth — quick summary:** JWT is a *token format* used to prove
identity after login. OAuth is a *protocol* for granting limited access to
third-party apps. In real projects they are often used together: OAuth
handles the login/consent flow, and the resulting access token may itself be
a JWT.

### Security tips

- Always use **HTTPS** so tokens cannot be stolen in transit.
- Keep token expiry short and use refresh tokens carefully.
- Never store passwords in plain text — hash them (e.g. with bcrypt).
- Store tokens securely on the client (avoid exposing them to scripts when
  possible; prefer `httpOnly` cookies for web apps).
- Give each token only the permissions it needs (principle of least
  privilege).

## 6. Conclusion

APIs are the backbone of modern web development. They let frontends,
backends, mobile apps and third-party services work together through simple
HTTP requests and JSON responses. By following REST principles — clear
resource URLs, correct HTTP methods, meaningful status codes and stateless
design — we can build APIs that are easy to use and easy to scale. GraphQL
offers a flexible alternative when clients need precise control over data.
And with authentication methods like JWT and OAuth, we can protect our APIs
while keeping the user experience smooth.

As a student, the best way to learn APIs is to build with them: consume a
public API like REST Countries, then build your own small API with Flask or
Node.js, and finally add authentication. Each step makes the concepts in
this blog real. Happy coding!

---

*Written by **Nithish V**, 3rd-year B.E. CSE student at Sri Ramakrishna
Engineering College (SREC), Coimbatore.
GitHub: [nithish144-cse](https://github.com/nithish144-cse) ·
LinkedIn: [nithish44](https://www.linkedin.com/in/nithish44) ·
Email: nithish.2401144@srec.ac.in*
