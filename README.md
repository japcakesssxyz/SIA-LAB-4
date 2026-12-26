# SIA 1 - Laboratory Activity #4

**Full-Stack Integration with Database, Pub/Sub, and Admin User Management**

## Submission Contents

| Item | Location |
|---|---|
| Source code | `server.js`, `package.json`, `public/` |
| Environment configuration | `.env.example` |
| SQL script | `database.sql` |
| API test collection | `talend-collection.json` |
| Lab sheet | `SIA-Laboratory-Activity4.docx` |
| Answered lab sheet | `SIA-Laboratory-Activity4-answered-Atencio.docx` |
| Screenshots | `screenshots/` |

## API Endpoints

Protected routes require a JWT in the `Authorization: Bearer <token>` header.

| Method | Route | Access | Description |
|---|---|---|---|
| `POST` | `/api/register` | Public | Registers a user with the fixed `user` role |
| `POST` | `/api/login` | Public | Authenticates a user, creates a login-log entry, and returns a JWT |
| `PUT` | `/api/profile` | Authenticated user | Updates the signed-in user's profile and optionally password |
| `GET` | `/api/users` | Admin | Lists users |
| `PUT` | `/api/users/:id` | Admin | Updates a user's name, email, and role |
| `DELETE` | `/api/users/:id` | Admin | Deletes a user; an administrator cannot delete their own account |
| `POST` | `/api/broadcast` | Admin | Creates and publishes an announcement |
| `GET` | `/api/announcements` | Authenticated user | Lists recent announcements |
| `DELETE` | `/api/announcements/:id` | Admin | Deletes an announcement and publishes a removal event |

## Tech Stack

- Node.js
- Express
- MySQL
- Redis Pub/Sub
- Socket.IO
- JSON Web Tokens (JWT)
- bcrypt
- dotenv
- HTML, CSS, and JavaScript
- Talend API Tester
