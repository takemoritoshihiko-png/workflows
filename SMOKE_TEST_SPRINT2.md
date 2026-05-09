# AUGMENT BRAWL — Sprint 2 Smoke Test Procedure

Phase 1 / Sprint 2 受け入れテスト手順書。タイトルから結果画面まで全シーンを通し、ドラフト・HUD・結果メニューのすべての経路を検証する。

実装は完了済み（Sprint 2-1〜2-7、6 コミット）。本書は **ブラウザ実機での目視・操作検証** が目的。Node sandbox 検証では拾えない視覚レイアウト・入力フィーリング・シーン遷移の自然さ・animation の破綻有無を確認する。

---

## 1. 前提条件

### 1.1 環境
- ブラウザ: **Chrome** または **Firefox**
- ファイル: `index.html` をローカルでブラウザに開く（Sprint 1 と同じ）
- DevTools 起動: Mac は `⌘+Option+I` / Win は `F12`
- Sprint 1 のスモークテストが**全て通過済み**である前提（Sprint 2 は Sprint 1 の上に積まれている）

### 1.2 推奨テスト構成

| 項目 | 推奨 | 理由 |
|---|---|---|
| モード | **ローカル 2P** | 両プレイヤーの draft 入力を実際にテストできる。1 人で確認したい場合は dev console で P2 を補完 |
| キャラクター | **両プレイヤーとも `Zen`（idx 0）** | バランス型・標準値、augment 効果の差分を見やすい |
| ステージ | **throne**（足場ゼロ）または **sakura**（足場あり） | augment 効果テストは throne、結果画面演出テストは sakura で背景の彩度を確認 |
| 残機 | 既定（`MAX_STOCKS = 2`） | Sprint 2-1 の値変更を検証 |

### 1.3 操作キー (Sprint 1 から継承 + Sprint 2 追加)

**P1（左）**
| 動作 | キー | フェーズ |
|---|---|---|
| 移動 / 攻撃 / ガード等 | (Sprint 1 と同じ) | battle |
| Draft カーソル | ← / → | augmentdraft |
| Draft 確定 | Z | augmentdraft |
| Draft 取消 | X | augmentdraft |
| 結果: もう一度 | Z または Enter | result |
| 結果: キャラ変更 | X または Esc | result |
| 結果: タイトル | C | result |
| Draft 中断 | Esc | augmentdraft |

**P2（右）**
| 動作 | キー | フェーズ |
|---|---|---|
| 移動 / 攻撃 / ガード等 | (Sprint 1 と同じ) | battle |
| Draft カーソル | A / D | augmentdraft |
| Draft 確定 | U | augmentdraft |
| Draft 取消 | I | augmentdraft |
| 結果: もう一度 | U | result |
| 結果: キャラ変更 | I | result |
| 結果: タイトル | O | result |

### 1.4 dev console チートシート (Sprint 2 拡張)

```js
// Sprint 1 (引継ぎ)
equipAugments(0, ['skyran', 'high_jumper'])
listAugments()

// Sprint 2-2 — ドラフトプール統計
testDraftPool(1000)               // 1000試行 → L@slot4 の頻度
generateDraftPool()               // 1回だけプール生成

// Sprint 2-3〜2-5 — ドラフト中の状態 inspection
draftState                        // pool, cursor, locks, timer, phase, revealTimer
draftState.timer                  // 残フレーム (60=1秒)
draftState.timer = 60             // 1秒残してテストを早送り
draftState.timer = 0              // 即タイマー切れ → 自動補完開始
draftState.locks[1].push(draftState.pool[0])  // P2 を console から代行ロック
draftState.locks[1].push(draftState.pool[1])  // P2 で 2 枚目代行 → next frame で commit

// Sprint 2-6 — HUD flash 確認
players[0]._augFlash              // { rebound: 60, ... } のような flash timer dict
players[0]._augFlash.rebound = 60 // 強制 flash 発動 → HUD で 1 秒間グロー

// Sprint 2-7 — 結果画面 (battle 中に gameOver=true をシミュレート困難なので、
// 通常の試合で勝敗を決めて結果画面に遷移して検証する)
```

### 1.5 試合とドラフトのリセット手順

| やりたいこと | 手順 |
|---|---|
| 同じ augments で再戦 | 結果画面で **Z（もう一度）** |
| キャラ変えてやり直し（augment ドラフト含む） | 結果画面で **X（キャラ変更）** |
| 完全リセット | 結果画面で **C（タイトル）** |
| ドラフト中にやり直し | **ESC** で前画面に戻る |
| dev console から augment 強制設定（draft skip） | `equipAugments(0, [...]); equipAugments(1, [...])` してから battle scene まで通常進行 |

---

## 2. タスク別テスト

### 2-1. `MAX_STOCKS = 2` 動作確認

**所要時間**: 1分

**操作**:
1. タイトル → vs 2P → augmentdraft（auto-fill OK）→ stageselect → battle に到達
2. console: `console.log(MAX_STOCKS)` → **2**
3. console: `console.log(players[0].stocks, players[1].stocks)` → **2, 2**
4. P1 ストック表示（HUD 上部左）と P2 表示（HUD 上部右）が **2 個** ずつ

**期待挙動**:
- 試合開始時に両者ストック 2
- 1 KO → ストック 1
- 2 KO → match end (gameOver=true)

**合格**: ✅ ストック 2 で開始 / 2 KO で勝敗確定。

---

### 2-2. ドラフトプール構成 (C案検証)

**所要時間**: 2分

**操作**:
1. dev console で `testDraftPool(1000)` を実行
2. 出力をメモ：
   ```
   trials=1000 | L@slot4=XX (X.X%) | R@slot4=YYY | dupes=0 | sizeWrong=0 | tierWrong=0
   ```

**期待挙動**:
- `L@slot4 = 6%〜14%` の範囲（10% 目標、統計誤差許容）
- `dupes = 0`（重複なし）
- `sizeWrong = 0`（必ず 5 枚）
- `tierWrong = 0`（slots 1-3 は C、slot 5 は R）

**合格**: ✅ 上記 4 条件すべて満たす。

**追加検証** (ライブドラフト中):
1. augmentdraft 画面に到達
2. console: `draftState.pool` → 5 つの augment ID
3. それぞれの tier を `draftState.pool.map(id => AUGMENTS[id].tier)` で確認 → `['C','C','C', 'R'or'L', 'R']` の形式

---

### 2-3. シーン遷移検証

**所要時間**: 3分

**vs 2P モード**:
1. タイトル → Enter → **select**
2. P1 キャラ確定 → P2 キャラ確定 → Enter → **augmentdraft** ✓
3. ドラフト両者 2 枚確定（または timer expire）→ reveal 1 秒 → **stageselect** ✓
4. ステージ確定 → **vsintro** → **battle**

**vs CPU モード**:
1. タイトル → select → P1 確定 → CPU 選択 → Enter → **difficulty** ✓
2. 難易度選択 → Enter → **augmentdraft** ✓（旧仕様は stageselect 直行だった）
3. ドラフト → stageselect → vsintro → battle

**ESC 経路**:
1. augmentdraft 中に **ESC**
   - vs 2P → select に戻る
   - vs CPU → difficulty に戻る
2. stageselect 中に ESC（既存挙動維持を確認）
3. select 中に ESC（既存挙動維持）

**期待挙動**:
- すべての遷移がフェードトランジション付きで滑らか
- ESC が想定通りに動く（戻り先が正しい）
- bossRush モードは augmentdraft を **バイパス**（select → stageselect 直行）

**合格**: ✅ 6 経路すべて期待通りに遷移、boss rush は augmentdraft をスキップ。

---

### 2-4. ドラフト UI レンダリング検証

**所要時間**: 2分

**操作**:
1. augmentdraft 画面に到達

**視覚チェックリスト**:
- [ ] 画面上部中央: `AUGMENT DRAFT` が金色グロー付きで表示
- [ ] サブタイトル: `— 各プレイヤー 2 枚を選択 —`
- [ ] 大きなカウントダウン秒数（例: `30` → `29` → ... → `00`）が画面上中央 (y≈130)
- [ ] 5 つのカードが画面中央に**横一列**で並んでいる（左右対称、画面に収まる）
- [ ] 各カードに：
  - tier バッジ（左上）: C=灰 / R=青 / L=金
  - tier ボーダー色（カード枠と上端アクセントバー）
  - 日本語名（大）
  - 英名（小、日本語名の下）
  - カテゴリラベル（movement / offense / defense / special、半透明）
  - 効果説明（折り返し有り）
- [ ] 画面下部に **P1 (青) / P2 (赤) のステータス**: `選択中…` / `1/2 確定 (あと1枚)` / `2/2 確定 ✓`
- [ ] P1 augments 名が表示される、P2 名は **`???`** で隠されている（picking 中のみ）
- [ ] 画面最下部: 操作ヒント `1P: ←→ で移動 Z で確定 X で取消 ...`
- [ ] 残り **3 秒以下**でタイマーが赤色 + 脈動

**カーソル動作**:
- [ ] P1 カーソル ▼ がカード上に青く表示、自分が選んでいるカードが青枠でハイライト
- [ ] P2 カーソル ▲ がカード下に赤く表示、相手のカーソル位置が見える

**合格**: ✅ 全視覚要素が想定通り表示、レイアウトに破綻なし、tier 色が読める。

---

### 2-5. ドラフト入力検証

**所要時間**: 3分

**P1 操作**:
1. augmentdraft 画面で → を 3 回押す → P1 カーソルが card 0 → 1 → 2 → 3 へ移動
2. → をさらに 1 回 → card 4
3. → をもう 1 回 → **wrap して card 0 へ**
4. ← を 1 回 → wrap で card 4 へ

**P1 ロック**:
1. card 1 にカーソル → **Z** → 1P-1 バッジが card 1 に表示、ステータスが `1/2 確定 (あと1枚)`
2. card 3 にカーソル → **Z** → 1P-2 バッジが card 3、ステータスが `2/2 確定 ✓`
3. card 0 にカーソル → **Z** → **何も起こらない**（slot full）

**P1 キャンセル**:
1. **X** を押す → 直近のロック（card 3 の 1P-2）が外れる
2. **X** → card 1 の 1P-1 も外れる
3. **X** → 何も起こらない（locks empty）

**P2 操作** (同様):
1. **D** を 2 回 → P2 カーソルが card 2
2. **U** → 2P-1 ロック（**P2 中はバッジ非表示**、ステータスのみ更新）
3. **A** → P2 カーソル戻す
4. **U** → 2P-2 ロック

**両者 2/2 確定後**:
- 即座に reveal フェーズに移行
- 黄色フラッシュ + 大きな `LOCKED IN!` テキストが拡大アニメ
- P2 のロックバッジ (2P-1, 2P-2) が初めて表示される
- 1 秒後に stageselect へ遷移

**Same-card 同時ロック**:
1. P1 が card 0 を Z でロック
2. P2 がカーソルを card 0 へ → U でロック → **両者ともに card 0 を取れる**（shared pool）
3. console: `players` 未生成だが `pendingAugmentEquip[0][0]` と `pendingAugmentEquip[1][0]` がコミット時に同じ augment ID

**期待挙動**:
- カーソル wrap 動作正常
- ロック失敗時は無音・無視
- キャンセル empty 時もクラッシュなし
- shared pool で両者同じカードを選べる

**合格**: ✅ 全入力経路が定義通り動作。

---

### 2-6. HUD アイコン + flash 検証

**所要時間**: 5分

**事前準備**:
```js
// 全 12 augment を試すには複数試合必要。下記は first_strike + rebound + just_parry でフラッシュを観察するパターン
equipAugments(0, ['first_strike', 'rebound'])
equipAugments(1, ['just_parry'])
// タイトル → battle まで進行
```

**HUD 静的チェック** (battle 開始直後):
- [ ] P1 augment アイコン 2 個 (FS, RB) が **左下** (x≈20, y≈602) に並ぶ
- [ ] P2 augment アイコン 1 個 (JP) が **右下** (x≈872, y≈602)
- [ ] 各アイコンに tier 色枠（first_strike=灰、rebound=青、just_parry=青）
- [ ] アイコン中央に 2-3 文字の略号（FS / RB / JP）

**flash 動作チェック**:

_first_strike (P1)_:
1. P1 が P2 を Z で 1 発攻撃
2. **FS アイコンが 1 秒間グロー**（フレームが太くなる + 拡大ring + アイコン上部に「ファースト・ストライク」テキスト）
3. P2 ダメージ% が通常の 1.5 倍

_rebound (P1)_:
1. P2 が P1 を 1 発攻撃
2. **RB アイコンが 1 秒間グロー**（同様、テキスト「リバウンド」）
3. P2 が即座に追撃しても 18F (約 0.3 秒) は通らない

_just_parry (P2)_:
1. P1 が P2 を攻撃する瞬間に P2 が **P** でジャストガード
2. **JP アイコンが 1 秒間グロー**（テキスト「ジャスト・パリィ」）
3. P1 が 30F スタン

**合格**: ✅ 3 augment 全てで flash 発動 / アイコン静的表示も正しい / 既存 HUD (stocks, damage%, ultimate gauge) と衝突なし。

**12 augment HUD 確認** (オプション、複数試合):
1. `equipAugments(0, ['skyran', 'high_jumper'])` → SR, HJ アイコン
2. `equipAugments(0, ['air_dash', 'anthem_of_return'])` → AD, AR
3. `equipAugments(0, ['grappler', 'sky_killer'])` → GR, SK
4. `equipAugments(0, ['iron_shield'])` → IS
5. `equipAugments(0, ['meter_boost', 'last_stand'])` → MB, LS
- [ ] 全 12 augment の HUD 略号が一致

---

### 2-7. 結果画面 Phase 5 + 3-button menu 検証

**所要時間**: 5分

**操作**:
1. 通常試合を完走（augments 装備して 2 KO で勝敗確定）
2. 結果画面の演出順序を観察:
   - Phase 1 (slow-mo + 白フラッシュ、~30F)
   - Phase 2 (`GAME SET!!` 大表示、60F)
   - Phase 3 (`GAME SET!!` フェードアウト、20F)
   - Phase 4 (winner 大表示 + spotlight + 金パーティクル、~70F)
   - **Phase 5** (新): gameSetTimer > 180 で fade-in

**Phase 5 視覚チェック**:
- [ ] 画面中央上部に `WINNER!!` + キャラ名（既存維持）
- [ ] その下に勝者キャラの大表示（既存維持）
- [ ] 中央付近 (y≈442) に `— AUGMENT LOADOUT —` 金色タイトル
- [ ] その下 (y≈466-514) に **P1 装備 augments** (左) と **P2 装備 augments** (右)
  - P1: 青 `1P` ラベル + augment アイコン 2 個 + 名前リスト
  - P2: 赤 `2P` ラベル + augment アイコン 2 個 + 名前リスト
- [ ] 装備が空の場合は **`(なし)`** 表示
- [ ] 画面下 (y≈568) に 3 つの直接ボタン:
  - 緑 `[Z]` + `もう一度`
  - 黄 `[X]` + `キャラ変更`
  - 灰 `[C]` + `タイトル`
- [ ] フットノート (y≈590): `Enter / Esc も使えます  |  2P: U / I / O`

**入力経路**:

_もう一度_:
1. 結果画面で **Z** → 即座に rematch (initBattle 直接、draft スキップ)
2. console: `getPendingAugments(0)` が **保持されている** (前試合と同じ augments)
3. battle 開始時に同じ augments で再装備されている

別経路:
- **U** → もう一度
- **Enter** → もう一度（既存）

_キャラ変更_:
1. 結果画面で **X** → select に遷移
2. console: `getPendingAugments(0)` が **空** にクリア
3. select → augmentdraft → 新しいプール

別経路:
- **I** → キャラ変更
- **Esc** → キャラ変更（既存）

_タイトル_:
1. 結果画面で **C** → title に遷移
2. console: `getPendingAugments(0)` が空にクリア
3. title から再開すると新しい draft + 新しいキャラ選択

別経路:
- **O** → タイトル

**合格**: ✅ 既存 4-phase 演出が破綻していない / Phase 5 が自然に追加 / 3 経路すべて正しく動作 / もう一度で augments 保持・他で クリア。

---

## 3. E2E 完走テスト

### 3-1. 標準フル経路（vs 2P, augments 効果確認）

**所要時間**: 5分

```js
// 試合前に固定 augments 装備（draft 飛ばす）
equipAugments(0, ['high_jumper', 'sky_killer'])
equipAugments(1, ['rebound', 'iron_shield'])
```

1. タイトル → ENTER → select → vs 2P モードで両者 Zen 確定
2. augmentdraft 画面到達 → 30 秒待つ or `draftState.timer = 0` で自動補完
   - **チェック**: pendingAugmentEquip がドラフト結果で**上書き**された（事前設定が無効化される）
3. 改めて: ESC → select → ESC → title。再度 navigate しつつ：
4. select → augmentdraft → 両者 Z + U で2枚ずつロック → reveal → stageselect
5. ステージ選んで battle
6. battle 中に HUD 確認（augment アイコン + flash 動作）
7. 2 KO で結果画面到達 → augment summary 確認
8. **Z (もう一度)** → 同じ augments で再戦
9. もう一度 → **X (キャラ変更)** → augments クリア → select で新キャラに変更 → 新しい draft → 新しい augments
10. 結果まで進む → **C (タイトル)** → タイトル復帰

**合格**: ✅ 全シーン経由でクラッシュなし / augments 装備状態が draft で上書きされる挙動 / 3 結果ボタンすべて動作。

---

### 3-2. 30秒タイマー切れ時の自動補完

**所要時間**: 1分

1. augmentdraft 画面で **何も操作せず 30 秒待つ**
2. タイマーが 0 になった瞬間 → 自動的に reveal フェーズへ
3. console: `getPendingAugments(0).length === 2` および `getPendingAugments(1).length === 2`
4. console: 各 pending は draftState.pool から選ばれている

**合格**: ✅ 30 秒経過で自動補完 / 両プレイヤーとも 2 枚装備 / pool 内から選ばれている。

---

### 3-3. 「もう一度」での augments 保持確認

**所要時間**: 2分

1. ドラフトで P1=`['skyran', 'rebound']`、P2=`['grappler', 'last_stand']` を選択
2. 試合 → 1 ストック分プレイ → console で `players[0].equippedAugments.map(a=>a.id)` → `['skyran', 'rebound']`
3. 完走 → 結果画面 → **Z (もう一度)**
4. 新試合開始 → console で再確認 → **同じ augments**
5. console: `players[0].airAccelMult` → 1.5 (skyran 適用済み)、複利になっていない（つまり 2.25 ではなく 1.5）

**合格**: ✅ もう一度で augments が再装備される / 乗数が複利されていない (createPlayer がフレッシュにリセット)。

---

### 3-4. 「キャラ変更」での augments クリア確認

**所要時間**: 2分

1. ドラフト → 選択 → 試合 → 結果 → **X (キャラ変更)**
2. console: `getPendingAugments(0)` → **`[]`**、`getPendingAugments(1)` → **`[]`**
3. select → vs 2P → augmentdraft へ → **新しい 5 枚プール** が出る
4. 新しい augments を選んで試合 → 期待通りの新装備で動作

**合格**: ✅ pendingAugmentEquip が空にクリア / 新しい draft で再選択される。

---

### 3-5. 「タイトル」での完全リセット

**所要時間**: 2分

1. ドラフト → 試合 → 結果 → **C (タイトル)**
2. console: `getPendingAugments(0)` → 空、`getPendingAugments(1)` → 空
3. title 画面 → 通常通り再進行可能

**合格**: ✅ タイトルへの遷移成功 / pending クリア / 再開可能。

---

### 3-6. boss rush mode の augmentdraft バイパス

**所要時間**: 1分

1. タイトル → C キーで boss rush モード → P1 キャラ確定
2. 通常通り stageselect に直行（**augmentdraft をスキップ**）
3. battle で `players[1].equippedAugments` → 空（ボスは augments なし）
4. ボス撃破後の Enter で次のボス → 通常の boss rush 流れが維持されている

**合格**: ✅ boss rush flow が augmentdraft で破壊されていない。

---

### 3-7. ドラフト中 ESC → 戻り先確認

**所要時間**: 1分

1. vs 2P で augmentdraft 到達 → **ESC** → select に戻る
2. vs CPU で augmentdraft 到達 → **ESC** → difficulty に戻る（select には行かない）

**合格**: ✅ mode-aware な戻り先。

---

## 4. エッジケース

### 4-1. 同じ augment を両者がロック (shared pool)

```js
// Sprint 2-5 の設計通り
draftState.locks[0].push(draftState.pool[0])
draftState.locks[1].push(draftState.pool[0])  // P2 も同じカード
// 両者 1/2 確定状態
// 1 枚追加でコミット
```

**合格**: ✅ 両者ともに同じ augment が pendingAugmentEquip に入る、battle で同じ効果が両者に適用される。

---

### 4-2. ドラフト中 ESC を連打

**所要時間**: 30秒

1. augmentdraft 画面で ESC を 5 回連打
2. select に戻る（最初の 1 回で transition、以降は無視）
3. クラッシュ・無限ループなし

**合格**: ✅ 安全な遷移。

---

### 4-3. 結果画面で gameSetTimer 閾値前のキー入力無視

**所要時間**: 30秒

1. gameOver になった瞬間（gameSetTimer が 0〜180 の間）に Z / X / C を連打
2. 何も起こらない（threshold 180 まで操作受付なし）
3. gameSetTimer > 180 になってから操作可能

**合格**: ✅ ceremony 中は操作無効、ceremony 完了後に操作受付。

---

### 4-4. リマッチ時の MAX_STOCKS 維持

**所要時間**: 1分

1. 試合 → 結果 → リマッチ（Z）
2. 新試合開始時 `players[0].stocks === 2 && players[1].stocks === 2`

**合格**: ✅ 各リマッチでストックがリセットされる。

---

### 4-5. Sprint 1 augment 動作の draft 経由検証

**所要時間**: 各 augment 30 秒 × 数個サンプル

1. 通常 draft で **first_strike** を引く
2. battle で 1 発目 1.5x ダメージ確認
3. console で `players[0].firstStrikePending === false` を確認（以前は dev console で強制装備していたが、今回は draft 経由）
4. 同じく **rebound**, **iron_shield** などをサンプリング

**合格**: ✅ Sprint 1 の augment 効果が draft 経由でも正しく適用される（applyEquippedAugments が initBattle で呼ばれているため）。

---

## 5. 合否判定チェックリスト

すべて ✅ で Sprint 2 完了とする。

### 視覚・レンダリング (12)
- [ ] 2-1. MAX_STOCKS = 2 で開始
- [ ] 2-2. testDraftPool 統計が許容範囲内
- [ ] 2-4-a. ドラフト UI: 5 cards 横並び表示
- [ ] 2-4-b. tier 色 (C灰 / R青 / L金) 視認
- [ ] 2-4-c. P1 / P2 カーソル両方表示
- [ ] 2-4-d. P1 lock badge 視認・P2 picking 中 hidden
- [ ] 2-4-e. タイマー色変化 (≤10s 黄、≤3s 赤+脈動)
- [ ] 2-4-f. reveal phase の LOCKED IN! アニメ
- [ ] 2-6-a. HUD アイコン bottom corners 表示
- [ ] 2-6-b. flash 動作 (first_strike / rebound / just_parry)
- [ ] 2-7-a. 結果画面 Phase 1-4 既存演出維持
- [ ] 2-7-b. 結果画面 Phase 5 (loadout summary + 3 buttons)

### 操作・遷移 (10)
- [ ] 2-3-a. 標準遷移 (vs 2P): select → augmentdraft → stageselect → battle
- [ ] 2-3-b. CPU mode: difficulty → augmentdraft → stageselect
- [ ] 2-3-c. boss rush bypass (augmentdraft skip)
- [ ] 2-5-a. P1 cursor + lock + cancel
- [ ] 2-5-b. P2 cursor + lock + cancel
- [ ] 2-5-c. cursor wrap (5→0, 0→4)
- [ ] 2-5-d. shared pool (両者同カードロック可)
- [ ] 2-7-c. もう一度 (Z/U/Enter): augments 保持
- [ ] 2-7-d. キャラ変更 (X/I/Esc): augments クリア
- [ ] 2-7-e. タイトル (C/O): augments クリア + title 復帰

### 整合性・エッジケース (5)
- [ ] 3-2. 30秒タイマー自動補完
- [ ] 3-7. augmentdraft ESC → mode-aware 戻り
- [ ] 4-2. ESC 連打安全
- [ ] 4-3. gameSetTimer < 180 で result 操作無効
- [ ] 4-5. Sprint 1 augment 効果が draft 経由でも動作

**全 27 項目** 通過で Sprint 2 完了。

---

## 6. 不具合発見時のレポートテンプレート

```
[BUG REPORT — Sprint 2 Smoke Test]

タスク: <例: 2-7 結果画面 Phase 5>
チェック項目: <例: 2-7-c もう一度で augments 保持>

試行手順:
1. <例: タイトル → vs 2P → augmentdraft で skyran + rebound 選択>
2. <例: 試合 1 ストック分プレイ → 完走>
3. <例: 結果画面で Z (もう一度)>

観測した挙動:
<例: 新試合で console.log(players[0].airAccelMult) が 2.25 だった>

期待した挙動:
<例: 1.5 のまま、複利になってはいけない>

dev console 出力:
players[0].airAccelMult: 2.25
players[0].equippedAugments.map(a => a.id): ['skyran', 'rebound']
getPendingAugments(0): ['skyran', 'rebound']
draftState.phase: 'idle'

環境:
ブラウザ: <例: Chrome 120>
ステージ: <例: throne>
キャラ: <例: P1=Zen, P2=Zen>
モード: <例: vs 2P>
```

---

## 付録: テスト中に役立つ console コマンド

```js
// 全ドラフト状態 dump
function dumpDraft() {
  console.log({
    phase: draftState.phase,
    timer: draftState.timer,
    timerSec: Math.ceil(draftState.timer / 60),
    revealTimer: draftState.revealTimer,
    pool: draftState.pool.map(id => `${id}(${AUGMENTS[id].tier})`),
    cursor: draftState.cursor,
    locks_p1: draftState.locks[0],
    locks_p2: draftState.locks[1],
  });
}

// HUD flash 強制発動 (動作確認用)
function forceFlash(playerIdx, augId) {
  if (!players[playerIdx]._augFlash) players[playerIdx]._augFlash = {};
  players[playerIdx]._augFlash[augId] = AUGMENT_FLASH_FRAMES;
  console.log('flash forced:', augId, 'on P' + (playerIdx+1));
}

// Sprint 2-2 統計を 5 セット連続実行
for (let i = 0; i < 5; i++) testDraftPool(1000);

// pendingAugmentEquip 完全 dump (リセット直前など)
function dumpPending() {
  console.log({
    p1: getPendingAugments(0),
    p2: getPendingAugments(1),
    p1_resolved: resolvePendingAugments(0).map(a => a.id),
    p2_resolved: resolvePendingAugments(1).map(a => a.id),
  });
}

// 全 27 チェックリスト項目を順番に手動実行する場合のチェック自動化補助
console.log('--- pre-test sanity ---');
console.log('MAX_STOCKS:', MAX_STOCKS);
console.log('AUGMENTS count:', Object.keys(AUGMENTS).length);
console.log('AUGMENTS_BY_TIER:', { C: AUGMENTS_BY_TIER.C.length, R: AUGMENTS_BY_TIER.R.length, L: AUGMENTS_BY_TIER.L.length });
console.log('expected: MAX_STOCKS=2, AUGMENTS count=12, tiers C=6 R=4 L=2');
```

---

**Document version**: v1.0
**Created**: 2026-05-09
**Sprint**: Phase 1 / Sprint 2
**Predecessor**: SMOKE_TEST_PROCEDURE.md (Sprint 1)
