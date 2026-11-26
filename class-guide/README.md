# AI Class Guide

The class runs in regular ChatGPT on the web, with Netlify for hosting.

## Classroom setup

1. Create a private ChatGPT Project.
2. Paste `CLASS-GUIDE.md` into Project settings under Project instructions. Once the lesson materials are ready, add them as project sources.
3. Open a chat in the project and type `Step 1` when the instructor starts the exercise. For another AI assistant, paste the guide and lesson material into a dedicated chat.

## Folder structure

- `CLASS-GUIDE.md` routes learner commands and defines how the AI teaches.
- `lessons/01-prompt-coach.md` covers configuring and testing the 8-Part Prompt Coach.
- `lessons/02-website.md` covers building, customizing, debugging, and publishing the website.

## Optional instructor walkthrough

After learners have shared their references in Step 3 and saved the first working website in Step 6, open that first version in a browser. Keep it as the baseline. Then install one design skill in a coding agent such as Codex CLI and use it on a copy of the page.

- [Impeccable installation](https://github.com/pbakaus/impeccable#installation) for reviewing visual hierarchy, spacing, and responsive behavior.
- [UI UX Pro Max installation](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill#installation) for exploring typography, color, and layout directions.

Follow the upstream instructions for the chosen coding agent in a separate practice project. Verify the skill is available and run it on the bakery page. Show one before-and-after change and connect it to the Step 6 design review. Regular ChatGPT learners can do that review with the prompt in the website lesson.

## Classroom pilot

Before class, use a signed-in Free ChatGPT account to load the guide, trigger the coach from a fresh Project chat, and complete one website publish and update with Netlify.
