# ALC Vocabulary Hub — GitHub Pages Deployment

## What this release contains
- `index.html`: the current student-facing ALC Vocabulary Hub.
- `data/vocabulary_database.json`: the current vocabulary data export, where available.
- `documentation/Phase1_Audit.xlsx`: category map and import/quality notes, where available.

## Publish the site for free with GitHub Pages

1. Sign in to GitHub and create a **public** repository named `alc-vocabulary-hub`.
2. Upload the contents of this folder to the repository's root. Make sure `index.html` is at the root level.
3. Open the repository's **Settings**.
4. Select **Pages** in the left-hand menu.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch `main` and folder `/ (root)`, then click **Save**.
7. Wait for GitHub Pages to publish the site. The URL will usually be:
   `https://YOUR-GITHUB-USERNAME.github.io/alc-vocabulary-hub/`

## Important current-release limitations
- This is an initial MVP, not the complete source vocabulary.
- The current app contains 79 initial Core and Listening vocabulary records.
- Phrasal Verbs, Additional Vocabulary, and Synonyms are visible as planned categories but are not yet populated in this release.
- Student learning progress is stored in each student's own browser using local storage. It is not centrally visible to the teacher and does not synchronize between devices.
- No student accounts are required for this initial shared-access version.

## Updating the site
To publish an updated version, replace `index.html` (and any updated data/documentation files) in the GitHub repository and commit the changes. GitHub Pages will redeploy automatically.

## Privacy note
Do not place student names, grades, contact details, or other personal information in this public repository.
