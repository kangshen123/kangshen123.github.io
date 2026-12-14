# Remote Portfolio — GitHub Pages

A responsive, single-page portfolio website with five interactive expertise tabs:

- Networking — cyan
- Quality Assurance — lavender
- Telesales / Customer Service — orange
- IT Support — green
- AI Data & Model Evaluation — yellow

No build tools or frameworks are required. The site uses plain HTML, CSS and JavaScript and can be hosted directly on GitHub Pages.

## 1. Personalise before publishing

Open `index.html` in a code editor and replace these placeholders:

- `YOUR NAME` — your preferred professional name.
- `YOUR_EMAIL@example.com` — the email address you want recruiters to use.
- `YOUR_GITHUB` — your GitHub username.
- `YOUR_LINKEDIN` — your LinkedIn profile slug.
- Update the page title and profile caption if needed.

The sample portrait is cropped from the screenshot supplied for the website. For a sharper result, replace `assets/profile.jpg` with a standalone portrait photo. Keep the filename `profile.jpg`, or update the image path in `index.html`.

## 2. Edit the five expertise tabs

Near the bottom of `index.html`, search for:

```js
const portfolioData = {
```

Each key (`networking`, `qa`, `customer`, `support`, `ai`) contains:

- `title`, `description` and `focus` — the introduction shown when the tab opens.
- `skills` — the skill tags.
- `cards` — experience, labs and case studies. Each card opens a detail window.

When adding a project, include a clear status such as `Completed lab`, `Work experience`, `Suggested build` or `In progress`. Do not label a planned exercise as completed. Add evidence such as screenshots, diagrams, test cases, sanitised logs or a project repository link when available.

## 3. Publish with GitHub Pages

1. Download and unzip this folder.
2. Put `index.html`, `README.md` and the `assets` folder in the **root** of your GitHub Pages repository.
3. Commit and push the changes to GitHub.
4. In the repository, open **Settings → Pages**. Select the branch you publish from (commonly `main`) and the root folder (`/`).
5. Save and open your GitHub Pages URL after the deployment finishes.

If the repository already contains an `index.html`, make a copy of the old version before replacing it.

## 4. Content accuracy notes

This starter version uses the background details shared in the conversation: IT education at An Giang University, B2 English, exposure to software testing and office network administration, approximately 2–3 months of telesales experience, AI data-annotation work through Outlier / data-annotation platforms, and hands-on networking / pfSense lab work. Some entries are explicitly marked as suggested portfolio exercises. Add exact employer names, dates, tools, responsibilities and measurable outcomes only after checking them against your real work history.

Before making the site public, remove any confidential company, customer, network, account or personal information from screenshots and documents.


## 5. AI Data & Model Evaluation tab

The AI section distinguishes reported platform experience from a suggested independent portfolio case study. Before publishing, add the exact Outlier project categories, dates, task types and any other platforms you used. Do not share confidential platform instructions, proprietary task content or personal data. List only annotation modalities (text, image, audio, etc.) that you personally handled.
