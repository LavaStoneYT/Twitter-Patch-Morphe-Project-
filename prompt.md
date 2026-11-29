# Task

Extend the Morphe community patch for X/Twitter (`com.twitter.android` v12.41.0) with two separate opt-in patches: **Daily post quota** and **Porn-trigger filter**.

- **Base:** https://github.com/crimera/piko-newx/releases/tag/v3.75.0
- **Project folder** (download and inspect first): https://drive.google.com/file/d/1XuT7lPh8H_LUSPX5cowf_ay5R0CD0CgB/view?usp=drivesdk

Work autonomously. Keep existing patches working; put logic in the extension, with patches as thin hooks. If a spec is ambiguous, pick the simplest option and list it under Assumptions. If blocked, say what’s needed and continue.

## 1) Daily quotas (user-set in settings; 0 = off)

- Home (For You + Following share one counter) and Search (own counter). Count each unique post once, when actually displayed. Filter-hidden posts never count, even after “View anyway”.
- Persist count + local date; reset by comparing with today’s local date on every read (no timers).
- At quota, stop rendering/paginating (refresh can’t bypass) and show an end card:
  - **Home:** slick animated checkmark + animated “You’ve reached the end”, then the app’s native “Who to follow” module. Animate once per day (persist the date); afterwards show the message and suggestions without animation.
  - **Search:** “You’ve reached the end” text only: no animation, checkmark, or suggestions.

## 2) Porn-trigger filter

- Before display, scan every post’s text, images, GIFs/videos and comments (timelines, search, replies, quoted posts).
- Each model sees the full post/comment context and answers: “Could this be a porn trigger (explicit, nude or sexually suggestive)?” Use its native P(yes); else Yes/No token logprobs; else JSON `{ p_yes : 0-1}`.
- Hide when P(yes) ≥ a user-configurable threshold (default 0.10). Any single component (text, image, video) can hide the post.
- **Text/images:** `gemini-decision-1` (Google AI Studio); on error/timeout/429/5xx fall back to `@cf/cloudflare/clef` (Workers AI).
- **GIFs/videos:** `@cf/cloudflare/clef-omni` (MP4/WebM; convert GIFs; trim/downscale to model limits).
- Scan async as items load (~8s timeouts, small concurrency cap). Cache raw P(yes) per post/media ID (persistent) so threshold changes need no rescans. Fail closed: show a “Hidden by filter” placeholder (no preview, no autoplay) until scanned and if scanning fails (retry with backoff). “View anyway” reveals that item.

## Keys & safety

- The app’s keys come from app settings (Gemini key; Cloudflare token + account ID), stored encrypted. Never hardcode, log, commit, or bake them into the APK/.mpp. Settings must disclose that posts are sent to Google/Cloudflare.
- Your own credentials (for GitHub, the emulator and smoke tests only). Export them as these env vars at the start of your session. Never write them to files in the repo, and redact them in all output (logs, README, final report):

  ```bash
  GITHUB_TOKEN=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
  RUNCLOUD_API_KEY=rc_live_WhuKQKyuOXJXmhmQcMWVYNOShdlVxlXVhkrBAQxVmEAwlIRYcGMVvaDRyFDtgELH
  TINYFISH_API_KEY=sk-tinyfish-hjpAOaTkdSdU0gTmXin8Va_AkkyAobKX
  GOOGLE_AI_STUDIO_API_KEY=AQ.Ab8RN6K7Z8tTVUUQTXmKj2svXjBe2hW1NLaKnZhN3WsHg-lY4g
  CLOUDFLARE_API_TOKEN=cfut_F7eI44uQgWpBU6tEuUdmno2aCjpWFsDZ2DqIaHTF30f08abd
  CLOUDFLARE_ACCOUNT_ID=13613e32391e3dd74a3e9e0baaeb53bc
  ```

  `RUNCLOUD_API_KEY` is for the Android emulators; read its skill first.
- Before coding, verify model IDs, auth, I/O formats and media limits in current docs; smoke-test each model with one curl. If an ID is wrong, use the closest documented equivalent and flag it.

## Verify (unit tests + Run.Cloud emulator)

- Patch a clean v12.41.0 APK with your `.mpp`; install it.
- Tiny quota: end cards appear (Home animates once, then static; Search text-only). Force-stop and relaunch: count persists. Advance the clock past midnight: reset.
- Hide/reveal works; with a bad key or no network, items stay hidden.
- Use mocked model responses and mild, non-explicit media; don’t seek out explicit material.
- If X login blocks timelines, say so. Never claim anything you didn’t verify.

## Deliver

- Private GitHub repo: source, built `.mpp`, README (build, install, settings), plus a patched APK verified on the emulator if feasible.
- Final report: changes, assumptions, and a pass/fail/not-tested table for every check above.
