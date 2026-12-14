---
name: convmd
description: Convert URLs (note, Zenn, Qiita, X, YouTube, GitHub, NDL, Kokusho, EDINET, Podcast, etc.) or local Office/PDF/audio/video files into Obsidian Markdown with the convMD CLI, including Parallel MCP fallback on fetch failure, failure classification, and evidence-folder naming. Use when asked to 取り込んで/変換して a URL or file into Markdown/Vault, or when convMD is mentioned.
---

# convMD

Webソース・ローカルファイルをObsidian向けMarkdownに変換するCLIツール（リポジトリ: `https://github.com/iida-masashi/convMD`、uv管理）。
- 1リポジトリ同梱構成（`convMD` ルート直下に本 `SKILL.md` がある場合）は、このフォルダ自体が `<convmd-repo>` となる。
- スキル単体配布（`skills` リポジトリ経由）の場合は、クローン済みの `convMD` リポジトリ（`<convmd-repo>`）へ移動して実行する。

> **2026-12-14時点の実装状態**: Parallelフォールバック、note単体記事取得、失敗分類、エビデンス命名はローカル実装済み・未Push。Pushは本人の許可待ちであり、Push済み（リモートで利用可能）として扱わない。

## 基本の呼び出し方

すべてのコマンドはconvMDリポジトリ内で `uv run` 経由で実行する。

```bash
cd "<convmd-repo>"
uv run python -m convmd.cli <URLまたはファイルパスまたはedinet:指定> [オプション]
```

**⚠️ 出力先は必ず明示すること。** `convMD/.convmd.yaml` に `obsidian_vault: "<vault>"` が設定済みの場合、`convMD`ディレクトリ内で`cd`して実行すると**何も指定しなくてもデフォルトで`<vault>`直下に出力される**（`convMD/output/`ではない）。意図せずVaultに直接書き込む事故を防ぐため以下を徹底する：

- `convMD/output/` に出したい/テスト目的の場合 → `--output-dir <path>` を明示的に渡す（CLI引数はYAML設定より優先される）
- 別のVaultや`<vault>`配下の特定フォルダに入れたい場合 → `--obsidian-vault <path>` を明示的に渡す
- ユーザーが単に「変換して」と言っただけでVault書き込みの意図が不明な場合は、まず`--output-dir`で`convMD/output/`に出力し、確認の上で必要ならVaultへ移動する

## ソース保存の命名・集約規則

Vault の一次資料保存先（cpg は `sources/`、awa・religion は `資料/`）へ保存するときの実務規則。出力先を決める前に必ず確認する。

| 規則 | 実務 |
|---|---|
| 主題ごとに1ディレクトリ | 保存前に既存の同主題ディレクトリがないか確認し、あればそこへ出力する。なければ主題が分かる名前で1つ作る |
| 調査バッチごとに新設しない | 調査の回・日付・バッチ名で新しいディレクトリを作らない。同じ主題の追加取得は既存ディレクトリへ寄せる |
| 命名の統一 | ファイル名は主題・発行主体・文書名が分かる命名にし、保存先の既存命名規則に合わせる。同一内容を重複保存せず、正本は1件に集約する |
| 統廃合時の参照追随 | ディレクトリの統廃合・改名・移動を行ったら、旧パスへの参照をノート側で検索してリンクを追随させ、リンク切れ（wikilink 未解決の新規発生）がないことを確認する |

### エビデンス命名・主題フォルダ（`core/evidence.py`）

| 指定・制約 | 動作 |
|---|---|
| `--evidence-theme sources/it/ai_governance` | 主題フォルダを明示して保存する（値は保存先からの相対パス） |
| `--evidence-auto` | 主題フォルダを推定する。候補は `sources/edi`／`sources/sap`／`sources/it/ai_governance`／`sources/it/token_saving`／`sources/bpo`／`sources/scm`／`sources/health`／`sources/academic`／`sources/company`／`sources/industry`、いずれにも当てはまらなければ `sources/misc/` |
| `.convmd-evidence.yaml` | 主題フォルダの推定・対応付けを上書きする |
| パス制約 | 相対パスのみ。`../` を含むパスと絶対パスは拒否する |
| ファイル名衝突 | `_2` サフィックスを付けて保存する |
| フォルダ新設 | 日付・バッチ名のフォルダを作らない（上の「調査バッチごとに新設しない」と同原則） |

未使用ソースの棚卸し・分類・削除の手順は vault-kg-facts-check スキルの「未使用ソースの分類・削除」を参照。

## プラットフォーム判定 → 推奨オプション

URLやターゲットを見て以下の表で判断する。convMDはドメイン/プレフィックスを自動判別するので、ほとんどの場合は素のURLを渡すだけでよい。追加オプションが要る/推奨されるケースのみ挙げる。

| ソース | 追加オプション | 備考 |
|---|---|---|
| EDINET (`edinet:<書類管理番号\|証券コード\|EDINETコード>`) | `--edinet-days N`（既定400、会社指定時の遡及営業日数） | 要 `EDINET_API_KEY`。XBRL→CSVから経営指標・財務諸表を期間/時点・連結/個別の表に無変換転記 |
| SEC提出書類 | 対象外 | 本人が保存を辞退済み。`--sec-user-agent` を指定・提案しない |
| 国書データベース (`kokusho.nijl.ac.jp`) | `--ocr`（翻刻したい場合）、`--bilingual`（現代語訳も併記） | `--ocr`なしだと画像ダウンロードのみ |
| NDLデジタルコレクション (`dl.ndl.go.jp`) / 国立公文書館 (`digital.archives.go.jp`) | 同上 | IIIF経由、国書DBと同じ仕組み |
| SpeakerDeck (`speakerdeck.com`) | （なし・自動でOCR文字起こし） | Gemini OCRが自動実行される |
| YouTube (`youtu.be` / `youtube.com`) | （なし） | 字幕を自動抽出 |
| X/Twitter (`x.com` / `twitter.com`) | （なし、要 `XAI_API_KEY`） | AI再構成のため出力に要検証タグが付く |
| ローカル音声/動画 (`.mp3/.m4a/.mp4`等) | （なし、要 `uv sync --extra whisper` + FFmpeg） | faster-whisperでオフライン文字起こし |
| Podcast/RSS (`*.rss`, `/feed`) | `--podcast-limit N`（既定1） | 最新エピソードのMP3を取得して文字起こし |
| JS動的レンダリングが必要な一般サイト | `--render-js`（要 `uv sync --extra render` + playwright install） | 静的抽出が失敗する/空になる場合に検討 |
| 上記以外で静的抽出が失敗しそうなサイト | `--ai-extract` | 直接取得の失敗時はまずParallelフォールバック、次にAI抽出（Gemini DOM解析）の順で再試行する（下記「取得失敗時のParallelフォールバックと失敗分類」） |
| Office/PDF (`.pptx/.xlsx/.docx/.pdf`) | （なし） | `anydoc`（優先） / `markitdown`（フォールバック）経由 |
| note単体記事 (`note.com/<urlname>/n/<key>`) | （なし・自動） | note API `/api/v3/notes/<key>` で取得。著者・日付・ハッシュタグ・アイキャッチをfrontmatterへ入れ、埋め込みはリンク化する。有料・限定記事は `note_price`／`note_limited` と「無料公開部分のみの可能性」バナーを付ける |
| 一般的なニュース/ブログ・SNS（Zenn, Qiita, Wikipedia, GitHub, Reddit, HN, はてな, Substack, Medium） | （なし） | 専用パーサーまたはReadability相当で抽出 |

## よく使う追加フラグ

- `--transform "<指示>"`: 既存の.mdファイルをAIで加工（例: 「現代語訳して」「要点を3つに要約」）。ローカルファイルパスを渡す。結果は `<元名>_transformed.md`。
- `--auto-link`: 重要キーワードをObsidianの `[[ ]]` リンクに自動変換。`--normalize-tags`（+`--tag-similarity-cutoff 0.85`既定）と併用すると既存Vaultのタグ表記に正規化される。
- `--summary`: 複数ファイル横断のエグゼクティブサマリー生成。`--slack-webhook <URL>` で通知も可能。
- `--diff-only`: 再取得時、内容変化があった場合だけ `*_diff.md`（unified diff）を出力。キャッシュは `.convmd.db`（出力先配下のSQLite）。
- `--no-cache`: キャッシュ・差分スキップを無効化し常に再取得。
- `--format {md,json,epub,pdf,docx,html}`: 既定md。epub/pdf/docx/htmlは要pandoc。
- `--schema '<JSON>'`: `--ai-extract` 時に構造化データとして抽出したい項目を指定。
- `--depth N`: 同一ドメインのリンクをBFSで辿って複数ページ取得（既定0=クロールなし）。
- `--interval N`: N分ごとに繰り返し実行するデーモンモード（既定0=1回のみ）。
- `--input-file urls.txt` / `--retry-failed`: 複数URL一括処理と失敗分の再試行（`--retry-failed`は同じ`--output-dir`を指定する必要あり）。失敗記録 `.convmd_failed.txt` の形式は下記「失敗分類」を参照。
- `--no-parallel-fallback` / 環境変数 `$CONVMD_NO_PARALLEL=1`: Parallelフォールバックを無効化する。
- `--evidence-theme <相対パス>` / `--evidence-auto`: エビデンスの主題フォルダ明示／推定（上記「エビデンス命名・主題フォルダ」）。

## 取得失敗時のParallelフォールバックと失敗分類

### Parallelフォールバック

直接取得に失敗した場合、キー不要のParallel MCP `web_fetch`（`full_content=true`）で自動再試行する。

| 条件・項目 | 動作 |
|---|---|
| 再試行する失敗 | 403／5xx／timeout／文字化け／空抽出 |
| 再試行の順序 | Parallel → AI抽出 |
| 再試行しない失敗 | 404／410／ログイン必須 |
| HTTP 429 | その実行中はParallelを停止する（ラッチ）。低レート再試行や別経路での迂回をしない |
| 保存ファイルの表記 | `extraction: "parallel_web_fetch"` と「Parallel web_fetch経由（原典ではない）」＋原典URLを明記する |
| 無効化 | `--no-parallel-fallback` または `$CONVMD_NO_PARALLEL=1` |
| 限界 | 全日本菓子協会PDFのように、Parallelでも文字化けが直らない例がある。Parallelで取得できたことを完全な回収とみなさない |
| 実績（2026-12-14） | convMDで取得できなかった328件（cpg 217・religion 63・awa 48）をParallelで再取得し、回収率は91.2%（筆者計算） |

### 失敗分類（`core/failures.py`）

| 分類群 | 分類 |
|---|---|
| HTTP | `http_403`／`http_404`／`http_410`／`http_429`／`http_4xx`／`http_5xx` |
| 通信 | `timeout`／`connect_error`／`dns_error`／`tls_error` |
| 内容 | `mojibake`／`empty_extraction`／`spa_shell` |
| その他 | `login_required`／`unsupported`／`unknown` |

失敗記録 `.convmd_failed.txt` は `URL<TAB>分類<TAB>詳細` 形式。旧形式のURLのみの行も読めるため、`--retry-failed` と互換である。

## 診断・トラブルシュート

環境不備が疑われる場合（APIキー未設定、pandoc/ffmpeg不在など）は必ず先に診断を走らせる。

```bash
cd "<convmd-repo>"
uv run python -m convmd.cli doctor
```

`[FAIL]`/`[MISSING]`の行を確認し、必要な環境変数（`GEMINI_API_KEY`/`GOOGLE_API_KEY`, `EDINET_API_KEY`, `XAI_API_KEY`, `FIRECRAWL_API_KEY`, `NOTION_API_TOKEN`, `OBSIDIAN_REST_API_URL`/`KEY`）や外部ツール（pandoc, FFmpeg）の有無をユーザーに伝える。終了コードは常に0（診断ツールのため）なので、成否判定は出力テキストの`[FAIL]`/`[MISSING]`で行う。

よくある不足への対処:
- Gemini系機能（OCR/transform/auto-link）が動かない → `$env:GOOGLE_API_KEY` または `$env:GEMINI_API_KEY` 未設定
- EDINET取得（`edinet:`）が動かない → `$env:EDINET_API_KEY` 未設定
- X/Twitter取得が動かない → `$env:XAI_API_KEY` 未設定
- 音声文字起こしができない → `uv sync --extra whisper` 未実行 or FFmpeg未インストール
- epub/pdf/docx/html変換が失敗 → pandoc未インストール

## 全文検索

既存の変換済みMarkdownを検索する場合:

```bash
uv run python -m convmd.cli find "<キーワード>" [--in <検索先dir>] [-i] [--frontmatter-only] [--limit N]

# 意味検索（ChromaDB + Gemini Embedding）
uv run python -m convmd.cli find "<自然文クエリ>" --semantic [--domain <ドメイン文字列>] [--title <タイトル文字列>]
```

## 判断の指針

1. ユーザーがURL/ファイル/`edinet:`を渡してきたら、まず上の判定表で追加オプションの要否を判断する。迷う場合はオプションなしで一度実行し、結果が不十分なら追加フラグを足す。
2. AI関連機能（OCR/transform/auto-link/ai-extract/summary/セマンティック検索）を使う前に、`GEMINI_API_KEY`か`GOOGLE_API_KEY`が環境にあるか確認する。EDINETは`EDINET_API_KEY`を確認する。なければユーザーに聞くか`doctor`で確認する。
3. 出力先は常に`--output-dir`または`--obsidian-vault`で明示する。
4. 複数URLを一度に処理する依頼が来たら、`--input-file`でバッチ化する（1行ずつ個別に`uv run`を呼ぶより堅牢— 失敗分は`.convmd_failed.txt`に記録され`--retry-failed`で再試行できる）。
5. 実行後、出力された.mdファイルパスをユーザーに報告する。生成物の中身をこのSkillが独自に加工/要約することはしない（`--transform`はconvMD側の機能として使う）。

詳細な実装（モジュール構成、Gemini呼び出し規約など）は `<convmd-repo>/CLAUDE.md` と `README.md` を参照。

## 文字層のない PDF の OCR（`scripts/pdf_ocr.py`）

スキャン PDF や、文字化けして抽出できない PDF（官報・関税表など）の指定ページを、Gemini で OCR してページごとに Markdown 保存する。通常の PDF は先に上の取込を試す。

```bash
cd "<convmd-repo>"
uv run --with pymupdf python -X utf8 <skills>/convmd/scripts/pdf_ocr.py <PDF> --pages 76-84 --out-dir <出力先> [--prompt-file <プロンプト.txt>] [--zoom 2.5] [--workers 4]
```

- `--pages` は `5` / `1-3` / `1,4,7-9`（1始まり）。出力は `<out-dir>/<PDF名>_p<ページ>.md`。同じ入力はキャッシュ（`<out-dir>/.ocr_cache`）を再利用する。
- 表は列名と値の写し方を `--prompt-file` に書くと精度が上がる。API キー（`GEMINI_API_KEY` / `GOOGLE_API_KEY`）が要る。
- 結果は OCR であり原典ではない。数値は原本と突き合わせてから根拠にする（確度 ⚠️）。5MB 以上の変換結果は Vault の `sources/` に置かず、原典 URL のリンクだけ残す（`rules/06_cpg.md`）。
