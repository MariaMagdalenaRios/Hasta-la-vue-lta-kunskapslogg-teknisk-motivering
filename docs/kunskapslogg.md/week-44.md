# Kunskapslogg

## Week 44 – Cloud Deployment and Azure (M6)

**Course goal:** Fullstack 4

### What I have understood

This week I worked just with Negar on the M6 tasks.We were only two people actively working on the assignment, which meant that we had to divide the responsibilities and manage several parts of the work between us.

The assignment was submitted late because of miscommunication within the group. This affected the coordination and distribution of tasks, and we needed additional time to organize and complete the remaining work.
We collaborated on preparing the Utpost application for cloud deployment, configuring Azure staging, and documenting our hosting and deployment decisions.

We updated the API to read configuration from `process.env` and changed the Nginx configuration to use a template with `API_UPSTREAM`. This makes it possible to use different API addresses in Docker Compose and Azure while keeping the same client image.

During this week, the repository ownership was also transferred to me. Because of this change, I had additional responsibility for reviewing and updating the project's README and documentation to make sure that they reflected the current project structure, deployment configuration, and hosting setup. This required extra work alongside the technical M6 tasks.

I learned the importance of keeping secrets outside the source code. The `JWT_SECRET` was moved to an environment variable and rotated because a secret that has previously been committed should no longer be trusted.

Another important part of the week was Docker startup configuration. We introduced `boot.js` to handle database initialization before the API starts. This includes checking whether the database is empty, seeding it when necessary, and running the required migration.

I also learned how to deploy an application using Azure Container Apps and GitHub Actions. Together with Negar, I worked on the Azure staging and deployment-related tasks. We configured the API and client images in GHCR, deployed them to Azure, and worked on the Deploy job in the CI/CD pipeline. The deployment uses OIDC authentication instead of storing Azure login credentials as GitHub secrets.

The `/api/health` endpoint was also updated to return the running commit SHA. This makes it possible to verify that the version deployed in Azure matches the commit on `main`.


### Where it can be seen in my work

- `api/src/config.js`
- `api/src/boot.js`
- `infra/azure/staging.yaml`
- `.github/workflows/ci.yml`
- `README.md`
- `docs/decisions/hosting.md`
- `docs/pipeline.md`

**Relevant pull requests:**

- PR #113 – Add Docker deployment and staging configuration
- PR #115 – Deploy Azure staging environment
- PR #132 – Fix Azure staging log migration
- PR #136 – Verify deployed SHA and smoke-test GraphQL in Azure deploy
- PR #137 – Document Azure hosting and deployment pipeline 

### What I still need to understand

I want to understand Azure Container Apps and its infrastructure configuration more deeply, especially how containers communicate with each other and how scaling to zero affects application availability.

I also want to understand OIDC authentication better.

### Aiming for VG

No.