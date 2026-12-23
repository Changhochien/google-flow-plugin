# Video Shots & Scene Editor

## 1. Generate Video Shots
- **Option A — Animate / Start & End frames:** Click **`Animate`** (`製作動畫`) on a grid tile (or right-click -> `Animate`, or toggle `Animate` / `製作動畫` in `/edit/`), or in the redesigned prompt bar type **`/animate`** and pick `/animate` (`Animate from start & end frames`) to reveal **`Start`** (`開始`), **`Swap start and end frames`** (`交換初始和結束影格` `⇄`), and **`End`** (`結束`) slots above the prompt bar.
- **Option B — Direct Ingredients video:**
  - *Redesigned layout:* Type **`/video`** in the project prompt bar and pick `/video` (`Generate a video directly` — adds `Video` / `影片` pill and changes placeholder to `Describe video` / `描述影片`), attach references via `+` / `@` / `Cmd+V`, then click **`button "Settings trigger"`** (`設定觸發條件`) -> Aspect ratio (`16:9` / `9:16` radio group), **Model** (`Omni 1.2 Flash` with `360p`/`720p` + `Length` slider, or `Veo 3.1` variants), and Output count (`x1` for video; `x1`–`x4` supported).
  - *Classic layout:* Click **`button "Settings trigger"`** -> Mode **`Video`** -> **Video type** (`Frames` for `Start`/`End` keyframes, or `Ingredients` via `+`) -> Aspect ratio, Model, and Output count.
- **Camera moves:**
  - *Controlled angle transitions (wide-to-close-up, whip-pan, arc):* Generate `Start` and `End` stills in `/image` mode first (same full-frame location + clean character portraits), then place them in `/animate` (or classic `Video` -> `Frames`).
  - *Simple push-in, pull-back, tilt, orbit:* Use `Animate` (`Start` frame only) and describe camera motion in the prompt.
- **Credit check & submit:** Confirm displayed credits in `Settings trigger` with the user if > `0`, fill the prompt (`Describe video` / `描述影片` or classic `"What do you want to create?"`), and click **`Start generation`** (`開始生成`).
- **Wait & single-clip download:** Wait until all `^\d+%$` overlays disappear and the playable video tile (or terminal error tile) appears (videos take longer than images). Never download an error tile (`Generation failed`, `Unusual activity`, `生成失敗`, etc.)—record `flagged` and stop without retrying. To download a good clip directly, click the tile's **`Download`** (`下載`) button or right-click -> **`Download`** (or open `/edit/<uuid>` -> `Download media` / `More options` `⋮`).

## 2. Create or Open a Scene
- *Redesigned layout:* Under `All Media` (`所有媒體`), toggle **`Scenes`** (`場景`) in the top `Media filters` (`媒體篩選器`) bar and click **`New scene`** (`新場景`, `/project/<uuid>/scene/<scene-uuid>`).
- *Classic layout:* Click **`Add media menu`** (`+` in top bar) -> **`New scene`**, or click **`Scenes`** in the left `Project navigation` sidebar (`>= 1280px` viewport).

## 3. Assemble, Edit & Export
1. Click **`Add clip`** (`+`) on the timeline -> pick from **`Videos`** or **`Uploads`** / **`Upload media`**.
2. Refine via **`Toggle aspect ratio`** (`16:9` / `9:16`), playback controls, or the scene prompt bar (`"Select a clip to edit"`).
3. Click **`Download scene`** in the top bar and report the saved file path(s).
