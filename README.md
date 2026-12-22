# PR Social Automator

Android app that automates PR.SOCIAL Instagram Follow and Like tasks.
You press Start and Stop. Everything between them runs by itself:
claim a task, open Instagram, tap Follow or Like, confirm the result, come back,
tap Check/Verify, then Next Task.

## Download

- Version: 1.10.0 (versionCode 12), signed release build
- File: `PR-Social-Automator-1.10.0-release.apk`
- Package: `com.prsocial.automator`
- Size: 10,818,961 bytes
- SHA-256: `b640fff1c48fe17f4bdaefb27120980034854b95b77ec6159d12fa7bc0791908`
- MD5: `cbdaf083663a9acce6a6350e3f25e7c6`
- Download link: see the latest release: https://github.com/auntor69/pr-social-automator/releases/latest
- Backup download (Gofile): https://gofile.io/d/DXfCUPBn

> The source code is not open. This repository holds the product page only.
> Before you install: this signed release cannot install over an older debug build.
> Uninstall the old debug app first. Saved counters and settings start fresh.

## What it does

- Runs only Instagram Follow and Like tasks. Comment tasks and other-platform tasks are never opened, claimed or verified. It never writes comments.
- If a Comment or other task window opens (for example after Next Task), the app closes it (Close button, then Next Task, then Back) and opens a Follow/Like task again.
- Confirms the action in Instagram first. It counts a task only after Instagram shows Following or Liked.
- Follow limit: 50 follows in 30 minutes. After that, Follow tasks pause for the follow cooldown time. You set this time in minutes. Default 360 minutes (6 hours). Set 0 for no extra cooldown. Like tasks keep running.
- "All slots are taken" goes to the next task and is never counted. "No tasks" waits and reloads the page.
- "Try Again" retries the task up to the limit you set (default 3), then fails the task and moves on.
- Instagram confirm timeout: if Following/Liked does not appear in time (default 30 s), the task is not counted and the app comes back.
- Banned words in Instagram (your own list): a restricted or blocked screen fails the task and moves on without retrying that account.
- Error words on pr.social (your own list): a failure message fails the task and moves on.
- Pause and Resume, Activity log (last 50 events), and Reset follow rate and cooldown only.
- It never solves or skips a security check or CAPTCHA. The app stops and tells you.
- Counters, cooldown, settings and log are saved on the phone.

## Settings

- Next task delay in seconds (default 5).
- Slots wait after a confirmed task in seconds (default 0).
- No-task refresh time in seconds (default 60, range 15-3600).
- Check delay: wait N seconds after returning from Instagram before it taps Check/Verify. Set 0 for instant.
- Follow cooldown (min): pause for Follow tasks after the follow limit. Default 360, range 0-1440. Set 0 for no extra cooldown.
- Instagram confirm timeout (s): default 30, range 10-120.
- Try Again max retries: default 3, range 1-10.
- Banned words in Instagram (comma list).
- Error words on pr.social (comma list).
- Edit button names: Start, Next Task, Try Again, Verify, task texts, and Instagram button names. Verify default names include Verify, Check, Check Task, Check my follow and Check my like.

## Requirements

- Android 10 or newer.
- Instagram app, logged in.
- PR.SOCIAL account, logged in inside the app.
- Accessibility service turned ON for PR Social Automator.

The app does not use the PR.SOCIAL API and sends no data to the seller.

## Changes in 1.10.0

- Only Instagram Follow and Like tasks are started. Comment and other-platform task windows are never started, claimed or verified.
- Comment or other task windows are closed automatically; the app then opens a Follow/Like task.
- New settings: Instagram confirm timeout, Try Again max retries, banned words in Instagram, error words on pr.social.
- Instagram restricted/banned screens fail the task without retrying that account.
- Try Again max retries stops endless retry loops.
- New Pause/Resume, Activity log, Reset follow rate only, collapsible settings.
- No-stuck guards: page load watchdog, stall reload, improved back-to-app checks.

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
