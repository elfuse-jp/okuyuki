# okuyuki

[English](README.md) | 日本語

**あなたのキャラクターのイラストを、配信で使える 3D モデルに。**

[Claude Code](https://github.com/anthropics/claude-code)（リンク先は英語）にキャラクターの設定画を渡すと、プラグイン `ningyo` が VRM 1.0 のアバターに仕上げます。まばたきをして、話して、笑って、その子らしく動くアバターです。まだ絵がなくても、アイデアだけで始められます。

> **ningyo** · 人形 · [ɲiŋɡʲoː] · *名詞・日本語*
>
> にんぎょう。「人」の「形」と書いて、人の姿をかたどったもの。
>
> <sub>伝承に出てくる「人魚（にんぎょ）」とは、別の言葉です。</sub>

- **3D ソフトは要りません。** Blender などの 3D ソフトがなくても、モデルを作れます。
- **モデリングの工程ごとに、別のエージェントがチェックします。** パーツを作るエージェントとは別のエージェントが、数値と画像で確かめます。
- **コードで作るので、同じモデルを作り直せます。** 入力とツールのバージョンが同じなら、同じモデルになります。CPU の種類が違うと、ファイルがわずかに変わることがあります。

https://github.com/user-attachments/assets/c2655573-1149-41a0-9f65-04476c421ac6

```sh
claude plugin marketplace add elfuse-jp/okuyuki
claude plugin install ningyo@okuyuki
```

インストールしたら Claude Code を再起動し、空のフォルダを開いて `/ningyo:project-setup` を実行してください。

![ningyo で作った、狐の耳のキャラクター。左から、正面、片手を上げて踊る姿、後ろ姿、顔のアップ](plugins/ningyo/docs/images/model.webp)

## VTuber の方へ

- **標準的な VRM 1.0 ファイルです。** Warudo、VNyan、3tene V PRO など、VRM 1.0 に対応した VTuber 向けアプリで使えます。
- **表情が豊かです。** 5 種類の表情（喜び・リラックス・悲しみ・怒り・驚き）と、まばたき、5 種類の口の形（あ・い・う・え・お）が入っています。
- **ウインクもできます。** 左右の目を片方ずつ閉じられます。
- **髪が揺れます。** キャラクターの動きに合わせて揺れます。
- **モーション付きです。** 手を振る動きと、ほかに 9 種類のモーションが VRMA ファイルで付いてきます。キャラクターに合わせたモーションも作ります。

## ゲーム開発者の方へ

- **いつものツールに持ち込めます。** VRM はオープンな形式で、Unity や Blender に読み込むためのアドオンがあります。
- **あとから変えられます。** 髪や袖のコードを編集して、モデルをビルドし直せます。コードも設定もチェックの記録も、自分のリポジトリに残ります。
- **利用条件は自分で決められます。** 作ったモデルの利用条件はあなたが決め、その内容がファイルに書き込まれます。

## 制作の流れ

Claude Code と会話しながら進めます。モデリングは Claude Code の担当です。

![キャラクターのイラストが 3D アバターになるまでの 11 の工程。イラスト、体、手、服、顔、目、髪、表情、塗り、ボーン、細部。イラストには採寸の線が重ねてある。右側では、完成したアバターが両手を上げて踊っている](images/steps.webp)

- **絵を描く前から手伝います。** キャラクターがはっきりするまで質問し、絵ごとに指示書を書きます。絵は自分で描いても、イラストレーターに依頼しても、好きな画像ツールで作ってもかまいません。
- **3D 生成サービスは使いません。** 体、顔、髪、服を設定画から採寸し、順を追ってモデリングします。
- **いろいろな方向からチェックします。** パーツを設定画や 3D のリファレンスと見比べ、問題があれば直してから次の工程に進みます。最終的な見た目は、あなたが確認して OK を出します。

## 使い方

1. 空のフォルダで Claude Code を開き、`/ningyo:project-setup` を実行します。足りないものを表示し、あなたの了承を得てからインストールして、フォルダを準備します。
2. 先に何か見てみたいときは、「ニュートラルなテンプレートから `mina`（表示名は Mina）を作り始めて、VRM を書き出して」と頼んでください。絵が 1 枚もなくても、シンプルなモデルが `characters/mina/dist/mina.vrm` にできます。
3. `/ningyo:character-design mina` でキャラクターを決めます。質問に答えていき、イメージが湧かないところは任せてもかまいません。
4. `/ningyo:character-art-brief mina` で設定画を用意します。できた指示書は、絵を描く人に渡してください。返ってきた絵のチェックもします。
5. `/ningyo:model-produce mina` を実行します。設定画をもとに、モデルの完成まで通して進めます。

プロフィールと設定画がもうあるなら、3 と 4 は飛ばして、[必要な条件（英語）](plugins/ningyo/docs/character-design.md)を満たしているか確かめてください。

## スキル

リンク先の説明は、すべて英語です。

| スキル | できること |
|---|---|
| [`/ningyo:project-setup`](plugins/ningyo/skills/project-setup/SKILL.md) | 必要なものを確認してインストールし、フォルダを準備します |
| [`/ningyo:character-design`](plugins/ningyo/skills/character-design/SKILL.md) | 性格、ふるまい、見た目を一緒に決めて、キャラクターのプロフィールを書きます |
| [`/ningyo:character-art-brief`](plugins/ningyo/skills/character-art-brief/SKILL.md) | 絵ごとに指示書を書き、届いた絵をチェックします |
| [`/ningyo:model-produce`](plugins/ningyo/skills/model-produce/SKILL.md) | 設定画から完成したモデルまで、3D 制作の全体を進行します |
| [`/ningyo:model-reference`](plugins/ningyo/skills/model-reference/SKILL.md) | 設定画を採寸し、モデルと見比べるためのリファレンスを作ります |
| [`/ningyo:model-body`](plugins/ningyo/skills/model-body/SKILL.md) | 体、服、靴を作ります |
| [`/ningyo:model-hand`](plugins/ningyo/skills/model-hand/SKILL.md) | 手を作ります |
| [`/ningyo:model-face`](plugins/ningyo/skills/model-face/SKILL.md) | 頭と表情を作ります |
| [`/ningyo:model-eye`](plugins/ningyo/skills/model-eye/SKILL.md) | 目を作ります |
| [`/ningyo:model-hair`](plugins/ningyo/skills/model-hair/SKILL.md) | 髪を作ります |
| [`/ningyo:model-paint`](plugins/ningyo/skills/model-paint/SKILL.md) | テクスチャを描きます |
| [`/ningyo:model-rig`](plugins/ningyo/skills/model-rig/SKILL.md) | 体がきれいに曲がり、髪や服が揺れるようにします |
| [`/ningyo:model-accessory`](plugins/ningyo/skills/model-accessory/SKILL.md) | 取り外しできるアクセサリーを作ります |
| [`/ningyo:model-motion`](plugins/ningyo/skills/model-motion/SKILL.md) | キャラクターに合うモーションを選んで作ります |
| [`/ningyo:model-review`](plugins/ningyo/skills/model-review/SKILL.md) | いろいろな方向から粗を探し、直すところをリストにします |
| [`/ningyo:model-finalize`](plugins/ningyo/skills/model-finalize/SKILL.md) | 完成したモデルの設定とドキュメントを仕上げ、Pull Request を作ります |

`/ningyo:model-produce` は、`model-` で始まるスキルを順番に呼び出します。一部だけ直したいときは、そのスキルを直接呼び出してください。

## 必要なもの

- Claude Code、git、[Node.js](https://nodejs.org/)（22.18 以降の 22.x、または 24 以降）、[uv](https://docs.astral.sh/uv/)（リンク先は英語）。Python は uv がダウンロードします。
- 画像の撮影には Google Chrome を使います。モデリングとチェックは、Chrome がなくてもできます。

Node.js、uv、Chrome は、あとからでもインストールできます。`/ningyo:project-setup` が手伝います。

## もっと詳しく

- [`ningyo` の README（英語）](plugins/ningyo/README.md): プラグインの中身
- [インストール、CI、アップデート（英語）](plugins/ningyo/docs/install.md): 特定のリポジトリだけで使う、コマンドを自分で実行する、バージョンを選ぶ、アップデートする
- [キャラクターデザイン（英語）](plugins/ningyo/docs/character-design.md): プロフィールと、設定画に必要な条件
- [モデル制作の工程（英語）](plugins/ningyo/docs/pipeline.md): 設定画から完成したモデルまでの全工程

## ライセンス

- **コード**（ツール、スキル、ドキュメント）: [MIT License（英語）](LICENSE)
- **素材**（人体のリファレンス、Vita から切り出した頭と手、テクスチャなど）: 素材ごとに異なります。入手元、ライセンス、再配布できるかどうかは、[素材の入手元と利用条件（英語）](plugins/ningyo/README.md#asset-sources-and-terms)にまとめています。

## 不具合の報告と変更の提案

このリポジトリは、開発用リポジトリから書き出したコピーです。不具合の報告や要望は Issue にお寄せください。Pull Request をここで直接マージすることはありません。採用した変更は開発用リポジトリに移し、次のバージョンに入れます。
