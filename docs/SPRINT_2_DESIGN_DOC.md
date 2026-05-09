# Sprint 2 — Draft UI + Match Flow 設計書

Phase 1 / Sprint 2 の事前設計書。コード変更前の論点整理・選択肢提示・既存コードへの影響予測を目的とする。Sprint 1 のスモークテスト完了 → 修正があれば反映 → 本書レビュー → 実装着手、の順で運用する。

---

## 1. Sprint 2 スコープ

### 含むもの
- **MAX_STOCKS の 3 → 2 への変更**（Spec 4.3）
- **augmentdraft シーンの追加**（5枚抽選 → 各プレイヤー 2 枚選択 → 30 秒タイマー → 自動フォールバック）
- **シーン遷移の更新**（select → augmentdraft → stageselect → vsintro → battle → result）
- **MatchHUD の augment アイコン表示と発動フラッシュ**
- **結果画面の augment サマリー表示と 3 択メニュー**（もう一度 / キャラ変更 / タイトル）
- **End-to-end スモーク**（タイトルから結果まで全画面を 2P で通す）

### 含まないもの（Sprint 3 以降）
- AI の augment 選択ロジック（Sprint 3：AI実装）
- 5 段階 AI 難易度（Sprint 3）
- ステージ選択画面の改修（既存5ステージをそのまま使用）
- オンライン PvP / デイリーチャレンジ（Phase 2 以降）

### Sprint 1 からの引継ぎ前提
- `AUGMENTS` レジストリ（12 種）と `pendingAugmentEquip` 状態は既に存在
- `applyEquippedAugments(p)` は `initBattle` から既に呼ばれている
- HUD フラッシュ規約 `ev._<id>Flash = true` は既に各 augment が立てている → Sprint 2 はこのフラグを HUD 側で「拾う」だけ

---

## 2. 画面遷移フロー設計

### 2.1 既存フロー（Sprint 1 完了時点）

```
title
  └─ [Enter] →  select  ←─────────────┐
                  ├─ [cpu mode]        │
                  │   └─ difficulty    │
                  │        └─ stageselect → vsintro → battle ──┐
                  └─ [vs mode]                                  │
                       └─ stageselect → vsintro → battle ──────┤
                                                                │
                            [ESC after gameOver]                │
                                  ├─ ENTER: リマッチ → vsintro ─┤
                                  └─ ESC:   キャラ変更 → select ┘
```

> 既存実装（line 15159+）は `gameOver && winner >= 0` 時に同じ `battle` シーン上で 4 フェーズの GAME SET 演出を流し、ENTER でリマッチ / ESC でキャラ変更へ抜ける。**シーン状態は battle のまま**で result を扱っている点に注意。

### 2.2 Sprint 2 後のフロー

```
title
  └─ [Enter] →  select  ←─────────────────────┐
                  ├─ [cpu mode]                │
                  │   └─ difficulty            │
                  │        └─ augmentdraft ────┤
                  └─ [vs mode]                 │
                       └─ augmentdraft ────────┤
                                               │
                  augmentdraft                 │
                    └─ 両者2枚確定 → stageselect
                                       └─ vsintro → battle ──┐
                                                              │
                            [gameOver gate]                   │
                                  ├─ もう一度 → vsintro ─────┤
                                  ├─ キャラ変更 → select ────┘
                                  └─ タイトル  → title
```

**新シーン**: `augmentdraft`（既存 `scene` 列挙に 1 つ追加）

**遷移ポイント変更**:

| 既存 | Sprint 2 後 |
|---|---|
| `select` 確定 → `stageselect`（vs mode） | `select` 確定 → `augmentdraft` |
| `select` 確定 → `difficulty` → `stageselect`（cpu mode） | `select` 確定 → `difficulty` → `augmentdraft` |
| `augmentdraft` （新規） | 両者 2 枚確定 → `stageselect` |
| `gameOver` 時 ENTER → リマッチ | 「もう一度」→ `vsintro` 経由でリマッチ（augments + stage 同一） |
| `gameOver` 時 ESC → キャラ変更 | 「キャラ変更」→ `select`（augments クリア＋再ドラフト） |
| (なし) | 「タイトル」→ `title`（全状態リセット） |

### 2.3 「もう一度」「キャラ変更」「タイトル」の戻り遷移詳細

| 選択 | pendingAugmentEquip | selectedStage | p1Select / p2Select | 遷移先 |
|---|---|---|---|---|
| **もう一度** | 保持 | 保持 | 保持 | `vsintro` → `battle`（再 `initBattle`） |
| **キャラ変更** | クリア（`clearPendingAugments()`） | 保持してもよい | リセット | `select` |
| **タイトル** | クリア | リセット | リセット | `title` |

**設計判断**:
- 「もう一度」は spec 4.3 の通り augments を保持し再戦できる UX。`pendingAugmentEquip` は Sprint 1 設計で既にこの動作（match end で自動クリアしない）を満たす。
- 「キャラ変更」では augments を**捨てる**べき。新しいキャラに合う augments は次のドラフトで引き直すのが自然。
- 「タイトル」は完全リセットが直感的。

### 2.4 トランジション方針

既存コードに `startTransition(target)` がある（line 18452-18457）。各シーンへの初期化は同関数の switch で行う：
- `select` → confirm フラグリセット
- `difficulty` → タイマーリセット
- `stageselect` → タイマーリセット
- `vsintro` → ファンファーレ
- `battle` → `initBattle()`

Sprint 2 では `augmentdraft` 用の case を追加し、`generateDraftPool()` 呼び出しと state の初期化（カーソル位置・ロック・タイマー 30 秒）を行う。**既存トランジションのアニメーション（フェード等）はそのまま流用**できるため、新規実装不要。

---

## 3. ドラフト画面のレイアウト案

### 3.1 5 枚カードの配置 — 4 オプション比較

#### Option A: 横一列（5 枚並列） ★推奨

```
┌──────────────────────────────────────────────────────────────┐
│              AUGMENT DRAFT       残り時間: 24                │
│                                                              │
│  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐                │
│  │  C   │ │  C   │ │  R   │ │  C   │ │  L   │  ← tier色枠   │
│  │スカイ │ │ハイ   │ │エア   │ │ファース│ │ラスト  │            │
│  │ラン   │ │ジャン │ │ダッシ │ │ストラ │ │スタン  │            │
│  │      │ │ パー  │ │ュ    │ │イク   │ │ ド    │            │
│  │空中加 │ │ジャ  │ │瞬間横 │ │1発+50%│ │1スト+ │            │
│  │速+50% │ │+25% │ │移動5回│ │ダメ   │ │20%全部│            │
│  └──────┘ └──────┘ └──────┘ └──────┘ └──────┘                │
│   ▲P1                                       ▲P2              │
│   1P選択中: skyran │ 1P確定: ─                               │
│   2P選択中: last_stand │ 2P確定: ─                           │
└──────────────────────────────────────────────────────────────┘
```

- 5 枚を canvas 中央に横並び。各カード幅 ~160px、高さ ~280px（960×640 canvas に余裕）。
- 両プレイヤーのカーソル（▲）は同一カードセット上を独立に動く。
- カードに `tier` 色枠（左上の "C/R/L" バッジ + ボーダー色）：
  - C = `#9aa3ad`（灰）
  - R = `#3da9fc`（青）
  - L = `#f5b700`（金）
- 各カード: 名前（日本語＋英文小フォント）、効果1行、ティア。

**Pros**: 全カードを一度にスキャン可能。Spec の「中央に5枚のaugmentカードを横並び表示」を文字通り満たす。
**Cons**: カードが小さめ（説明文 1 行限界）。

#### Option B: プレイヤーごとに別行（10 カード描画）

```
P1: [1][2][3][4][5]
P2: [1][2][3][4][5]
```

各プレイヤーが自分の行のカードを操作。
**Pros**: 各カードが大きく描ける。
**Cons**: spec の「同じ 5 枚プールから選ぶ」と矛盾しないか曖昧。spec 再確認必要。

#### Option C: 中央に 1 行 + プレイヤーごとのカーソルサイドバー

```
                ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐
                │  1   │ │  2   │ │  3   │ │  4   │ │  5   │
                └──────┘ └──────┘ └──────┘ └──────┘ └──────┘

[P1]                                                       [P2]
選択1: ─                                              選択1: ─
選択2: ─                                              選択2: ─
```

カードは中央、左端に P1 ステータス、右端に P2 ステータスを表示。
**Pros**: 情報整理がきれい。
**Cons**: 左右パネルで描画範囲が増える。

#### Option D: 2 段配置（3 + 2）

```
   ┌──────┐ ┌──────┐ ┌──────┐
   │  1   │ │  2   │ │  3   │
   └──────┘ └──────┘ └──────┘
        ┌──────┐ ┌──────┐
        │  4   │ │  5   │
        └──────┘ └──────┘
```

**Pros**: カードを大きくでき詳細記述可能。
**Cons**: 視線移動が多い。fighting game の「即決ドラフト」UX には不向き。

### 3.2 推奨: **Option A（横一列）**

理由：
1. spec 4.2 の「中央に5枚のaugmentカードを横並び表示」を文字通り満たす。
2. 一目で全カードを比較できる。電車待ちプレイの即決感に合う。
3. 既存 smash-game の HUD・キャラ選択画面（横並び）と意匠統一。
4. 1 試合 60〜120 秒・短時間プレイ前提のため、情報密度は **適度に粗く** で良い（C/R/L 色帯と効果 1 行）。

### 3.3 各カードの情報量

```
┌────────────────┐  ← 上端: tier色枠（C/R/L）が左上に小さなバッジ
│ ┌─┐            │     カード全体のボーダー色も tier 色
│ │R│            │
│ └─┘            │
│                │
│  エアダッシュ    │  ← 日本語名（22pt太字）
│  Air Dash      │  ← 英名（10pt 補助）
│  ──────────    │
│  movement      │  ← カテゴリ（10pt 半透明）
│                │
│  空中で最大5回、 │  ← 効果説明 2 行（12pt）
│  瞬間横移動    │
│  (約200px)     │
│                │
│  ─────────     │
│  発動: 2F無敵   │  ← サブ効果 1 行（10pt 半透明）
└────────────────┘
```

**含める情報**:
- ティアバッジ + ボーダー色
- 日本語名（主）＋英名（補）
- カテゴリ（movement/offense/defense/special）
- 効果説明（1〜2 行）
- サブ効果（あれば、1 行）

**含めない情報**:
- 詳細な発動条件・数値（HUD/HOW TO PLAY ページに譲る）
- アイコン画像（Sprint 2 では文字のみ。Sprint 4 で polish 候補）

### 3.4 両プレイヤー選択状態の表示

Spec: 「相手が選択中は『相手選択中…』と表示（相手の選択は最後まで非公開）」

| 表示要素 | 自分 | 相手 |
|---|---|---|
| カーソル位置 | 表示（▲ アイコン、自色） | 表示（▼ アイコン、相手色）— 「どこを見ているか」は見せる |
| 1 枚目確定 | カードに「1」バッジ自色 | 「相手 1 枚選択済み」テキストのみ |
| 2 枚目確定 | カードに「2」バッジ自色 | 「相手 2 枚選択済み」テキストのみ |
| 両者 2 枚確定後 | リビールアニメで相手の選択を 1 秒間ハイライト | 同左 |

これにより：相手の挙動の「忙しさ」だけ見えて、選択内容は最後まで読めない。spec 通り。

### 3.5 30 秒タイマー UI

3 案：

| 案 | 形式 | プレビュー |
|---|---|---|
| A. 数字カウントダウン | 中央上部に大きな秒数 | `残り時間: 24` |
| B. リング | 画面外周に円形ゲージ | 360°→0° に減る |
| C. バー | 画面上部に横バー | 100% → 0% |

**推奨: A（数字）**。理由:
- 即読み性が最高。fighting game 文化に合う。
- 残り 10 秒で色変更（白→黄）、5 秒で赤に。点滅は 3 秒以下から。
- リング/バーは美しいが、5 枚カードと相手ステータスでスペース競合する。

時間切れ時:
- 未選択分は AUGMENTS_BY_TIER 抽選プールから自動ランダム選択（spec 4.2）。
- 選択フィードバック: 自動選択されたカードを 0.5 秒間ハイライト → ロックバッジ。

### 3.6 入力フロー

| アクション | P1 キー | P2 キー |
|---|---|---|
| カーソル移動 | ← / → | A / D |
| 確定（1 枚目／2 枚目） | Z または Enter | U または Enter |
| キャンセル（直前確定の取り消し） | X | I |
| ESC | 戻り（select へ） | 戻り（select へ） |

> Enter は P1/P2 共通。共有キーで両者が同時に decide していく挙動 OK か要確認（決定方針: **両者個別キーを優先**、Enter は P1 専用にして P2 は U に統一）。

**シーケンス**:
1. シーン遷移直後、両者カーソル位置はカード中央（index 2）。
2. 各プレイヤーは自分のキーで左右移動 → 確定キーで 1 枚目を lock。
3. lock 後、カーソルは別カードへ自動移動（lock 済みは選択不可）。
4. 2 枚目を lock。
5. 両者 2 枚揃った → 1 秒の 「両者選択完了」 演出 → リビール（相手の選択を表示）→ 1.5 秒後 stageselect へ。

**エッジケース**:
- 両者同時に同じカードを 1 枚目確定: 両者そのカードを取れる（同じ augment を両者が装備可能）。spec 通り。
- 30 秒タイムアップで未選択: 残り枚数を自動選択 → リビール。
- 1 人が 2 枚選び終わって相手を待っている間: 「相手選択中…」表示。

---

## 4. MatchHUD の augment 表示

### 4.1 配置

Spec 4.5 「装備augment 2枚を小アイコン（左下 / 右下のコーナー）」

```
┌──────────────────────────────────────────────────────────────┐
│ [P1ストック] [P1名前]                  [P2名前] [P2ストック] │  ← top
│                                                              │
│                                                              │
│                                                              │
│                  ▷  battlefield  ◁                            │
│                                                              │
│                                                              │
│                                                              │
│ [P1ダメージ%]                              [P2ダメージ%]      │
│ [aug1][aug2]                                  [aug1][aug2]    │  ← bottom
└──────────────────────────────────────────────────────────────┘
```

**詳細**:
- 各 augment アイコン: 36×36 px、tier 色枠で囲む。
- アイコン中身: テキスト 2〜3 文字（日本語名の頭文字、例: スカ、ハイ、エア、アン、ファ、グラ、スカキ、アイ、リバ、メタ、ジャパ、ラス）。
  - 視認性のため漢字+ひらがなで作る案（例: 「ファー」「リバ」「ラス」など）。
  - もしくはアルファベット略号（"SR"、"HJ"、"AD"、"AR"、"FS"、"GR"、"SK"、"IS"、"RB"、"MB"、"JP"、"LS"）。
- 装備が 1 枚しかない場合: 1 枚分のスペースのみ描画。
- 装備が 0 枚: 何も描画しない。

### 4.2 発動フラッシュの実装方針

Sprint 1 の augment 設計では、event-driven な augment が `ev._<id>Flash = true` を event オブジェクトに立てる。Sprint 2 はこのフラグを **dispatcher 層で拾って** プレイヤーに flash timer を立てる。

```js
// Sprint 2 案: fireAugmentEvent をラップ拡張（新関数 or 既存改修）
function fireAugmentEvent(p, ev) {
  // (既存) 各 augment の onMatchEvent を回す
  for (const aug of p.equippedAugments) if (aug.onMatchEvent) aug.onMatchEvent(p, ev);
  // (新規) flash flag を拾って timer を立てる
  for (const k in ev) {
    if (k.startsWith('_') && k.endsWith('Flash')) {
      const augId = k.slice(1, -5); // '_reboundFlash' → 'rebound'
      p._augFlash = p._augFlash || {};
      p._augFlash[augId] = 60; // 1 秒 (60 fps)
    }
  }
  return ev;
}
```

HUD 側（`drawMatchHUD` などに新セクション追加）:

```js
function drawAugmentIcons(p, x, y) {
  for (let i = 0; i < p.equippedAugments.length; i++) {
    const a = p.equippedAugments[i];
    const flashRemaining = (p._augFlash && p._augFlash[a.id]) || 0;
    const flashAlpha = flashRemaining > 0 ? 0.4 + 0.6 * (flashRemaining / 60) : 0;
    // 通常描画 (薄め)
    ctx.globalAlpha = 0.7;
    drawAugmentIcon(a, x + i * 40, y);
    // フラッシュ重ね描き（強い tier 色のリング）
    if (flashAlpha > 0) {
      ctx.globalAlpha = flashAlpha;
      ctx.strokeStyle = AUGMENT_TIER_COLORS[a.tier];
      ctx.lineWidth = 3;
      ctx.strokeRect(...);
    }
  }
}

// per-frame timer decrement
for (const p of players) {
  if (p._augFlash) for (const k in p._augFlash) p._augFlash[k] = Math.max(0, p._augFlash[k] - 1);
}
```

**フラッシュが起きる augment（onMatchEvent 経由）**:
- `first_strike`（compute_outgoing_damage で発火、`_first_strikeFlash`）
- `rebound`（hit_taken、`_reboundFlash`）
- `just_parry`（just_guard、`_just_parryFlash`）
- ※ `last_stand`、`air_dash`、`anthem_of_return` も実装済みフラッシュフラグはなし。これらは継続パッシブなので「常時アクティブ」の半透明グロー（pulse）で OK。

**継続パッシブのアクティブグロー**:
- skyran / high_jumper / grappler / sky_killer / iron_shield / meter_boost / anthem_of_return / last_stand（active 時）/ air_dash（charges>0 時）
- アイコンを薄い tier 色グラデーションで常時グロー。`last_stand` は active 時のみ強グロー。`air_dash` は残チャージ数を小さく重ね表示（"5"→"0"）。

### 4.3 効果名テキストの表示

Spec: 「発動時（イベントトリガー型）：1秒間アイコンフラッシュ + 効果名テキスト」

flash trigger 時にプレイヤー頭上に短いテキストを 1 秒表示:

```js
comicTexts.push({
  text: a.nameJa.toUpperCase(),  // 「リバウンド」など
  x: p.x, y: p.y - 80,
  life: 60, maxLife: 60,
  color: AUGMENT_TIER_COLORS[a.tier]
});
```

既存の `comicTexts` 配列を流用。既存コード `cmdNameDisplay` も同じ役割なのでそちらでも可。

### 4.4 HUD 混雑度の懸念

| 懸念 | 対策 |
|---|---|
| 28 キャラに既存固有ゲージ表示があり、augment アイコンと重なる | augment アイコンは bottom-corner に固定、キャラゲージは top または mid に避ける。実装時に既存ゲージ位置を確認して衝突回避。 |
| ストック表示と augment アイコンが同じ corner で混雑 | ストックは top-corner、augment は bottom-corner と分離。 |
| flash が頻発するとうるさい | 1 秒フラッシュ + 0.5 秒クールダウンで連続フラッシュ抑制（同じ augment の再フラッシュ間隔）。今回は `first_strike` が 1 試合 1〜2 回しか光らないので問題低い。`rebound` は被弾頻度依存だが視覚的に派手すぎない設計に。 |

---

## 5. 結果画面の augment サマリー表示

### 5.1 既存実装の活用

既存 line 15159+ の Phase 1〜4 演出は完成度が高いため **Phase 4（勝者表示）以降に新セクションを追加** する方針。スポットライト + 勝者キャラ大表示は維持。

### 5.2 新レイアウト案

```
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│                       WINNER!!                               │
│                       1P  ZEN                                │
│                                                              │
│                       [大キャラ表示]                          │
│                                                              │
│  ──────────── AUGMENT LOADOUT ────────────────────────       │
│                                                              │
│  P1 1P:  [スカ R][アイ C]                                     │
│  P2 2P:  [リバ R][グラ C]                                     │
│                                                              │
│  ──────────────────────────────────────────────              │
│                                                              │
│   [Z] もう一度    [X] キャラ変更    [C] タイトル             │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 5.3 3 択メニューの操作

| キー | 動作 |
|---|---|
| Z（P1） / U（P2） | もう一度（リマッチ） |
| X / I | キャラ変更 |
| C / O | タイトル |
| ESC | タイトル（ショートカット） |
| Enter | （無効化、キー曖昧回避） |

**設計判断**: 3 択を方向キー＋Enter で navigate するか、3 つの直接ボタンか。

| 案 | Pros | Cons |
|---|---|---|
| 方向キー＋Enter | 一般的 | 入力が 2 ステップ |
| 直接ボタン（推奨） | 1 ステップ即決 | キー割当の覚え方が必要（カード上にラベルあれば OK） |

**推奨**: 直接ボタン（カード上に `[Z]` などキーラベルを表示）。

### 5.4 augment アイコンの一覧表示

prepended player label（1P / 2P / CPU）と alongside augment 略号 + tier 色枠。
- 装備なし: 「(なし)」表示。
- 1 枚装備: 1 つだけ表示。
- 2 枚装備: 並べて表示。

---

## 6. Sprint 2 タスク分解案

| # | タスク | 概要 | 想定行数 | 依存 |
|---|---|---|---|---|
| **2-1** | MAX_STOCKS = 2 へ変更 | 定数 1 行変更、3 を hardcode してる箇所がないか grep 検証 | ~5 行 | なし |
| **2-2** | Draft pool generator + state struct | `generateDraftPool()`（C 案: 3C + 1R/L + 1R）、draft state（カーソル・ロック・タイマー）の変数群 | ~80 行 | なし |
| **2-3** | augmentdraft シーン追加・遷移配線 | `scene` 列挙拡張、`startTransition('augmentdraft')` 初期化、select→draft / draft→stageselect | ~50 行 | 2-2 |
| **2-4** | Draft UI 描画 (`drawAugmentDraft`) | カードレイアウト、tier 色枠、カーソル、タイマー、両プレイヤーステータス、リビール演出 | ~250 行 | 2-3 |
| **2-5** | Draft 入力ハンドリング | カーソル移動、ロック確定、キャンセル、タイムアウト時のランダム自動選択 | ~120 行 | 2-3, 2-4 |
| **2-6** | HUD augment アイコン + フラッシュキャプチャ | `fireAugmentEvent` 拡張で flash flag 拾う、`drawAugmentIcons()`、per-frame flash timer 減算 | ~150 行 | なし（Sprint 1 上に直積） |
| **2-7** | 結果画面拡張 | 既存 line 15159+ の Phase 4 後に augment summary + 3 択メニュー、もう一度/キャラ変更/タイトル の遷移実装 | ~180 行 | 2-3 |
| **2-8** | E2E スモークテスト | タイトル → ドラフト → ステージ → 試合 → 結果 → 3 択それぞれ。SMOKE_TEST_PROCEDURE.md の Sprint 2 編を作成 | （ドキュメントのみ） | 全部 |

**合計**: 8 タスク、約 800 行追加 + 既存 50 行ほど改修。Sprint 1 と同等のスコープ。

---

## 7. 既存コードへの侵襲度予測

### 7.1 改修される既存箇所

| ファイル | 行 | 改修内容 | 影響度 |
|---|---|---|---|
| `index.html` | line 5408 | `MAX_STOCKS = 3 → 2` | 1 行変更（balance に影響大、UI には影響なし） |
| `index.html` | line 32 | `scene` 列挙コメント更新（'augmentdraft' 追加） | 1 行変更 |
| `index.html` | line 18452-18457 | `startTransition` switch に case 追加 | ~10 行追加 |
| `index.html` | line 17352, 19833（推定） | select 確定 → augmentdraft へ流す（既存は stageselect 直行） | ~5 行変更 |
| `index.html` | line 20051+ | `drawSelect` 内の確定後処理を draft 経由に | ~5 行変更 |
| `index.html` | line 5618（既存）の `fireAugmentEvent` | flash flag 拾う処理を末尾に追加 | ~10 行追加 |
| `index.html` | line 15159-15282 | 結果画面の Phase 4 以降を augment summary + 3 択メニューに置換 | ~80 行（既存 60 行を 140 行へ拡張） |
| `index.html` | （HUD 描画箇所、要発見） | augment アイコン描画呼び出し追加 | ~20 行追加 |

### 7.2 新規追加される塊

| 塊 | 概要 | 行数 |
|---|---|---|
| Draft pool generator | `generateDraftPool()`、draft state グローバル | ~80 行 |
| Draft scene state / 入力 | カーソル・ロック・タイマー・キー処理 | ~120 行 |
| Draft UI 描画 | `drawAugmentDraft()`、`drawAugmentCard()`、リビール演出 | ~250 行 |
| HUD augment アイコン | `drawAugmentIcons()`、`drawAugmentIcon()`、flash 描画 | ~120 行 |
| 結果画面 3 択メニュー | augment サマリー + 入力ルーティング | ~80 行 |

**合計新規**: ~650 行。**既存改修**: ~130 行。

### 7.3 リスクある既存コード

| 箇所 | リスク | 対策 |
|---|---|---|
| 結果画面 Phase 4（line 15225+） | 既存演出が 4 段階で組まれており、5 番目の Phase（augment summary）追加か、Phase 4 末尾に重ねるかで意匠が変わる | Phase 5 として明示追加、Phase 4 が完了した後に augment summary をフェードイン |
| HUD 描画関数の発見 | 28 キャラ × 個別ゲージ表示で散在している可能性 | 実装時にマップ作業を Sprint 2-6 タスクの最初の 30 分に充てる |
| `MAX_STOCKS = 3` の hardcode 検証 | 数字 `3` がストック値として埋まっているコードがあると変更時に不整合 | 実装時 `grep -n "stocks.*3\|3.*stocks\|STOCK"` で全洗い出し |
| `scene` 列挙拡張による既存条件分岐 | `if (scene === 'select')` 等が 30+ 箇所、新シーン追加で漏れる場所あり | 全 `scene === ` 箇所を grep で列挙してチェックリスト化 |

### 7.4 影響度判定（Sprint 1 vs Sprint 2）

Sprint 1 は augment 配線のために 21 箇所の small edit。Sprint 2 は同等以上の small edit + 大型関数 4〜5 個追加。**侵襲度は Sprint 1 と同程度**。Single-file vanilla JS の構造は崩さない（feedback memory 通り）。

---

## 8. 設計上の論点・要確認事項

### 8.1 即決判断が必要な UI/UX 選択肢（としに確認）

| 項目 | 選択肢 | 推奨 | 備考 |
|---|---|---|---|
| **Draft レイアウト** | A 横一列 / B 2 行 / C サイドバー / D 2 段 | **A** | spec の文言「中央に5枚のaugmentカードを横並び表示」に最も忠実 |
| **カード情報量** | lean（名前+効果1行）/ medium（名前+カテゴリ+効果2行）/ rich（+発動条件+数値） | **medium** | 即決ドラフトに過剰情報は不要 |
| **相手のカーソル可視化** | フル可視 / カーソル位置のみ / 完全非表示 | **カーソル位置のみ** | spec「相手の選択は最後まで非公開」+ 「相手選択中…」表示を両立 |
| **タイマー UI** | A 数字 / B リング / C バー | **A** | 即読性最高 |
| **3 択メニュー操作** | 方向キー＋Enter / 直接ボタン（Z/X/C） | **直接ボタン** | 1 ステップ即決、再戦テンポ重視 |
| **カードのキャラ別フィルタ** | なし（全 12 種から抽選）/ あり（キャラ相性で重み付け） | **なし**（Sprint 2）/ Sprint 4 polish 候補に | spec 4.2 の C 案抽選に従う |
| **CPU 戦時の augment 可視性** | 完全可視 / fog of war | **完全可視** | spec 5 の AI 選択ロジックは Sprint 3 だが、CPU の augment 自体は表示してよい |

### 8.2 既存 smash-game デザインとの統一性

| 既存要素 | 引き継ぎ判断 |
|---|---|
| キャラ選択画面のロゴ・ボーダー意匠 | augmentdraft も同色系・同フォント・同コーナー rounding で統一 |
| GAME SET 演出（黄色系 + 白フラッシュ） | 結果画面の既存 4 フェーズはそのまま維持、augment summary だけ Phase 5 として後付け |
| HUD 上部のストックアイコン | augment アイコンは下部に逃がし、上下分離で衝突回避 |
| 既存トランジションフェード（startTransition） | augmentdraft も同関数で遷移、新トランジションは作らない |

**トレードオフ**:
- spec の「ティア色枠（C=灰 / R=青 / L=金）」は既存ゲームの色パレット（赤系・青系・黄金）と部分的に被る。augment 用は明度を下げて差別化（例：tier R は #3da9fc 中明度、ゲーム HUD の青は #44AAFF 高明度）。
- ドラフト画面のレイアウトは既存ゲームに該当画面なし → 新規フォーマットでよいが、フォント / グラデーション / 角丸サイズは既存に合わせる。

### 8.3 仕様書解釈の確認事項

| 項目 | 要確認 |
|---|---|
| 「先攻側」のステージ選択 | spec 4.3「ステージ：プレイヤーが3ステージから1つ選択（先攻側）」— 既存実装は P1 が選ぶ仕様。Sprint 2 もそれを踏襲してよいか？それとも勝者が選ぶなどの動的化が必要か？ |
| ESC でドラフト中断 | augmentdraft 中に ESC を押した場合 select に戻る挙動でよいか（pendingAugmentEquip はそのまま保持／クリア どちら？） |
| 「もう一度」での乱数固定 | spec 9 の Phase 2 布石「乱数シードを試合開始時に固定」— Sprint 2 ではドラフトプール生成の乱数を試合ごと再 reroll でよい？それとも match seed を持つべき？ |
| HOW TO PLAY ページ更新 | 既存 `howtoplay` シーン（line 4741）に augment 説明を加えるか、ドラフト画面初回表示時にチュートリアル overlay を出すか |

### 8.4 Sprint 2 完了条件

`spec 7 Sprint 2 完了条件`:
> タイトルから試合終了まで人間2人がローカル対戦できる、画面遷移が破綻しない

これに加えて Sprint 2 自身のスモークテスト観点:
- [ ] augmentdraft → stageselect → battle のフロー完走
- [ ] 「もう一度」「キャラ変更」「タイトル」全 3 経路の遷移
- [ ] 30 秒タイマー切れ時の自動選択
- [ ] HUD 上で全 12 augment のアイコンが表示される
- [ ] flash が `first_strike` `rebound` `just_parry` で発火する
- [ ] 結果画面で両プレイヤーの装備 augment が表示される

---

## 付録: Sprint 2 開始前チェックリスト（としによる承認用）

実装着手前に以下が決まっている必要あり：

- [ ] Sprint 1 スモークテスト全 18 項目通過 / または不具合の修正完了
- [ ] §3.1 ドラフトレイアウト案の採択（推奨: A）
- [ ] §3.3 カード情報量の採択（推奨: medium）
- [ ] §3.4 相手カーソル可視化の採択（推奨: カーソル位置のみ）
- [ ] §3.5 タイマー UI の採択（推奨: 数字）
- [ ] §5.3 結果画面 3 択メニューの操作方式（推奨: 直接ボタン）
- [ ] §8.3 「先攻側ステージ選択」の解釈確定（推奨: P1 のみ）
- [ ] §8.3 ESC でドラフト中断時の挙動確定（推奨: select に戻る + pending 保持）

承認が揃った時点で Sprint 2-1（MAX_STOCKS 変更）から実装に入る。

---

**Document version**: v1.0
**Created**: 2026-05-09
**Sprint**: Phase 1 / Sprint 2（事前設計フェーズ）
**Author / Reviewer**: Claude Code → とし
