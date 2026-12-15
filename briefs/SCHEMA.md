# brief JSON の書き方

`./bin/mmx storyboard <brief.json>` に渡す絵コンテ定義です。
サンプル: [`meta_reels_15s_sample.json`](meta_reels_15s_sample.json) / [`youtube_instream_30s_sample.json`](youtube_instream_30s_sample.json)

## トップレベル

| キー | 必須 | 既定 | 説明 |
|---|---|---|---|
| `name` | ○ | ファイル名 | 出力ディレクトリと納品ファイル名に使われる |
| `preset` | ○ | `meta_reels_9x16` | 配信面プリセット（`./bin/mmx presets` で一覧） |
| `shots` | ○ | — | カット定義の配列 |
| `style` | | `""` | 全カット共通の画のトーン。`image_prompt` の後ろに連結される |
| `cast` | | なし | キャスト名 → 人物参照画像のパス or URL（下記） |
| `video_model` | | `MiniMax-Hailuo-02` | 動画モデル |
| `image_model` | | `image-01` | 画像モデル |
| `resolution` | | プリセット値 | 動画解像度の上書き（`512P`/`768P`/`1080P`） |
| `subtitles` | | `true` | 字幕を焼き込むか |
| `font` | | 自動選択 | 字幕フォント名。無い場合は入っている日本語フォントに自動フォールバック |
| `subject_reference` | | なし | 全カット共通の人物参照画像。顔を揃えたいときに指定（パス or URL） |
| `voiceover` | | なし | ナレーション設定（下記） |
| `bgm` | | なし | BGM 設定（下記） |

### `voiceover`

```json
{
  "enabled": true,
  "voice_id": "Japanese_CalmLady",
  "speed": 1.05,
  "volume": 1.0,
  "emotion": "neutral",
  "script": "ナレーション原稿。15秒なら55〜65文字が目安。"
}
```

`voice_id` は `./bin/mmx voices` の一覧か、MiniMax コンソールで確認した ID を指定します。

### `cast`（特定の人物を登場させる）

手元の人物写真を主役として各カットに登場させたいときに使います。

```json
{
  "cast": {
    "male":   "assets/brand/consultant_male_2.jpg",
    "female": "assets/brand/consultant_female_4.jpg"
  },
  "shots": [
    { "id": "s1", "seconds": 5, "cast": "female", "image_prompt": "...", "motion_prompt": "..." }
  ]
}
```

仕組み: キーフレーム生成時に image-01 の `subject_reference` として参照画像を渡し、
**顔を保ったままプリセットのアスペクト比で新しい画を作ります**。
そのキーフレームを `first_frame_image` として動画化するため、
横長のポートレート写真しか無くても縦型広告に使えます。

| 制約 | 内容 |
|---|---|
| 参照画像 | JPG / JPEG / PNG / WebP、20MB未満、短辺300px超、アスペクト 2:5〜5:2 |
| 対象 | 人物の顔のみ（`type: character`）。1カットにつき1人 |
| 併用不可 | `keyframe` 指定時は無視され、`use_keyframe: false` では使えません |
| 一貫性 | **完全な同一性は保証されません。** 同一人物は2カットまでを推奨（超えると警告） |

### `cast` と `subject_reference` の使い分け

人物参照の指定方法は2つあり、**併存しています**。

| 方式 | 書き方 | 向くケース |
|---|---|---|
| `cast`（辞書） | トップレベルに名前→画像、カットに `cast: "male"` | **複数人物を出し分ける**（L-Brain の男女など） |
| `subject_reference`（単一） | トップレベルに画像パス1つ | **全カット同じ1人**（Mille Finance のような1人語り） |

解決の優先順位は `shot.cast` → `shot.subject_reference` → `brief.subject_reference`。
いずれも `use_subject_reference: false` のカットでは無効になります。
実装は `minimax_ads/storyboard.py: shot_subject_reference()` の1か所に集約されています。

> 動画生成APIに人物参照を直接渡せるのは `S2V-01` のみ（720P / 6秒固定、プロンプト追従が弱い）です。
> 本ツールは既定でキーフレーム経由の方式を使います。

### `bgm`

```json
{ "path": "assets/bgm/corporate_uplift.mp3", "gain_db": -20 }
```

- BGM は**自前で用意**してください（MiniMax の音楽生成は本ツール未対応）。ライセンスを確認のこと。
- 尺が足りなければ自動ループ、最後 0.6 秒はフェードアウトします。
- ナレーションがある場合は `-18` 〜 `-22` dB が目安です。

## `shots[]`

| キー | 必須 | 既定 | 説明 |
|---|---|---|---|
| `id` | | `s1`, `s2`… | カットID。出力ファイル名と `--resume` の識別に使う |
| `seconds` | ○ | `5` | 完成尺での長さ。6 を超えると 10 秒生成になる |
| `image_prompt` | ○※ | `""` | キーフレームの画（英語推奨） |
| `motion_prompt` | ○ | `""` | 動き・カメラワークの指示 |
| `caption` | | `""` | 焼き込む字幕。空なら字幕なし |
| `keyframe` | | なし | 既存画像を使う場合のパス or URL（`image_prompt` より優先） |
| `use_keyframe` | | `true` | `false` にすると画像を挟まず T2V。**縦型では非推奨** |
| `cast` | | なし | トップレベル `cast` のキー。そのカットに登場させる人物（**最優先**） |
| `subject_reference` | | なし | このカットだけ別の人物を参照する場合（`cast` 未指定のとき有効） |
| `use_subject_reference` | | `true` | `false` でこのカットだけ人物参照を使わない。**手元だけのカットでは必ず `false`**（顔が入り込みます） |

※ `keyframe` を指定する場合は `image_prompt` 不要。

### 尺と課金の関係

`seconds` は完成尺です。生成は 6 秒単位なので:

| `seconds` | 生成 | 課金 |
|---|---|---|
| 4 | 6秒 | 6秒分 |
| 6 | 6秒 | 6秒分 |
| 8 | 10秒 | 10秒分（解像度は 768P まで） |

無駄を避けるなら **各カット 5〜6 秒**で設計してください。

## 検証

```bash
./bin/mmx storyboard briefs/xxx.json --check
```

合計尺・カット数・API 呼び出し見込みを表示し、以下を警告します（API は呼びません）。

- 合計尺がプリセット上限超過 / 広告尺として不自然
- 1 カットが 10 秒超
- `image_prompt` も `keyframe` も無い
- `motion_prompt` が空
- `cast` の参照画像が存在しない / 未定義のキャスト名を参照している
- 同一キャストが3カット以上に登場している

---

# talk レシピ（`briefs/talk/*.json`）

話者動画（リップシンク）1本分の制作条件をまとめたもの。`storyboard` の brief とは別系統です。

```bash
./bin/mmx talk --recipe briefs/talk/consultant_female_4.json
./bin/mmx --dry-run talk --recipe <同上>       # API を呼ばず内容確認（課金なし）
./bin/mmx talk --recipe <同上> --resolution 2K  # フラグはレシピより優先される
```

| キー | 必須 | 説明 |
|---|---|---|
| `name` | | 出力ファイル名のベース |
| `image` | ○※ | 話者の参照画像。**プリセットと同じ比率にしておく**（9:16 の広告なら 9:16 の画像） |
| `segments` | ○※ | フレーズ単位の読み上げ指定（上記 `cast` の項と同じ形式） |
| `script` | ○※ | 一括合成する原稿。`segments` と排他 |
| `voice` / `speed` / `emotion` | | ナレーションの声・速度・感情 |
| `prompt` | | H3 への映像指示（**英語**）。H3 はテキスト必須 |
| `preset` | | 最終的に合わせる配信面サイズ |
| `resolution` / `ratio` / `duration` / `model` | | H3 のパラメータ。既定は `768P` / `adaptive` / 音声尺に自動追従 |
| `trim_seconds` | | 生成後に切り出す秒数（下記） |

※ `image` は必須。原稿は `segments` / `script` / `--audio` のいずれか。

## `trim_seconds` が必要な理由

H3 の `duration` は整数秒しか取れないため、**映像は音声より長くなります**。
通常は末尾の無音を詰めればよいのですが、**音声終了後に手振りなどの見せ場を置く場合、
「音声尺＋α」で自動計算すると見せ場ごと切り落とされます**。

実例: 音声5.29秒の素材で、左手を上げる動きが5.5秒に完成した。
音声＋0.45秒（＝5.74秒）で切ると手が上がりきった瞬間に切れるため、`trim_seconds: 6.45` を指定した。

この秒数は人がフレームを見て決めるものなので、レシピに残して再現できるようにしています。

## 参照画像について

H3 の出力比は `ratio: adaptive` で**参照画像に従います**。横長のポートレートを渡すと
出力も横長になり、縦型広告に切るとき大きく失います。

縦型なら、先に `image-01` の `subject_reference`（上記 `cast` と同じ経路）で
**9:16 のキーフレームを作ってから** `image` に指定してください。
