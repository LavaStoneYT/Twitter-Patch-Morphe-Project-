# Task: Extend the Morphe Community Patch for X/Twitter

## Objective

Extend the Morphe community patch for X/Twitter (`com.twitter.android` v12.41.0) with two separate opt-in patches: **Daily post quota** and **Porn-trigger filter**.

- Base: https://github.com/crimera/piko-newx/releases/tag/v3.75.0
- Project folder (download and inspect first): https://drive.google.com/file/d/1XuT7lPh8H_LUSPX5cowf_ay5R0CD0CgB/view?usp=drivesdk

Work autonomously. Keep existing patches working; put logic in the extension, with patches as thin hooks. If a spec is ambiguous, pick the simplest option and list it under **Assumptions**. If blocked, say what’s needed and continue.

## 1. Daily quotas

User-set in settings; `0` means off.

- Home (For You + Following share one counter) and Search (own counter) have separate quotas.
- Count each unique post once, when actually displayed. Filter-hidden posts never count, even after **View anyway**.
- Persist count and local date; reset by comparing with today’s local date on every read (no timers).
- At quota, stop rendering/paginating (refresh can’t bypass) and show an end card:
  - **Home:** slick animated checkmark + animated “You’ve reached the end,” then the app’s native Who to follow module. Animate once per day (persist the date); afterwards show the message and suggestions without animation.
  - **Search:** “You’ve reached the end” text only: no animation, checkmark, or suggestions.

## 2. Porn-trigger filter

Before display, scan every post’s text, images, GIFs/videos and comments (timelines, search, replies, quoted posts).

- Each model sees the full post/comment context and answers: “Could this be a porn trigger (explicit, nude or sexually suggestive)?” Use its native `P(yes)`; else Yes/No token logprobs; else JSON `{ p_yes : 0-1 }`.
- Hide when `P(yes) ≥` a user-configurable threshold (default `0.10`). Any single component (text, image, video) can hide the post.
- Text/images: `gemini-decision-1` (Google AI Studio); on error/timeout/429/5xx fall back to `@cf/cloudflare/clef` (Workers AI).
- GIFs/videos: `@cf/cloudflare/clef-omni` (MP4/WebM; convert GIFs; trim/downscale to model limits).
- Scan asynchronously as items load (~8s timeouts, small concurrency cap). Cache raw `P(yes)` per post/media ID (persistent) so threshold changes need no rescans.
- Fail closed: show a **Hidden by filter** placeholder (no preview, no autoplay) until scanned and if scanning fails (retry with backoff). **View anyway** reveals that item.

## Keys and safety

- The app’s keys come from app settings (Gemini key; Cloudflare token + account ID), stored encrypted. Never hardcode, log, commit, or bake them into the APK/.mpp. Settings must disclose that posts are sent to Google/Cloudflare.
- Use your own credentials only for GitHub, the emulator, and smoke tests. Supply them through environment variables at the start of your session. Never write them to files in the repo, and redact them in all output (logs, README, final report).
- Required environment-variable names: `GITHUB_TOKEN`, `RUNCLOUD_API_KEY`, `TINYFISH_API_KEY`, `GOOGLE_AI_STUDIO_API_KEY`, `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`.
- Obtain credential values through a secure, out-of-band mechanism. Do not put credential values in this prompt, source control, or other repository files. (Values supplied in the original request have been intentionally omitted from this repository file.)
- Read the Run.Cloud skill before using `RUNCLOUD_API_KEY`.

## Verify model APIs before coding

Before coding, verify model IDs, authentication, I/O formats and media limits in current docs; smoke-test each model with one `curl`. If an ID is wrong, use the closest documented equivalent and flag it.

## Verification (unit tests + Run.Cloud emulator)

- Patch a clean v12.41.0 APK with your `.mpp`; install it.
- Tiny quota: end cards appear (Home animates once, then static; Search text-only). Force-stop and relaunch: count persists. Advance the clock past midnight: reset.
- Hide/reveal works; with a bad key or no network, items stay hidden.
- Use mocked model responses and mild, non-explicit media; don’t seek out explicit material.
- If X login blocks timelines, say so. Never claim anything you didn’t verify.

## Deliverables

- Private GitHub repo: source, built `.mpp`, README (build, install, settings), plus a patched APK verified on the emulator if feasible.
- Final report: changes, assumptions, and a pass/fail/not-tested table for every check above.
