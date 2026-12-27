# World Chat

A real-time chat room for anyone. Messages, typing indicators and the online list update instantly over WebSockets, and guests can join without an account.

**Live demo:** https://world-chat-kla6.onrender.com

## What it does

- Sends messages to everyone in the room at once over WebSockets
- Shows who is online and who is typing
- Lets people join as a guest or register with a password
- Has three roles: guest, user and admin. Admins can edit and delete any message
- Hides banned words
- Keeps messages in MongoDB, so the chat is still there after a refresh
- Has a light and a dark theme

## Built with

Python, FastAPI, WebSockets, MongoDB Atlas (Motor), JWT, bcrypt, Jinja2 and plain JavaScript.

## Run it on your computer

You need Python 3 and a MongoDB address (a free Atlas cluster is enough).

```bash
git clone https://github.com/IdealAnkit/World_Chat_Real-time_Global_Chat_Application.git
cd World_Chat_Real-time_Global_Chat_Application
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS and Linux
pip install -r requirements.txt
```

Create a file named `.env`:

```
MONGODB_URI=your-mongodb-address
DATABASE_NAME=worldchat
JWT_SECRET=a-long-random-text
```

Start the server and open http://localhost:8000/login

```bash
uvicorn main:app --reload --port 8000
```

To make someone an admin, change `role` to `"admin"` for that person in the `users` collection.

## Where things are

| Path | What is inside |
|---|---|
| `main.py` | Starts the app, serves the pages and the `/health` check |
| `auth/` | Register, sign in, password hashing and role checks |
| `chat/` | WebSocket room, saved messages and the word filter |
| `models.py`, `database.py`, `config.py` | Data shapes, database connection and settings |
| `templates/`, `static/` | The pages and their styles |

Made by [Ankit Kumar](https://idealankit.me).
