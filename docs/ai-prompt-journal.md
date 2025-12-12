# AI Prompt Journal — express-capstone-project

This document records prompts used with a generative AI assistant while designing and implementing the project.
Include prompts, the model or tool used, short responses, and reflections.

## Prompt Entry 1
**Date:** 2025-12-07
**Prompt:** "Give me a simple Express.js project structure for a notes API with GET and POST endpoints and a prompt journal document."
**Response summary:** Received layout, sample code for routes and index, recommendation to document prompts in docs/.
**Reflection:** Used the sample to scaffold the project and adapt code to local style.

## Prompt Entry 2
**Date:** 2025-12-07
**Prompt:** "Create a src/notes.js router that validates title and content, returns 400 for missing fields, and assigns incremental ids."
**Response summary:** Provided router implementation that we used (in-memory store).
**Reflection:** Validation is basic but sufficient for assignment; in production replace with DB.

## Prompt Entry 3
**Date:** 2025-12-07
**Prompt:** "Write a toolkit.md document modeled after the example repo with sections: objective, quick summary, setup, minimal example, prompt journal, common issues."
**Response summary:** Generated toolkit.md content used in docs/toolkit.md.
**Reflection:** Documentation now mirrors the expected example structure.

---

## Notes & Next Steps
- For the final submission, consider adding tests (Supertest + Jest) and a small README screenshot.
- If you want persistence, add a simple JSON file DB or SQLite and update NOTES logic.
