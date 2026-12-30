[English](#english) | [日本語](#japanese)

---

<a id="english"></a>

# ITTOKU — design-vintage-sundries-kottou

> **"Handed down from Edo to Heisei."**

A design study exploring a fictional Kyoto kobijutsu (fine antiques) dealer — third-generation, Kyoto Bijutsu Club affiliated — targeting **a 58-year-old art-history lecturer who collects Edo-period imari, Tang painting, and tea ware** and refuses anything with restoration ambiguity.

ITTOKU is a fictional dealer created for this design study.

## Overview

| | |
|---|---|
| **Brand** | ITTOKU (古美術 一徳) |
| **Persona** | kottou (Antiques / kobijutsu) |
| **Live Site** | [design.vintage-sundries-kottou.riumu.net](https://design.vintage-sundries-kottou.riumu.net/) |

## Design Concept

- **Color**: Lacquer black `#0c0a08` × deep navy `#1f2e4a` × old gold `#b88a3a` × porcelain `#f4f0e6` × cinnabar seal `#a8302a`. Gold and cinnabar are for lines, frames, seals and large numerals; small text uses `#c89c51` (gold), `#a89f94` (grey), `#de5a54` (cinnabar)
- **Typography**: Yuji Syuku (display, vertical, buttons) × Shippori Mincho B1 500 (body and captions). Body 15–16px, nothing under 12px
- **Aesthetic**: Museum-grade gravity × scroll/hanging-axis layout × vertical-rl heavily used
- **UX**: Tokonoma-style hero (hanging scroll beside the headline, even at 360px), four select works with full metadata, owner essay with red-seal sign-off, reservation-only contact
- **Buttons**: Gold hairline only, never filled; 16px and 14px text, both 48px high, square corners. Gold rises from the bottom on hover
- **Menu**: Below 760px, a "メニュー" button unrolls a scroll of vertical links from the header (`popover`); from 760px the same list sits in the header
- **Signature motion**: The hanging scroll unrolls once on load — the roller drops, overshoots slightly and settles, then the seal is pressed
- **Texture**: Lacquer micro-grain (SVG turbulence with overlay)

## Tech Stack

- Pure HTML + CSS Custom Properties + Vanilla JS
- Google Fonts CDN
- No framework, no build step — GitHub Pages ready

## Spec

See [spec.md](./spec.md) for the full design specification.

## Install as a skill / スキルとして導入

This repo ships a cross-agent **`SKILL.md`** (open standard) usable by both Claude Code and Codex CLI as a design-reference skill. Link the repo into the agent's skills directory:

このリポジトリは Claude Code / Codex CLI 共通の **`SKILL.md`**（オープン標準）を同梱し、デザイン参照スキルとして使えます。

```bash
# Claude Code
ln -s "$(pwd)" ~/.claude/skills/design-vintage-sundries-kottou
# Codex CLI
ln -s "$(pwd)" ~/.codex/skills/design-vintage-sundries-kottou
```

Restart the agent; it is matched automatically by the skill's `description` (skill name: `design-vintage-sundries-kottou`). / エージェント再起動後、`description` に基づき自動マッチします。

## Part of

vintage-sundries persona series — 1 of 4. Navigator: [design showroom](https://design-showroom.riumu.net/)

---

<a id="japanese"></a>

# 古美術 一徳 — design-vintage-sundries-kottou（日本語）

> **「江戸より平成へ、手渡された逸品。」**

ヴィンテージ雑貨 ・ デザイン研究シリーズの骨董ペルソナ。**58歳・美術史講師の真剣コレクター**——江戸期の古伊万里・唐津・書画・蒔絵を、来歴の確かなものだけ集める層——に特化した、京都・上京区の老舗古美術商（三代目）という設定の架空店舗です。

古美術 一徳は本デザイン研究のために作成した架空店舗です。

## 概要

| | |
|---|---|
| **ブランド** | 古美術 一徳（ITTOKU） |
| **ペルソナ** | kottou（骨董 ・ 古美術） |
| **公開URL** | [design.vintage-sundries-kottou.riumu.net](https://design.vintage-sundries-kottou.riumu.net/) |

## デザインコンセプト

- **カラー**: 漆黒 × 群青 × 渋金 × 白磁 × 朱印。渋金と朱は線・枠・印・大きな数字に使い、小さな字には明るめの金 `#c89c51`・灰 `#a89f94`・朱 `#de5a54` を使う
- **フォント**: Yuji Syuku（見出し・縦書き・ボタン）× Shippori Mincho B1 500（本文・添え書き）。本文 15〜16px、いちばん小さい字も 12px
- **世界観**: 美術館的格調 × 軸物・巻物UI × 縦書き多用
- **UX**: 床の間風ヒーロー（360px でも主題の左に軸を掛ける）、逸品列伝4品（来歴・寸法・状態・箱・価格）、店主の鑑識観＋朱印、完全予約制
- **ボタン**: 渋金の線だけで、塗らない。文字は 16px と 14px、高さはどちらも 48px、角は丸めない。触れると金が下から満ちる
- **メニュー**: 760px 未満は「メニュー」で、縦書きのリンクが帯の下から巻き下りる（`popover`）。760px からは同じリストを帯に並べる
- **その店らしい動き**: 開いたとき一度だけ、床の間の軸が巻き下りる。軸棒が少し行き過ぎて戻り、最後に印が押される
- **テクスチャ**: 漆の微細グレイン（SVG feTurbulence × overlay）

## 技術

- 純粋なHTML + CSS Custom Properties + Vanilla JS
- Google Fonts CDN、ビルド不要で GitHub Pages 対応

## 仕様書

詳細は [spec.md](./spec.md) を参照。デザイン判断の経緯は [DESIGN_LEARNINGS.md](./DESIGN_LEARNINGS.md) に。

## シリーズ

ヴィンテージ雑貨 ・ ペルソナシリーズ4作のうち1作。
ナビゲーターページ: [デザインショールーム](https://design-showroom.riumu.net/)

## ライセンス

© 2026 torifo. All rights reserved.

無断での利用・改変・再配布はできません。

同梱の `SKILL.md` を手元のエージェントに読ませて、デザインの参考にすることはできます。
