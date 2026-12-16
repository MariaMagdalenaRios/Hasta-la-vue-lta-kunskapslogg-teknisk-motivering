# Week 42 – GraphQL API and CI/CD Image Pipeline

**Course goals:** Fullstack 5 · Cloud 3

### What I have understood

**Fullstack 5:**

During M4, I learned about GraphQL and how it differs from REST. GraphQL allows the client to request exactly the fields it needs through a single query, instead of relying on predefined REST endpoints that may return more data than necessary.

I worked with the implementation of a GraphQL API using GraphQL Yoga. I gained a better understanding of schemas, queries, mutations and resolvers.

Something important I learned is that the GraphQL schema acts as a contract between the API and the client. It is also important to consider which fields should be exposed, especially when working with user data. For example, sensitive information such as `password_hash` should never be exposed through the API.

**Cloud 3:**

During M4, I learned about how Docker images can be built and published automatically through GitHub Actions.

I worked with extending our CI/CD pipeline so that both the API and frontend images could be built and published to GitHub Container Registry (GHCR). I also learned why multi-stage builds are useful: Node.js and the development dependencies are only needed during the build stage, while the final frontend image only needs nginx and the built files.

Another thing I learned was how important permissions are in CI/CD workflows. For example, the `packages: write` permission should only be given to the job that needs to publish images. We also need to ensure that images are only published from `main`, while pull requests can still build the images without publishing them.

### Where it can be seen in my work

**Fullstack 5:**

The GraphQL API implementation can be seen in `api/src/graphql/`, including the schema, resolvers and server configuration. The API is exposed through the `/graphql` endpoint alongside the existing REST API.

My work is documented in [issue #70 – Implement GraphQL API v1](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/issues/70), which was completed and merged through [PR #79](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/79).

**Cloud 3:**

The CI/CD image pipeline can be seen in `.github/workflows/ci.yml`, where the Image job builds and publishes the API and frontend Docker images to GHCR.

My work is documented in [issue #75 – Add CI/CD Image Build and Publish Pipeline](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/issues/75), merged through [PR #84](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/84).

I also worked on preparing the M4 release by creating and pushing the annotated `M4` Git tag after verifying that the pipeline on `main` was successful.

The release work can be seen in issue #77.

### What I still need to understand

**Fullstack 5:**

I want to understand more about GraphQL performance, especially the N+1 problem.

I also want to understand more about how GraphQL handles errors and partial responses, particularly why an API can return HTTP 200 even when the response contains errors.

**Cloud 3:**

I want to understand more about Docker image optimization.

I also want to learn more about how GitHub Actions permissions and branch protection rules work together, especially how required status checks prevent changes from being merged when the pipeline fails.

### Aiming for VG

No.

