# Balance Notes — Phase 1+ 調整候補メモ

Sprint 中に発見されたバランス上の懸念点・副作用を蓄積するメモ。判断は **smoke test → 友人テストで実害が確認されてから** 行う方針。

---

## 1. Don「激怒」passive × `last_stand` スタッキング

**発見**: 2026-05-09 / Sprint 2-1（MAX_STOCKS = 3 → 2 への変更時に audit で発見）

### 観測

charIdx 1 (Don) の既存 passive「激怒」は `stocks === 1` で発動：
- 与ダメ +30%（line 8825）
- 被ダメ +10%（line 8836）

augment `last_stand` も同条件 `stocks === 1` で発動：
- 与ダメ +20% / 速度 +20% / 被ダメ -20%

両者を Don に装備した状態で最終ストックに到達すると、合成効果は次のとおり：

| 効果 | 激怒のみ | last_stand のみ | 両方発動 |
|---|---|---|---|
| 与ダメ倍率 | 1.30× | 1.20× | **1.56×** |
| 被ダメ倍率 | 1.10× | 0.80× | 0.88×（軽減） |
| 速度倍率 | 1.00× | 1.20× | 1.20× |

特に与ダメ +56% は spec 想定（augment 単独 +20%）から大きく逸脱する。

### MAX_STOCKS = 3 → 2 による副作用

| 設定 | 「激怒」発動タイミング | 試合中の「激怒」継続時間 |
|---|---|---|
| 旧 (MAX_STOCKS=3) | 最終ストック（試合の 1/3） | 試合の終盤のみ |
| 新 (MAX_STOCKS=2) | 最終ストック（試合の 1/2） | 試合の半分以上 |

つまり、Don + last_stand 装備時は **試合の半分以上で 1.56× 状態が維持** される可能性が高い。

### 暫定方針

**今 fix しない**。理由：
- spec に明示的な制約として書かれていない
- 友人テストで「Don ばかり強すぎる」が体感される前に手を入れると過剰チューニング
- multiplicative compose は augment 設計の本質。個別キャラ passive 側を絞るほうがクリーン

### 候補となる nerf 案（友人テストで実害が確認されてから検討）

1. **激怒の発動条件を厳格化**: `stocks == 1 AND damage < 50%` のように HP 条件を追加
2. **last_stand の damage mult 軽減**: Don 専用に `1.2 → 1.1` の係数調整
3. **augment + passive 同条件発動の検出と片方無効化**: `stocks === 1` 系の合成を一般原則として 1.3 上限でクランプ
4. **激怒を別条件に再設計**: `stocks === 1` ではなく「自分のダメージ ≥ 80%」など別軸の "rage" 化

判断時に再評価する観点：
- 友人テストで Don ピック率が異常に高くなるか
- last_stand augment が事実上「Don 専用」になっていないか
- 他キャラの「最終ストック passive」（charIdx 9 ジャッジマンなど）にも同種のスタックがないか確認

---

## 2. 過去 Sprint で先送りした Sprint 1 項目（参考）

Sprint 1 完了報告 (2026-05-09) で「Sprint 1 範囲外として後送り」としたもの：

- **投射物経由の `first_strike` 発動**: 投射物の attacker が projectile object の場合、`fireAugmentEvent` が安全に no-op となる。直接攻撃のみで動作。
- **`meter_boost` のニッチゲージソース**: ultimate-gauge-steal 系（line 5899, 18739/18740）と shawden just-guard bonus (8638) は未配線。main path 3 箇所のみカバー。
- **`air_dash` の strict double-tap**: 既存 ground dash と同じセマンティクス（hold > 1F でも発動）。strict double-tap にしたい場合は input handler 改修。

これらは「効果が一切ない」のではなく「ニッチケースで発動しない」レベルで、Phase 1.5 の polish 候補に。

---

## メモのフォーマット

新しい balance 懸念を追加する際は、上記 §1 のテンプレートに沿って：
- 観測（数値・条件・コード line 番号）
- 副作用の経緯（なぜ顕在化したか）
- 暫定方針（fix する／しない／条件付き）
- 候補となる対策案（複数案）
- 判断時の評価観点

を残す。

**Document version**: v1.0 / Created: 2026-05-09
