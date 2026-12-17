# Kunskapslogg

## Week 46 – API Security, Authentication and Validation

**Course goal:** Fullstack 8 (Part 2)

### What I have understood

This week I learned how to make the Utpost application more secure. I personally worked on frontend authentication and API authentication and authorization.

I learned that checking if a user is logged in only on the frontend is not enough. The backend also needs to check if the user has permission. For example, users should only be able to delete their own tours, while editors can delete other users' tours. I also learned the difference between HTTP 401 and 403 errors.

I also learned how Pinia can manage login information and why tokens should be stored in memory instead of localStorage. I learned how to protect pages so users who are not logged in are sent to the login page.

As part of the team work, I also learned about server-side validation and security scanning. These help prevent incorrect data and find security problems.

### Where it can be seen in my work

- Frontend authentication – my PR #154.
- API authentication, authorization and security tests – my PR #155.
- Validation and guide authorization – team PR #156.
- Security scanning – team PR #167.
- `api/src/lib/auth.js` – Checking if users are logged in.
- `api/src/routes/tours.js` – Checking tour permissions.
- `client/src/stores/auth.ts` – Managing login information.
- `client/src/lib/token.ts` – Storing tokens in memory.
- `client/src/router/index.js` – Protecting pages.
- `docs/security.md` – Security documentation.

### What I still need to understand

I want to learn more about refresh tokens and httpOnly cookies, and how they help keep users logged in safely.

### Aiming for VG

No.