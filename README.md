# Ian AI Assistant — Cloudflare Pages website

A static website for the Ian AI Assistant WhatsApp service.

## Files
- `index.html` — landing page
- `privacy.html` — privacy notice
- `styles.css` — responsive styles
- `favicon.svg` — site icon

## Deploy with Cloudflare Pages + GitHub
1. Create a GitHub repository named `ian-ai-assistant-site`.
2. Upload the contents of this folder to the repository root (not the enclosing folder).
3. In Cloudflare Dashboard, open **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
4. Select the GitHub repository and production branch `main`.
5. For a plain static site, choose **None** as the framework preset. Leave the build command empty. Set the build output directory to `.` because the files are in the repository root.
6. Deploy. Cloudflare will assign a `*.pages.dev` address. The exact hostname is not guaranteed to be available in advance.
7. Open the homepage and `/privacy.html` in a private/incognito browser and confirm both return successfully over HTTPS.
8. Only after verification, update the Website field in Meta Business Settings to the actual Pages URL.

## Important before submitting the Meta display name
- Do not change the existing WhatsApp Worker or webhook URL. Pages is a separate project.
- The website does not claim that Meta has approved the display name.
- The privacy notice intentionally avoids claiming that messages are never stored. Review it against the actual Worker implementation and the retention/data-processing terms of Meta, OpenAI, Groq, Cloudflare and Google.
- The privacy notice currently says there is no public contact channel. For a public launch, establish a real privacy-request/contact method and add it to `privacy.html`.
- Ensure the business identity and website content accurately represent the person or organization operating the WhatsApp account. A website alone does not guarantee Meta approval.

## Updating the site
Commit changes to the `main` branch. Cloudflare Pages will automatically build and deploy the update.
