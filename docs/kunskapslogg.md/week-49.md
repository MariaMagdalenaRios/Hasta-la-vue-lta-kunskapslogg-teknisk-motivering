# Kunskapslogg

## Week 49 – AI in the Pipeline

**Course goals:** Fullstack 13 – AI tools. Fullstack 15 – AI-generated code.

### What I have understood

This was a shorter week with smaller tasks. Negar completed almost all the practical work on her own. I was on leave after giving birth, so I did not take part in the implementation.

I caught up with Negar to understand what she had done and what the work was about. I also read the assignment and the project files.

I understood that AI can help developers review code and suggest improvements, but its comments are not always correct. Developers must check the suggestions and decide whether they are useful.

I also learned why AI-generated code needs to be reviewed and adapted to the existing project. AI does not always know how the application works or which components and data already exist.

Another important part was security. The AI review can read code and write comments, but it should not be able to approve or merge pull requests. The API key must also be stored safely as a GitHub secret.

### Where it can be seen in the work

- `.github/workflows/ai-review.yml`
- `scripts/ai-review.mjs`
- `docs/ai-in-pipeline.md`
- `docs/decisions/ai-granskning.md`
- The generated Vue component and its pull request

### What I still need to understand

I want to learn more about how AI code reviews work in practice and how to recognise when an AI suggestion is wrong. I would also like to try generating and adapting a Vue component myself.

### Aiming for VG

No.