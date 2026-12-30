# voice-asset-forge

A tool that makes short voice clips for games from a list of words. It creates WAV files with the [VOICEVOX](https://voicevox.hiroshiba.jp/) speech synthesizer (Japanese), then lets you listen to them on one page and fix any odd intonation.

*[日本語の README](README.md)*

Write a list like this (excerpt from [`examples/words.json`](examples/words.json); the words are "apple" and "gloves"):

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

and you get `ringo.wav` and `tebukuro.wav`. `↑` and `↓` raise or lower the pitch of a sound.

## Features

- **Build in one go:** turn every entry into a WAV with the same speaker, speed, and volume
- **Catch misreadings:** check the reading first, and stop if it is wrong
- **Listen and note:** a review page lines up the clips so you can write down what to fix
- **Fix the intonation:** change the pitch sound by sound with arrows

## Usage

You need Python 3.12 or later, [uv](https://docs.astral.sh/uv/), and [VOICEVOX Engine](https://github.com/VOICEVOX/voicevox_engine).

```bash
uv venv .venv
uv pip install --python .venv/bin/python -e '.[dev]'
~/opt/voicevox_engine/run --host 127.0.0.1   # start the Engine from where you put it, then use another terminal
```

```bash
.venv/bin/python -m voicegen build examples/words.json    # writes WAV files to local/words/
.venv/bin/python -m voicegen review examples/words.json   # writes local/words-review.html
```

To use it for a game, copy this repository into the game's repository and keep your word lists outside the copy.

## How it's built

- **Fixes are kept as text:** intonation fixes live in the list, so the clips can be rebuilt with the same fixes at any time
- **Only changed clips are rebuilt:** the text, fixes, speaker, and Engine version are recorded, and unchanged clips are skipped
- **No half-finished output:** if a reading is wrong or the Engine fails, it stops without writing anything

## Development

```bash
.venv/bin/pytest -q   # works without the Engine
```

| Path | Contents |
|---|---|
| `src/voicegen/` | The tool itself |
| `examples/` | A sample list |
| `tests/` | Tests |

## Documentation (in Japanese)

- [Writing a list](docs/voice-set.md): every field, the arrow rules, and details of the commands
- [`CLAUDE.md`](CLAUDE.md): the rules Claude follows

## License and credits

[MIT License](LICENSE). VOICEVOX is not included. When you use the clips, credit the speaker, for example "VOICEVOX:ずんだもん" (Zundamon), and follow that speaker's terms ([terms for Zundamon](https://zunko.jp/con_ongen_kiyaku.html), in Japanese).
