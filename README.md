# PR Social Automator

Android app that automates PR.SOCIAL Instagram Follow and Like tasks.
You press Start and Stop. Everything between them runs by itself:
claim a task, open Instagram, tap Follow or Like, confirm the result, come back,
tap Check/Verify, then Next Task.

## Download

- GitHub release: https://github.com/auntor69/pr-social-automator/releases/tag/v1.7.0
- File: `PR-Social-Automator-1.7.0.apk`
- Version: 1.7.0 (versionCode 8), package `com.prsocial.automator`
- Size: 12,927,144 bytes
- MD5: `09e06dee9f78f96772e46be745c10db2`

> The source code is not open. This repository holds the product page and the release file only.

## What it does

- Runs only Instagram Follow and Like tasks. Comment tasks are always skipped. It never writes comments.
- Confirms the action in Instagram first. It counts a task only after Instagram shows Following or Liked.
- Follow limit: 50 follows in 30 minutes. After that, Follow tasks wait 6 hours. Like tasks keep running.
- "All slots are taken" goes to the next task. "No tasks" waits and reloads the page.
- "Try Again" retries the task. It never solves or skips a security check.
- Counters and cooldown are saved on the phone.

## Settings

- Next task delay in seconds.
- Slots wait after a confirmed task in seconds.
- No-task refresh time in seconds.
- Check delay: wait N seconds after returning from Instagram before it taps Check/Verify. Set 0 for instant.
- Edit button names: Start, Next Task, Try Again, Verify, task texts, and Instagram button names. Verify default names include Verify, Check, Check Task, Check my follow and Check my like.

## Requirements

- Android 10 or newer.
- Instagram app, logged in.
- PR.SOCIAL account, logged in inside the app.
- Accessibility service turned ON for PR Social Automator.

The app does not use the PR.SOCIAL API and sends no data to the seller.

## Changes in 1.7.0

- New Check delay setting.
- Verify default names now include "Check my follow" and "Check my like".
- Fix: the app comes back to the front when Instagram gives no answer. It no longer stays stuck on a post.
- Fix: the verify timer is reset for each task. A later task no longer fails fast.
- Fix: old screen text from an earlier task no longer appears in problem reports.
