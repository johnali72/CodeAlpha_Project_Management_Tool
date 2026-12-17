# Task 3 — Project Management Tool

Collaborative project board with project creation, member invitations, task assignment, status columns and task comments.

## Requirements
- Node.js 18 or newer
- npm

## Setup
1. Extract this ZIP.
2. Open a terminal in this project folder.
3. Run `npm install`.
4. Run `npm start`.
5. Open http://localhost:3000

The server creates a local `data.json` file automatically for demo persistence. Do not use the default development setup as-is for production.

## Configuration

Before testing beyond a local demo, set a long random `JWT_SECRET` in your terminal environment. `.env.example` is a reference template; this project does not automatically load `.env` files. The included fallback secret is for local demonstration only.

## Screenshots for your submission

Capture your own screenshots after running the app: the home/dashboard screen, one successful feature workflow, and the relevant result (for example an order, post, task board, or call room). Save them in a `screenshots/` folder in your GitHub repository. Do not use mock screenshots.

## Notes
- This is a learning/demo implementation for the CodeAlpha task.
- Use a strong `JWT_SECRET` environment variable before deployment.
- For production, use HTTPS, a managed database, input validation, rate limiting, secure cookie/session handling, backups, and deployment secrets.
### Features
- Create projects and invite registered members by email
- Create tasks with descriptions and assignee labels
- Move tasks between To do, In progress and Done
- Add and view task comments
- JWT demo authentication

