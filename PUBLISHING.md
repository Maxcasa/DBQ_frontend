# Publishing Only The Documentation

## Goal

Publish only the documentation bundle to a personal GitHub repository while keeping the application source code in the current repository.

## Recommended Approach

Use the contents of this folder as the entire content of a new repository. Do not push the project root. This keeps code and documentation fully separated.

## Files To Publish

- README.md
- ARCHITECTURE.md
- PUBLISHING.md

## Safe Workflow

1. Create a new empty repository in your personal GitHub account.
2. Keep it separate from the current project repository.
3. Copy only the files from this documentation folder into the root of the new repository.
4. Commit and push from that new repository folder.

## Example Using Git On Windows

From a folder outside the current codebase:

```powershell
mkdir dbq-docs
cd dbq-docs
git init
git branch -M main
```

Copy these files from the current workspace into that new folder:

- github-docs/README.md -> README.md
- github-docs/ARCHITECTURE.md -> ARCHITECTURE.md
- github-docs/PUBLISHING.md -> PUBLISHING.md

Then connect the new repository and push:

```powershell
git add .
git commit -m "Add public project documentation"
git remote add origin https://github.com/YOUR-USERNAME/YOUR-DOCS-REPO.git
git push -u origin main
```

## Important Do-Not-Do List

- Do not run git remote add origin on the current application repository unless you intend to change that repository.
- Do not push the root folder of the existing project.
- Do not copy JavaScript, HTML, CSS, configuration files, or runtime assets unless you explicitly want them public.

## Optional Improvements Before Publishing

- Replace the repository name placeholders with your actual GitHub repository URL.
- Add screenshots if they do not expose sensitive data.
- Add a license for the documentation itself if you want reuse terms to be explicit.