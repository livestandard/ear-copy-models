# ear-copy-models

耳コピ用のWebアプリ「Ear Copy Studio」が、ブラウザで使うAIモデルの配布場所です。

| フォルダ | 内容 | ライセンス |
|---|---|---|
| `spleeter-4stems/v1/` | 曲をボーカル、ドラム、ベース、その他に分けるモデル | MIT(同じフォルダの`LICENSE.txt`) |

## spleeter-4stems

- 元のモデル: [Deezer Spleeter](https://github.com/deezer/spleeter)の学習済みモデル「4stems」。Copyright (c) 2019-present, Deezer SA.
- 変更した点: パートごとにONNX形式へ変換し、重みを16ビットの浮動小数点で保存しました。学習はし直していません。
- 論文: Hennequin et al., "Spleeter: a fast and efficient music source separation tool with pre-trained models", JOSS, 2020.
- Deezerが公式に配布しているものではありません。

公開したファイルは書き換えません。モデルを替えるときは、`v2`のように新しいフォルダを足します。
