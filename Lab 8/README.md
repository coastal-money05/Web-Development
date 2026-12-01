# Lab 8 — Mini-Twitter (Express REST API + React Frontend)

A full-stack Mini-Twitter web application built with a **Node.js / Express** REST API backend and a **React (Vite)** frontend. Users can view all posts, publish new posts, inspect individual posts, and add comments.

---

## Project Structure

```text
Lab 8/Labbb/Labbb/lab-8-web/
├── backend/                  # Express.js REST API (Port 3000)
│   ├── app/
│   │   └── app.js            # Server entry point, CORS middleware, and API routes
│   └── package.json
└── mini-twitter/             # React + Vite frontend (Port 5173)
    ├── src/
    │   ├── api/api.js        # Frontend HTTP client helpers
    │   ├── components/       # UI components (PostList, NewPostForm, SinglePostView, etc.)
    │   └── App.jsx
    └── package.json
```

---

## Getting Started

### Prerequisites
- **Node.js** (v18+ recommended) and **npm**

### 1. Run the Backend Server
```bash
cd "Lab 8/Labbb/Labbb/lab-8-web/backend"
npm install
node app/app.js
```
The API server starts at **`http://localhost:3000`**.

### 2. Run the Frontend Application
Open a second terminal:
```bash
cd "Lab 8/Labbb/Labbb/lab-8-web/mini-twitter"
npm install
npm run dev
```
Open **`http://localhost:5173`** in your browser.

---

## API Documentation

### Overview
- **Base URL:** `http://localhost:3000`
- **Data Format:** JSON (`Content-Type: application/json`)
- **CORS:** Enabled for all origins (`*`), allowing `GET`, `POST`, and `OPTIONS` requests.
- **Persistence:** In-memory array (`posts`) for the lifetime of the server process.

### Endpoints Summary

| Method | Endpoint | Description | Success Status | Error Status |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/posts` | Get all posts | `200 OK` | — |
| `POST` | `/posts` | Create a new post | `201 Created` | — |
| `GET` | `/posts/:id` | Get a single post by ID | `200 OK` | `404 Not Found` |
| `GET` | `/posts/:id/comments` | Get all comments on a post | `200 OK` | `404 Not Found` |
| `POST` | `/posts/:id/comments` | Add a comment to a post | `201 Created` | `404 Not Found` |

---

### Data Models

#### Post Object
| Field | Type | Description |
| :--- | :--- | :--- |
| `id` | `number` | Auto-incremented unique identifier (starts at `1`). |
| `name` | `string` | Title of the post. |
| `content` | `string` | Body content of the post. |
| `comments` | `Comment[]` | List of comments associated with the post. |

#### Comment Object
| Field | Type | Description |
| :--- | :--- | :--- |
| `comment` | `string` | Text content of the comment. |

---

### Endpoint Reference

#### 1. Get All Posts
Retrieves the full list of posts currently stored on the server.

- **URL:** `/posts`
- **Method:** `GET`
- **Request Body:** None

**Success Response (`200 OK`):**
```json
[
  {
    "id": 1,
    "name": "Hello World",
    "content": "My first post on Mini-Twitter!",
    "comments": [
      {
        "comment": "Welcome!"
      }
    ]
  }
]
```
*(Returns `[]` when no posts exist.)*

**Example (`curl`):**
```bash
curl http://localhost:3000/posts
```

---

#### 2. Create a New Post
Creates a new post with an auto-generated `id` and an empty `comments` array.

- **URL:** `/posts`
- **Method:** `POST`
- **Headers:** `Content-Type: application/json`

**Request Body:**
| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `name` | `string` | Yes* | Post title (*also accepts `title` as an alias*). |
| `content` | `string` | Yes | Post body text. |

```json
{
  "name": "Hello World",
  "content": "My first post on Mini-Twitter!"
}
```

**Success Response (`201 Created`):**
- Empty response body.

**Example (`curl`):**
```bash
curl -X POST http://localhost:3000/posts \
  -H "Content-Type: application/json" \
  -d '{"name":"Hello World","content":"My first post on Mini-Twitter!"}'
```

---

#### 3. Get a Single Post by ID
Retrieves details of a specific post, including its comments.

- **URL:** `/posts/:id`
- **Method:** `GET`
- **Path Parameters:**
  - `id` (`number`, required) — ID of the post to retrieve.

**Success Response (`200 OK`):**
```json
{
  "id": 1,
  "name": "Hello World",
  "content": "My first post on Mini-Twitter!",
  "comments": [
    {
      "comment": "Welcome!"
    }
  ]
}
```

**Error Response (`404 Not Found`):**
- Returned with an empty body if no post with the specified `id` exists.

**Example (`curl`):**
```bash
curl http://localhost:3000/posts/1
```

---

#### 4. Get Comments for a Post
Retrieves all comments belonging to a specific post.

- **URL:** `/posts/:id/comments`
- **Method:** `GET`
- **Path Parameters:**
  - `id` (`number`, required) — ID of the post whose comments are requested.

**Success Response (`200 OK`):**
```json
[
  {
    "comment": "Welcome!"
  },
  {
    "comment": "Great post!"
  }
]
```

**Error Response (`404 Not Found`):**
- Returned with an empty body if no post with the specified `id` exists.

**Example (`curl`):**
```bash
curl http://localhost:3000/posts/1/comments
```

---

#### 5. Add a Comment to a Post
Appends a new comment to the specified post.

- **URL:** `/posts/:id/comments`
- **Method:** `POST`
- **Path Parameters:**
  - `id` (`number`, required) — ID of the target post.
- **Headers:** `Content-Type: application/json`

**Request Body:**
| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `comment` | `string` | Yes | Comment text to add. |

```json
{
  "comment": "Great post!"
}
```

**Success Response (`201 Created`):**
- Empty response body.

**Error Response (`404 Not Found`):**
- Returned with an empty body if no post with the specified `id` exists.

**Example (`curl`):**
```bash
curl -X POST http://localhost:3000/posts/1/comments \
  -H "Content-Type: application/json" \
  -d '{"comment":"Great post!"}'
```
