# How to edit this website

Personal academic website of Dr. Mukesh Kumar Sharma, built with Jekyll and published by GitHub Actions.

## How to edit (all from the GitHub website, no installation needed)

Open a file on GitHub, click the pencil icon, edit, then click **Commit changes**.
The site rebuilds automatically and is live within 2–3 minutes.

| I want to change… | Edit this file |
|---|---|
| About me text, skills, education | `index.md` (plain Markdown) |
| Name, tagline, location, menu | `_config.yml` |
| ORCID, Google Scholar, Scopus, GitHub, LinkedIn, Email links | `_data/links.yml` (write `None` to hide one) |
| Research Activity timeline | `_data/research.yml` |
| A publication's link, PDF or a paper missing from Scholar | `_data/publications_extra.yml` |
| Hide a repository from "My Gits" | `_data/repos_hidden.yml` |
| Contact page text | `contact.md` |
| Profile photo | replace `assets/img/profile.jpg` (keep it about 400×400 px) |
| Colours and fonts | `assets/css/style.css` |

## Add a photo to the Gallery

1. Open the folder `assets/gallery/` on GitHub and choose **Add file → Upload files**. Upload your photo
   (jpg/png/webp, ideally under 500 KB; resize large phone photos first) and commit.
2. Optional caption: edit `_data/gallery.yml` and add
   ```yaml
   - file: my-photo.jpg
     caption: Presenting ETHER at a workshop in Berlin
     date: 2025-06-12
   ```
3. That's it. The photo appears on the Gallery page after the automatic rebuild.

## Publications, citations and repositories

`scripts/update_data.py` runs every Monday (and when you press **Run workflow** under the
**Actions** tab). It fetches your Google Scholar profile (publications, citations, h-index,
citations per year) and your public GitHub repositories, and commits the result to
`_data/scholar.yml` and `_data/repos.yml`. Don't edit those two files by hand.

The list comes **only** from your Google Scholar profile. Google sometimes blocks automated
requests from GitHub's servers; when that happens the update is skipped and the page keeps the
last correct list (the date under the chart shows when it last succeeded). To hide a paper,
add part of its title under `exclude:` in `_data/publications_extra.yml`.

## One-time setup on GitHub

1. In the **MukeshKumar-Sharma** organisation, create a **public** repository named exactly
   `MukeshKumar-Sharma.github.io` and upload these files.
2. Go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**.
3. Go to **Actions → Build and deploy site → Run workflow** once.
4. Visit <https://mukeshkumar-sharma.github.io>.

The My Gits page still lists the repositories of your personal account `mukkelian`
(set by `github:` in `_config.yml`).

## Preview on your own computer (optional)

```bash
bundle install
bundle exec jekyll serve      # then open http://localhost:4000
pip install requests beautifulsoup4 pyyaml
python scripts/update_data.py # refresh publications and repos locally
```

## Reuse this website for yourself

Anyone may reuse this template for their own site (the content itself, including photos, may not
be used for AI/ML training; see README.md).

All your profile links live in one file, `_data/links.yml`: ORCID, Google Scholar, Scopus, GitHub,
LinkedIn and Email. Put your own link in each line, or write `None` for any you don't have; that link
is then hidden everywhere on the site.

The Publications page needs only your Google Scholar profile link (`google_scholar`). Every Scholar
profile has its own unique ID, so the page lists exactly the papers of that profile and nothing else,
and the update checks that the page it receives belongs to that ID. The "My Gits" page lists the public
repositories of the `github` account.

Then: empty `_data/publications_extra.yml` (set `overrides: []`), and run the workflow once from
the **Actions** tab to replace the publications in `_data/scholar.yml` with yours.
For the other pages, change your name and location in `_config.yml`, your own text in
`index.md`, `_data/research.yml` and `contact.md`, and your photo in `assets/img/profile.jpg`.
