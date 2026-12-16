# Kunskapslogg

## Week 45 - Serverless Image Processing and Azure Functions (M7)

**Course goal:** Cloud 2

### What I have understood

This week I worked on M7, which focused on moving image processing out of the main API and into Azure Functions. The purpose was to prevent image processing from blocking other requests in the application. 

We implemented the HTTP-triggered function `process-image` in the `functions/` directory. The API communicates with it using `IMAGE_FUNCTION_URL`, and the function key is provided through the environment variable `IMAGE_FUNCTION_KEY`. I learned why secrets must be kept outside the source code and why the function key should never be exposed to the client or committed to the repository.

Another important part of M7 was measuring the performance before and after the change. The maximum response time for the health endpoint under load went from **4,524 ms before** to **231 ms after** moving image processing out of the API. This helped me understand that the main improvement was not that an individual image was processed faster, but that the rest of the application could respond much faster while image processing was happening.

We also deployed the function to Azure Functions using a separate GitHub Actions job called `Deploy → Azure Functions`. I learned that deploying the function separately from the API makes it possible to maintain and deploy the two parts independently. 

One issue we had to investigate was the cold-start measurement. The test file was originally located inside `functions/src/`, which meant that Azure Functions could load it as part of the application. The test changed the module-level cold-start state before real requests were made. We moved the test file to `functions/test/` and updated the GitHub Actions deployment configuration to respect `.funcignore`. This was important because the local Azure Functions publishing command and the GitHub Actions deployment did not handle excluded files in exactly the same way.

After fixing this, we performed a new cold-start measurement after 25 minutes without requests. The first request took approximately **1,045 ms** and returned `coldStart: true`. The second request took approximately **229 ms** and returned `coldStart: false`. Both requests reached the same instance. This gave us a confirmed measurement of the cold-start behaviour in the deployed Azure Function App.

I also tested the deployed function directly using `curl`. At first, I received a `401 Unauthorized` response because I had not replaced the placeholder with the actual function key. I learned where to find the function-specific key in Azure Portal and how to send it in the `x-functions-key` header. After using the correct key, the function returned `200 OK` and generated four image variants. 

I also added a collaborator to the Azure Portal so that the other team member could access and work with the Azure resources when I was not available. This made it easier to share responsibility for the cloud environment instead of having access dependent on only one person.


### Where it can be seen in my work

- `functions/src/process-image.js`
- `functions/test/process-image.test.js`
- `.github/workflows/ci.yml`
- `docs/decisions/serverless.md`
- `infra/azure/staging.yaml`

**Relevant pull requests:**

- PR #149 – Fix Azure Functions deployment and cold-start test configuration
- PR #150 – Record confirmed cold-start measurement

### What I still need to understand

I want to understand Azure Functions scaling and concurrency in more depth, especially how Azure decides when to start additional instances and how requests are distributed between them.

I also want to learn more about cold starts and the different ways to reduce their impact.

### Aiming for VG

No.