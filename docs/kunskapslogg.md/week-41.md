## Week 41 – Docker Compose and Containerisation

**Where:** Team repository, `compose.yaml`, Dockerfiles and API health route.

**What I learned:**

I learned how Docker Compose brings multiple services together and how they communicate through service names on the Compose network. I also learned why health checks and service dependencies are important when the API relies on databases being ready before it starts.

Using one Compose file makes it easier to start the whole application consistently instead of managing each service separately.

**What I worked on:**

I worked on Issue #54, *Compose.yaml with four services*, and created PR #67, *Configure Docker Compose with four services*. 

My work included configuring Docker Compose to run four services:

- PostgreSQL
- MongoDB
- API
- Client

I added health checks for both databases and configured the API to wait until they were healthy before starting. I also configured `DATABASE_URL` and `MONGO_URL` to use the Docker Compose service names instead of `localhost`.

Other changes included:

- Adding Dockerfiles for the API and client, using the repository root as the build context.
- Adding a root `.dockerignore`.
- Removing the old `docker-compose.dev.yml`.
- Updating the API health route to report both PostgreSQL and MongoDB connection statuses.

I validated the Compose configuration and checked that both databases became healthy, the health endpoint returned HTTP 200 with both database statuses set to `ok`, the guides and tours API endpoints returned data, and the client responded on port 3001.

PR #67 passed both checks and was merged into `main`.

**What I still need to understand:**

I want to become more confident troubleshooting Docker networking, health checks and service dependencies.

**Aiming VG:** 

No.
