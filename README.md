# AI Frontier Forge

This repository contains the AI Frontier Forge project. The instructions below cover the end-to-end setup, development, build, lint, and GitHub deployment workflow.

## Prerequisites

Install these tools on your machine:

- Git
- Bun

Verify installation:

```bash
git --version
bun --version
```

## Project setup

Open the project folder:

```bash
cd "/Users/apple/Desktop/infograpics/AI Frontier Forge"
```

Install dependencies:

```bash
bun install
```

## Run the development server

Start the local development server:

```bash
bun run dev
```

Open the app in your browser:

- http://localhost:8080/

## Production build

Build the app for production:

```bash
bun run build
```

The output is generated under:

- `dist/client/`
- `dist/server/`

## Lint and format

Format the codebase:

```bash
bun run format
```

Run the linter:

```bash
bun run lint
```

If lint reports any errors, fix them and re-run the command.

## GitHub deployment

### Create the GitHub repository

1. Go to https://github.com/new
2. Choose a repository name such as `AI-FRONTIER-FORGE`
3. Create the repo

### Push the project to GitHub

If the repo is new:

```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/Ruthvikprana/AI-FRONTIER-FORGE.git
git branch -M main
git push -u origin main
```

If `origin` already exists and you want to update it:

```bash
git remote set-url origin https://github.com/Ruthvikprana/AI-FRONTIER-FORGE.git
git add .
git commit -m "Update project"
git push
```

## Common troubleshooting

- `remote: Repository not found`
  - Verify the GitHub repo URL is correct and that the repo exists.

- `error: remote origin already exists`
  - Use `git remote set-url origin <url>` instead of `git remote add origin <url>`.

- Lint errors after formatting
  - Fix the reported ESLint issues and run `bun run lint` again.

## Notes

- Use a repo name without spaces for GitHub.
- If the dev server stops, restart it with `bun run dev`.
- This repo is already configured with Vite, React, TypeScript, and Tailwind.
