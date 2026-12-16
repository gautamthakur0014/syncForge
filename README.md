# SyncForge

A real-time collaborative code playground. Create or join a room, edit code together in a shared Monaco editor with live cursors, and run it in a sandboxed Docker container. Output is streamed to everyone in the room.

## Features

- **Real-time collaborative editing**: [Yjs](https://yjs.dev) CRDT synced over Socket.IO and bound to the Monaco editor with `y-monaco`.
- **Live remote cursors**: each collaborator gets a colored cursor with a name label.
- **Rooms**: up to **4 users per room**. The first user to join becomes `admin` and the rest are `member`s.
- **Shared editor settings**: language, theme, stdin input and run output are synced across the room.
- **Sandboxed code execution**: every run happens in a throwaway Docker container with no network, a read-only root filesystem, and CPU, memory and PID limits.
- **Supported languages**: JavaScript, Python, C++ and Java.
- **Reconnect handling**: clients rejoin their room and resync document state after a dropped connection.

## Screenshots

### Landing page

![SyncForge landing page](docs/screenshots/landing-hero.png)

### Live collaboration

Shared rooms with presence, colored remote cursors and a shared terminal.

![Live collaboration with remote cursors and shared terminal](docs/screenshots/live-colab-p1-view.png)
![Live collaboration with remote cursors and shared terminal](docs/screenshots/live-colab-p2-view.png)

### Playground

The editor with language and theme selectors, an output console and a stdin panel.

 ![Playground showing Hello, World! output](docs/screenshots/playground.png) 

## Tech Stack

| Layer     | Technology                                                                                                                      |
| --------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Client    | React 19, Vite, Tailwind CSS 4, Zustand, Redux Toolkit, React Router 7, Monaco Editor, Yjs, `y-monaco`, Socket.IO client, Axios |
| Server    | Node.js, Express 5, Socket.IO, Yjs, Dockerode, Mongoose, Winston, Helmet, `express-rate-limit`                                  |
| Execution | Docker (one container per run)                                                                                                  |

## Project Structure

```
syncForge/
├── docs/                        # screenshots + architecture diagrams
├── client/                      # React + Vite frontend
│   └── src/
│       ├── components/          # Editor, toolbar, console, stdin, room modal
│       ├── hooks/               # editor / yjs / socket hooks
│       ├── pages/               # HomePage, Playground
│       ├── services/api.js      # Axios client (POST /execute)
│       ├── store/               # Zustand stores (room, editor, yjs)
│       ├── utils/               # socket singleton, cursor widgets, starter templates
│       └── yjs/                 # YDoc, awareness, Monaco binding, socket sync
└── server/                      # Express + Socket.IO backend
    └── src/
        ├── config/              # docker, logger, database
        ├── controllers/         # code execution controller
        ├── docker/              # image, container, volume, log management
        ├── execution/           # execution service + concurrency queue
        ├── managers/roomManager.js   # in-memory room state
        ├── middleware/          # error handler, rate limiter, validation
        ├── routes/              # /api/v1/execute
        ├── sockets/             # room, cursor, yjs, input, settings, leave handlers
        └── index.js             # app entry point
```

## Architecture

The diagrams below are Mermaid, so GitHub renders them directly. PNG copies live in [`docs/architecture/`](docs/architecture/) with the `.mmd` sources.

### 1. Individual user (no room)

With no room joined, nothing uses WebSockets for collaboration. The editor works on a local Yjs document, and **Run** sends one HTTP request. The result goes back only to the caller.

```mermaid
flowchart TB
  subgraph Browser["Browser - single user (no room)"]
    UI["React UI<br/>Toolbar, Console, StdIn"]
    Monaco["Monaco Editor<br/>local Yjs doc"]
  end

  subgraph Server["Node.js + Express 5"]
    RL["1. Rate limiter<br/>5 req/min per IP"]
    Ctrl["2. Controller<br/>code max 10KB, stdin max 5KB"]
    Queue["3. Execution queue<br/>3 concurrent runs"]
    Svc["4. Execution service<br/>pick image + command"]
    Runner["5. Code runner<br/>workspace, container, logs"]
    RL --> Ctrl --> Queue --> Svc --> Runner
  end

  subgraph Docker["Docker host"]
    Box["Sandbox container<br/>no network, 256MB, 0.5 CPU<br/>read-only rootfs, 5s timeout"]
  end

  Monaco --- UI
  UI -- "POST /api/v1/execute (no roomId)" --> RL
  Runner -- "create, start, wait, remove<br/>temp workspace mounted at /app" --> Box
  Box -- "stdout / stderr (1MB cap)" --> Runner
  Runner -. "result" .-> Ctrl
  Ctrl -. "JSON response to caller only" .-> UI
```

![Solo architecture](docs/architecture/solo-architecture.png)

### 2. Collaboration / room

Each room maps to a Socket.IO channel keyed by `roomId`. The server keeps the room's members, Yjs document and editor settings **in memory**. Edits, cursors, stdin and settings are relayed to the other members. A run still goes through HTTP, but with a `roomId`, so the result is stored in the room and broadcast to every member as `outputUpdate`.

```mermaid
flowchart LR
  subgraph Clients["Clients (max 4 per room)"]
    direction TB
    A["Client A - admin<br/>Monaco + Yjs doc"]
    B["Client B - member<br/>Monaco + Yjs doc"]
    C["Client C / D<br/>Monaco + Yjs doc"]
  end

  subgraph Server["Node.js server"]
    direction TB
    IO["Socket.IO<br/>one channel per roomId<br/>join, yjs-update, cursorMove,<br/>sendInput, updateLanguage, leave"]
    RM[("Room manager - in memory<br/>members, roles, colors<br/>server Yjs doc<br/>language, theme, stdin, output")]
    API["REST execute pipeline<br/>rate limit, queue, runner"]
    IO <--> RM
    API -- "updateOutput" --> RM
    API -- "outputUpdate" --> IO
  end

  Docker["Docker sandbox<br/>one container per run"]

  Clients <== "WebSocket: edits, cursors,<br/>stdin, settings, presence" ==> IO
  Clients -- "HTTP POST /execute + roomId" --> API
  API --> Docker
```

![Room architecture](docs/architecture/room-architecture.png)

### 3. Room lifecycle

```mermaid
sequenceDiagram
  autonumber
  participant A as Client A (admin)
  participant S as Server (Socket.IO + Room manager)
  participant B as Client B
  participant D as Docker sandbox

  A->>S: joinRoom {roomId, userName, state}
  S-->>A: roomMembers {members, roomState, ydocState}
  Note over S: first joiner becomes admin
  B->>S: joinRoom {roomId, userName}
  S-->>B: roomMembers {members, roomState, ydocState}
  S-->>A: userJoined

  loop Editing
    A->>S: yjs-update (CRDT delta)
    S->>S: apply to server Y.Doc
    S-->>B: yjs-update
    A->>S: cursorMove
    S-->>B: cursorUpdate {name, color, position}
  end

  B->>S: sendInput / updateLanguage
  S-->>A: receiveInput / updatedLanguage

  A->>S: POST /api/v1/execute {roomId, language, code, input}
  S->>D: run in sandbox (queued)
  D-->>S: stdout, stderr, exit status
  S-->>A: HTTP result
  S-->>A: outputUpdate (room broadcast)
  S-->>B: outputUpdate (room broadcast)

  B->>S: leaveRoom / disconnect
  S-->>A: userLeft
```

![Room sequence](docs/architecture/room-sequence.png)

### Solo vs. room at a glance

|                        | Solo                         | Room                                                              |
| ---------------------- | ---------------------------- | ----------------------------------------------------------------- |
| Transport              | HTTP only                    | WebSocket (Socket.IO) + HTTP for runs                             |
| Editor state           | Local Yjs doc in the browser | Local doc on each client, merged via the server's Yjs doc         |
| Cursors / presence     | None                         | Colored remote cursors, join and leave events                     |
| Run output             | Returned to the caller only  | Returned to the caller and broadcast to the room (`outputUpdate`) |
| Stdin, language, theme | Local                        | Synced to all members                                             |
| Server state           | None                         | In-memory room (max 4 members, admin and member roles)            |

## How It Works

**Collaboration.** Each room has a Yjs document held on the server. Clients send Yjs updates and awareness (cursor) data over Socket.IO, and the server relays them to the other members. A user who joins receives the current document state, member list and room settings.

**Code execution.**

1. The client sends `POST /api/v1/execute` with `{ roomId, language, code, input }`.
2. The request goes into an execution queue (3 concurrent runs).
3. A temp workspace is created containing the source file and `input.txt`.
4. A container starts from the language's image with the workspace mounted at `/app`.
5. stdout and stderr are collected with size limits.
6. The result is returned to the caller and broadcast to the room via the `outputUpdate` socket event.
7. The container and workspace are removed.

### Sandbox limits

| Limit             | Value                                       |
| ----------------- | ------------------------------------------- |
| Network           | Disabled (`NetworkMode: none`)              |
| Memory            | 256 MB (swap disabled)                      |
| CPU               | 0.5 core                                    |
| Processes         | 64                                          |
| Open files        | 128                                         |
| Root filesystem   | Read-only; `/tmp` is a 64 MB `noexec` tmpfs |
| Capabilities      | All dropped; `no-new-privileges`            |
| User              | `1000:1000` (non-root)                      |
| Time limit        | 5 seconds                                   |
| Output limit      | 1 MB (the container is killed if exceeded)  |
| Code / stdin size | 10 KB / 5 KB                                |
| API rate limit    | 5 execution requests per minute per IP      |

### Language runtimes

| Language   | Docker image                    | Command                          |
| ---------- | ------------------------------- | -------------------------------- |
| JavaScript | `node:20-alpine`                | `node main.js`                   |
| Python     | `python:3.12-alpine`            | `python main.py`                 |
| C++        | `gcc:14`                        | `g++ main.cpp -o main && ./main` |
| Java       | `eclipse-temurin:21-jdk-alpine` | `javac Main.java && java Main`   |

Images are pulled automatically on server startup if they are not already present. To add a language, add an entry to `server/src/docker/languageConfig.js`, add the image to `ImageManager.images`, and add an option to the client's `LanguageSelector`.

## Prerequisites

- **Node.js** 18+ (20+ recommended)
- **npm**
- **Docker**, running and accessible to the user who starts the server
- **MongoDB** (local or hosted). The server connects on startup.

## Getting Started

### 1. Clone

```bash
git clone https://github.com/gautamthakur0014/syncForge
cd syncForge
```

### 2. Configure the server

```bash
cd server
npm install
```

Create `server/.env`:

```env
PORT=5000
NODE_ENV=development
CLIENT_URL=http://localhost:5173
MONGO_URI=mongodb://localhost:27017/syncforge
# LOG_LEVEL=debug
```

| Variable     | Description                                                                                           |
| ------------ | ----------------------------------------------------------------------------------------------------- |
| `PORT`       | API port (default `5000`)                                                                             |
| `NODE_ENV`   | `development` or `production`. Production enables JSON logs and rotating log files in `server/logs/`. |
| `CLIENT_URL` | Frontend origin, used for CORS, Socket.IO CORS and the CSP                                            |
| `MONGO_URI`  | MongoDB connection string                                                                             |
| `LOG_LEVEL`  | Optional Winston log level                                                                            |

Start the server (the first start pulls the four language images, which can take a while):

```bash
npm run dev     # nodemon, auto-reload
# or
npm start
```

### 3. Configure the client

```bash
cd client
npm install
```

Create `client/.env`:

```env
VITE_BASE_URL=http://localhost:5000
```

```bash
npm run dev
```

Open <http://localhost:5173>.

### 4. Try it

1. Open the app and create a room, or join one with a room ID.
2. Open the same room ID in a second browser window.
3. Edit the code in one window and see it, plus the cursor, appear in the other.
4. Pick a language, optionally add stdin, and hit **Run**.

## Scripts

**Server** (`/server`)

| Command       | Description        |
| ------------- | ------------------ |
| `npm run dev` | Start with nodemon |
| `npm start`   | Start with Node    |

**Client** (`/client`)

| Command           | Description                  |
| ----------------- | ---------------------------- |
| `npm run dev`     | Vite dev server              |
| `npm run build`   | Production build to `dist/`  |
| `npm run preview` | Preview the production build |
| `npm run lint`    | Run ESLint                   |

## API

### `POST /api/v1/execute`

```json
{
  "roomId": "optional-room-id",
  "language": "python",
  "code": "print(input())",
  "input": "hello"
}
```

Response:

```json
{
  "success": true,
  "statusCode": 0,
  "output": "hello\n",
  "error": ""
}
```

| `statusCode` | Meaning                                               |
| ------------ | ----------------------------------------------------- |
| `0`          | Success                                               |
| `> 0`        | Program exited with an error (see `error` for stderr) |
| `-1`         | Internal execution error                              |
| `-2`         | Output limit exceeded                                 |
| `-3`         | Time limit exceeded                                   |

If `roomId` is provided, the result is also broadcast to everyone in that room.

## Socket Events

| Event                     | Direction       | Purpose                                                         |
| ------------------------- | --------------- | --------------------------------------------------------------- |
| `joinRoom`                | client → server | Join a room with `{ roomId, userName, state, ydocStateVector }` |
| `roomMembers`             | server → client | Member list, room state and Yjs state, sent to the joining user |
| `userJoined` / `userLeft` | server → room   | Presence updates                                                |
| `roomError`               | server → client | For example `ROOM_FULL`                                         |
| `outputUpdate`            | server → room   | Broadcast execution results                                     |
| `leaveRoom`               | client → server | Leave a room                                                    |

Cursor, Yjs, stdin and editor-setting (language and theme) sync use their own handlers in `server/src/sockets/`.

## Security Notes

- User code runs only inside Docker containers with the restrictions above. The server needs access to the Docker daemon, so run it on a host you trust and avoid exposing the Docker socket elsewhere.
- Room state lives **in server memory**. Restarting the server clears all rooms.
- There is no authentication. Anyone with a room ID can join (up to 4 users).
- For production, consider additional isolation (gVisor or Firecracker, dedicated execution hosts) and per-room rate limiting.

## Known Issues

- **File-name casing.** Several `require` calls use different casing than the files on disk, for example `./docker/ImageManager` vs `imageManager.js`, and `./CodeRunner`, `./LanguageConfig` and `./VolumeManager` in the `docker/` folder. This works on Windows and macOS but fails on case-sensitive filesystems such as Linux, so you may need to align the names before deploying there.
- MongoDB is connected on startup, but no models are defined yet.

## Roadmap Ideas

- Persistent rooms and snippets (MongoDB)
- Authentication and room passwords
- More languages (Go, Rust, TypeScript)
- Terminal-style interactive stdin
- Docker Compose setup for one-command startup

## License

ISC. Author: Gautam Thakur.
