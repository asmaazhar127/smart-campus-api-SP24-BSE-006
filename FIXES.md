# Fixes

## Bug 1: App would not start

- File: src/models/ServiceRequest.js
- Why it happened: There was a missing comma after the `priority` field, which broke the whole file.
- Fix: I added the comma and the app started running.

## Bug 2: Students could do admin actions

- File: src/middleware/auth.js
- Why it happened: The role check used `=` instead of `===`, so it set the role to admin instead of checking it.
- Fix: I changed it to `===` so only real admins get through.

## Bug 3: Request steps could be skipped

- File: src/utils/workflow.js
- Why it happened: Any later status was accepted, so a new request could go straight to Closed.
- Fix: A request can now only move to the very next status.

## Bug 4: Students could see each other's requests

- File: src/routes/requests.js
- Why it happened: The route for viewing a single request never checked who owned it.
- Fix: I added the owner or admin check, so other students now get a 403.

## Bug 5: Wrong unresolved count

- File: src/routes/requests.js
- Why it happened: Only Resolved requests were left out, so Closed ones were still counted as unresolved.
- Fix: It now counts only Submitted, Assigned and In Progress requests.

## Bug 6: Password hash was visible

- File: src/models/User.js
- Why it happened: The whole user record was sent back in responses, including the password hash.
- Fix: I made the model remove the password before sending user data.

## Bug 7: Errors showed too much and used wrong status codes

- File: src/middleware/errorHandler.js
- Why it happened: The stack trace was sent to the client, and bad input like an invalid id gave a 500 error.
- Fix: I removed the stack trace, returned 400 for bad input and 409 for duplicates, and hid internal error details.

## Warning: Duplicate index on email

- File: src/models/User.js
- Why it happened: The email index was defined twice, so Mongoose showed a warning on startup.
- Fix: I removed the second definition and kept `unique: true`.
