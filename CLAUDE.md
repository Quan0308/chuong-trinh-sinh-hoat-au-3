# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

This is "Lật Ô Số", a quiz game for the Ấu 3 catechism session (TNTT, Xứ đoàn Thánh Phanxicô Xaviê, Giáo xứ Thạch Đà) on Sunday 27/12/2026. A Huynh trưởng (the MC) runs it on a projector in a lit hall, and the children answer out loud in 5 teams.

- All UI text is Vietnamese.
- Teams are always called "Chi đoàn 1–5", never "Đội".
- Points are stars (⭐, "tặng sao"), not flowers: flowers didn't fit Christmas.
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

- `TOPICS`: 2 topics. `t1` has 17 questions and `t2` has 19, exactly as in the question file `~/Downloads/CÂU HỎI SINH HOẠT ẤU 3.pdf` (which is the source for question wording, options and numbering).
  - Each topic has `start`, its first question number: `t1` is Câu 1–17 and `t2` is Câu 18–36, continuing from topic 1 like the file. The bauble and the question header show `cur.start+i`.
  - Each question is a tuple `[question, answer, explanation, imgKey?]`.
  - A question written `"Sắp xếp các chữ đúng vị trí:|a / b / c"` is a scramble. The part after `|` is the shuffled letters.
  - `imgKey` (`a`/`b`/`c`) points into `IMG`, which maps to `assets/*.jpg` and marks a "Đuổi hình bắt chữ" picture question.
- `WRONG[topicId][questionNumber]`: the 3 wrong options for multiple-choice questions.
  - Keys are **1-based** positions within the topic (not the displayed Câu number), while `openQ(i)` is 0-based.
  - Empty strings render as dashed blank slots. Most are still blank, waiting for the user to fill them in.
  - The correct answer's position A–D is rotated by formula in `buildOpts`, not stored.
- `WRAP`: the "Đúc kết" closing text for each topic.
- `TEAMS`: the team names and colours.
- `TOPIC_SECONDS`: 20 minutes per topic.
- `Q_SECONDS`: 10 s per question (the team found 20 s too long). The last 3 s turn red. It is a soft guide, not a rule: at 0 the timer stops and turns grey, with no overtime count and no alarm. It does **not** start when a question opens: the MC reads the question first, then clicks the clock or presses Space. While it waits, the clock says "bấm để chạy".

**Screens:** `<section class="screen">` elements are switched with `show(id)`.
- `home` → `board` (one topic's questions as a Christmas tree) → `q` (the question) → back to the board.
- The board is a Christmas tree in both topics. Each question is a round bauble (`button.tile.bauble`, colours `c0`–`c3`) hanging on the tree; the tree itself (jagged tiers, light strings, star, trunk, gifts) is a background SVG `#treeArt`.
  - `treeRows(n)` splits the questions into rows that grow from the top: 17 → 1·2·3·5·6 and 19 → 1·3·4·5·6.
  - A played bauble (`.done`) turns paper-coloured with a dashed border, a faded number and a green ✓.
  - `layoutTree()` measures `#grid`, works out the slot size `b` from the free space, draws `#treeArt` and positions each bauble. It runs from `renderBoard`, from `show("board")` (the board must be visible to measure) and on `resize`.
  - The bauble is drawn smaller than its slot (`BALL = .9`, the team asked for smaller baubles), so the tree shows more green. Tune `BALL` to resize the baubles; the number is `.6 × --b`.
  - `RH = 1.3` is the row spacing. The team wanted a taller, slimmer tree that doesn't look squashed: a bigger `RH` makes the tree taller and narrower, but the slot `b` shrinks, so raise `BALL` to compensate.
  - An earlier variant (each question as a slanted piece of the tree, with lights and ornaments once played) was tried and dropped in favour of baubles.
- `end` is the thank-you / Giáng Sinh page, opened from home.
- `#rail` is the fixed right column (`--railw`, `paper-2` panel with an ink left border), shown on `home`/`board`/`q` via `body.rail-on`, which narrows those screens. It is the one HUD cluster:
  - the topic clock `#topicClock` at the top, only in a topic (`body.in-topic`), so the top bars no longer hold a clock;
  - the "Bảng điểm" header (opens the big `score` screen);
  - one round avatar per chi đoàn (team colour + number, star-count pill under it, auto-battler style), sorted by stars with FLIP reordering. The leader gets a yellow ring, a yellow pill and a 👑. Click is +1. To take a star away, there is a red "−" badge that appears on hover (handled by one delegated capture listener on `.minus`), right-click, or Shift+1–5. A removal gives a short low beep and a red shake (`.drop`). Stars never go below 0. `renderRail()` is called from `renderHome`/`renderTeams`.
  - There is no separate award row. When the answer is shown, `#rail.give` shows a "⭐ Tặng sao" tip instead.
  - It hides below 900px wide.
- `score` is the big "Bảng điểm" ranking (`openScore`/`closeScore`), opened by the rail header or B; it returns to the screen it came from. The rail is hidden on `score` and `end`.
- Overlays: `#wrap` (Đúc kết) and `#ask` (the in-game "Chơi lại từ đầu?" confirm; don't use native `confirm()`/`alert()`).
- `cur` is the current topic object and `curQ` the current question index.

**Question modes**, set in `openQ`:
- Normal questions show A–D options (`#opts`).
- Scramble and picture questions set `#q.free`, which hides the options and the answer box and shows `#word` letter boxes instead.
  - The boxes are sized by CSS container-query vars `--n` (letters) and `--w` (words), so long answers stay on one line.
  - Clicking one box reveals that letter as a hint. Revealing every box calls `toggleAnswer()`.
  - `#q.pic` additionally enlarges the image.

**State:** `S = {done, clock, flowers, mute}` (`flowers` holds the star points; the name is kept so saved games still load) is saved to `localStorage` under key `latoso-au3-2026` through `save()` after every change, so a refresh mid-game loses nothing.
- It is per browser, so each tester has their own progress.
- "Chơi lại từ đầu" resets `done`, `clock` and `flowers`.

**Christmas theming:** `body.xmas` is toggled on only for topic `t2`. It shows the `.garland` light string under the top bar of the question screen. The garland is hidden on `board`, because the tree has its own lights and the height goes to the baubles. The end screen always shows the garland and the `STAR` SVG.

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
- 1–5: give a star to a chi đoàn.
- Shift+1–5: take one away (matched by `e.code`, so it works with Shift; the numpad works too).
- B: open or close the Bảng điểm.
- Esc: go back.
- M: mute.
- F: fullscreen.

The home "Phím tắt" panel lists these keys, so keep it in sync.

## Skills used for the UI

The user installed two Claude Code skills, in `~/.claude/skills/`, for this project. Load them with the Skill tool before UI or visual changes.

- **`game-ui-frontend`** (from OpenAI's game-studio plugin). This is the main reference here, and the game follows it:
  - Protect the play surface (the board and the question card).
  - Keep one primary control cluster (the right rail) and show secondary UI only in context, e.g. the tặng-sao tip, hint boxes, the overlays.
  - Save strong motion for state changes and rewards: tile flip, answer reveal, confetti.
  - Respect reduced motion.
  - Use DOM for text-heavy UI.
- **`design-taste-frontend`** (tasteskill, the "anti-slop" skill). It was used when the user said the first design looked AI-generated, and it led to the current TNTT-colour sticker system: committed palette tokens, deliberate font pairing, no generic gradients or glassmorphism.
  - Most of its rules target marketing websites and don't apply to this game: one section per screen, stock photographs, dealt heroes, the `gate.mjs` / `consistency.mjs` checker scripts.
  - Take its taste principles, not its page workflow.

## Preferences the user has stated

- Keep the MC screen minimal. Hide what isn't needed for the current step; for example, the "tặng sao" tip appears only once an answer is revealed.
- File names have no spaces or diacritics.
- The repo holds only `index.html`, `assets/` and this file.
