# MukeshKumar-Sharma.github.io

This repository holds the content of the website [MukeshKumar-Sharma.github.io](https://mukeshkumar-sharma.github.io).

All data available on this website, including photos, must not be used for training purposes
(for example, training artificial intelligence or machine learning models).

---

## Use this repository for your own website

The site is built with Jekyll and published free on GitHub Pages. You only edit text files;
GitHub builds and publishes the site for you. Your publications are fetched automatically from
your Google Scholar profile.

Please replace all personal content (text, photos, publications) with your own. The content of
this website may not be used for AI/ML training.

### 1. Make your own copy

1. Sign in to GitHub and create a new **public** repository named exactly
   `<your-username>.github.io` (for an organisation: `<organisation-name>.github.io`).
2. Download this repository (**Code → Download ZIP**), unzip it, and upload all files,
   including the hidden `.github` folder, to your new repository.
   Or with git:
   ```bash
   git clone https://github.com/MukeshKumar-Sharma/MukeshKumar-Sharma.github.io.git my-site
   cd my-site
   rm -rf .git && git init -b main
   git remote add origin https://github.com/<your-username>/<your-username>.github.io.git
   ```

### 2. Add your links (one file)

Open `_data/links.yml` and put your own value on each line:

| Line | What to put |
|---|---|
| `orcid` | your ORCID link, e.g. `https://orcid.org/0000-0000-0000-0000` |
| `google_scholar` | your Google Scholar profile link (the Publications page uses **only** this) |
| `scopus` | your Scopus author profile link |
| `github` | your GitHub profile link (the "My Gits" page lists its public repositories) |
| `linkedin` | your LinkedIn profile link |
| `email` | one email address, or several as a list |

If you don't have one of them, write `None`. That link is then hidden everywhere on the site.

### 3. Add your own details

| File | What to change |
|---|---|
| `_config.yml` | your name, tagline, location, website address (`url`), menu |
| `index.md` | the About me text, research interests, skills, education |
| `_data/research.yml` | your Research Activity timeline |
| `contact.md` | the short text on the Contact page |
| `assets/img/profile.jpg` | your photo (square, about 400 × 400 px, under 100 KB) |
| `_data/publications_extra.yml` | set `overrides: []` and `additional: []` to remove the previous owner's corrections |
| `assets/gallery/` and `_data/gallery.yml` | delete the existing photos and captions |

You don't need to edit `_data/scholar.yml` or `_data/repos.yml`. They are filled in automatically.

### 4. Switch on GitHub Pages

1. In your repository, go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**.
2. Go to **Settings → Actions → General → Workflow permissions** and choose **Read and write permissions**
   (for an organisation, also allow this in the organisation's Actions settings).
   This lets the weekly update save your publications.

### 5. Publish

1. Commit and push (or upload) your changes.
   ```bash
   git add -A
   git commit -m "My website"
   git push -u origin main
   ```
2. Open the **Actions** tab, select **Build and deploy site** and press **Run workflow**.
   This fetches your publications and repositories and publishes the site.
3. After about 2–3 minutes your site is live at `https://<your-username>.github.io`.

### 6. Keep it up to date

- **Publications and citations** update automatically every Monday from your Google Scholar profile.
  Google sometimes blocks these requests; the site then keeps the last correct list and tries again
  the next week. Press **Run workflow** to try again at any time.
- **Gallery:** upload a photo to `assets/gallery/` and, if you like, add a caption to `_data/gallery.yml`.
  The site rebuilds by itself within a few minutes.
- **Any text:** edit the file on GitHub (pencil icon) and commit. Every commit republishes the site.

More details on every file are in [EDITING.md](EDITING.md).

### Preview on your computer (optional)

```bash
bundle install
bundle exec jekyll serve          # open http://localhost:4000
pip install requests beautifulsoup4 pyyaml
python scripts/update_data.py     # fetch publications and repositories locally
```
