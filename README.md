# LED Dot Editor

A small web editor for 8x8 and 5x5 LED dot matrices, such as M5Stack Chain RGB, Unit Puzzle, and Atom Matrix.

Try it here: https://linclip.github.io/led-dot-editor/

![LED Dot Editor](led-dot-editor.png)

## Features

- Click a dot to light it, click again with the same color to turn it off
- Drag to draw, right-click to erase
- 16-color palette plus a custom color picker
- Small preview at about 1/5 size, close to how the real display looks
- Switch between 8x8 (Chain RGB / Unit Puzzle) and 5x5 (Atom Matrix)
- Four pattern slots with copy between slots
- Animation preview: mark slots for playback and repeat them at an adjustable speed
- Copy the pattern as a C array (`0xRRGGBB`, `-1` for off), and paste an array back in to load it
- Save as PNG

## 日本語

8x8／5x5のLEDドットマトリクス（M5Stack Chain RGB、Unit Puzzle、Atom Matrixなど）の絵をブラウザで試作できる小さなエディタです。

こちらで使えます: https://linclip.github.io/led-dot-editor/

- クリックで点灯、同じ色をもう一度クリックで消灯
- ドラッグでなぞって描画、右クリックで消しゴム
- 16色パレット＋カスタム色
- 約1/5サイズの実物イメージ表示
- 8x8（Chain RGB／Unit Puzzle）と5x5（Atom Matrix）の切替
- パターンは4枠にストックでき、枠同士でコピー可能
- 「再生」を付けた枠を繰り返すアニメーション確認（速度調整可）
- C言語の配列としてコピー（`0xRRGGBB`、消灯は `-1`）、配列を貼り付けて読み込みも可能
- PNG保存
