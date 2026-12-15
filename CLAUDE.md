# CLAUDE.md

このリポジトリは **MiniMax API で Meta / YouTube 広告用の静止画・動画を作る**ためのものです。
ユーザーは Claude Code から自然文で制作を依頼します。

## 依頼への対応方針

1. **brief JSON を作る → `--check` → 実行**、が基本フロー。
   単発の画像・動画依頼以外は `briefs/` に brief を作ってから `storyboard` を回す。
2. **課金が発生する操作の前に必ず見積もりを提示して確認を取る。**
   動画生成は 1 カットずつ課金される。`--check` の出力（カット数・生成秒数）を見せてから実行する。
3. 画の方向性が未確定なら、まず `--skip-video` でキーフレームだけ生成してユーザーに確認してもらう。
4. 失敗・中断時は作り直さず `--resume`。編集のやり直しだけなら `assemble`。

## ブランチとプロジェクトの分け方

**1プロジェクト = 1ブランチ。`main` は共有物だけ。**

```
main                       共有コード・共有素材・横断ルール。プロジェクト固有のものは置かない
├── project/lbrain         L-Brain 30秒広告
├── project/mille-finance  Mille Finance 60秒
└── project/<新規>         templates/project/ を project/ にコピーして開始
```

| | `main` にあるもの | プロジェクトブランチが足すもの |
|---|---|---|
| コード | `minimax_ads/` `bin/` `tests/` `scripts/` | **なし** |
| 知見 | `docs/` `briefs/SCHEMA.md` `briefs/samples/` | なし |
| 素材 | `assets/brand/`（複数プロジェクトで使う人物）`assets/bgm/` | `project/assets/`（そのプロジェクト専用） |
| 仕様 | `templates/project/` | `project/PROJECT.md` `project/LEDGER.md` `project/*.json` |

### 守らないと破綻するルール

1. **プロジェクトブランチで共有コードを変更しない。**
   `minimax_ads/` `docs/` `briefs/SCHEMA.md` `assets/brand/` を直したくなったら、
   `main` から別ブランチを切ってそこで直し、`main` に入れてから各プロジェクトに降ろす。
   これを破ると、別々のセッションが同じ機能を二度実装する。**実際に起きた**
   （人物参照機能が `cast` と `subject_reference` として二重に実装された。
   `shot_subject_reference()` のコメント参照）。

2. **セッションの開始時に必ず `main` を取り込む。**
   ```bash
   git fetch origin && git merge origin/main
   ```
   長命ブランチなので `rebase` は使わない（他セッションが同じブランチを見ている）。

3. **プロジェクト固有のものを `project/` の外に置かない。**
   `briefs/` 直下や `scripts/` にプロジェクトのファイルを置くと、`main` に混ざる。

4. **生成物はコミットしない。** `out/` は gitignore 対象で、
   **コンテナが作り直されると消える**。納品物は外部ストレージに保存し、
   場所と費用を `project/LEDGER.md` に記録する。

### Pull Request は作らない

`project/*` を push すると GitHub が「Compare & pull request」のバナーを出すが、
これは最近 push されたブランチに一律で出るもので、**作ってはいけない**。
`project/*` は `main` にマージしない長命ブランチで、PR を通すと
プロジェクト固有の素材が `main` に入り、分離した意味がなくなる。

流れは一方通行:

| 向き | やること |
|---|---|
| `main` → `project/*` | `git merge origin/main` で共有の改良を降ろす（セッション開始時に毎回） |
| `project/*` → `main` | **しない。** 共有コードを直すときは `main` から別ブランチを切る |

### 新しいプロジェクトを始める

```bash
git fetch origin && git checkout -b project/<名前> origin/main
mkdir -p project/assets && cp -r templates/project/* project/
# project/PROJECT.md を埋めてからコミット
```

## コマンド

```bash
./bin/mmx doctor                          # 設定・依存・疎通の確認（まずこれ）
./bin/mmx presets                         # 配信面プリセット一覧
./bin/mmx image "<prompt>" --preset <k>   # 静止画
./bin/mmx video "<prompt>" --first-frame <img> --preset <k>
./bin/mmx talk --image <画像> --script "<原稿>" --preset <k>   # 話者動画(リップシンク)
./bin/mmx storyboard briefs/x.json --check
./bin/mmx storyboard briefs/x.json [--skip-video|--resume]
./bin/mmx assemble briefs/x.json out/<run_dir>
```

`--dry-run` を付けると API を呼ばずリクエスト内容だけ表示する。実装の確認にはこれを使う。

## 制作時に必ず守ること

- **「しゃべる動画」は `talk`（MiniMax-H3）を使う。** `video`（Hailuo-02）は映像しか生成せず、
  音声を後乗せしても口は同期しない。話者動画で `video` を使ってはいけない。
- **画像・動画の中に日本語テキストを生成させない。** プロンプトに `no text, no lettering, no watermark, no logo` を必ず入れる。文字は `caption` として ffmpeg で焼き込む。
- **人物参照は `cast`（複数人を出し分け）と `subject_reference`（全カット同じ1人）の2方式がある。**
  解決は `storyboard.py: shot_subject_reference()` の1か所に集約されている。**ここを複製しない。**
- **縦型（9:16 / 4:5）は必ずキーフレーム経由。** 動画の比率は `first_frame_image` で決まる。T2V にすると 16:9 になる。
- **image_prompt / motion_prompt は英語**、`caption` と `voiceover.script` は日本語。
- 実在の人物・企業・ブランド・ロゴを想起させるプロンプトは使わない。
- 字幕はセーフエリア外に出さない（`presets.py` の `safe_area` で自動計算済み）。

## 秘密情報

- API キーは `.env`（gitignore 済み）。**キーの値をコード・コミット・ログ・PR 本文に出さない。**
- `out/` の生成物はコミットしない。

## 実装の構造

| ファイル | 役割 |
|---|---|
| `minimax_ads/config.py` | エンドポイント・モデル・制約の一元定義。**仕様変更はここから直す** |
| `minimax_ads/api.py` | HTTP レイヤ（リトライ、`base_resp` 検査、ダウンロード） |
| `minimax_ads/images.py` / `video.py` / `audio.py` | 各 API のラッパ（v1） |
| `minimax_ads/talk.py` | MiniMax-H3 / v2 API。音声同期つき話者動画 |
| `minimax_ads/presets.py` | 配信面プリセット（解像度・アスペクト比・セーフエリア） |
| `minimax_ads/storyboard.py` | brief 実行パイプライン（`run.json` で再開可能） |
| `minimax_ads/assemble.py` | ffmpeg 編集（尺調整・連結・ASS 字幕・音声ミックス） |
| `minimax_ads/cli.py` | CLI |

外部 Python パッケージには依存しない方針（標準ライブラリのみ）。ffmpeg は外部コマンドとして使う。

## 既知の未検証事項

実 API で確認済み（詳細は `docs/minimax-api.md` の各「実 API で確認済みの挙動」）:

- **v2 / H3**: 1:1 話者動画の生成まで通った。data URI 可、`ratio: adaptive` は参照画像に従う、
  応答は `task.content.url`、完了は小文字の `succeeded`、音声 MIME は `audio/mp3` に寄せる必要あり
- **v1 / image-01 の `subject_reference`**: data URI 可。参照画像が横長でも
  `aspect_ratio` で指定した比率の画が生成され、顔の同一性は保たれる（brief の `cast` がこの経路）

- **v1 / Hailuo-02 の動画生成**: 6秒・1080P・`first_frame_image` 指定で通った。
  出力は **1080x1920・音声なし・実尺 5.875秒**（`duration: 6` を指定しても6.0秒にはならない）。
  生成は 3〜7分。連結して尺を測るときはこの実尺を使う
- **v1 / t2a_v2**: 多数の合成で確認済み。`language_boost` が必要（下記 docs 参照）

未検証: S2V-01。
食い違いが出たら `docs/minimax-api.md` の「仕様変更への対応」に従って直す。
ffmpeg の編集パイプライン（連結・字幕焼き込み・音声ミックス・書き出し）は実ファイルで動作確認済み。
