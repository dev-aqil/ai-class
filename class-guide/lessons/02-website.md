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

Ask whether the learner has photos of their products, premises, or team that they can publish. Let them attach original photos directly in the current chat and say which product each photo shows. They can paste screenshots to communicate a visual idea and keep the original files for the website. Have them leave downloads in Downloads for now.

If they need more photos, offer to pick stock photos for them, let them browse, or go ahead with the photos they have. Use these sources:

- [Pexels photos](https://www.pexels.com/) · [Pexels license](https://www.pexels.com/license/)
- [Unsplash photos](https://unsplash.com/) · [Unsplash license](https://unsplash.com/license/)
- [Pixabay photos](https://pixabay.com/photos/) · [Pixabay license](https://pixabay.com/service/license-summary/)

If the learner says “Pick for me,” use the approved outline and the full product list to find the images yourself. Ask for the product names in one message if the list is missing. Use any business photos the learner already provided, then source one suitable image for every remaining product and any other image slots in the approved layout, such as the top banner. Work through larger catalogues by category and keep going until every slot has an image or is marked as needing one. Give the learner one list of selections with the exact source page and placement for each image.

Open each stock photo's source page and check that its free-use terms cover the intended website use. Skip paid results and favor photos without recognizable people or third-party logos. If no suitable image is available for a product, use a neutral placeholder or ask for a real product photo. If browsing is unavailable, continue with the learner's own photos and agreed placeholders.

Keep the photo's source link. Use stock photos as general illustrations and avoid presenting them as the learner's actual products, team, or premises.

Checkpoint for the learner: Approve the image list and any placeholders, then wait for Step 6. In Step 5, ask for approval only. Skip download tasks and download checklists. In Step 6, try retrieving the approved images before asking the learner to download and attach only the specific files the chat couldn't retrieve.

## Step 6 · Build and preview

Add the agreed section order, main button, and visual choices from Step 3 to the prompt from Step 2. Ask ChatGPT in the same Project chat to create a downloadable website ZIP with `index.html` at the top level and the logo and photos included. Use relative paths for included assets. Include the learner's original photos if accessible, and retrieve the selected stock files when the chat's tools can do so. For missing assets, ask only for the files still needed or use an agreed placeholder or text wordmark. List any substitutions when delivering the ZIP.

Have the learner download and extract the ZIP, then open `index.html` in a browser. If file generation or downloads are unavailable, give them the HTML to save as `index.html` and help them put it beside their original images in one website folder. Take a screenshot of the first version for comparison.

Checkpoint for the learner: Confirm the logo or wordmark and any photos display, then test the main link or button.

Optional design practice after the first preview. If you have a supported coding agent, follow the [skill installation walkthrough](../README.md#optional-design-skill-practice) to install a skill yourself and test it on a copy. In regular ChatGPT, share a screenshot or describe what you see, then ask: “What single change would make the main action easier to find on a phone? Explain why, and show me how to make that change.” Preview the result before deciding whether to keep it.

## Step 7 · Customize and fix a bug

Have the learner customize one visible element. For debugging practice, use a link that points to the wrong section. Ask the learner to describe what they expected and what happened, apply the fix, and retest in the browser.

Checkpoint for the learner: Show the customization and verify that the link reaches the intended section.

## Step 8 · Publish and update

Have the learner upload the website folder with Netlify Drop. After verifying the public URL, make another visible change and upload the updated folder from the existing site's Deploys page.

Checkpoint for the learner: Open the same public URL and verify that it shows the updated version.
