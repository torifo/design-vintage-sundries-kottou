---
name: design-vintage-sundries-kottou
description: "vintage sundries / zakka shop landing-page design study — 'kottou' theme/persona (pure HTML/CSS/JS, no build). Use when designing a 'kottou'-style vintage sundries / zakka shop site aesthetic. Handed down from Edo to Heisei. vintage sundries / zakka shopの「kottou」テーマLPのデザイン参照スキル。"
---

# design-vintage-sundries-kottou

A landing-page **design study** for a fictional **kottou**-theme vintage sundries / zakka shop (pure HTML + CSS + vanilla JS, no build, GitHub-Pages ready). Use this as a **style / design-system reference** when building a similar aesthetic.

架空の「kottou」テーマのvintage sundries / zakka shop LP デザイン研究。同種の世界観を作るときの**スタイル／デザインシステム参照**として使う。

## When to use / 使いどころ
- **EN:** designing a 'kottou'-style vintage sundries / zakka shop site — match its palette, typography and layout discipline.
- **JP:** 「kottou」系のvintage sundries / zakka shopサイトを設計するとき。配色・タイポ・レイアウト規律を流用。

## Bundled assets / 同梱アセット
This skill folder is the reference implementation — start from these files:
- `index.html` — the whole page in one file: markup, `<style>` (design tokens in `:root` + layout) and a short `<script>` / 1 枚で完結（CSS の変数も JS もこの中）
- `spec.md` — design decisions and measured values (see 「ボタンと配置の決まり（2026-12）」) / 決めた値の表
- `DESIGN_LEARNINGS.md` — what to watch for when building the next one / 次に作るときに効くこと
- `README.md` — full bilingual doc, brand context and series links

## Design reference / デザイン参照
_Lifted from the repo README — see README.md for the complete, bilingual version._

### Overview
| | |
|---|---|
| **Brand** | ITTOKU (古美術 一徳) |
| **Persona** | kottou (Antiques / kobijutsu) |
| **Live Site (planned)** | `design.vintage-sundries-kottou.riumu.net` |

### Design Concept
- **Color**: Lacquer black `#0c0a08` × deep navy `#1f2e4a` × old gold `#b88a3a` × porcelain `#f4f0e6` × cinnabar seal `#a8302a`. Gold and cinnabar are for lines, frames, seals and large numerals; small text uses `#c89c51` (gold), `#a89f94` (grey), `#de5a54` (cinnabar)
- **Typography**: Yuji Syuku (display, vertical, buttons) × Shippori Mincho B1 500 (body and captions). Body 15–16px, nothing under 12px
- **Aesthetic**: Museum-grade gravity × scroll/hanging-axis layout × vertical-rl heavily used
- **UX**: Tokonoma-style hero (hanging scroll beside the headline, even at 360px), four select works with full metadata, owner essay with red-seal sign-off, reservation-only contact
- **Buttons**: Gold hairline only, never filled; 16px and 14px text, both 48px high, square corners. Gold rises from the bottom on hover
- **Menu**: Below 760px, a "メニュー" button unrolls a scroll of vertical links from the header (`popover`); from 760px the same list sits in the header
- **Signature motion**: The hanging scroll unrolls once on load — the roller drops, overshoots slightly and settles, then the seal is pressed
- **Texture**: Lacquer micro-grain (SVG turbulence with overlay)

### 概要
| | |
|---|---|
| **ブランド** | 古美術 一徳（ITTOKU） |
| **ペルソナ** | kottou（骨董 ・ 古美術） |
| **公開URL（予定）** | `design.vintage-sundries-kottou.riumu.net` |

### デザインコンセプト
- **カラー**: 漆黒 × 群青 × 渋金 × 白磁 × 朱印。渋金と朱は線・枠・印・大きな数字に使い、小さな字には明るめの金 `#c89c51`・灰 `#a89f94`・朱 `#de5a54` を使う
- **フォント**: Yuji Syuku（見出し・縦書き・ボタン）× Shippori Mincho B1 500（本文・添え書き）。本文 15〜16px、いちばん小さい字も 12px
- **世界観**: 美術館的格調 × 軸物・巻物UI × 縦書き多用
- **UX**: 床の間風ヒーロー（360px でも主題の左に軸を掛ける）、逸品列伝4品（来歴・寸法・状態・箱・価格）、店主の鑑識観＋朱印、完全予約制
- **ボタン**: 渋金の線だけで、塗らない。文字は 16px と 14px、高さはどちらも 48px、角は丸めない。触れると金が下から満ちる
- **メニュー**: 760px 未満は「メニュー」で、縦書きのリンクが帯の下から巻き下りる（`popover`）。760px からは同じリストを帯に並べる
- **その店らしい動き**: 開いたとき一度だけ、床の間の軸が巻き下りる。軸棒が少し行き過ぎて戻り、最後に印が押される
- **テクスチャ**: 漆の微細グレイン（SVG feTurbulence × overlay）

## Tech / 技術
- Pure HTML + CSS Custom Properties + Vanilla JS
- Google Fonts CDN (Yuji Syuku + Shippori Mincho B1 500)
- No framework, no build step — GitHub Pages ready

## How to apply / 適用方法
1. Reuse the custom properties in the `:root` of `index.html` (color / type / header height / spacing / easing) as the design-system base.
2. Copy the `index.html` layout as the starting structure, then swap brand name and content.
3. Keep the palette, font pairing and layout discipline described above.

## 流用するときの決まり / Rules when reusing
- **縦書き / Vertical text**: 一行を 1 つの要素（`.gyou`）に流し、紙の大きさは文字の量に合わせる。1 文字ずつ `span` で組んだり、全角空白で間を空けたりしない。 / Keep each vertical line in one element and let the paper hug the text. No per-character spans, no full-width spaces for gaps.
- **折り返し / Line breaks**: 見出しと品名は `.ph`、段落は `word-break:keep-all` と文節ごとの `<wbr>`。最後の文節は 5 字以上にして、行末に 2〜3 字だけ残さない。語の間の空きは空白の文字でなく `.ma`。 / `.ph` for headings and item names; `word-break:keep-all` plus a `<wbr>` per phrase for paragraphs, with a last phrase of five characters or more; `.ma` instead of a space character for intentional gaps.
- **色 / Color**: 渋金と朱は飾り（線・枠・印・大きな数字）、文字は `--kin-moji`・`--hai-moji`・`--shu-moji`。暗い地で 4.5:1 を割らない。 / Raw gold and cinnabar are decorative; text uses the `-moji` tones, 4.5:1 or more on the dark ground.
- **動き / Motion**: 見せ場は軸の巻き下り 1 か所で、開いたとき一度だけ。紙（`clip-path`）と軸棒（`translate`）は同じ曲線 `--bane` で動かす。商品カードは動かさない。 / One showpiece: the scroll unrolls once on load, paper and roller on the same `--bane` curve. Product cards stay still.
- **数字 / Numerals**: 「一」の隣に「─」を置かない（見分けがつかない）。「〇七五（四四一）」「十一時より十八時」「三五・五糎」と書く。 / Never put a dash next to the numeral 一; the two look the same.
- **絵 / Illustration**: 写真は使わず、平らな SVG で描く。品名・寸法・説明と合う形にする（大鉢を壺の形で描かない）。人物は顔を描かず、後ろ姿と手元の道具を、入り抜きのある金の線で見せる。 / No photos: flat SVG that matches the item's name, size and description. Show people from behind, faceless, with their tools, in tapered gold lines.

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.
