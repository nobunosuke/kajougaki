<h1 align="center"><ruby>/kajougaki<rp>（</rp><rt>かじょうがき</rt><rp>）</rp></ruby></h1>

<p align="center">
  <img src="./assets/before-after.ja.png" alt="「上司と合わない。どうすればいい？」への返事。左のスキルなしは長い文、右の kajougaki はまとまりに分かれた短い箇条書き" width="900">
</p>

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

[English](./README.en.md)

AI に相談すると、長い文章で返ってきて、読むだけで疲れることがあります。kajougaki は、返事をパッと見て分かる箇条書きにさせるスキルです。

上の画像は、Claude Code に同じ質問「上司と合わない。どうすればいい？」を送って返ってきた 2 つの返事です。右は頭に `/kajougaki` を付けて送りました。

<details>
<summary>比べ方</summary>

どちらも個人の CLAUDE.md・メモリ・設定を読ませない Claude Code で、モデルは Opus 5.6、エフォートは中です（2026 年 12 月 25 日）。それぞれ 1 回目の結果をそのまま使いました。仕上がりは毎回変わります。

</details>

## kajougaki が AI にやらせること

- 1 つ 1 つを短い文の箇条書きにする
- 一度に並べるのは 3〜5 個。人が一度に掴めるのがそのくらいだから
- それより多いときは、まとまりに分けたり入れ子にしたりして、構造を見せる

スキルの中身は [`skills/kajougaki/SKILL.md`](./skills/kajougaki/SKILL.md) の数行です。

## 入れ方

いちばん早いのは、AI に「https://github.com/nobunosuke/kajougaki をダウンロードして」と送ることです。自分で入れるなら、次のどれかです。

### Claude Code のプラグイン

```text
/plugin marketplace add nobunosuke/kajougaki
/plugin install kajougaki@kajougaki
```

### npx skills add

```bash
npx skills add nobunosuke/kajougaki
```

Claude Code、Codex、Cursor など、スキルを読めるエージェントに入ります。

### Claude.ai（Web・デスクトップアプリ）

[kajougaki.zip](https://github.com/nobunosuke/kajougaki/releases/latest/download/kajougaki.zip) をダウンロードし、解凍せずに「設定」のスキルの画面からアップロードします。

## 使い方

名前を出して頼んだときだけ動きます。

```text
/kajougaki 会社員でも、確定申告っているの？
```

プラグインで入れたときは `/kajougaki:kajougaki` で呼びます。

毎回付けるのが面倒なら、CLAUDE.md や AGENTS.md に「返事は kajougaki で」と 1 行書いておくと、いつもの返事が箇条書きになります。

## ライセンス

[MIT](./LICENSE)
