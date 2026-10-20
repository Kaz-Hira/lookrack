---
title: .lookrack の形式
---

# `.lookrack` の形式

LookRack 1.2 以降の配布物。**プラグイン1個ぶんを1つの ZIP にしたもの**で、Finder で開けば中身が見えます。

```
io.github.alice.soft-film-1.0.0.lookrack
  lookrack.json      記述子(先頭・無圧縮)
  manifest.json      作者が書いたバイト列のまま
  README.md
  thumb.jpg
  looks/soft.cube
  lenses/*.xml       レンズプロファイルの元データ(あれば)
```

```jsonc
// lookrack.json
{
  "bundleSchema": 2,
  "id": "io.github.alice.soft-film",
  "version": "1.0.0",
  "kind": "look",                 // look / lens-profile / mixed(中身から決まる)
  "files": [
    { "path": "manifest.json", "sha256": "…", "size": 1834 },
    { "path": "looks/soft.cube", "sha256": "…", "size": 718231 }
  ]
}
```

## 入るもの

マニフェストが参照する LUT・`meta.thumbnail`・`README.md`・`lenses/*.xml` だけです。
作業フォルダに置いてある無関係なファイルは入りません。

- `manifest.json` は**書いたバイト列のまま**運ばれます。古い版の LookRack が知らないノードの中身も落ちません
- `lookrack.json` の `files` には `manifest.json` を含む全ファイルが載り、実物と過不足なく一致する必要があります
- `lookrack.json` の sha256 は**破損の検出**のためのものです(自己申告なので改ざんは防げません)
- `lookrack.json` が無い ZIP(フォルダを Finder で圧縮して拡張子を変えたもの)も読めます。
  そのときは警告が出て、先頭に1段挟まったフォルダと `__MACOSX/` は取り除かれます

## 読み込むときの検査

**全部メモリ上で検査してから**書き出します。1つでも引っかかれば、何も書きません。

| 拒否するもの | 理由 |
|---|---|
| `..`・絶対パス・`\`・隠しファイル・許可外の拡張子 | 展開先の外への書き込み(zip slip)、実行されうるもの |
| シンボリックリンク | 展開先の外を指せる |
| 暗号化・ZIP64・DEFLATE 以外の圧縮 | 検査できないものは開かない |
| 同じ名前が2つ・中央ディレクトリとローカルヘッダで名前が違う | 見る道具によって中身が変わる細工 |
| 宣言サイズが上限超え・展開した結果が宣言と違う | 展開爆弾 |
| CRC32 の不一致・`lookrack.json` と中身の不一致・id / version の食い違い | 破損、黙って足された/抜かれたファイル |
| 257 個以上のファイル | 上限 |

入れられる拡張子は `.cube` `.xml` `.md` `.txt` `.jpg` `.jpeg` `.png` と、`manifest.json` / `lookrack.json` だけです。
大きさは1ファイル 32 MB、全体 64 MB まで。

## 同じものからは同じバイト列

詰めるときは時刻を 1980-01-01 に固定し、並びをパス順にします。同じ中身からは同じファイルができるので、
sha256 で「更新があったか」を判定できます。

## 旧形式 `.rawplugin`

LookRack 1.1 の配布物(1枚の JSON)も読めます。形式は拡張子ではなく先頭のバイトで決めます
(`PK` で始まれば ZIP、`{` で始まれば旧形式)。書き出しは `.lookrack` だけです。
