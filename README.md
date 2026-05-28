# 15パズル スライド

- **タイトル**: 15パズル スライド
- **スラグ**: 71-fifteen-puzzle-slide
- **カテゴリ**: O:games / バケット: playful
- **スコア**: F10 N5 V7 FUN9 R1 = 8.5

## 機能要旨

4x4 グリッド上の 15 枚タイル + 空き 1 マスを動かして 1〜15 の昇順に並べるクラシックパズル。シャッフルは完成形から 100 手ランダムに戻すため必ず解ける。経過時間（0.1 秒刻み）と手数を表示し、クリア時に最短手数 / 最短時間を localStorage で更新。

## 使い方

1. 「シャッフル」ボタンを押す
2. 空きマスに隣接するタイルをクリック（またはキーボード矢印キー）で移動
3. すべて昇順に並べたらクリア・タイルがパルス表示
4. 「完成形」ボタンで初期状態にリセット

## localStorage キー

- `fifteen-puzzle-slide:bestMoves` — 最短手数（整数文字列）
- `fifteen-puzzle-slide:bestTime` — 最短秒数（小数1桁）

## ビジュアル要件

- 配色: cyan-900 / sky-300 ベース・グラデ背景
- 影付きタイル（box-shadow で立体感）
- アニメ: タイル移動 transition + クリア時 pulse アニメ

## a11y

- 全 button に `aria-label`
- 結果領域 `aria-live="polite"` (role=status)
- 盤面は `role="grid"` / 各セルは `role="gridcell"`
- 矢印キー対応（キーボード操作可）

## 外部依存

- Tailwind CDN のみ
- Google Fonts ゼロ・外部 API ゼロ

## 起動方法

`index.html` をブラウザで開くだけ。
