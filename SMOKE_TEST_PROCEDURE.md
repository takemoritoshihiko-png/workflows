# AUGMENT BRAWL — Sprint 1 Smoke Test Procedure

Phase 1 / Sprint 1 受け入れテスト手順書。dev console から12augmentを順に発動させ、それぞれが定義通りに動くこと、および 6 つのクロスカットシナリオが整合することを確認する。

すべて **ローカル 2P 対戦モード**で実行する（CPU 戦は augment 配線が同じなので必要に応じて）。

---

## 1. 前提条件

### 1.1 環境
- ブラウザ: **Chrome** または **Firefox**（どちらも canvas + ES6 が問題なく動く）
- ファイルを開く: `index.html` をローカルでブラウザにドラッグ＆ドロップ、または `file://` で直接開く
- DevTools: Mac は `⌘+Option+I`、Win/Linux は `F12`

### 1.2 推奨テスト構成

| 項目 | 推奨 | 理由 |
|---|---|---|
| ステージ | **throne**（足場ゼロ・地面のみ） | 物理が一番素直。movement系 augment の挙動が読みやすい。一部のテストは sakura（足場あり）に切り替える |
| キャラクター | **両プレイヤーとも `Zen`（idx 0）** | バランス型・シンプルな moveset・jumpPower=-10.1 / moveSpeed=7.5 の標準値。同キャラ対戦で「片方だけ augment あり」の差分を見る |
| モード | **ローカル 2P**（vs ヒト） | augment は両プレイヤーに装備可能。1人で触りたい場合は P2 を放置でOK |
| 残機 | 既定（`MAX_STOCKS = 3`） | Sprint 2 で 2 に変更予定。今は 3 で OK。`last_stand` テスト時のみ `players[0].stocks = 1` を console で直接設定 |

### 1.3 操作キー（offline 2P 既定）

> 正式な操作ガイドはタイトル画面の `H  HOW TO PLAY` ページに記載。以下は本テスト手順で使用するキーの抜粋。

**P1（左側）**
| 動作 | キー |
|---|---|
| 移動 | ← → |
| ジャンプ | ↑ |
| 下方向 | ↓ |
| 弱攻撃 | Z |
| 強攻撃 | X |
| 必殺技 | C |
| ガード | S |
| つかみ | Q |

**P2（右側）**
| 動作 | キー |
|---|---|
| 移動 | A / D |
| ジャンプ | W |
| 下方向 | S（※ P1 のガードと同キーだが入力は独立） |
| 弱攻撃 | U |
| 強攻撃 | I |
| 必殺技 | O |
| ガード | P |
| つかみ | K |

### 1.4 dev console チートシート

```js
// 装備（次の試合開始から有効）
equipAugments(0, ['skyran', 'high_jumper'])  // P1
equipAugments(1, [])                         // P2 を素手に

// 確認
getEquippedAugments(0)            // { pending: [...], live: [...] | null }
listAugments()                    // 12種テーブル
players[0].equippedAugments.map(a => a.id)  // 試合中の実装備

// 状態クエリ（試合中のみ players が存在）
players[0].damage                  // % 表記の生値
players[0].stocks                  // 残ストック
players[0].grounded                // 地上判定
players[0].invincibleTimer         // 無敵残F
players[0].guardDurability         // シールド耐久
players[0].ultimateGauge           // 必殺ゲージ (0–100)
players[0].jumps                   // 残ジャンプ回数
players[0].lastMoveDir             // 直近入力方向 (-1/0/1)

// augment固有state
players[0].firstStrikePending      // true=次の1発が1.5倍
players[0].lastStandActive         // true=last_stand発動中
players[0].airDashCharges          // 残り回数 (0–5)
players[0].anthemOfReturn          // true=場外無制限ジャンプ有効

// 強制セットアップ
players[0].damage = 100            // 高%にしてKBテスト
players[0].stocks = 1              // last_stand 起動条件
players[0].invincibleTimer = 0     // 試合開始無敵を切る
clearPendingAugments()             // 次戦リセット
```

### 1.5 試合のリセット手順

- ESC で結果画面 → タイトルへ → キャラ選択 → 試合再開
- pendingAugmentEquip は試合終了後も保持される（同じ装備で「もう一度」可能）
- 装備を変更したい場合: ESC → タイトルに戻ってから `equipAugments(...)` を呼んで再開

---

## 2. 12 augment 個別テスト

各テストの所要時間目安は **30秒〜2分**。順序通りでなくてもよい。

> ✅ = 合格基準を満たした時にチェック

---

### M1. `skyran` — 空中横移動加速度 +50%

```js
equipAugments(0, ['skyran'])
equipAugments(1, [])
```

**操作**:
1. 試合開始後、P1 と P2 を地面で停止状態に（入力なし）。
2. P1: ↑ でジャンプ → 空中で → を1秒ホールド。同時に P2: W でジャンプ → D を1秒ホールド。
3. 着地時の 2 人の水平到達距離を比較。

**期待挙動**:
- P1 の空中加速が体感で 1.5 倍。同じ時間で P2 より明らかに遠くまで届く。
- console: `players[0].vx` が同フレームで `players[1].vx` よりおよそ 1.5 倍大きい（最高速到達直後あたり）。

**合格**: ✅ P1 が空中で P2 より明らかに早く加速する。地上の最高速度には差が出ない（地上は cm[0] のみで airAccelMult は読まない）。

---

### M2. `high_jumper` — ジャンプ高度 +25%

```js
equipAugments(0, ['high_jumper'])
equipAugments(1, [])
```

**操作**:
1. P1, P2 を並べる。
2. 同時に ↑ / W でジャンプ。

**期待挙動**:
- P1 の最高到達点が P2 より 25% 高い。
- console: ジャンプ直後 `players[0].vy ≈ players[1].vy * 1.25`（負値、より大きな絶対値）。

**合格**: ✅ 視覚的に P1 のジャンプが明らかに高い。値検証で約 +25%。

---

### M3. `air_dash` — 空中で5回まで瞬間横移動（200px）+ 2F無敵

```js
equipAugments(0, ['air_dash'])
equipAugments(1, [])
```

**操作**:
1. ジャンプ後、空中で → を一度離して再度 → を素早くタップ（同方向 2 連続入力）。
2. 連続して 5 回試す。
3. 着地後にもう一度試す。

**期待挙動**:
- 双方向タップ毎に P1 が瞬時に 200px 右へワープ。
- 水色のリング + ダッシュエフェクト表示。
- 2F 無敵が乗る（敵の攻撃にすり抜ける感覚）。
- console: 各発動で `players[0].airDashCharges` が 5→4→3→2→1→0 と減る。
- 6 回目以降は不発（charges=0）。
- 着地で `console.log(players[0].airDashCharges)` を見ると `5` に戻る。

**合格**: ✅ 5 回まで発動 / 6 回目不発 / 着地後に再充填。

---

### M4. `anthem_of_return` — 場外時、空中ジャンプ無制限

```js
equipAugments(0, ['anthem_of_return'])
equipAugments(1, [])
```

**操作**:
1. ステージ throne 推奨。P1 を端から落とす（→を押し続けて場外へ）。
2. 場外で ↑ を連打。
3. 復帰してステージに戻り、再びジャンプ回数制限（2回）に戻ったか確認。

**期待挙動**:
- 場外（`x < STAGE_LEFT` または `x > STAGE_RIGHT`）にいる間、↑ を押すたびにジャンプし続けられる。
- console: 場外でジャンプしても `players[0].jumps` が減らない（augment が消費スキップ）。
- ステージに着地後、`players[0].jumps` が `2`（または Sam なら 3）にリセットされる（既存の landingCheck 経由）。
- ステージ上に戻った状態で連続ジャンプ → 通常通り 2 回（または 3 回）で打ち止め。

**合格**: ✅ 場外で何度でもジャンプ可、ステージ復帰で通常制限に戻る。

---

### O1. `first_strike` — 各ストックの最初の1発 +50%ダメージ

```js
equipAugments(0, ['first_strike'])
equipAugments(1, [])
```

**操作**:
1. 試合開始。`console.log(players[0].firstStrikePending)` → `true`。
2. P1 が P2 に Z で弱攻撃を 1 発当てる。P2 のダメージ % を観察。
3. P1 がもう 1 発 Z を当てる。`%` を比較。
4. `console.log(players[0].firstStrikePending)` → `false`。
5. 検証: `players[1].damage = 0` で P2 のダメージをリセット。再度 P1 が攻撃しても通常ダメージのみ（再 1.5 倍にならない）。

**期待挙動**:
- 1 発目: 通常ダメージ × 1.5（Zen の Z は base 6 → 9〜10前後 + 既存補正）。
- 2 発目: 通常ダメージ。
- 攻撃ヒット後、`firstStrikePending` が即座に `false`。

**合格**: ✅ 第1発の % 増加が第2発の約 1.5 倍。

---

### O2. `grappler` — 投げダメージ +40%

```js
equipAugments(0, ['grappler'])
equipAugments(1, [])
```

**操作**:
1. P1 が P2 を Q（つかみ）でつかむ。
2. つかみ成立後、Z または X などで投げを実行。
3. P2 のダメージ増加量を観察。

**期待挙動**:
- 投げダメージが通常の 1.4 倍。
- Zen の前投げ base 10 → 14 程度（kuma パッシブなどがなければ）。

**合格**: ✅ 投げのダメージが通常版より明らかに高く、概ね +40% 相当。

---

### O3. `sky_killer` — 空中攻撃の撃墜倍率 +15%

```js
equipAugments(0, ['sky_killer'])
equipAugments(1, [])
players[1].damage = 100  // 高%でKB差を見やすく
```

**操作**:
1. P2 のダメージを 100 に設定。
2. P1 がジャンプして空中弱攻撃（ジャンプ中 Z）または空中下（↓+Z）で当てる。
3. P2 の吹っ飛び距離を観察。
4. 比較: `equipAugments(0, [])` で augment を外して同じ条件で空中攻撃→吹っ飛び距離を比較。

**期待挙動**:
- aerial / downair ヒット時のみ KB が 1.15 倍。
- 地上攻撃（Z, X など空中以外）は変化なし。

**合格**: ✅ 空中攻撃の吹っ飛びが明らかに長い、地上攻撃は変化なし。

---

### D1. `iron_shield` — ガード回復 +50%, 耐久 +25%

```js
equipAugments(0, ['iron_shield'])
equipAugments(1, [])
```

**操作**:
1. 試合開始直後: `console.log(players[0].guardDurability)` → **125**（通常は 100）。
2. P1 が S でガード状態を保持。`players[0].guardDurability` がガード中に徐々に減る（GUARD_DECAY_RATE）のを観察。
3. ガードを解いて待機。回復速度を観察（通常 0.3/F → augment あり 0.45/F）。
4. 再度ガード → 攻撃を受ける（P2 で何発か殴る）→ シールド破壊までの被弾回数を確認。
5. ガード破壊スタン後、`players[0].guardDurability` が `125 * 0.3 = 37.5` に回復していることを確認。

**期待挙動**:
- 開始時 max=125
- 回復速度が通常の 1.5 倍
- 破壊後リフィルが 37.5（通常は 30）

**合格**: ✅ 試合開始時 125 / 回復速度向上 / 破壊後リフィル 37.5。

---

### D2. `rebound` — 被弾後 18F（0.3秒）追撃無効

```js
equipAugments(0, ['rebound'])
equipAugments(1, [])
```

**操作**:
1. P2 が P1 を 1 発殴る（Z など）。
2. ヒット直後に `console.log(players[0].invincibleTimer)` → **18 以上**。
3. P2 が即座に追撃を試みる（連打）。
4. 18F 経過後、追撃が通るかを確認。

**期待挙動**:
- ヒット直後の 0.3 秒間（18F）追撃が当たらない（既存の `if (target.invincibleTimer > 0) return;` でブロック）。
- 18F 経過後は通常通り殴れる。

**合格**: ✅ 1 発目通る → 18F 間 P2 の攻撃が空振り → 18F 後は通る。

---

### S1. `meter_boost` — 必殺ゲージ蓄積 +25%

```js
equipAugments(0, ['meter_boost'])
equipAugments(1, [])
```

**操作**:
1. 試合開始。`console.log(players[0].ultimateGauge)` → 0。
2. P1 が P2 を 5 発殴る。`ultimateGauge` の増加量をメモ。
3. 比較: `equipAugments(0, [])` で外し、再度 5 発殴って増加量を比較。

**期待挙動**:
- 1 発あたりの蓄積量が通常の 1.25 倍。
- 通常: 1 発あたり attacker側 ~1.5 → augment あり ~1.875。
- 5 発で約 7.5 vs 9.4 の差（HUD のゲージバー差で見える）。

**合格**: ✅ 増加速度が augment あり版で明らかに速い。

---

### S2. `just_parry` — 出始め 4F 以内のシールドで被弾 → 相手 30F スタン

```js
equipAugments(0, ['just_parry'])
equipAugments(1, [])
```

**操作**:
1. P2 が攻撃モーションに入った直後（弱攻撃のフレームを観察）、P1 が S を押してジャストガードを狙う。
2. ジャストガード成功時、白フラッシュ＋衝撃エフェクト（既存挙動）。
3. ジャストガード成立直後、 `console.log(players[1].stunned)` → **30**。

**期待挙動**:
- 既存のジャストガードスタガー（`hitstun = JUST_GUARD_STAGGER`）に加えて、`players[1].stunned = 30` が augment によりセットされる。
- P2 は概ね 0.5 秒間動けない。

**合格**: ✅ ジャストガード成立時に P2 がスタンモーションになり、stunned が 30 と確認できる。

> ⚠️ 入力タイミングが厳しいため、複数回試行してOK。それでも成立しない場合は P2 を CPU Easy にしてリズムを取る。

---

### S3. `last_stand` — 残り 1 ストック時、攻撃・速度 +20% / 被ダメ -20%

```js
equipAugments(0, ['last_stand'])
equipAugments(1, [])
players[0].stocks = 1   // 強制1ストック
fireAugmentEvent(players[0], { type: 'stock_lost', stocksLeft: 1 })
// または: ESC→再入場で stocks==1 にしてから装備
```

> ※ `players[0].stocks = 1` は live state を直接書き換えるため、`fireAugmentEvent` を手動で呼んで `lastStandActive` を起動する必要がある（apply() は match start 時のみ参照される）。

**操作**:
1. 上記コマンド実行後、`console.log(players[0].lastStandActive)` → **true**。
2. P1 が P2 に攻撃を当てる → ダメージ +20%（first_strike なしの状態で比較）。
3. 移動して速度感を見る → +20% 体感。
4. P2 から攻撃を受ける → 被ダメージが -20%。
5. `players[0].stocks = 2` にして再度 `fireAugmentEvent(players[0], { type: 'stock_lost', stocksLeft: 2 })` → `lastStandActive = false` になる。

**期待挙動**:
- 残り 1 ストックの間だけ +20%/+20%/-20% の三重バフ。
- 残機が増える操作（`stocks = 2`）+ stock_lost イベントで自動的に解除。

**合格**: ✅ stocks=1 でバフ起動、stocks≥2 で解除。3 つのバフが同時に効いている。

---

## 3. クロスカット試験

### CC1. `last_stand` × `first_strike` 合成（damage 1.8倍）

```js
equipAugments(0, ['first_strike', 'last_stand'])
equipAugments(1, [])
players[0].stocks = 1
fireAugmentEvent(players[0], { type: 'stock_lost', stocksLeft: 1 })
console.log(players[0].lastStandActive, players[0].firstStrikePending)
// → true true を確認
```

**操作**: P1 が P2 を Z で 1 発殴る。

**期待挙動**:
- ベースダメージ × 1.5（first_strike）× 1.2（last_stand）= **1.8 倍**。
- ヒット直後 `firstStrikePending` が false。`lastStandActive` は true のまま。
- 2 発目は last_stand のみで 1.2 倍。

**合格**: ✅ 第 1 発が約 1.8 倍、第 2 発が約 1.2 倍。multiplicative compose が成立。

---

### CC2. `first_strike` リスポーン時のフラグ再装填

```js
equipAugments(0, ['first_strike'])
equipAugments(1, [])
```

**操作**:
1. 試合開始 → `console.log(players[0].firstStrikePending)` → **true**。
2. P1 が P2 に 1 発当てる → `firstStrikePending = false`。
3. P1 が場外に落ちて KO → リスポーン待機。
4. リスポーン後（`players[0].alive === true` になった直後）→ `console.log(players[0].firstStrikePending)` → **true**（再装填）。
5. 次の 1 発が 1.5 倍で当たる。

**期待挙動**:
- リスポーン時に augment の `onMatchEvent('respawn')` が発火し、pending フラグが true に戻る。

**合格**: ✅ ストック開始時の最初の 1 発のみ 1.5 倍、以降は通常。

---

### CC3. `anthem_of_return` の場外/復帰サイクル

```js
equipAugments(0, ['anthem_of_return'])
equipAugments(1, [])
```

**操作**:
1. P1 をステージ右端に持っていき、場外に落とす。
2. 場外で ↑ を 5 回連打 → 5 回ジャンプできる（無制限）。
3. ステージに戻る。
4. ステージ上で ↑ を連打 → **2 回（Sam なら 3 回）まで**。3 回目以降不発。

**期待挙動**:
- 場外: `_augOffstage = true` で `if (!_augOffstage) p.jumps--` がスキップされ jumps が減らない。
- 場上: `_augOffstage = false` なので通常通り jumps が消費される。
- 着地で `p.jumps` がリセット。

**合格**: ✅ 場外無制限・場上制限あり、復帰でリセット。

---

### CC4. `last_stand` のストック 2→1 起動 / 復活時もアクティブ判定

```js
equipAugments(0, ['last_stand'])
equipAugments(1, [])
```

**操作**:
1. 試合開始（stocks=3）→ `console.log(players[0].lastStandActive)` → **false**。
2. P1 を 2 回 KO → stocks=1 に到達 → `lastStandActive` → **true**。
3. P1 がさらに 1 回 KO → stocks=0 → match end へ（last_stand 状態は match end で意味なし）。
4. 別シナリオ: stocks=1 で respawn → respawn event 発火 → `lastStandActive` 再評価 → **true** が保持される。

**期待挙動**:
- stocks==1 のときだけ active。それ以前は false、それ以降は match end。
- 既存ゲームコードでは stocks が増える経路はない（KO で減るのみ）。よって「stock再加算では起きない」は自動的に満たされる。

**合格**: ✅ stocks=1 ちょうどで起動、それ以外で false（または match end）。

---

### CC5. `iron_shield` の 125 持続（試合中ライフサイクル全カバー）

```js
equipAugments(0, ['iron_shield'])
equipAugments(1, [])
```

**操作**:
1. 試合開始 → `players[0].guardDurability` = **125**。
2. ガードを保持して P2 から数発受ける → 0 まで落ちる → ガード破壊スタン。
3. スタン終了直後 → `players[0].guardDurability` = **37.5**（= 125 × 0.3）。通常版は 30。
4. 数秒待つ → ゲージが 125 まで回復（augment regen 1.5x）。
5. P1 が KO → respawn → `players[0].guardDurability` = **125**（既存コードは GUARD_MAX_DURABILITY の 100 にリセットしてしまうが、augment hook が `guardDurabilityMaxMult` を考慮する）。
6. もう一度ガード溜め → 再び 125 に達する。

**期待挙動**:
- 開始時 / 破壊後リフィル / リスポーン時 すべてで augment-boosted な値（125 / 37.5 / 125）。

**合格**: ✅ 3 つのライフサイクル（試合開始・破壊後・リスポーン）すべてで 125 持続。

---

### CC6. `rebound` の 18F 無敵中に追撃が無効化される

```js
equipAugments(0, ['rebound'])
equipAugments(1, [])
```

**操作**:
1. P2 が P1 を 1 発殴る（hit_taken event 発火 → invincibleTimer = 18）。
2. `console.log(players[0].invincibleTimer)` を即座に → **18**。
3. P2 が即座に追撃（Z 連打）→ ダメージが入らない（applyHit の冒頭の invincibleTimer ガードでスキップ）。
4. 18F（約 0.3秒）経過後 → invincibleTimer = 0 → 通常ヒット可能。
5. ダメージ % を観察: 1 発目で増えた → 18F 中追撃しても増えない → 18F 後にまた増える。

**期待挙動**:
- rebound が hit_taken event で `invincibleTimer = max(invincibleTimer, 18)` をセット。
- 既存の applyHit() が `if (target.invincibleTimer > 0) return;` で追撃を弾く。

**合格**: ✅ 18F 間追撃が完全無効、18F 後復帰。

---

## 4. 合否判定チェックリスト

すべて ✅ で Sprint 1 完了とする。

### 個別 augment（12）
- [ ] M1. skyran 空中加速 +50% 観測
- [ ] M2. high_jumper ジャンプ +25% 観測
- [ ] M3. air_dash 5回まで / 着地で復元
- [ ] M4. anthem_of_return 場外無制限 / 場上制限あり
- [ ] O1. first_strike 第1発 1.5倍 / 第2発通常
- [ ] O2. grappler 投げ +40%
- [ ] O3. sky_killer 空中KBのみ +15%
- [ ] D1. iron_shield max=125 / 回復1.5x / 破壊後 37.5
- [ ] D2. rebound 被弾後 18F 追撃無効
- [ ] S1. meter_boost ゲージ +25%
- [ ] S2. just_parry 相手 30F スタン
- [ ] S3. last_stand stocks=1 で攻防速 +20%

### クロスカット（6）
- [ ] CC1. last_stand + first_strike = 1.8倍
- [ ] CC2. first_strike リスポーン時再装填
- [ ] CC3. anthem_of_return 場外/復帰サイクル正常
- [ ] CC4. last_stand stocks=1 起動 / それ以外で false
- [ ] CC5. iron_shield 125 が 3 ライフサイクル全てで持続
- [ ] CC6. rebound 18F 中の追撃無効化

---

## 5. 不具合発見時のレポートテンプレート

検証中に期待挙動と異なる結果が出たら、以下のテンプレートで報告してください。修正→再テストのループに入ります。

```
[BUG REPORT — Sprint 1 Smoke Test]

augment ID: <例: skyran>
テスト項目: <例: M1, CC3>

試行手順:
1. <例: equipAugments(0, ['skyran']) を実行>
2. <例: 試合開始、P1 ジャンプ→空中で → を1秒ホールド>
3. <例: 着地時の vx を console.log>

観測した挙動:
<例: P1 の vx が P2 とほぼ同じだった（差異が見えない）>

期待した挙動:
<例: P1 の vx が約 1.5 倍になるはず>

dev console 出力:
<例: 関連する console.log 結果をそのまま貼る>
players[0].airAccelMult: 1.5
players[0].vx: 4.2
players[1].vx: 4.1
players[0].equippedAugments: ['skyran']

環境:
ブラウザ: <例: Chrome 120>
ステージ: <例: throne>
キャラ: <例: P1=Zen, P2=Zen>
```

---

## 付録: テスト中に役立つ console コマンド

```js
// 全 augment 状態をダンプ
function dumpAug(idx) {
  const p = players[idx];
  if (!p) return console.log('player not in match');
  console.log({
    id: idx,
    stocks: p.stocks,
    damage: p.damage,
    grounded: p.grounded,
    invincibleTimer: p.invincibleTimer,
    guardDurability: p.guardDurability,
    ultimateGauge: p.ultimateGauge,
    jumps: p.jumps,
    equipped: p.equippedAugments.map(a => a.id),
    // multipliers
    airAccelMult: p.airAccelMult,
    jumpPowerMult: p.jumpPowerMult,
    throwDamageMult: p.throwDamageMult,
    aerialKbMult: p.aerialKbMult,
    shieldRegenMult: p.shieldRegenMult,
    guardDurabilityMaxMult: p.guardDurabilityMaxMult,
    meterGainMult: p.meterGainMult,
    // event-driven flags
    firstStrikePending: p.firstStrikePending,
    lastStandActive: p.lastStandActive,
    anthemOfReturn: p.anthemOfReturn,
    airDashCharges: p.airDashCharges,
  });
}
dumpAug(0);  // P1
dumpAug(1);  // P2

// last_stand を試合中に強制起動（stocks 操作 + event 発火）
function forceLastStand(idx) {
  players[idx].stocks = 1;
  fireAugmentEvent(players[idx], { type: 'stock_lost', stocksLeft: 1 });
  console.log('last_stand active:', players[idx].lastStandActive);
}

// rebound 効果中の追撃を試す前に invincibleTimer を確認
players[0].invincibleTimer
```
