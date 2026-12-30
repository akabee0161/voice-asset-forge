# voice-asset-forge

ゲームで使う短い読み上げの声を、文の一覧からまとめて作る道具です。音声合成ソフト [VOICEVOX](https://voicevox.hiroshiba.jp/) で WAV を作り、1つのページで聞き比べて、おかしな抑揚を直します。

*A tool that makes short voice clips for games from a list of words, using the VOICEVOX speech synthesizer. → [English README](README.en.md)*

文の一覧（[`examples/words.json`](examples/words.json) から抜粋）を書くと、

```json
{
  "speaker": 3,
  "out": "../local/words",
  "entries": [
    { "id": "ringo", "text": "リンゴ" },
    { "id": "tebukuro", "text": "テブクロ", "accent": 2, "pitch": "テ→ブ↑ク→ロ↓" }
  ]
}
```

`ringo.wav` と `tebukuro.wav` ができます。`↑` と `↓` は、その音を上げる・下げる印です。

## できること

- **まとめて作る:** 一覧の文を、同じ話者・速さ・音量で WAV にする
- **読み間違いを防ぐ:** 作る前に読みを確かめ、違っていれば止まる
- **聞いて直す:** 声を並べた試聴ページで、直したいところを書き留める
- **抑揚を直す:** 1音ごとに、矢印で高さを変える

## 使い方

Python 3.12 以上と [uv](https://docs.astral.sh/uv/)、[VOICEVOX Engine](https://github.com/VOICEVOX/voicevox_engine) を使います。

```bash
uv venv .venv
uv pip install --python .venv/bin/python -e '.[dev]'
~/opt/voicevox_engine/run --host 127.0.0.1   # Engine を置いた場所で起動し、別の画面で続ける
```

```bash
.venv/bin/python -m voicegen build examples/words.json    # local/words/ に WAV ができる
.venv/bin/python -m voicegen review examples/words.json   # local/words-review.html ができる
```

ゲームで使うときは、このリポジトリをゲームのリポジトリの中にコピーし、文の一覧はその外に置きます。

## 開発における工夫など

- **直しを文字で残す:** 抑揚の直しも一覧に書くので、いつでも同じ直しで作り直せる
- **変えた声だけ作る:** 文・直し・話者・Engine の版を記録し、前回と同じ声は作り直さない
- **途中で壊さない:** 読みの間違いや Engine の失敗があれば、何も書かずに止まる

## 開発

```bash
.venv/bin/pytest -q   # Engine が無くても動く
```

| 場所 | 中身 |
|---|---|
| `src/voicegen/` | 道具の本体 |
| `examples/` | 文の一覧の見本 |
| `tests/` | テスト |

## 詳しい文書

- [文の一覧の書き方](docs/voice-set.md)：全部の項目、矢印の決まり、命令の細かい動き
- [`CLAUDE.md`](CLAUDE.md)：Claude が守る決まり

## ライセンスとクレジット

[MIT License](LICENSE) です。VOICEVOX はこのリポジトリに含まれません。作った声を使うときは「VOICEVOX:ずんだもん」のように話者の名前を出し、その話者の規約に従ってください（ずんだもんは[東北ずん子・ずんだもんプロジェクトの規約](https://zunko.jp/con_ongen_kiyaku.html)）。
