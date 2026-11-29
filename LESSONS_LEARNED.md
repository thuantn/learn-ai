# Lessons learned

## Rules for this repo

- Keep it clean enough to be public: no lesson content, audio, `data/`, `.env`, real hostnames or personal details. Those live outside the repo. Design docs belong in `docs/`, written without those details.
- Run `tests/e2e_browser.py` and look at the screenshots after any UI change. A passing check over a blank page has happened.

## Traps found

- 02/11/2026 — Playwright `wait_for_function` with a string is refused by the app's CSP. `page.evaluate` works, so the e2e script polls with that.
- 02/11/2026 — Markdown strips the backslashes of `\(` and `\)`, so formulas must be set aside before `marked.parse`. Test the Ask box with an answer that contains a formula.
- 02/11/2026 — DOMPurify logs a CSP violation in the console when it strips an `on*` attribute. The handler does not run; it is only noise.
- 02/11/2026 — Outbound QUIC can be blocked, and a healthy app container says nothing about the tunnel. Check the public URL after every deploy. See `docs/operations.md`.
- 03/11/2026 — A CSP block is a console error, not a page error. `pageerror` listeners miss it, so the e2e scripts listen to the console too.
- 03/11/2026 — Playwright delivers console events at the next sync call, so they can arrive after the page has gone. Filter by the source URL, not by timing.
- 03/11/2026 — `doc.set` replies before the write. A save that arrived during a write over 2 seconds used to wait for the next save; `tests/e2e_platform.py` holds a PUT open to pin this.
- 03/11/2026 — Commit only inside `if pytest ...`. A pipe into `tail` hides the exit code.
- 03/11/2026 — A thinking model counts its thinking against `max_tokens`. On OpenRouter a real question spent 5000 tokens and returned no text, and `effort: low` did not help; `reasoning: {enabled: false}` did. A test call with a tiny budget proves nothing either way, so measure a real question too.
- 03/11/2026 — WebKit reloads a sandboxed page on a `#` link; Chrome does not. The bridge now scrolls by itself. Test samples need the link types real lessons use, or the WebKit run passes without exercising them.
- 03/11/2026 — `wait_for_function` with a string is refused by the app's CSP. Poll from Python instead.

- 03/11/2026 — In WebKit runs, `/api/lessons due to access control checks` is a home-screen request cut off by the test leaving the page. It happens on main too. `e2e_platform` and `e2e_sandbox` count it as a page error, so read the message before treating that failure as new.
- 03/11/2026 — Ask threads live on the server and the browser cannot supply earlier turns, so a page or a request cannot put words in the model's history. A failed call is not kept.
- 30/11/2026 — `web/static/lesson-fonts.css` is linked by every lesson page, so it also carries `body { overflow-wrap: break-word; }`: a quiz question with code in it made a lesson wider than a phone with text at 120%. Headless Chromium's fallback font is narrower than the app's, so measure lesson width in WebKit at 320 px.
- 30/11/2026 — The lesson Ask prompt carries quiz questions and options only, never the answer or `why`: a learner could ask before answering. `test_prompt_keeps_author_text_in_the_data_block` pins it. Practice-test item asks may carry answers because they open only after the solution is shown.
- 03/11/2026 — The Ask box exists on two pages. A change to one needs the same check on the other, or the server remembers a thread that one page never shows.

- 03/11/2026 — On Windows, upload tests can fail at random with `Lỗi khi giải nén`. The log shows `[WinError 5] Access is denied` when a just-unpacked folder is renamed, and main fails the same way. It looks like a file scanner holding the folder, though that is not proven. Read the log before treating it as new. Linux CI decides.
- 03/11/2026 — A browser test killed by `timeout` can leave its `uvicorn` running on a fixed port, and the next run then logs in to the old server and fails. Check the port first.
- 03/11/2026 — Claude app and web limit a skill description to 200 characters and need the skill folder at the zip root, per the help center. `tests/test_toolkit.py` pins both, and runs the checker with `python -S` so a new dependency shows up. Upload to claude.ai itself is not covered by any test.

- 03/11/2026 — iOS ignores an SVG icon when adding to the home screen, so `apple-touch-icon.png` is needed beside `icon.svg`. The PNGs are screenshots of the SVG; redraw them if the SVG changes.
- 17/11/2026 — On Windows, run pytest with `PYTHONUTF8=1`. Without it the two CLI tests in `tests/test_bundle.py` read the script's UTF-8 output as cp1252 and fail on main too.
- 17/11/2026 — `tests/e2e_browser.py` pins the long podcast of lesson 2 at 22:59. The current package has 15:22, so that one check fails until the number follows the content.
- 21/11/2026 — iOS zooms the page when a field with text under 16px is tapped. The last rule in `app.css` sets fields to 16px under `(pointer: coarse)`; a new field styled by an id or compound selector can beat it, so run `tests/e2e_touch_inputs.py`, which measures every field on login, password, app and admin.
- 21/11/2026 — Font sizes in `app.css` use the `--fs-*` steps in `:root`. A new size should pick a step; buttons are `--fs-ui` (14px), and the review screen's two buttons only just fit one row at 390px.
- 17/11/2026 — Home lessons and flashcards are grouped by package. Each `.lesson-group` has its own "Xem tất cả", so a test must click the button inside the group that holds its lesson.
- 22/11/2026 — One accent-filled button per action group. A screen that shows the Ask dock beside its own buttons counts as one group, so "Gửi câu hỏi" is secondary; the test Ask dialog is its own window and keeps its primary.
- 22/11/2026 — States carry text or a mark, never color alone: grid ✓/✕, "Bạn chọn"/"Đáp án đúng" chips, `.studio-alert` icons. Ask errors go through `askFailed` in `answer.js` (a limit or busy is `wait`, anything else `error`), used by the app, the lesson page and the test Ask dialog.
- 22/11/2026 — Floating layers use `--float-line` + `--shadow-float`: hairline only in dark, shadow only in light. Accent borders read as the focus ring in dark mode, so selected/current states are filled instead.
- 22/11/2026 — Chrome with `has_touch` emulation can keep a stale computed style: a `(pointer: coarse)` rule matches in CDP yet `getComputedStyle` reports the old value until a reflow. Measure touch sizes in WebKit, or force a recalc first.
- 22/11/2026 — No browser `confirm()`/`prompt()`: use `askConfirm` in `web/static/confirm.js` (loaded by app and admin). E2E tests answer it with `confirm_ok` from `tests/e2e_platform.py`. A danger action gets `danger: true`; one that deletes data also `icon: "trash"`.
- 22/11/2026 — Admin action results show on the row that caused them (`say(key, …)` in `admin.js`), not at the top of the page. Playwright `get_by_role(name=…)` matches substrings, so "Đăng xuất" also hits "Đăng xuất mọi nơi"; use `exact=True`.
- 23/11/2026 — The admin page is ARIA tabs (`#tab-<name>` / `#panel-<name>`, open tab in the URL hash; without one it opens where work waits). E2E opens a tab with `tab(pg, name)` in `tests/e2e_admin.py` before touching its panel, and layout checks count only shown elements (`offsetParent`): hidden panels measure 0 px wide.
- 23/11/2026 — The full lesson list (`#lessonList`) lives on the `#lessons` screen, not on home; home has `#homeNext` (up to 3 next lessons). Its filter defaults to "Chưa xong", which hides done lessons: a test that clicks a finished lesson picks `#lessonFilter [data-filter=all]` first, after the list has rendered (the saved filter loads before it and would win). Filter and folded packages live in `user_pref` via `/api/prefs`.
- 23/11/2026 — The phone tab bar holds 6 items with Ask on; at 380 px and below it narrows its frame so each item stays ≥ 44 px and "Trang đầu" fits. A 7th item needs another plan; measure label width against item width in Chrome and WebKit at 320/360/390 px.
