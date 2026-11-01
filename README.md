# Housing Laws Navigator (public site)

California housing and land use statutes (Government, Health and Safety, and Public Resources Code) with the bills that changed them. Code text comes from the California Legislature's own data (the bulk download behind leginfo.legislature.ca.gov); the official text is on leginfo.legislature.ca.gov. Bill records are from the Legislature's data and from LegiScan (CC BY 4.0). Summaries are written by Claude and marked as such. Not legal advice.

## How it updates itself

- The site's source (`source.zip`) is attached to a **release**, not committed, so the repository holds only this README, the workflow and `.gitignore`.
- **Rebuild and publish** runs every day at 15:20 UTC, whenever a release is published, and by hand from the Actions tab. It takes the newest Code text and bill dates from `betterleg/ca-statute-snapshot`, rebuilds, checks every link, and publishes to GitHub Pages. A failed check leaves the site as it was.

## One-time setup (website only)

1. **Keep your email private** (account-wide, do this first): your picture → Settings → Emails → tick **Keep my email addresses private**. Web uploads then use a `noreply` address instead of your work email.
2. **Create the repository**: New repository → `housing-laws-navigator` → Public → Create.
3. **Add the workflow**: Add file → Create new file → name `.github/workflows/publish.yml` → paste `publish.yml` → Commit message `Add workflow`.
4. **Add the ignore rules**: Add file → Create new file → name `.gitignore` → paste `gitignore.txt` → Commit.
5. **Add this README**: Add file → Upload files → `README.md` → Commit.
6. **Protect against secrets**: Settings → Code security → turn on **Secret scanning** and **Push protection** (free for public repositories).
7. **Turn on Pages**: Settings → Pages → Source: **GitHub Actions**.
8. **Publish the source**: Releases → Draft a new release → tag `site-2026-10-25` (Create new tag) → title `Site source` → attach `source.zip` → **Publish release**. The Actions tab shows **Rebuild and publish** (about 3 minutes); when green, the site is at `https://betterleg.github.io/housing-laws-navigator/`.

## Updating

Claude sends a new `source.zip` after each approved change. Publish it as a new release (new tag, e.g. `site-2026-11-02`) and delete the older release; nothing new is added to the repository's history.
