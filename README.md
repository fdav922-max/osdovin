# OSDOVIN website

This is a static HTML, CSS, and JavaScript website. There is no compile or package-install step.

## Publish with Netlify

The included `netlify.toml` configures the repository root as the publish directory. There is no build command.

1. Push this project to a Git provider supported by Netlify.
2. In Netlify, choose **Add new site → Import an existing project** and connect the repository.
3. Keep the publish directory set to `.` and leave the build command blank, then deploy.

The large project video is excluded by `.gitignore` and is not used by the website.

## Publish with GitHub Pages

1. Create a GitHub repository and push this project to its `main` branch.
2. In the repository, open **Settings → Pages** and set the source to **GitHub Actions**.
3. The included workflow deploys the site on each push to `main`. You can also run it from the **Actions** tab with **Run workflow**.

The workflow publishes the site files and project images. Video files are excluded: they are not used by the website, and some exceed GitHub's 100 MB file limit.

The existing SEO canonical URLs and sitemap use `www.osdovin.com`. If you want that domain, add it under **Settings → Pages → Custom domain** and configure its DNS. If you plan to use the default `github.io` address instead, update the canonical URLs and sitemap to match it.

## Preview locally

Serve this folder with any local static web server and open its root URL. A local server is needed for the project archive, which loads `projects-gallery.json`.
