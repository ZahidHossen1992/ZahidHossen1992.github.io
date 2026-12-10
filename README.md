# Zahid Hossen — Portfolio Website

A responsive, single-page portfolio website built with plain HTML, CSS and JavaScript. It has no build step and no external dependencies, so it can be published directly with GitHub Pages.

## 1. Personalize the content first

Open `index.html` and search for text in square brackets, such as `[your professional title here]`. Replace each placeholder with your real information:

- Professional title and introduction
- About section and location
- Real skills and technologies
- Project names, descriptions and repository/demo links
- Work experience, education and certifications
- Contact email and GitHub profile URL

The LinkedIn link is already set to the profile URL supplied for this site. The email, GitHub username, skills, experience and projects are placeholders and should be updated before publishing. Do not leave placeholder content on the live site.

To add a profile photo, place an image in the `assets` folder and replace the `ZH` initials element in `index.html` with an `<img>` element. Keep the image optimized for the web.

## 2. Upload to GitHub

1. Sign in to GitHub and create a new repository, for example `zahid-portfolio`.
2. For the easiest public portfolio URL, you can instead name the repository `YOUR-GITHUB-USERNAME.github.io`.
3. Upload **all the contents** of this project (the `index.html`, `README.md` and `assets` folder). Make sure `index.html` is at the repository root, not inside another nested folder.
4. Commit the files to the `main` branch.

## 3. Publish with GitHub Pages

1. Open the repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main** and folder **/(root)**, then click **Save**.
5. GitHub will publish the site and show its URL in the Pages section. It may take a short time for the first deployment to become available.

For a repository named `YOUR-GITHUB-USERNAME.github.io`, the site URL is usually `https://YOUR-GITHUB-USERNAME.github.io/`. For a regular repository named `zahid-portfolio`, it is usually `https://YOUR-GITHUB-USERNAME.github.io/zahid-portfolio/`.

## 4. Updating the site

Edit `index.html` in GitHub or upload a revised copy and commit the changes. GitHub Pages republishes the website from the selected branch automatically.

## Notes

- No Node.js, framework, package manager or build command is required.
- The contact email link uses a placeholder address until you replace it.
- Project cards currently contain sample layout only; add your real project links.
- Check the live site on both mobile and desktop after publishing.
