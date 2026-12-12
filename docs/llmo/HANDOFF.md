# 引継書：Claude由来の初診相談予約を最大化する（LLMO）

作成日: 2026-09-25 ／ 前セッション: 「AI検索対策1」（session_01SshBwxUVBpWzwauLk5SYQq）
リポジトリ: `dai916/iconnect-gbp-media` ブランチ `claude/iconect-omori-patient-acquisition-uvyvik`（push済み、PR未作成）

## 1. 目的と結論

アイコネクト大森矯正歯科に「Claudeで検索して来た」初診相談患者が毎月数人いる。これを計測し、意図的に増やす。

Claude は Brave 検索 + Google Maps/Places を使い、複数ソースで一致する事実を持つ医院だけを推薦する。勝ち筋は
①NAP（名称・住所・電話）の全ネット統一 ②サイトの「一文で答えられる」構造（FAQ・料金・限定解除4要件・JSON-LD）
③第三者の裏取り（Googleレビュー・まとめ記事・学会）④無料初診相談・24時間WEB予約が最初の画面にある導線。
最初に計測を入れる。

## 2. 完了したこと

| 項目 | 状態 |
|---|---|
| 戦略調査（Claudeの仕組み、国内外事例、医療広告ガイドライン） | 完了。`docs/llmo/README.md` に要約 |
| 実装キット `docs/llmo/`（20ファイル） | 作成・push済み（コミット 5cbce91, 5fc0a90） |
| 問診票に「AIに聞いた（Claude/ChatGPT/Gemini）」設問を追加 | **院長が実施済み**（2026-09-25） |
| GitHub push 権限（Claude GitHub App のインストール） | 解消済み |
| GA4手順書のリンク目印を既存の `src=` 方式に統一 | 完了（`?src=gbp_post` 等） |

`docs/llmo/` の構成
- `01-measurement/` 問診票設問、GA4 AI Referral 手順、固定プロンプト20本（`prompts.csv`）、計測ツール `tools/measure_ai_mentions.py`
- `02-website/` robots.txt / llms.txt 例、JSON-LD（Dentist, FAQPage）、FAQ草案35問、サイト点検表（限定解除4要件）
- `03-listings/` NAP統一チェックリスト（13掲載先）、まとめ記事2本の掲載確認
- `04-gbp/` 投稿本文ガイド（毎回「医院の事実」を1つ入れる）、Q&A欄の種10問
- `05-compliance/` 医療広告ガイドライン・ステマ規制・AI向け逆効果行為

## 3. 判明している事実（2026-09-25 Mac側で確定）

GA4 の設定は `01-measurement/ga4-ai-referral.md` §0 にまとめた。要点:

- 測定ID `G-V9ECX6FNG1` / プロパティ `352420487`。GTM `GTM-5BVCBHW` 経由。院長アカウントは**閲覧者のみ**（管理はアウトカム）。
- 予約CV（キーイベント）は既設: `web_予約` / `denwa_yoyaku` / `line_yoyaku` / `form_submit`。予約完了は外部ドメインで取れない。
- `src=` はランディングページのクエリ文字列として残るだけ（カスタムディメンション無し）。
- **デフォルトチャネルグループに `AI Assistant` が既にある**。カスタムチャネルグループは不要（閲覧者権限では作れない）。
- **claude.ai は参照元として 0 件**（2026-01〜09）。AI参照元はほぼ chatgpt.com。Claude 由来は Direct か指名検索に混ざるため、**問診票が唯一の一次データ**。
- API は非公開リポジトリ `iconnect-column` の `ga4-adhoc.yml`（読み取り専用）で叩ける。手順書 §3 にクエリJSONあり。ベースライン数値は Obsidian `AI検索対策/2026-09-25_GA4現状とAI経由流入ベースライン.md`。

## 4. 未完了・次にやること（優先順）

1. ~~GA4の既存設定を把握する~~ **完了**（§3）。
2. ~~GA4に AI Referral チャネルを作る~~ **不要**。標準の `AI Assistant` チャネルを使う。代わりに毎月1日に §3 のクエリを実行し、問診票の集計と並べて Obsidian に記録する。
3. ~~`【要確認】` の事実確定~~ **完了**（2026-09-26 院長回答＋サイト実査で反映済み。処置料は来院ごと税込5,500円、観察料3,300円、保定2年、検査は相談当日、追加アライナー費なし、カード可、保険適用矯正なし、英語なし、駐輪場なし）。
   残る `【要確認】` は NAP 掲載先の登録有無（Apple/Yahoo/Bing/歯科医師会）と未承認医療機器の注記のみ。
   サイト実査で判明: Yoast の `MedicalOrganization` JSON-LD は既にある（`page-checklist.md` §D）。`/llms.txt` は404。まとめ記事2本はいずれも未掲載。
4. ~~ベースライン計測~~ **仕組み完成・初回実行済み**（2026-09-27）。
   非公開リポジトリ `dai916/iconnect-column` の `ai-mentions.yml`（手動実行のみ、スケジュール無し）が、この公開リポジトリの
   `01-measurement/` から質問20本とツールを取得し、登録済みの API キーで実行する。結果は `iconnect-column/data/ai_mentions/`
   （`summary.md` に推移表、`history.csv` に1行=1実行）。月1回、セッションから次で起動する:
   ```
   gh workflow run ai-mentions.yml -R dai916/iconnect-column
   ```
   （この PR がマージされるまでは `-f tool_ref=claude/iconect-omori-patient-acquisition-uvyvik` を付ける）
   ChatGPT/Gemini は同じ20本を月次セッションで手動確認し、`iconnect-column/data/ai_mentions/manual-YYYYMM.csv` に記録。
5. **制作会社に依頼**: 第1弾（FAQ追加・構造化データ追記）は **2026-09-30 完了・サイトで検証済み**（/question に FAQPage 129問、トップの FAQPage 削除、MedicalOrganization に priceRange 等追加、診療時間2区間）。
   第2弾は小分けで依頼中。**2026-10-05 完了・検証済み**: FAQ 2問の訂正（インビザライン総額・分割払い）、/llms.txt 設置（リポジトリ版と一致）、robots.txt にAIクローラー4種を許可、住所表記の半角統一（6ページ＋構造化データ）。**2026-10-26 本番反映済み**: トップ最初の画面のテキスト、予約リンクの統一（テンプレート＋コラム記事）、GA4重複タグの整理、遠隔診療加算110,000円。**未依頼**: 料金表の作り直し＋Offer（`price-table-spec.md`、2026-10-23 院長確認済み・依頼文作成済み）、「最長120回」の修正（作り直しに含める）、ブログ `/archives/1803` の古い金額、コラムの公開日表示・meta description・著者欄の誤字。
6. **NAP統一**: マスター表記は確定済み。メディカルドック・Oh my teeth のまとめ記事はどちらも**未掲載**（2026-09-26 確認）。掲載申請文は上記 Obsidian ノートにあり、**院長が送信**。13掲載先の1文字比較は未着手。
7. ~~GBP投稿本文の変更~~ **完了**（2026-09-27、iconnect-gbp PR #1 マージ済み）。本文に「医院の事実」を毎日1つ入れる。初回生成（2026-09-29分）で事実文が入ることを確認済み。リンクは従来どおり CTA ボタン（`?src=gbp`）。
8. ~~PR 作成~~ **完了**（iconnect-gbp-media PR #1 マージ済み。`docs/llmo/` は main にある）。
9. **翌月（2026-11-01 頃）の計測**で、FAQ公開・まとめ記事掲載の効果を P01〜P17 の言及率で確認する。ベースラインは 10/20（50%）。

## 5. 注意事項

- このリポジトリは **公開**。認証情報・患者情報・計測結果の本文は置かない（README に明記済み）。
- `measure_ai_mentions.py` は SDK 1.7.0 で構文とパラメータ名を確認済みだが、APIキーがなく実行は未検証。
- iconnect-ortho.com 本体はクラウド環境からアクセス遮断されており、既存の JSON-LD / robots.txt は未確認。
- 医療広告ガイドライン: 体験談・比較優良・保証表現は書かない。レビューの対価提供はしない。

## 6. 参照

- ブランチ: https://github.com/dai916/iconnect-gbp-media/tree/claude/iconect-omori-patient-acquisition-uvyvik
- 関連セッション: 「GMB新セッション作成」（`src=gbp_site` 設定）、「ホームページコラム検証結果」（GA4設定）、「アイコネクト大森矯正歯科集客レポート」（2026年9月 集客レポート artifact: https://claude.ai/artifact/9QSDwQSm1QzRfZf46jiCVX）
- 調査ソースは `docs/llmo/README.md` 末尾および前セッションの初回回答を参照

## 効果検証（2026-11-15）

同じ20問・同じモデルでの2回目の計測を実施。言及率は 10/20 → 17/20。GA4の流入・予約完了の数値と所見は
Obsidian `AI検索対策/2026-11-15_AI検索対策_効果検証.md`、回答本文は `iconnect-column/data/ai_mentions/` にある（公開リポジトリには置かない）。
残課題: メディカルドックの電話・休診日、ドクターズ・ファイルの費用、ブログ /archives/1803 と料金表の本番反映確認、03番号の掲載先、症例数・分割条件の明記。
問診表の「AIに聞いた」の集計は未実施（Claude由来の予約を測る唯一の一次データ）。

## 効果検証（2026-12-12）

同じ20問・同じモデルでの3回目の計測を実施。言及率は 10/20 → 17/20 → 15/20。数値と所見は
Obsidian `AI検索対策/2026-12-12_AI検索対策_効果検証.md`、回答本文は `iconnect-column/data/ai_mentions/` にある。

- **初診相談の数え方を訂正した。** 予約システムのメニュー構成が 2026-11-12 に変わったため、`mm_id%3D20` ではなく `sm_id%3D4%26` で数える（`01-measurement/ga4-ai-referral.md`）。2026-10-21 の申し送り書の数え方は古い。
- 指名質問の回答に、誤った電話番号（03番号）と休診日「月曜」が出た。外部サイトの不一致が回答に直接出ている。
- 料金の古い数字（マウスピース 99万円まで、セカンドオピニオン、遠隔診療加算）が指名質問に残る。出どころは `/lp-kyousei` かコラムの可能性があり、目視確認が必要。
- 取りこぼしは 品川区×矯正専門、土日診療、費用の総額、分割払い、選び方。
- 問診表の「AIに聞いた」の集計は引き続き未実施。
