# Apply Studio

Apply Studio is a local-first job application assistant I'm building from scratch
to learn Python, browser extensions, and how to use a local language model with Ollama.

The goal is to open a job posting, click **Personalize Resume**, and get a draft
based on my master resume and the job description. I can review the changes,
draft answers to screening questions, autofill supported forms, and track
exactly which resume I submitted.

## Roadmap

- [ ] Build a Python command-line app that captures the company and job title.
- [ ] Save and reopen job records locally.
- [ ] Connect Ollama to suggest resume edits based on a job description.
- [ ] Review changes and export a single-column resume PDF.
- [ ] Draft screening answers using evidence from the master resume.
- [ ] Build a Chrome extension for autofill on one job platform.
- [ ] Track application status and the exact resume version submitted.
- [ ] Add an optional LaTeX editor and PDF preview for manual changes.

## How it will work

1. Open a job posting and personalize a copy of the master resume.
2. Review suggested edits and approve the resume for that job.
3. Autofill profile details and reuse confirmed answers for questions like
   work authorization and sponsorship. Use AI to draft open-ended answers.
4. Review and submit the application, then save its status and resume version.

## Tech stack

- **Python** for the first command-line version and local backend.
- **Ollama** for local AI drafting.
- **HTML, CSS, and JavaScript** for the interface and Chrome extension.

## Project status

Early development. Test data in this repository will use fictional resumes
and application details.
