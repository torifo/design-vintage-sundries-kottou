[English](#english) | [日本語](#japanese)

---

<a id="english"></a>

# IKKOKU — design-vintage-sundries-kottou

> **"Handed down from Edo to Heisei."**

A design study exploring a fictional Kyoto kobijutsu (fine antiques) dealer — third-generation, Kyoto Bijutsu Club affiliated — targeting **a 58-year-old art-history lecturer who collects Edo-period imari, Tang painting, and tea ware** and refuses anything with restoration ambiguity.

IKKOKU is a fictional dealer created for this design study.

## Overview

| | |
|---|---|
| **Brand** | IKKOKU (古美術 一徳) |
| **Persona** | kottou (Antiques / kobijutsu) |
| **Live Site** | [design.vintage-sundries-kottou.riumu.net](https://design.vintage-sundries-kottou.riumu.net/) |

## Design Concept

- **Color**: Lacquer black `#0c0a08` × deep navy `#1f2e4a` × old gold `#b88a3a` × porcelain `#f4f0e6` × cinnabar seal `#a8302a`
- **Typography**: Yuji Syuku (display, vertical) × Shippori Mincho B1 (subhead) × Noto Serif JP (body)
- **Aesthetic**: Museum-grade gravity × scroll/hanging-axis layout × vertical-rl heavily used
- **UX**: Tokonoma-style vertical-rl hero, four select works with full metadata, owner essay with red-seal sign-off, reservation-only contact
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
| **ブランド** | 古美術 一徳（IKKOKU） |
| **ペルソナ** | kottou（骨董 ・ 古美術） |
| **公開URL** | [design.vintage-sundries-kottou.riumu.net](https://design.vintage-sundries-kottou.riumu.net/) |

## デザインコンセプト

- **カラー**: 漆黒 × 群青 × 渋金 × 白磁 × 朱印
- **フォント**: Yuji Syuku（見出し ・ 縦書き）× Shippori Mincho B1（サブ）× Noto Serif JP（本文）
- **世界観**: 美術館的格調 × 軸物 ・ 巻物UI × 縦書き多用
- **UX**: 床の間風ヒーロー、逸品列伝4品（来歴 ・ 寸法 ・ 状態 ・ 箱 ・ 価格）、店主の鑑識観＋朱印、完全予約制
- **テクスチャ**: 漆の微細グレイン（SVG feTurbulence × overlay）

## 技術

- 純粋なHTML + CSS Custom Properties + Vanilla JS
- Google Fonts CDN、ビルド不要で GitHub Pages 対応

## 仕様書

詳細は [spec.md](./spec.md) を参照。デザイン判断の経緯は [DESIGN_LEARNINGS.md](./DESIGN_LEARNINGS.md) に。

## シリーズ

ヴィンテージ雑貨 ・ ペルソナシリーズ4作のうち1作。
ナビゲーターページ: [デザインショールーム](https://design-showroom.riumu.net/)
