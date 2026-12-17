# Kunskapslogg

## Week 48 – Performance and rendering

**Course goals:** Fullstack 6 – Rendering and performance. Fullstack 7 – Structure and scalability.

### What I have understood

This week, I used Lighthouse again, but for a different purpose. In an earlier assignment, I used it to check accessibility problems on a website. This time, I used it to check how fast our Utpost application loads.

I worked on adding the Lighthouse performance check to our GitHub Actions pipeline. This means that every pull request is checked for performance problems. I also worked with setting limits so that the pipeline can warn us or stop a merge if the application becomes too slow.

Before making changes, we measured the performance of our pages. The results showed that images were not a problem because they were 0 kB on the pages we tested. Instead, we found that the main heading on the start page was waiting for the GraphQL query before it appeared.

I changed the code so the heading could appear earlier, without waiting for GraphQL. This helped me understand how the order in which things appear on a page can affect loading speed.

I also worked on adding gzip compression in nginx for JavaScript, CSS and JSON files. This makes the files smaller when they are sent to the browser, which can help the pages load faster.

### Where it can be seen in my work

**My contributions:**
- PR#191 – Added the Performance job and Lighthouse budget to GitHub Actions.
- PR#192 – Changed the start page so the main heading renders without waiting for GraphQL.
- PR#193 – Added gzip compression for JavaScript, CSS and JSON in nginx.

**Other M10 work:**
- PR#190 – Lighthouse measurement script and performance baseline, created by Negar.

### What I still need to understand

I want to understand Lighthouse measurements better, especially LCP and how the browser decides which element is the largest contentful element.

I also want to learn more about compression, caching and how network requests affect loading times. I would like to understand the differences between CSR, SSR and SSG and how to choose the best option for different applications.

### Aiming for VG

No.
