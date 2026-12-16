# Week 43 – GraphQL Performance and Integration Testing

**Course goals:** Fullstack 5 · Cloud 3

### What I have understood

**Fullstack 5:**

During M5, I learned more about GraphQL performance, especially the N+1 problem and how DataLoader can help reduce unnecessary database queries.

Before implementing DataLoader, we measured how many database queries our heaviest GraphQL query generated. The baseline was 138 SQL executions when fetching 50 tours. The breakdown was 1 tour query, 50 user queries, 37 guide queries and 50 photo-count queries.


Another important part was GraphQL Codegen, which generates TypeScript types from the API schema and the queries used in the client. This makes it easier to keep the frontend and backend consistent.

**Cloud 3:**

During M5, I learned more about integration testing and how tests can be included directly in the CI/CD pipeline.

We extended the pipeline with an Integration job that runs tests against the API using PostgreSQL and MongoDB. This is important because frontend tests that mock GraphQL queries cannot verify that the actual API and database work correctly.

I also learned why database setup is important in automated testing. The databases need to be seeded and the log migration needs to run before the integration tests can execute successfully.

### Where it can be seen in my work

**Fullstack 5:**

My work can be seen in the M5 documentation, particularly the measurement of the GraphQL N+1 problem before DataLoader was implemented.

I created [issue #86 – Measure GraphQL database queries before DataLoader](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/issues/86), which was completed through [PR #96](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/96).

TBefore implementing DataLoader, the GraphQL query fetching 50 tours generated 138 SQL executions. The breakdown was 1 query for tours, 50 for users, 37 for guides and 50 for photo counts. This demonstrated the N+1 query problem and provided a baseline for measuring the improvement after DataLoader.

**Cloud 3:**

I contributed to the final M5 verification and release process through [issue #94 – Verify M5 Definition of Done and create the M5 tag](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/issues/94).

I also participated in reviewing and testing the complete M5 implementation through [issue #95 – Review and test the complete M5 implementation](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/issues/95).

This included checking the DataLoader measurements, generated GraphQL types, migration verification, integration tests and the new Integration job in GitHub Actions.

The final release was prepared by verifying that all four CI jobs passed on `main` before creating the annotated `M5` tag.

### What I still need to understand

**Fullstack 5:**

I want to understand DataLoader more deeply, especially how the batch functions work and how the results need to be returned in the same order as the requested keys.

I also want to understand more about how urql's document cache works.

**Cloud 3:**

I want to understand integration testing better.

I also want to learn more about how GitHub Actions services work and how required status checks protect the main branch.

### Aiming for VG

No.