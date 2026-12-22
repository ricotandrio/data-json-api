# Deployment

The GitHub Pages workflow does not deploy `.git/`, `.github/`, or `configs/`.
These directories are excluded when the site content is staged; they are still
tracked in the repository.

To exclude another top-level directory, add an rsync exclusion to the
`Prepare Pages content` step in
[`.github/workflows/gh-pages.yml`](.github/workflows/gh-pages.yml). For example,
to exclude `drafts/`, add `--exclude='/drafts/'` to the `rsync` command.
