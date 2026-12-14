# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

This is "Lật Ô Số", a quiz game for the Ấu 3 catechism session (TNTT, Xứ đoàn Thánh Phanxicô Xaviê, Giáo xứ Thạch Đà) on Sunday 27/12/2026. A Huynh trưởng (the MC) runs it on a projector in a lit hall, and the children answer out loud in 5 teams.

- All UI text is Vietnamese.
- Teams are always called "Chi đoàn 1–5", never "Đội".
- The questions and answers come from the program PDF (`~/Downloads/2026 - CHƯƠNG TRÌNH SINH HOẠT ẤU 3.pdf`). Don't reword them.

## Layout, build, deploy

The project is just two things:
- `index.html`: the whole game, with inline CSS and JS. The logo is embedded as base64.
- `assets/`: the 3 picture-puzzle images, referenced by relative path. `index.html` and `assets/` must stay side by side.

There is no build step, package manager, linter or test suite.

- **Run:** open `index.html` in Chrome. It works from `file://`.
- **Syntax check after editing JS:**
  ```bash
  node -e 'const h=require("fs").readFileSync("index.html","utf8");new Function(h.match(/<script>([\s\S]*)<\/script>/)[1]);console.log("JS OK")'
  ```
- **Visual check:** use headless Chrome screenshots at 1600×900 and 1280×720, which is the projector range. Make a temporary copy that:
  - replaces `localStorage.getItem(KEY)` with `null`;
  - injects calls after the `renderHome();` line (e.g. `openTopic(1);openQ(18);toggleAnswer();stopQTimer();`);
  - disables animations.

  Save the copy *inside this folder*, so `assets/` paths resolve, then delete it.
  ```bash
  "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --disable-gpu --hide-scrollbars \
    --window-size=1600,900 --virtual-time-budget=3000 --screenshot=out.png "file://$PWD/_t.html"
  ```
- **Deploy:** GitHub Pages from `main` of `Quan0308/chuong-trinh-sinh-hoat-au-3`. Live at https://quan0308.github.io/chuong-trinh-sinh-hoat-au-3/. To ship a change, commit and `git push`; Pages rebuilds in about a minute.

## Architecture (inside index.html)

**Content data** sits at the top of the `<script>`. Edit content here, not in the rendering code.

- `TOPICS`: 2 topics. `t1` has 17 questions and `t2` has 20.
  - Each question is a tuple `[question, answer, explanation, imgKey?]`.
  - A question written `"Sắp xếp các chữ đúng vị trí:|a / b / c"` is a scramble. The part after `|` is the shuffled letters.
  - `imgKey` (`a`/`b`/`c`) points into `IMG`, which maps to `assets/*.jpg` and marks a "Đuổi hình bắt chữ" picture question.
- `WRONG[topicId][questionNumber]`: the 3 wrong options for multiple-choice questions.
  - Keys are **1-based** question numbers, while `openQ(i)` is 0-based.
  - Empty strings render as dashed blank slots. Most are still blank, waiting for the user to fill them in.
  - The correct answer's position A–D is rotated by formula in `buildOpts`, not stored.
- `WRAP`: the "Đúc kết" closing text for each topic.
- `TEAMS`: the team names and colours.
- `TOPIC_SECONDS`: 20 minutes per topic.
- `Q_SECONDS`: 20 s per question. It is a soft guide, not a rule: at 0 the timer stops and turns grey, with no overtime count and no alarm.

**Screens:** `<section class="screen">` elements are switched with `show(id)`.
- `home` → `board` (the tile grid for one topic) → `q` (the question) → back to the board.
- `end` is the thank-you / Giáng Sinh page, opened from home.
- Overlays: `#wrap` (Đúc kết) and `#ask` (the in-game "Chơi lại từ đầu?" confirm; don't use native `confirm()`/`alert()`).
- `cur` is the current topic object and `curQ` the current question index.

**Question modes**, set in `openQ`:
- Normal questions show A–D options (`#opts`).
- Scramble and picture questions set `#q.free`, which hides the options and the answer box and shows `#word` letter boxes instead.
  - The boxes are sized by CSS container-query vars `--n` (letters) and `--w` (words), so long answers stay on one line.
  - Clicking one box reveals that letter as a hint. Revealing every box calls `toggleAnswer()`.
  - `#q.pic` additionally enlarges the image.

**State:** `S = {done, clock, flowers, mute}` is saved to `localStorage` under key `latoso-au3-2026` through `save()` after every change, so a refresh mid-game loses nothing.
- It is per browser, so each tester has their own progress.
- "Chơi lại từ đầu" resets `done`, `clock` and `flowers`.

**Christmas theming:** `body.xmas` is toggled on only for topic `t2`. It shows the `.garland` light string and dotted tile borders, and puts the `STAR` SVG in the spare grid cell. The end screen always shows the garland.

**Design system:** "sticker" style in TNTT scarf colours.
- Every control uses `.stk` (ink border + hard offset shadow).
- Colours are `:root` tokens: `--yellow`, `--red`, `--blue`, `--green`, `--ink`, `--paper`.
- Fonts come from Google Fonts, so the hall needs internet:
  - Lobster (`--card-font`) is only for titles.
  - Baloo 2 (`--display`) is for numbers and buttons.
  - Nunito is for body text.
- Sizes use `vh`/`clamp()` so the layout scales to the projector.
- Sounds are generated with Web Audio (`beep`/`ding`/`buzz`/`flip`), so there are no audio files.
- Animations respect `prefers-reduced-motion` (`RM`).

**Keyboard:**
- Space: start or stop the question timer.
- Enter: show or hide the answer.
- 1–5: give a flower to a chi đoàn (right-click a team chip removes one).
- Esc: go back.
- M: mute.
- F: fullscreen.

The home "Phím tắt" panel lists these keys, so keep it in sync.

## Skills used for the UI

The user installed two Claude Code skills, in `~/.claude/skills/`, for this project. Load them with the Skill tool before UI or visual changes.

- **`game-ui-frontend`** (from OpenAI's game-studio plugin). This is the main reference here, and the game follows it:
  - Protect the play surface (the board and the question card).
  - Keep one primary control cluster and show secondary UI only in context, e.g. the award row, hint boxes, the overlays.
  - Save strong motion for state changes and rewards: tile flip, answer reveal, confetti.
  - Respect reduced motion.
  - Use DOM for text-heavy UI.
- **`design-taste-frontend`** (tasteskill, the "anti-slop" skill). It was used when the user said the first design looked AI-generated, and it led to the current TNTT-colour sticker system: committed palette tokens, deliberate font pairing, no generic gradients or glassmorphism.
  - Most of its rules target marketing websites and don't apply to this game: one section per screen, stock photographs, dealt heroes, the `gate.mjs` / `consistency.mjs` checker scripts.
  - Take its taste principles, not its page workflow.

## Preferences the user has stated

- Keep the MC screen minimal. Hide what isn't needed for the current step; for example, the award row appears only once an answer is revealed.
- File names have no spaces or diacritics.
- The repo holds only `index.html`, `assets/` and this file.
