# Open Career Compass

**An open, private career-exploration tool that Vietnamese students control.**

Live demo: `https://<github-username>.github.io/open-career-compass/` (replace after enabling GitHub Pages)

Open Career Compass helps students aged 13–18 explore what kinds of work they enjoy and which paths are worth looking into. It explains every suggestion and never chooses a career for the student.

## What it does (prototype v0.1)

1. The student rates 30 everyday activities (e.g. "Fix a bicycle", "Explain a lesson to a classmate") from *Not for me* to *Love it*, or marks them *I've never tried this*.
2. The student picks strengths they recognise in themselves (optional).
3. The tool draws a compass rose of six interest areas and, for the strongest areas:
   - shows **which of the student's own answers led to the suggestion**;
   - suggests several study and career paths, plus a path that **combines two areas**;
   - says how **uncertain** the result is (e.g. many activities not yet tried);
   - gives one small thing to try this week and questions to ask a teacher or parent.
4. The student can copy their results or delete all their data in one tap.

Interface in Vietnamese and English.

## Privacy by design

- No account, no phone number, no sign-up.
- No server: answers are stored only in the browser on the student's own device (`localStorage`).
- No analytics, no trackers, no external requests. All code, fonts and images are inside the page.
- Works offline after the first visit (service worker).
- Not linked to any paid service.

## Run it

It is a static page. Open `index.html` in a browser, or serve the folder with any static host (e.g. GitHub Pages). No build step.

## How results are calculated

The prototype uses a transparent rule, not a black-box model:

- Each activity belongs to one of six interest areas, based on the widely used six-area (RIASEC) theory of vocational interests.
- Area score = average rating of the activities the student has tried (0–3, scaled to 0–100), plus 8 points for each strength the student picked in that area (max 100).
- Activities marked *never tried* are excluded and reported as uncertainty.

All questions and texts were written for this project and are **not** taken from any commercial or copyrighted test.

## Roadmap (12 months)

- **Co-design** with students and teachers in 2–3 Vietnamese public schools, including the rules for how data is handled.
- **AI explanation layer**: a small open model that a school can host itself, used to help students reflect in their own words. It explains, it does not decide.
- **Public bias audit** of the suggestions by gender, region and family income.
- **Openly licensed Vietnamese question bank and teacher guide**, plus an install guide so any school can run the tool on its own.

## Licence

- Code: MIT (see `LICENSE`).
- Questions, texts and teacher materials: Creative Commons Attribution 4.0 (CC BY 4.0).

## Authorship

Maintained by Nguyen Thi Hong Nhan. This prototype was built with the help of an AI assistant (Claude); design decisions, content review and the project direction are the maintainer's.
