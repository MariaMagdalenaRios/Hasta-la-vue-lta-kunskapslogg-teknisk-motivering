# Kunskapslogg

## Week 47 – Headless CMS and Contentful

**Course goal:** Fullstack 18 – Integrating and working with a headless CMS in a fullstack project.

### What I have understood

This week Negar and I worked together on moving guide content from PostgreSQL to Contentful. My contributions focused on displaying Contentful guide content and notices, implementing rich-text rendering and editor previews, configuring the webhook and staging secrets, and improving retry behavior when Contentful is unavailable.

I learned what a headless CMS is and how it allows editors to update content without asking a developer to change the code or deploy the application.

I worked with sending the authentication token with GraphQL requests and allowing editors to preview unpublished notices. I also learned why regular members must not be able to access draft content. The role check in the GraphQL API was implemented as part of the team work.

Another thing I learned was how to render rich text as structured data instead of using raw HTML with `v-html`. This makes the content safer because text, links, bold text and italic text are rendered as normal elements.

I also learned how the webhook clears the CMS cache when an editor publishes new content. I worked with the staging secrets script to make sure the Contentful keys are handled safely.

As a team, we created the Contentful content model and migrated the guides from the database. I also learned why unpublished guides should not be visible to readers.

### Where it can be seen in my work

**My contributions:**
- PR#173 – Rich-text notices, editor preview and authentication token in GraphQL requests.
- PR#176 – Displaying guide content from Contentful and rendering rich text safely without `v-html`.
- PR#178 – Webhook, webhook tests and staging secrets script.
- PR#179 – Retry backoff when a Contentful guide fetch fails.
- `client/src/urql.ts` – Sending the authentication token with GraphQL requests.
- `client/src/components/RichText.vue` – Rendering rich text safely.
- `client/src/components/NoticeList.vue` – Displaying notices.
- `client/src/views/HomeView.vue` – Showing notices and allowing editors to preview drafts.
- `client/src/views/GuideDetailView.vue` – Displaying guide content from Contentful.

**Team contributions:**
- PR#171 – Checking editor permissions for draft notices.
- PR#174 and#175 – Content model and guide migration.
- `infra/azure/cms-till-staging.sh` – Configuring Contentful secrets in Azure staging.

### What I still need to understand

I want to understand the Contentful content model and migration process better. I also want to learn more about API limits, errors and how retry behavior works when the CMS is unavailable.

I would also like to understand the difference between references and slugs when connecting content in Contentful, and how caching affects when published changes become visible.

### Aiming for VG

No.