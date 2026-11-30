# My Personal Tutor — Class XII CS & IP

A responsive, browser-based self-learning portal for CBSE Class XII Computer Science (083) and Informatics Practices (065).

## Features
- Separate, topic-wise CS and IP syllabus maps.
- Dedicated Python and SQL practice paths.
- Concept summaries and worked examples for key programming topics.
- Short diagnostic checks with instant explanations.
- **Adaptive tutor:** a 10-question diagnostic selects the next topic using current mastery and prior exposure.
- **Mastery tracking:** topic-level mastery estimates, streaks, question levels and recurring misconception tags.
- **Personalised revision report:** prioritises topics below the mastery threshold and links back to lessons.
- Topic completion checklist, quiz scores and progress dashboard.
- Student progress is stored locally in the browser using localStorage; no account or server is required.

## Run locally
Open `index.html` in a modern browser. No build step or external dependencies are required.

## Publish with GitHub Pages
In the repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select **main** and **/(root)**, then save. The expected site address is:

https://amityerpude-blip.github.io/mypersonaltutor-/

## Curriculum references
The topic map follows the official CBSE 2026–27 Class XII curriculum:
- Computer Science (083): https://cbseacademic.nic.in/web_material/CurriculumMain27/SecPart2/Computer_Science_SecP2_2026-27.pdf
- Informatics Practices (065): https://cbseacademic.nic.in/web_material/CurriculumMain27/SecPart2/Informatics_Practices_SecP2_2026-27.pdf

## Adaptive engine: current implementation and limitations
The current adaptive tutor is a **transparent, rule-based adaptive learning engine**, not a connected generative LLM. It:
1. Selects diagnostic questions from a curated question bank, prioritising unseen and lower-mastery topics.
2. Updates a topic mastery estimate with **Bayesian Knowledge Tracing (BKT)** after each response, using estimated prior knowledge, guess, slip and learning probabilities.
3. Tags incorrect responses with a likely misconception.
4. Uses mastery and error history to recommend revision topics and question level.
5. Stores the learning profile in the student's browser only.

The BKT parameters are initial educational defaults and should be calibrated against real student response data before research-grade evaluation. This implementation deliberately does not put an AI provider API key in public client-side JavaScript. To add conversational LLM explanations or dynamically generated questions, deploy a secure server/API endpoint, keep the provider key on that server, validate requests, and send only the minimum student data required. The browser-only version remains usable without that service.

## Important notes
- Progress is local to the browser/device and is not synchronised between devices.
- The question bank is a starter diagnostic set, not a complete CBSE question bank or a substitute for teacher assessment.
- Mastery percentages are learning indicators based on this limited question bank, not formal grades or a validated psychometric measurement.
- Students should use the current CBSE curriculum and prescribed learning materials as the final authority.
