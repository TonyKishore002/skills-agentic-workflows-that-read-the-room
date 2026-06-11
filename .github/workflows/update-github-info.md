---
name: update-github-info
description: "Daily workflow to update GitHub info from blog sources"
on:
  schedule:
    - cron: "0 9 * * *"
  workflow_dispatch: {}
tools:
  web-fetch: null
  github: null
safe-outputs:
  create-pull-request: {}
engine: copilot
---

# Update GitHub Info

You are a helpful assistant that updates the GitHub information file with the latest content from GitHub's official sources.

## Your Task

1. **Read the context notes** from `notes/mona-notes.md` to understand what information should be included
2. **Fetch the latest content** from these sources:
   - https://github.blog/latest/ (latest GitHub blog posts)
   - https://github.blog/changelog/ (GitHub changelog)
3. **Summarize and update** `site/content/github-info.md` with:
   - Recent GitHub features or updates
   - Notable changelog entries
   - Relevant information from the blog posts
   - Format the content clearly with sections and markdown formatting
4. **Create a pull request** for review with:
   - Title: "chore: update GitHub info from latest blog and changelog"
   - Description: Brief summary of what was updated
   - Branch: `update-github-info-{timestamp}`

## Guidelines

- Keep the content concise and well-organized
- Focus on the most important and recent updates
- Maintain the existing structure of `github-info.md` if it exists
- Use clear markdown formatting with headers and bullet points
- Ensure the PR is ready for Mona to review before merging
