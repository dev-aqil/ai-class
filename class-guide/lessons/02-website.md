# Build, fix, and publish a website

## Step 3 · Plan the page design

Use the revised website prompt from Step 2. Ask the learner to paste it into the class chat if it is missing. Confirm what visitors should do first and ask whether the learner already has a layout in mind. If they are unsure, share two or three examples relevant to their business and point out one feature to look at on each site:

- [Levain Bakery](https://levainbakery.com/) for a featured products section and links to pickup and locations.
- [Taskrabbit](https://www.taskrabbit.com/) for a clear opening headline and a list of service categories.
- [The Bouqs Co.](https://bouqs.com/) for a seasonal feature with a clear shopping button.

Ask the learner to screenshot one or two sections they like and upload them with a short note, such as “I like the product cards and want three for my best sellers.” If uploading is unavailable, ask for the page link and a short description. Use the selected features as inspiration for an original layout with the learner's own branding, text, and images.

Propose a short outline showing the sections in order and the main button. For a bakery, that could be an opening section with a “View Menu” button, featured items, and a location and hours section.

Checkpoint for the learner: Approve the section order and main button.

## Step 4 · Choose or create a logo

Ask if the learner already has a logo they can publish. If they do, use it. Otherwise, ask for the business name and preferred style, then help them create a simple logo in ChatGPT. If image generation is unavailable, use a styled text wordmark in the page.

Checkpoint for the learner: Choose a logo file or agree on a text wordmark.

## Step 5 · Select business or stock photos

Ask whether the learner has photos of their products, premises, or team that they can publish. If they have none, offer to pick a photo for them or let them browse these sources:

- [Pexels photos](https://www.pexels.com/) · [Pexels license](https://www.pexels.com/license/)
- [Unsplash photos](https://unsplash.com/) · [Unsplash license](https://unsplash.com/license/)
- [Pixabay photos](https://pixabay.com/photos/) · [Pixabay license](https://pixabay.com/service/license-summary/)

If the learner says “Pick for me,” search these sites for one suitable photo and open its source page to check that it is covered by the free-use license for the intended website use. Skip paid results and favor photos without recognizable people or third-party logos. Give the learner the exact photo page, where it will go, and a suggested filename so they can download it without browsing a shortlist. If browsing is unavailable, offer to build the first preview without a photo and add one later.

Keep the photo's source link. Use stock photos as general illustrations and avoid presenting them as the learner's actual products, team, or premises.

Checkpoint for the learner: Save the selected photos or decide to proceed without them.

## Step 6 · Build and preview

Add the agreed section order, main button, and visual choices from Step 3 to the prompt from Step 2. Use it to create a one-page website in a single `index.html` file. Save any logo or photo files in an `images/` folder beside it. Give ChatGPT the exact filenames so the HTML can use relative paths such as `images/bakery.jpg`. Open the page locally in a browser and take a screenshot of the first version for comparison.

Checkpoint for the learner: Confirm the logo or wordmark and any photos display, then test the main link or button.

Optional design practice after the first preview. If you have a supported coding agent, follow the [skill installation walkthrough](../README.md#optional-design-skill-practice) to install a skill yourself and test it on a copy. In regular ChatGPT, share a screenshot or describe what you see, then ask: “What single change would make the main action easier to find on a phone? Explain why, and show me how to make that change.” Preview the result before deciding whether to keep it.

## Step 7 · Customize and fix a bug

Have the learner customize one visible element. For debugging practice, use a link that points to the wrong section. Ask the learner to describe what they expected and what happened, apply the fix, and retest in the browser.

Checkpoint for the learner: Show the customization and verify that the link reaches the intended section.

## Step 8 · Publish and update

Have the learner upload the website folder with Netlify Drop. After verifying the public URL, make another visible change and upload the updated folder from the existing site's Deploys page.

Checkpoint for the learner: Open the same public URL and verify that it shows the updated version.
