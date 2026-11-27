# Build, fix, and publish a website

## Worked example · Bakery catalogue

Run this as a short guided build before Step 3. Use the same brief and media files for everyone so learners can compare their finished pages. Use the exercise business name, Zara Bakery, and a fixed section order: a welcome section with a “Lihat Menu” button, a three-item bakery catalogue, then a section with a short video and an audio clip. Use Bahasa Melayu by default with an English switch. The main button scrolls to the catalogue.

Before class, prepare one shared ZIP with media you can distribute. Include a wide banner photo, one primary photo for each of the three products, one alternate photo for at least one product, a short MP4, and a short MP3. Add a source note and provide a working reference build for learners to compare against. Use the same filenames in the lesson and the pack, or supply a filename-to-section list with the pack.

Use the [class bakery photos](../assets/bakery-photos/README.md) and include the [class bakery icons](../assets/icons/README.md) in that pack. Use the loaf icon beside “Lihat Menu” so learners can see how a local icon is added to a working button.

1. Have the learner extract the media pack. Give them the preset brief above as a single copyable prompt, with the exact filenames and what goes where.
2. Generate a single `index.html` that links to those local files. Have the learner save it beside the media and open it in a browser.
3. Add a short fade-in, hover feedback, and a crossfade to the alternate product photo using the motion guidance in Step 6. Use native video and audio controls and start playback only on request.
4. Have the learner test the menu button, language switch, image swap and touch controls, video, and audio. Compare with the reference build, then return to their own project at Step 3.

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

Checkpoint for the learner: Approve the image list and any placeholders, then wait for Step 6. In Step 5, ask for approval only.

## Step 6 · Build and preview

Add the agreed section order, main button, and visual choices from Step 3 to the prompt from Step 2. Ask ChatGPT in the same Project chat to create a downloadable website ZIP with `index.html` at the top level and any accessible logo and photo files included. Use relative paths for included assets. Try retrieving the approved stock files when the chat's tools allow it.

If approved photos can't be bundled, keep the first preview usable. Use direct image URLs only if the host permits embedding and the URLs can be verified to load. Otherwise, show styled placeholders and keep the product names and details visible. List which images were bundled, linked, or replaced. If the learner wants a self-contained ZIP with every photo, give the exact source link and expected filename for each missing file. They can download those originals and place them in the extracted website folder at the paths you specify.

Have the learner download and extract the ZIP, then open `index.html` in a browser. If file generation or downloads are unavailable, give them the HTML to save as `index.html` and help them put it beside their original images in one website folder. Take a screenshot of the first version for comparison.

Checkpoint for the learner: Confirm the logo or wordmark and any photos display, then test the main link or button.

### Motion and product photos

Choose a small, consistent set of icons that matches the business, such as a loaf for the menu, a pin for directions, and a bag for pickup. Use a simple local SVG for a custom icon when it helps identify the action. Pair unfamiliar icons with visible labels, hide decorative icons from screen readers, and give icon-only controls an accessible name.

Use brief CSS hover and keyboard focus feedback on buttons and links. Fade in the heading and selected sections once, and keep content visible if scripts fail. Respect reduced-motion preferences by showing content immediately and making photo changes instant.

If a product has a second photo, crossfade to it on hover and keep both photos the same size so the card stays in place. Offer a labelled “View alternate photo” button for touch and keyboard users. Keep the primary photo visible when only one photo is available. Test the hover effect with a mouse, the button with a keyboard or touchscreen, and the page with reduced motion enabled.

### Customer-facing copy and functionality

Write the site as the business's public website, using the business name and the facts the learner supplied. Remove template and classroom labels such as “demo,” “prototype,” “sample,” and “AI-generated” from page copy. Keep image source and replacement notes in the handoff, outside the public page. Use stock images as general illustrations, with accurate alt text and no claim that they show the business's actual products, team, or premises.

Use working links and buttons for the actions the business offers. Use confirmed contact details, prices, and hours. If a detail or integration is missing, omit the affected claim or use a working alternative such as a link to the menu. Before publishing, test the main action, navigation, and language switch if included.

### Install and try Impeccable

After saving the first ZIP and a screenshot, open Plugins in ChatGPT, search for Impeccable, and select Install if available. Open a new chat in the same Project, type `@`, and select Impeccable if it appears. Share the first preview and ask for one specific improvement, such as making the main button easier to find on a phone. Apply the change to a copy and compare it with the first preview.

If the plugin is unavailable on your account, ask regular ChatGPT for the same design review or follow the [coding-agent walkthrough](../README.md#optional-design-skill-practice).

## Step 7 · Customize and fix a bug

Have the learner customize one visible element. For debugging practice, use a link that points to the wrong section. Ask the learner to describe what they expected and what happened, apply the fix, and retest in the browser.

Checkpoint for the learner: Show the customization and verify that the link reaches the intended section.

## Step 8 · Publish and update

Have the learner upload the website folder with Netlify Drop. After verifying the public URL, make another visible change and upload the updated folder from the existing site's Deploys page.

Checkpoint for the learner: Open the same public URL and verify that it shows the updated version.
