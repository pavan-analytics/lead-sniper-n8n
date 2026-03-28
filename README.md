# Lead Sniper – High Value GitHub Lead Tracker

## Overview

This workflow tracks new GitHub stargazers, filters high-value developers, generates an AI-based outreach pitch, and sends it to Discord.

## Workflow Steps

1. Poll GitHub stargazers API
2. Remove duplicate users (only new leads)
3. Fetch full user profile
4. Filter high-value users:

   * Followers > 100 OR Public repos > 50
5. Generate AI outreach pitch
6. Send formatted message to Discord

## Features

* Deduplication to track only new users
* Rate limit handling using delay (Wait node)
* Secure API key handling (placeholders used)

## Tech Stack

* n8n
* GitHub API
* Groq API (LLM)
* Discord Webhook

## Output Example

Includes:

* Username
* Followers
* Repositories
* Bio
* AI-generated pitch

## Notes

* API keys are removed for security
* Replace placeholders before running

## Demo

## 🎥 Demo & Explanation

This recording covers:

* End-to-end workflow execution
* Filtering logic (high-value lead criteria)
* Deduplication handling
* Rate limit strategy
* AI-generated outreach pitch

👉 [Watch Full Demo](https://drive.google.com/file/d/1ke0BVKCQQqgPQWkfKVeCOTa2V4mEybKx/view?usp=drive_link)

