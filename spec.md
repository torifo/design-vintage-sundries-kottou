# 古美術 一徳 — vintage-sundries/kottou Spec

**Status:** Approved
**Author:** torifo
**Created:** 2026-05-23
**Updated:** 2026-12-23

---

## 1. Overview

### Problem Statement
和骨董を真剣に蒐集する50代以上のコレクターは、商業性が強すぎるEC的なデザインを「信頼に値しない」と感じる。美術館図録・茶道具会のような「格調」の Web 翻訳が市場に少なく、本物を扱う古美術商が新規顧客と出会う Web 上の場が乏しい。

### Goal
京都・上京区の老舗古美術商（三代目）という設定で、江戸〜大正の和骨董を扱う架空店舗「古美術 一徳（ITTOKU）」を、漆黒×渋金×群青×白磁の重厚配色、Yuji Syuku＋ Shippori Mincho B1 の縦書き多用、款記・朱印モチーフ、巻物的UIで実装し、美術館・図録のような格調を Web で再現する。

### Non-Goals
- カート、即時購入、ポイント機能
- SNS シェアボタン
- ライトモード、軽い装飾

### Background
- 古美術 一徳（ITTOKU）は本デザイン研究のための架空店舗
- 同シリーズ4作の中で「ダーク・縦書き多用・格調」が唯一のサイト

---

## 2. User Stories

| ID | Persona | Want to | So that |
|----|---------|---------|---------|
| US-01 | 美術史講師の50代コレクター | ページを開いた瞬間に「美術館図録の格」を感じたい | 信頼に値する店だと直感できる |
| US-02 | 同上 | 商品の来歴 ・ 状態 ・ 寸法を詳細に確認したい | 真贋を判断する材料が揃う |
| US-03 | 同上 | 店主の鑑識観を読みたい | 価格より前に商売の姿勢を理解したい |
| US-04 | 同上 | 来店予約フローを確認したい | 完全予約制の店をしっかり訪問できる |

### Acceptance Criteria

**US-01:**
- WHEN ページが読み込まれた THEN 床の間の軸が上から巻き下り、大型明朝の主題と並ぶ（360px 幅でも、軸・主題・「来店の御案内」が最初の画面に入る）
- WHEN 表示後 THEN 漆黒の背景＋渋金のアクセントで美術館的「格」が感じられる

**US-02:**
- WHEN 逸品列伝セクションに到達した THEN 4品の SVG＋名称＋時代＋寸法＋状態＋付属＋価格が確認できる
- WHEN 商品の説明文を読んだ THEN 鑑定書付・本歌・修理なしなどの語彙が使われている

**US-03:**
- WHEN 「鑑識の言」セクションに到達した THEN 縦書き引用＋本文＋朱印で店主の哲学が示される

**US-04:**
- WHEN 「来店」セクションに到達した THEN 完全予約制 ・ 鑑定相談フロー ・ 古物商番号が表示される

---

## 3. Functional Requirements

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-01 | 床の間ヒーロー（軸物風縦書き） | P0 | 上に渋金の八双、下に軸先の付いた軸棒。文は「古きを知り」「新たに逸品を蒐む」の二行 |
| FR-02 | 逸品列伝（4商品 SVG＋カード） | P0 | 寸法・状態・箱・価格。絵は品名と説明に合う形を描く（大鉢は見込みを正面に、茶碗は横から） |
| FR-03 | 鑑識の言（縦書き＋本文＋朱印） | P0 | 店主哲学 |
| FR-04 | 当店の来歴（年表5項目） | P1 | 縦のタイムライン |
| FR-05 | 当代主人（プロフィール＋勲功バッジ） | P0 | 美術倶楽部所属。挿絵は、月を背に拡大鏡で茶碗を見る羽織の後ろ姿（顔は描かない） |
| FR-06 | 御来店＋鑑定予約 | P0 | 古物商番号必須 |
| FR-07 | スクロールリビール（shizuka） | P1 | 10px、0.9s。最初の画面は開いたとき、下の節は画面に入ったときに一度だけ |
| FR-08 | ヘッダー（朱印＋ブランド明朝） | P0 | sticky。760px 未満はメニューを軸のように巻き下ろす |
| FR-09 | モバイル対応（360px） | P0 | 縦書きのまま、軸を主題の左に小さく掛ける |

---

## 4. Architecture

```
kottou/index.html
├── <header>                       # 朱印＋明朝ロゴ
├── <section class="tokonoma">     # 床の間ヒーロー
├── <section id="ippin">           # 逸品列伝 4品
├── <section id="kanshiki">        # 鑑識の言
├── <section id="raireki">         # 来歴 年表
├── <section id="shujin">          # 当代主人
├── <section id="annai">           # 御来店＋鑑定予約
└── <footer>                       # 頁の中の 5 節へのリンク
```

### Key Design Decisions

| Decision | Chosen | Rationale | Rejected |
|----------|--------|-----------|----------|
| テーマ | ダーク（漆黒） | 美術館図録の格 | ライト |
| 主書体 | Yuji Syuku | 落款的明朝 | Hina Mincho（軽い） |
| 装飾 | 朱印 ・ 識箱 ・ 軸物 | 古美術の語彙 | テープ ・ ポラロイド |
| アニメ | shizuka（静か）＋軸の巻き下り 1 か所 | 茶事的所作。軸を掛ける所作だけを見せ場にする | 強いスライド、商品カードの動き |
| 縦書き | 多用（軸・鑑識の言・開くメニュー） | 縦組み図録 | 全横書き |
| 来店ボタン | 線だけの「御案内」 | 商業的に見せない | 塗りの主ボタン |

---

## 5. Design System

### Color Palette
```css
--shikkoku:#0c0a08;        /* 漆黒 */
--kuro:#1a1612;
--gunjo:#1f2e4a;            /* 群青 */
--gunjo-asa:#3a4a6a;
--shibukin:#b88a3a;         /* 渋金 */
--shibukin-koi:#8a6325;
--hakuji:#f4f0e6;           /* 白磁 */
--hakuji-uss:#d8d0c0;
--shuin:#a8302a;            /* 朱印 */
--kobi:#6a4a30;

/* 文字用。上の渋金・朱は飾り（線・枠・印・大きな数字）に使う */
--kin-moji:#c89c51;         /* 漆黒に対して 7.8:1 */
--hai-moji:#a89f94;         /* 7.6:1 */
--shu-moji:#de5a54;         /* 5.4:1 */
```

### Typography
```css
--font-yu:'Yuji Syuku','Shippori Mincho B1',serif;            /* 見出し・縦書き・ボタン */
--font-shippori:'Shippori Mincho B1','Noto Serif JP',serif;    /* 本文・サブ見出し・キャプション（500 だけを読み込む） */
```

### Texture & Motion
```css
/* 漆の微細質感 */
body::before {
  background: url("...feTurbulence baseFrequency=.95...");
  mix-blend-mode: overlay;
  opacity: .5;
}

/* shizuka リビール */
@keyframes shizuka{ from{ opacity:0; translate:0 10px } }
.reveal{ animation: shizuka .9s cubic-bezier(.16,1,.3,1) both }

/* 軸の巻き下り：紙の clip-path と軸棒の translate を、同じばねの曲線で動かす */
@keyframes hiraku{ from{ clip-path: inset(0 0 100%) } }
@keyframes orosu{ from{ translate: 0 calc(-100% + 11px) } }
```

---

## 9. Testing Strategy

| Layer | Scenarios |
|-------|-----------|
| Desktop (1280px) | 軸物縦書き表示、商品 SVG の暗色フレーム、縦組キャプション可読 |
| Mobile (360px) | 軸は主題の左に並び、「来店の御案内」まで最初の画面に入る。メニューの開閉。商品カードは縦並び |
| アニメ | 軸の巻き下りと shizuka は 1 回のみ、`prefers-reduced-motion` で停止し、最初から見えている |
| ホバー | nav 下線が真ん中から伸びる、ボタンは金が下から満ちる、商品カードは静止 |
| フォント | Yuji Syuku・Shippori Mincho B1 正常 |

---

## 10. Implementation Notes

- **床の間軸物**: 上に渋金の帯（`border-top:8px`）と掛け釘（`::before`）、下に軸棒と左右の軸先（`::after`、`--jikubou`）。一行を 1 つの要素（`.gyou`）に流し、紙は文字の量に合わせる
- **朱印モチーフ**: 全セクションで `background: var(--shuin)` の四角＋白文字「徳/印」を統一マークとして使用
- **款記キャプション**: 商品名の下に小サイズの英字 ・ 時代バッジ ・ 寸法 ・ 状態 ・ 箱を `dl` で構造化
- **来歴年表**: 縦線＋斜め四角のマーカーで「巻物的」連続性を表現
- **完全予約制**: 来店ボタンを「来店予約のお問い合わせ」と書字、商業的 CTA を回避。押すと電話の行（`#denwa`）へ移り、その行が一度だけ灯る

---

## ボタンと配置の決まり（2026-12）

| 項目 | 決まり |
|------|--------|
| ボタン | 標準 16px（`.btn`）と小 14px（`.menu-btn`）の 2 つ。高さはどちらも 48px、太さ 400、角丸 0、渋金の線 1px。塗りの主ボタンは置かない |
| 頭の帯 | `--bar`：760px 未満 64px、760px 以上 80px。狭い画面は店名と「メニュー」の 1 行、広い画面は同じ 4 項目を横に並べる |
| 開くメニュー | `popover`。帯の下から 0.38 秒で巻き下りる。縦書き 21.6px、一枚の高さ 184px、右から左へ並べる |
| 節の間隔 | `--sec`：760px 未満 72px、760px 以上 112px。左右の余白は全部の節で `--side`（中身の幅は 1120px まで） |
| 段の切り替え | 600px（軸の右に本文、品の絵と説明を横に）、760px（帯・鑑識・来店が横並び）、880px（主題を大きく）、1080px（品を 2 列） |
| 文字の大きさ | 本文 15〜16px。英字の添え書きも 12px を割らない |
| 文字の色 | 金 `--kin-moji`、灰 `--hai-moji`、朱 `--shu-moji`。`--shibukin`・`--shuin` は線・枠・印・大きな数字だけ |
| 折り返し | 見出しと品名は `.ph`、段落は `word-break:keep-all` と文節ごとの `<wbr>`（最後の文節は 5 字以上）。記号をまたいで続ける語は `.tsuzuki`、語の間の空きは空白の文字でなく `.ma` |
| その店らしい動き | 軸の巻き下り。手本は UI Moments の Pull Cord Lamp（引く → 弾んで戻る → 灯る）。軸棒が 1.7 秒で下りて 2.7% 行き過ぎて戻り、印が 0.35 秒で押される。曲線は `--bane` |
| ほかの動き | ボタンは金が下から満ちる（0.3 秒）、リンクは下線が真ん中から伸びる（0.35 秒）、店の印は触れると傾く。押すと 0.1 秒で縮む |

---

## 11. Open Questions

| # | Question | Status |
|---|----------|--------|
| 1 | 商品 SVG を実写へ差し替えるか | Open |
| 2 | 鑑定書 PDF のサンプルを掲載するか | Open |
| 3 | 来店予約をフォーム化するか、書面のみとするか | Open |

---

## References

- [navigator README](../README.md)
- Font: [Yuji Syuku](https://fonts.google.com/specimen/Yuji+Syuku), [Shippori Mincho B1](https://fonts.google.com/specimen/Shippori+Mincho+B1)
- Inspiration: 五島美術館図録、根津美術館 Web、出光美術館図録、京都美術倶楽部関連書籍
