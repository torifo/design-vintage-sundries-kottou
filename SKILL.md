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
- `index.html` — full page markup
- `style.css` — design tokens (CSS custom properties) + layout
- `script.js` — vanilla JS (if present)
- `README.md` — full bilingual doc, brand context and series links

## Design reference / デザイン参照
_Lifted from the repo README — see README.md for the complete, bilingual version._

### Overview
| | |
|---|---|
| **Brand** | IKKOKU (古美術 一徳) |
| **Persona** | kottou (Antiques / kobijutsu) |
| **Live Site (planned)** | `design.vintage-sundries-kottou.riumu.net` |

### Design Concept
- **Color**: Lacquer black `#0c0a08` × deep navy `#1f2e4a` × old gold `#b88a3a` × porcelain `#f4f0e6` × cinnabar seal `#a8302a`
- **Typography**: Yuji Syuku (display, vertical) × Shippori Mincho B1 (subhead) × Noto Serif JP (body)
- **Aesthetic**: Museum-grade gravity × scroll/hanging-axis layout × vertical-rl heavily used
- **UX**: Tokonoma-style vertical-rl hero, four select works with full metadata, owner essay with red-seal sign-off, reservation-only contact
- **Texture**: Lacquer micro-grain (SVG turbulence with overlay)

### 概要
| | |
|---|---|
| **ブランド** | 古美術 一徳（IKKOKU） |
| **ペルソナ** | kottou（骨董 ・ 古美術） |
| **公開URL（予定）** | `design.vintage-sundries-kottou.riumu.net` |

### デザインコンセプト
- **カラー**: 漆黒 × 群青 × 渋金 × 白磁 × 朱印
- **フォント**: Yuji Syuku（見出し ・ 縦書き）× Shippori Mincho B1（サブ）× Noto Serif JP（本文）
- **世界観**: 美術館的格調 × 軸物 ・ 巻物UI × 縦書き多用
- **UX**: 床の間風ヒーロー、逸品列伝4品（来歴 ・ 寸法 ・ 状態 ・ 箱 ・ 価格）、店主の鑑識観＋朱印、完全予約制
- **テクスチャ**: 漆の微細グレイン（SVG feTurbulence × overlay）

## Tech / 技術
- Pure HTML + CSS Custom Properties + Vanilla JS
- Google Fonts CDN
- No framework, no build step — GitHub Pages ready

## How to apply / 適用方法
1. Reuse `style.css` custom properties (color / type / spacing tokens) as the design-system base.
2. Copy `index.html` layout as the starting structure, then swap brand name and content.
3. Keep the palette, font pairing and layout discipline described above.

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.
