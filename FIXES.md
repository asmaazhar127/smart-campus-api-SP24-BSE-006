# Fixes

## Bug 1: App crashed on startup

- File: src/models/ServiceRequest.js
- Why it happened: A comma was missing after the `priority` field, so the file was a syntax error and `npm start`, `npm test` and `npm run lint` all failed.
- Fix: Added the missing comma.

## Bug 2: Students could use administrator routes

- File: src/middleware/auth.js
- Why it happened: `requireAdmin` used `=` instead of `===`, which made every logged-in user an admin and always passed the check.
- Fix: Changed the condition to `req.user.role === 'admin'`.

## Bug 3: Requests could skip workflow steps

- File: src/utils/workflow.js
- Why it happened: `canTransition` accepted any later status (`next > current`), so a request could jump from `Submitted` straight to `Closed`.
- Fix: Only the immediately following status is now allowed (`next === current + 1`).

## Bug 4: Students could read other students' requests

- File: src/routes/requests.js
- Why it happened: `GET /api/requests/:id` had no ownership check, unlike the edit and delete routes.
- Fix: Added the `isOwnerOrAdmin` check, which returns 403 to other students.

## Bug 5: Unresolved statistics counted Closed requests

- File: src/routes/requests.js
- Why it happened: The query excluded only `Resolved`, so `Closed` requests were counted as unresolved.
- Fix: The query now matches only the open statuses: `Submitted`, `Assigned` and `In Progress`.

## Bug 6: Password hashes were returned in responses

- File: src/models/User.js
- Why it happened: The register, login and me routes send the whole user document, which included the `password` hash.
- Fix: Added a `toJSON` transform that removes `password` from every serialized user.

## Bug 7: Errors leaked stack traces and bad input returned 500

- File: src/middleware/errorHandler.js
- Why it happened: The handler sent `err.stack` to clients and did not translate Mongoose errors, so an invalid id or a too-long description returned 500.
- Fix: Removed the stack from responses, mapped invalid ids and validation errors to 400 and duplicate keys to 409, and hid internal messages on 500.

## Warning: Duplicate schema index on email

- File: src/models/User.js
- Why it happened: The email index was declared twice, with `unique: true` and again with `userSchema.index()`, so Mongoose warned at startup.
- Fix: Removed the extra `userSchema.index()` call; `unique: true` still creates the unique index.
