# Resume and Bio-data Website

A responsive, multi-page static website built using HTML5, CSS3 and JavaScript.

## Pages
- `index.html` — home page
- `resume.html` — resume
- `biodata.html` — bio-data
- `contact.html` — contact page with a sample email form

## Run locally
1. Extract the ZIP file.
2. Open the project folder in Visual Studio Code.
3. Open `index.html` in a browser, or use the VS Code **Live Server** extension and select **Go Live**.

No database or backend is required.

## Customize
Search the HTML files for text inside square brackets, such as `[Your Name]`, and replace it with your own information. Update the skill list, education, projects and contact email. In `js/script.js`, replace `your.email@example.com` with the email address you want the contact form to open.

## Host free on GitHub Pages
1. Sign in to GitHub and create a new **public** repository, for example `resume-biodata-website`.
2. Upload the contents of this extracted folder to the repository's root (make sure `index.html` is at the root).
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then click **Save**.
6. Wait for GitHub Pages to publish. The website URL will appear in the Pages section, usually in the form `https://YOUR-USERNAME.github.io/resume-biodata-website/`.

## Alternative: Netlify
1. Sign in to Netlify.
2. Choose **Add new site → Deploy manually**.
3. Drag the extracted project folder (the folder containing `index.html`) into the deployment area.
4. Netlify will publish it and provide a website URL. You can change the site name in site settings.

## Important privacy note
A public website can be viewed by anyone. Do not publish sensitive information such as a full home address, personal identity numbers, private documents or details you do not want to share. Use only contact information you are comfortable making public.

## Add your profile photo
1. Open the `images` folder.
2. Copy your own photo into it and name the file `profile.jpg`.
3. The Home and Bio-data pages already use `images/profile.jpg`.
4. If your photo has another filename or format, update the `src` value in `index.html` and `biodata.html` to match it.
