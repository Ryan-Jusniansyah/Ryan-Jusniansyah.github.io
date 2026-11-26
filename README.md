# Ryan Jusniansyah – Portfolio

Personal portfolio website (IT Support | Web Developer | Data Analyst).
Built with React and Tailwind CSS (loaded via CDN), so there is **no build step**: just edit `index.html`.

## Folder structure
```
ryan-portfolio/
├── index.html        # the whole website (edit this)
├── assets/           # put your CV and photo here
└── README.md
```

## Add your photo and CV
- **Full-body formal photo:** save it as `assets/ryan-full-body.png` (or change `PHOTO_URL` in `index.html`).
  Best result: portrait orientation (3:4), at least 900 x 1200 px, plain or removed background (transparent PNG looks great on the navy background). Until the file exists, a placeholder silhouette is shown.
- **CV:** save it as `assets/CV-Ryan-Jusniansyah.pdf` (or change `CV_URL`).

## What to edit in `index.html`
Open the file in VS Code and search for these:
- `CV_URL`, `PHOTO_URL`, `EMAIL`, `LINKEDIN`, `GITHUB`: file paths and real links.
- `function About`, `function Skills`, `function Experience`, `function Projects`: texts and lists.
- In `Projects`, replace the `GITHUB` link in "View Details" with each project's real URL.
- Colors: `tailwind.config` near the top (`navy` and `brand`).

## Preview locally
Double-click `index.html`, or use the VS Code "Live Server" extension.

## Publish for free with GitHub Pages
1. Create a new public repository on GitHub (e.g. `ryan-portfolio`).
2. Upload all files from this folder (or use `git init`, `git add .`, `git commit`, `git push`).
3. Go to **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. After about a minute your site is live at `https://<username>.github.io/ryan-portfolio/`.

Other options: drag and drop the folder to Netlify Drop, or import the repository in Vercel or Cloudflare Pages.
