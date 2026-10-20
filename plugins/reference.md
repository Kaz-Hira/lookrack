---
title: プラグインの仕様
---

# プラグインの仕様(manifestSchema 1 / engineApi 2)

LookRack 1.2 以降。機械が読める版は [manifest.schema.json](manifest.schema.json)。
作り方の流れは[プラグインの作り方](index.html)。

## manifest.json の最上位

| キー | 必須 | 中身 |
|---|---|---|
| `manifestSchema` | ○ | `1` |
| `id` | ○ | 逆ドメイン形式の名前空間([ID の決め方](index.html#id-の決め方)) |
| `version` | ○ | `MAJOR.MINOR.PATCH` |
| `engineApi` | ○ | `{ "min": 2, "max": 2 }`([版](#版)) |
| `meta` | ○ | `name`(表示名)・`author`、省略可で `license`・`thumbnail`(パッケージ内の相対パス)・`authoredProcessVersion` |
| `stack` | ○ | ノードの配列。**上から順に当たる** |
| `links` | | 束ねたつまみ([束ねたつまみ](#束ねたつまみ-links)) |
| `$schema` | | エディタ向け。LookRack は読み飛ばす |

## 色の状態とスロット

パイプラインには色の状態が2つだけあります。

| 状態 | 中身 |
|---|---|
| **SCENE** | シーン参照の線形光(ACEScg、1.0 を超えてよい) |
| **DISPLAY** | 表示参照の sRGB(0〜1) |

**状態を SCENE → DISPLAY に移せるのは `tone-map` だけ**で、1つの stack に1回だけです。
`tone-map` が無ければ、最後に単純なクリップで表示に移ります(ハイライトは飛びやすい)。

状態に合わない場所のノードは**無効化され、警告が出ます**(絵は出るので気づきにくい):

| ノード | 置く場所 |
|---|---|
| `parametric-tone`・`tone-curve`(domain が `acescct-log` / `acescg-linear`) | `tone-map` より前 |
| `matrix-profile` | `tone-map` より前 |
| `tone-map` | 1つだけ |
| `saturation`・`lut3d`・`tone-curve`(domain が `srgb-display` / `rec709-display`) | `tone-map` より後 |

LookRack の画面では、プラグインのノードは**利用者の調整より前**に入ります。利用者の調整には
`tone-map` があるので、DISPLAY 用のノードを持つプラグインは自分で `tone-map` を持ってください
(持たないと、そのノードは利用者の `tone-map` より前に来て無効化されます)。

スロットは `profile` → `lens` → `tone` → `color-grade` → `finish` の5つで、ノードの型ごとに決まっています。

## ノード

### 共通の外枠

```jsonc
{
  "type": "saturation",          // 型の名前
  "slot": "color-grade",         // 型ごとに決まったスロット
  "enabled": true,
  "intensity": { "type": "scalar", "value": 1, ... },   // 強度(0〜1)
  "mask": { "type": "none", "invert": false, "feather": 0.25 },
  "referenceResolution": 6000,   // 画素数に依存する型だけ(下の表の「解像度」)
  "params": { ... }              // 型ごとの中身
}
```

`referenceResolution` は「この画素数の写真で作った効き」という基準です。当てた写真の長辺で
半径などを引き直すので、プレビューと書き出しで効きが揃います。

### 型の一覧(16型)

「不可逆」の型は、効きを戻しても元に戻らない処理です。LookRack は印を付け、何が失われるかを表示します。

| type | スロット | params | 解像度 | 不可逆 |
|---|---|---|---|---|
| `matrix-profile` | profile | `matrix`(matrix3x3) | | |
| `lens-correction` | lens | `distortion` `vignetting` `tca`(lens-model)、`distortionAmount` `vignettingAmount` `tcaAmount`(scalar)、`edge`(enum)、`lens`(lens-ref、省略可) | | ○ |
| `deblur` | lens | `amount` `length` `angle` `iterations`(scalar)、`shape`(enum) | ○ | ○ |
| `parametric-tone` | tone | `contrast` `highlights` `shadows` `whites` `blacks`(scalar)、`domain`(文字列) | | |
| `tone-curve` | tone / color-grade | `curve`(curve) | | |
| `tone-map` | tone | `preset`(enum: `aces-fitted` / `narkowicz-aces` / `reinhard` / `none`) | | ○ |
| `lut3d` | color-grade | `lut`(asset-ref) | | |
| `saturation` | color-grade | `saturation` `vibrance`(scalar) | | |
| `color-balance` | color-grade | `lift` `gamma` `gain`(rgb) | | |
| `hsl` | color-grade | `hue` `saturation` `luminance`(bands8) | | |
| `clarity` | finish | `amount` `radius`(scalar)、`midtoneBias`(scalar、省略可) | ○ | ○ |
| `denoise` | finish | `amount` `radius`(scalar)、`threshold`(scalar、省略可) | ○ | ○ |
| `sharpen` | finish | `amount` `radius`(scalar)、`threshold`(scalar、省略可) | ○ | ○ |
| `lens-blur` | finish | `amount` `radius`(scalar) | ○ | ○ |
| `grain` | finish | `amount` `size`(scalar)、`midtoneBias`(scalar、省略可) | ○ | ○ |
| `vignette` | finish | `amount` `midpoint` `feather` `roundness`(scalar) | | |

`tone-curve` と `parametric-tone` がどちらのスロットに入るかは domain の色状態で決まります。

## パラメータ

すべてのパラメータは `type` と、共通の `reference`(`absolute` / `relative`)・`includeInLook`
(ルックとして書き出すときに含めるか)を持ちます。つまみとして見せるものは `exposed: true` と
`ui: { label, min, max, step }` を持ちます。

| type | 中身 |
|---|---|
| `scalar` | `value`(数値) |
| `int` | `value`(整数) |
| `enum` | `value`(文字列)、`options`(選べる値の配列) |
| `rgb` | `rgb`(3要素) |
| `bands8` | `values`(8色域ぶん: 赤・橙・黄・緑・アクア・青・紫・マゼンタ) |
| `matrix3x3` | `m`(9要素、行優先) |
| `curve` | `domain`、`interp`(`"linear"` か `"monotone-cubic"`。後者は計算版 7 以降で滑らかに補間し、はみ出さない)、`points`(`[x, y]` の配列、0〜1、x 昇順。点の数・間隔は任意)、省略可で `pointsR` `pointsG` `pointsB` |
| `asset-ref` | `kind`(`lut3d`)、`path`(パッケージ内の相対パス)、`sha256`、`inputDomain`、`exposed` |
| `lens-model` | `model`、`terms`(係数の配列)、`exposed` |
| `lens-ref` | `maker` `model` `focal` `source`、省略可で `aperture` `calibCropFactor` `calibAspectRatio`。**由来の記録で、描画には効きません** |

`lut3d` の `inputDomain` は `srgb-display` か `rec709-display`(DISPLAY 用の LUT)です。

## マスク

| type | 中身 | プラグインとして運べるか |
|---|---|---|
| `none` | マスクなし | ○ |
| `luminosity` | `rangeLow` `rangeHigh`(0〜1)の輝度で選ぶ | ○ |
| `focus` | `rangeLow` `rangeHigh` の合焦度で選ぶ | ○ |
| `radial` | `center` `radius`(0〜1 の座標) | × |
| `linear` | `start` `end`(0〜1 の座標) | × |

どれも `invert`(反転)と `feather`(境界のぼかし)を持ちます。
**位置で決めるマスク(`radial` / `linear`)は、その写真の構図に結びついている**ので、
ルックとして書き出すときに外れます。輝度や合焦度で決めるマスクは写真の中身から決まるので、
どの写真に当てても同じ意味で成り立ちます。

## 束ねたつまみ(links)

1本のつまみで、複数のノードのパラメータを一緒に動かします。

```jsonc
"links": [{
  "id": "strength",
  "value": 1,
  "ui": { "label": "効きの強さ", "min": 0, "max": 1, "step": 0.01 },
  "targets": [
    { "nodeIndex": 1, "key": "vibrance", "scale": 0.15, "offset": 0 }
  ]
}]
```

行き先の値は `value × scale + offset` になります。行き先は `stack` の番号(0 から)と、
そのノードの**つまみとして見せている scalar**(`exposed: true` で `ui` を持つもの)のキーです。
存在しない行き先は無視され、警告が出ます。束ねられたパラメータは、個別のつまみとしては表示されません。

## 版

| 軸 | 意味 |
|---|---|
| `manifestSchema` | manifest.json の文法。今は `1` |
| `engineApi` | 使える型・スロット・domain の互換範囲。`min` = 動くのに最低限必要な版、`max` = 作者が確かめた最新の版。今のエンジンは `2` |
| `version` | プラグイン自身の改訂 |
| `meta.authoredProcessVersion` | 作ったときの現像エンジンの計算の版。**情報だけで、適用先の写真の版で描かれます** |

エンジンが `engineApi.max` より新しいときは、拒否せず警告します(作者は将来の版を知りようがないため)。
`engineApi.min` がエンジンより新しいときは読み込めません。

## 読めないものがあったとき

LookRack は**読めない部分だけを無効化し、残りは当てます**。全部を断るのは `engineApi.min` が足りないときだけです。

- 知らない `type` → そのノードだけ無効化して警告(新しい版の LookRack で作られたもの)
- 色の状態に合わない場所のノード → そのノードだけ無効化して警告
- `tone-map` が2つ以上 → 2つ目以降を無効化して警告
- LUT の `sha256` が合わない・読めない → そのノードだけ無効化して警告
- 行き先の無い `links` → その行き先だけ無視して警告

## アセットの制限

| | 制限 |
|---|---|
| 3D LUT(`.cube`) | `LUT_3D_SIZE` は 17 / 33 / 65 のどれか |
| 1ファイル | 32 MB まで |
| パッケージ全体 | 64 MB まで |
| 入れられる種類 | `.cube` `.xml` `.md` `.txt` `.jpg` `.jpeg` `.png` |

## 完全な例

`tone-map` のあとに彩度を下げ、自然な彩度を上げるルック。つまみ1本で両方を動かします。

```json
{
  "$schema": "https://kaz-hira.github.io/lookrack/plugins/manifest.schema.json",
  "engineApi": {
    "max": 2,
    "min": 2
  },
  "id": "io.github.alice.soft-film",
  "links": [
    {
      "id": "strength",
      "value": 1,
      "ui": {
        "label": "効きの強さ",
        "min": 0,
        "max": 1,
        "step": 0.01
      },
      "targets": [
        {
          "nodeIndex": 1,
          "key": "vibrance",
          "scale": 0.15,
          "offset": 0
        },
        {
          "nodeIndex": 1,
          "key": "saturation",
          "scale": -0.1,
          "offset": 0
        }
      ]
    }
  ],
  "manifestSchema": 1,
  "meta": {
    "name": "ソフトフィルム",
    "author": "alice",
    "license": "CC-BY-4.0"
  },
  "stack": [
    {
      "enabled": true,
      "intensity": {
        "exposed": true,
        "includeInLook": true,
        "reference": "absolute",
        "type": "scalar",
        "ui": {
          "label": "強度",
          "max": 1,
          "min": 0,
          "step": 0.01
        },
        "value": 1
      },
      "mask": {
        "feather": 0.25,
        "invert": false,
        "type": "none"
      },
      "params": {
        "preset": {
          "exposed": true,
          "includeInLook": true,
          "options": [
            "aces-fitted",
            "narkowicz-aces",
            "reinhard",
            "none"
          ],
          "reference": "absolute",
          "type": "enum",
          "ui": {
            "label": "トーンマップ",
            "max": 0,
            "min": 0,
            "step": 0
          },
          "value": "aces-fitted"
        }
      },
      "slot": "tone",
      "type": "tone-map"
    },
    {
      "enabled": true,
      "intensity": {
        "exposed": true,
        "includeInLook": true,
        "reference": "absolute",
        "type": "scalar",
        "value": 1
      },
      "mask": {
        "feather": 0.25,
        "invert": false,
        "type": "none"
      },
      "params": {
        "saturation": {
          "exposed": true,
          "includeInLook": true,
          "reference": "absolute",
          "type": "scalar",
          "ui": {
            "label": "彩度",
            "max": 1,
            "min": -1,
            "step": 0.01
          },
          "value": -0.1
        },
        "vibrance": {
          "exposed": true,
          "includeInLook": true,
          "reference": "absolute",
          "type": "scalar",
          "ui": {
            "label": "自然な彩度",
            "max": 1,
            "min": -1,
            "step": 0.01
          },
          "value": 0.15
        }
      },
      "slot": "color-grade",
      "type": "saturation"
    }
  ],
  "version": "1.0.0"
}
```
