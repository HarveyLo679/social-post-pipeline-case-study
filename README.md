**English** | [繁體中文](README.zh-TW.md)

# Social Post Pipeline

> This repo is a case study only and **contains no source code** (proprietary software).

## Problem and outcome

The marketing team used to switch between different tools to write copy, create images, and then schedule social media posts. I brought these steps together in one back office, so colleagues can generate drafts, edit, approve and schedule in one place. The tool was then used for the team's day-to-day posting; based on the team's usage, it is estimated to have helped schedule about 100 posts.

The back office generates post copy and images with AI, and after human approval schedules and publishes them to Facebook and Instagram, recording who did each step; scheduling is the feature the marketing colleagues use most. The flow from human approval to publishing runs on a single machine, and the post-generation duplicate check is in use. The other planned automated checks, quantitative evaluation and cloud deployment are not implemented, and video publishing is not enabled.

Technology: Node.js (with its built-in SQLite), Express, a plain HTML/CSS/JavaScript frontend, sharp, Cloudinary, the Meta Graph API, and text and image generation APIs from several providers. Development was assisted by AI coding agents.

## Two design decisions

### 1. Keep human approval, and hand unknown publish results to a person

If generated content goes out unchecked, any mistake is public immediately, so every post must be approved by a marketing colleague before it can be scheduled. When a platform returns no clear result for a publish attempt, the system does not retry automatically; it pauses that post and asks a person to check on the platform, so the same post is not published twice.

### 2. Check generated copy against past posts for repetition

Models tend to reuse the same sentences, and a rule file cannot remember what has already been written. After generation, the system compares each sentence with the example sentences in the rule files and with all previous posts; on a match it regenerates the post with the list of repeated sentences and checks it again before saving. Product specification sentences and the fixed opening and closing templates are exempt. False matches in the exemption rules were found with synthetic test cases, without calling the generation APIs.

Test observation: when an opening template came with one complete example sentence, the next batch copied that sentence word for word; a template with only slots and allowed values produced new combinations that appeared in no example.

## Screenshots

![Draft editor with separate Facebook and Instagram captions and character counts](screenshots/01-draft-editor.jpg)

*Draft editor with sample content for a fictional brand.*

![Weekly calendar with five scheduled demo posts and fixed publishing slots](screenshots/02-weekly-calendar.jpg)

*Weekly calendar shown with demo data.*
