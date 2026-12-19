# PR Social Automator

Android app that automates PR.SOCIAL Instagram Follow and Like tasks.
You press Start and Stop. Everything between them runs by itself:
claim a task, open Instagram, tap Follow or Like, confirm the result, come back,
tap Check/Verify, then Next Task.

## Download

- Version: 1.9.1 (versionCode 11), signed release build
- File: `PR-Social-Automator-1.9.1-release.apk`
- Package: `com.prsocial.automator`
- Size: 10,763,225 bytes
- SHA-256: `9c3c70aa108597a522c972cd98acc36dd4897ca355a128753ecf9bd9c2b51c8a`
- MD5: `d8a818346a776c7569d8d648ecd1063c`
- Download link: see the latest release: https://github.com/auntor69/pr-social-automator/releases/latest

> The source code is not open. This repository holds the product page only.
> Before you install: this signed release cannot install over an older debug build.
> Uninstall the old debug app first. Saved counters and settings start fresh.

## What it does

- Runs only Instagram Follow and Like tasks. Comment tasks are always skipped. It never writes comments.
- Confirms the action in Instagram first. It counts a task only after Instagram shows Following or Liked.
- Follow limit: 50 follows in 30 minutes. After that, Follow tasks pause for the follow cooldown time. You set this time in minutes. Default 360 minutes (6 hours). Set 0 for no extra cooldown. Like tasks keep running.
- "All slots are taken" goes to the next task. "No tasks" waits and reloads the page.
- "Try Again" retries the task. It never solves or skips a security check.
- Counters and cooldown are saved on the phone.

## Settings

- Next task delay in seconds.
- Slots wait after a confirmed task in seconds.
- No-task refresh time in seconds.
- Check delay: wait N seconds after returning from Instagram before it taps Check/Verify. Set 0 for instant.
- Follow cooldown (min): pause for Follow tasks after the follow limit. Default 360. Set 0 for no extra cooldown.
- Edit button names: Start, Next Task, Try Again, Verify, task texts, and Instagram button names. Verify default names include Verify, Check, Check Task, Check my follow and Check my like.

## Requirements

- Android 10 or newer.
- Instagram app, logged in.
- PR.SOCIAL account, logged in inside the app.
- Accessibility service turned ON for PR Social Automator.

The app does not use the PR.SOCIAL API and sends no data to the seller.

## Changes in 1.9.1

- New signed build with version number 1.9.1. No behavior change from 1.9.0.

## Changes in 1.9.0

- Follow cooldown is now a setting: Follow cooldown (min). Default 360 minutes. Range 0 to 1440.
- If you lower the cooldown during a running cooldown, the running cooldown becomes shorter at once.
- Status messages show the cooldown time that you set.

## Changes in 1.8.0

- First signed release build.
- New Check delay setting.
- Verify default names now include "Check my follow" and "Check my like".
- Fix: the app comes back to the front when Instagram gives no answer.
- Fix: the verify timer is reset for each task.
- Fix: old screen text from an earlier task no longer appears in problem reports.
