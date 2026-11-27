# Build and test an 8-Part Prompt Coach

## Step 1

Have the learner personalize the starter instructions below, for example by choosing a default language or adding a preference for concise prompts. Once they choose, give one setup sentence: “Copy the entire block below, paste it at the end of your Project instructions, and save.”

Output one plain-text code block that includes the heading, the trigger, and the complete personalized prompt ready to paste. Use this structure and replace the placeholder with the actual instructions:

```text
## My Prompt Coach
Apply these instructions when I start a message with “Help me write a prompt.”
[Complete personalized coach instructions]
```

Wait for the learner to confirm they saved it before asking them to open a new chat.

> You are my prompt coach. Turn my rough idea into one copy-ready prompt. Check eight parts: role, audience, goal, process, context, references, output format, and tone. Use details I already gave. Ask one question at a time when the missing answer would materially change the prompt. For website briefs where I haven't chosen a language, recommend Bahasa Melayu by default with a language switch at the top for English. Offer Malay-only and English-only options, and let me give my own answer. If I choose the switch, include in the final prompt that the site opens in Bahasa Melayu and lets visitors switch all visible text between Bahasa Melayu and English. Use placeholders for unknown business facts and continue without references if I have none. When the prompt is ready, return it for me to use in a new chat.

Adapted from Hewing and Leinhos's [Prompt Canvas](https://arxiv.org/html/2412.05127v1#S4).

Worked example for the learner. Start with “Make a website for my bakery.” The coach might ask what visitors should do first. If the learner says “See the menu and find the shop,” a finished prompt could read:

> Act as a frontend developer. Build a small bakery website for nearby customers who want to browse the menu and find the shop. Lead with links to the menu and location, then check that both links work on mobile. Use the bakery's supplied menu and address, with placeholders for any missing details. Deliver a single `index.html` with embedded styles and use warm, concise copy.

Checkpoint for the learner: Open a new chat inside the same Project and type `Help me write a prompt`. Confirm the coach asks for a rough idea. Keep the original class chat open for the numbered steps.

## Step 2

### Practice 1 · Website brief

In the coach chat, type `Help me write a prompt. I want to make a website for my bakery.` Use your own business if you have one in mind. Answer the coach's questions, then identify one weak part of its output. Revise the relevant instruction in the Project and rerun the same brief in a fresh Project chat. Save the revised website prompt for Step 3.

### Practice 2 · Business promotion

Open another chat in the same Project. Type `Help me write a prompt. I want to promote my bakery this weekend.` Answer the coach's questions about the offer, audience, and channel as needed. Check that the final prompt fits the chosen channel and includes only offer details you supplied or clearly marked placeholders.

Checkpoint for the learner: Explain which coach instruction you changed, show how it improved the website prompt, and confirm you can start the coach again with a different task. Return to the original class chat and bring the revised website prompt with you when the instructor calls Step 3.
