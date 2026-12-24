# kulbirghumman.com

Personal profile website of Kulbir Singh Ghumman.

## How it works
Everything inside `site/` is the website. When a change is saved to the `main` branch, a GitHub Action
(`.github/workflows/deploy.yml`) checks every page and, only if all checks pass, copies `site/` to the
S3 bucket behind kulbirghumman.com and refreshes CloudFront.

## Adding pages later
Put new pages in `site/` (for example `site/projects.html`, which becomes kulbirghumman.com/projects.html),
and images or styles in subfolders such as `site/images/`. Nothing else needs to change: the pipeline
publishes whatever is in `site/` and checks every `.html` file it finds.
Note: a link like `/projects/` (a folder) needs one small CloudFront setting first, so prefer `projects.html` for now.

## Rolling back
Open the Commits list, choose the last good change and use Revert. The pipeline publishes the old version again.

## Never publish
`cases_full_for_interviews.js` (private interview material) is blocked by `.gitignore` and by the checks.
