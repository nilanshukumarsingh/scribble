# Scribble 🎨

Scribble is a real-time collaborative whiteboard application that allows multiple users to draw, create, and interact on a shared canvas. Users can collaborate in the same room, sketch ideas, draw shapes, add text, and make changes that are synchronized in real time.

## ✨ Features

- **Real-time Collaboration** – Multiple users can work together on a shared canvas.
- **Drawing Tools** – Draw rectangles, circles, ellipses, lines, and freehand sketches.
- **Text Support** – Add text directly to the canvas.
- **Shape Manipulation** – Select, move, and erase shapes.
- **Undo & Redo** – Revert or restore previous drawing actions.
- **Room-based Collaboration** – Join shared rooms and collaborate with others.

## 🛠️ Tech Stack

- React
- TypeScript
- HTML Canvas API
- Socket.IO
- Rough.js

## 🚀 Getting Started

Clone the repository:

```bash
git clone git@github.com:Satyam00915/Scribble.git
cd Scribble
```

Create local environment files from the examples:

```bash
cp server/.env.example server/.env
cp client/.env.example client/.env
```

Install dependencies in each app:

```bash
cd server && npm install
cd ../client && npm install
```

Start the backend in one terminal:

```bash
cd server
npm run build
npm run dev
```

Start the frontend in another terminal:

```bash
cd client
npm run dev
```

The server reads `PORT` from `server/.env`. The client reads `VITE_SOCKET_URL` from `client/.env`; its example points to `http://localhost:5000`.

---

**Scribble** — Turn ideas into sketches, together.
