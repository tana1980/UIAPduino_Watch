# 初回調査記録 — 2026-10-06

## 確認方法と範囲

検索結果は発見用にのみ使用し、登録は元ページ本文・READMEを確認してから行った。製品仕様・公式関係の基準は https://www.uiap.jp/uiapduino/ 。URLの実在性チェックだけで本文確認の代わりにはしない。各登録に確認日と確認URL、取得内容のハッシュを記録した。実機、動画の再生、引用した第三者の手順の追試は行っていない。

公式ページで確認した製品は CH32V003 V1.4（General Availability）、CH32V006 V1.1（Beta）、Tiny CH32 Pad Lite V0.1（Alpha）。CH32V002は準備中として案内されており、販売済み製品として登録していない。旧版・準備中の別シリーズは製品構成を増やすためだけには登録していない。

調査した主な情報源：

- UIAP公式シリーズ、V003/V006/Tiny Pad製品資料、イベント記録、英語資料。資料内の開発環境、Arduino、設計データ、販売先、コミュニティ参照リンクを辿った。
- 公式から案内される `YuukiUmeta-UIAP` のUIAP-Devices、Arduinoコア、rv003usb、ボードマネージャ、ゲームコンソールのフォーク。公式関係はアカウント名だけでは判断しない。
- GitHubリポジトリ検索 `UIAPduino`：64件、7ページを取得。元リポジトリを訪問しREADMEを読み、用途・価値を確認したものを選別。
- GitHubの英語クエリ `UIAPduino project`, `UIAPduino tutorial`, `UIAPduino CH32V003`, `UIAPduino CH32V006`, `UIAPduino Arduino`, `UIAPduino RISC-V`, `UIAPduino WebHID`。RISC-V/WebHIDの初回429は時間を置いた再検索で解消。
- 製品名検索 `UIAPduino Pro Micro CH32V003`, `UIAPduino Pro Micro CH32V006`, `UIAPduino CH32V002`, `Tiny CH32 Pad`。GitHubで新たなV002/Tiny Padリポジトリは見つからず、公式の資料・フォークから調査。
- Qiitaのサービス内検索：16件の元ページを取得。直接関係する導入・制作・比較記事を選び、組織の記事一覧や一般トレンド一覧を除外。
- Zennのサービス内公開検索API：5件。元記事を取得し、PlatformIO、Mac Lチカ、製造取材、教育環境の記事を収録。短い週次報告は有用なリンクを辿る発見資料として使用。
- Makerメディア：FabSceneの開発者・量産取材記事を元本文で確認。
- 個人ブログ：うたカモ、島根大学ドメインのSetup Diary。デバイス紹介とDebianでの試用記録を確認。
- 国内販売先：スイッチサイエンス、UIAP BOOTH、BTOS。海外：Elecrow、Tindie。公式からの案内と元販売ページを確認。
- X：液晶デモ作者の公開投稿を確認。
- 海外Makerメディア：Hackaday、CNX Softwareの `UIAPduino` サイト内検索は両方「Nothing Found」。Hacksterは静的取得では検索結果が表示されず、結果不明。

## 一般検索の制約

Googleで上記の英語クエリ、国内サービス指定、製品名検索を実施したが、取得HTMLはJavaScriptの再試行画面で検索結果を確認できなかった。Bingの非引用検索は無関係な結果、DuckDuckGoはUIAPduinoをArduinoへ補正した。引用符付き検索に変更したところbot確認（HTTP 202）となり、検索結果を読めなかった。結果がないとは判断していない。

一般検索は掲載根拠に使わず、公式と元記事の参照リンク、GitHub・Qiita・Zenn内検索に切り替えた。これらの再検索で新しく得られる用途が減った段階で収録を整理したが、**一般Web検索・note・動画・海外記事の探索は制約が残るため、全探索の完了・網羅性は主張しない**。

## 掲載を見送った主な候補

|候補|理由・次の確認|
|---|---|
|`hsgw/uiapduino_v003_prog_midi`|README冒頭に「WIP: DO NOT USE」。利用を薦める初期情報から除外。将来の完成を確認。|
|空のREADME、タイトルだけのGitHubリポジトリ|ソース・利用手順を十分に読み解けず読者価値を確認できない。スニペットだけでは登録しない。|
|`chandana-docs/UIAPduino-CH32V003`|READMEはexample projectsの一文のみ。内容の追加確認まで保留。所在国も推測しない。|
|`metanest/UIAPduino-Mandelbrot`|READMEはタイトルのみ。制作方法や対象の確認が不足。|
|`inufuto`のゲーム多数|各ゲームの元READMEを確認。初回ではLIFT・ASCEND・AntiAirを選び、同じ構成・同じ作者の類似ゲームだけで件数を増やさない。ほかは下記の追跡リストに残す。|
|Qiitaの組織記事一覧／毎日トレンド紹介|UIAPduino記事へのリンクを含むが、直接の内容がない。元記事を収録。|
|一般CH32V003記事、上流の汎用ゲームコンソール|UIAPduinoとの直接関係が確認できないページを単独で増やさない。UIAP公式フォークと直接使用の制作例を優先。|
|ロボ☆スタディオンの販売ページ|取得本文はタイトルのみ。元商品説明を確認できるまで保留。|
|Tindie販売ページ|実在するが公式は「非推奨」と表示。購入の入口は公式が推奨するElecrowを優先し、在庫や推薦の事情を推測しない。|
|YouTube `ztnDVnJdpo0`, `O8TE0JtaixU`|公式・作者が参照しているが、この環境から元動画ページを確認できない。Videoカテゴリには未登録。参照元を根拠に動画内容を補完しない。|
|noteの検索|静的HTMLに記事本文・検索結果がなく、公開検索APIは403。記事が存在しないという判断はしていない。|
|Hacksterの検索|JavaScriptによる結果表示が必要で、結果不明。|

## 保留情報を失わないための追跡

掲載前の未確認情報は `docs/discovery-backlog.yml` に保存。確認済み・収録済みの情報は `data/candidates.yml` に保持する。未確認情報はWebサイトへ表示せず、Weekly Picksの選考に入れる前に元ページを確認する。


## 週次調査記録 — 2026-10-11

### 確認した範囲

- 公式シリーズページとイベントページを再確認。CH32V003 V1.4、CH32V006 V1.1 Beta、Tiny CH32 Pad Lite V0.1 Alpha、および準備中製品の表示を確認。PicoRubyKaigi 2026 Assemble（2026-10-31）の展示協賛とUIAPduino提供の記載を確認し、公式イベントリソースを更新。
- Web検索語：`UIAPduino 2026 project CH32V003`、`"UIAPduino" "2026"`、`site:github.com UIAPduino CH32V003 project`、`"UIAPduino Pro Micro CH32V006" project tutorial`、`"Tiny CH32 Pad Lite"`、`UIAPduino WebHID FFT note papico`。英語クエリを含む検索を実施。検索結果は発見に使い、採用根拠は元ページ本文を確認。
- GitHub検索結果を確認し、既存GitHub候補と照合。検索で見つかった汎用CH32V003案件はUIAPduinoの直接利用を本文で確認できなかったため追加しなかった。今回、追加登録したGitHub情報はない。
- Zennの2026-10-03記事「URB Block Lab と最近のXの投稿まとめ」を本文確認。ブロック→Ruby→URB1バイトコード→EEPROM→TinyVMの流れ、24FC256対応、Xcratch v0.3.0、接続診断、CoderDojoでの改善を確認。
- noteの `papico_2020` による2026-09-23 WebHID記事と2026-09-12 センサー・FFT記事を本文確認。前者はWebHID LabのHID Console、Ruby/ブロック環境、CdS測定値表示、後者は複数センサーとメモリ制約下のFFT表示を確認。
- nRF Connect SDKのZephyrボード資料を本文確認。UIAPduino Pro Micro CH32V003の基本GPIO/LED、minichlink、west build/flash手順と、ページ上の保守状態表示を確認。

### 選定・見送り

- Weekly Picksは公式の次回予定、子ども向け電子工作に実装されたブロック環境の新機能、Zephyrでの開発手順を組み合わせ、イベント／教育記事／開発ドキュメントの分野を分散した。
- noteのWebHID記事は技術的価値があるが、今週選んだZennの更新記事とWebHID Labの話題が一部重なるため候補として保存。センサー・FFT記事も独立した制作事例として候補に残し、次週以降に比較する。
- 3件の選定理由は、開催時期の近さ、子ども向け教育・EEPROM対応などの最近の具体的な開発、別開発環境の手順と保守状態が明確な資料である。

### 未確認範囲

この実行ではYouTubeでは検索結果から既存の紹介動画の内容・公開日を確認したが、今回の新規情報としては採用しなかった。Qiita、Zenn、noteのサービス内検索と本文、公式イベント、GitHub検索を確認。公開SNSの全投稿、各ショップの商品ページ、一般検索サービスの網羅的探索までは行っていない。検索結果の未表示を「情報なし」とは扱わない。Zephyr資料は最新ドキュメントとして公開されているが、ページ上で積極的な保守担当者がいないと表示されるため、その点を紹介文に含めた。

## 週次調査記録 — 2026-10-13

- 公式シリーズページを確認。CH32V003 V1.4、CH32V006 V1.1 Beta、Tiny CH32 Pad Lite V0.1 Alphaを現行資料の基準とした。CH32V002などの準備中製品は発売済みと扱わない。
- 日本語・英語のWeb検索で `UIAPduino project tutorial CH32V003 CH32V006`、`UIAPduino WebHID RISC-V Arduino`、個別製品名を調査。GitHub、Qiita、Zenn、note、技術ブログ、YouTube、公開SNS、イベント、Shopに関する検索結果と既存データを照合した。一般のCH32V003記事はUIAPduinoとの直接の関係を確認できなければ収録しない。
- kame404 blogのWindows向けHID開発記事、ロジックラボのLED点滅教材、jh4vajのUFSS01実験ボードの公開本文を確認し、3件を登録。既存候補のセンサー・FFT制作記事も元ページを再確認した。
- 今週はUSB開発の実用手順、センサー・FFTという制作上の工夫、初学者向けの段階的教材を選定。UFSS01は用途が異なる良質なハードウェア情報として候補に保持した。
- 掲載済み65件のURL応答確認では64件が到達、Zephyr資料1件が403。404/410は確認されず、403はリンク切れと断定しない。公開SNS投稿や動画の内容の網羅確認、個々のショップの在庫・価格確認は行っていない。

## 週次調査記録 — 2026-10-18

- 公開GitHubのmainは37acf58で前回と同一。未公開の10月13日草案を再評価し、推薦日を今回の実行日に合わせた。
- UIAP公式シリーズでCH32V003 V1.4、CH32V006 V1.1 Beta、Tiny CH32 Pad Lite V0.1 Alphaを確認。CH32V002は準備中。第三者の制作例をOfficialとは扱わない。
- 日本語・英語検索：`UIAPduino 2026 October project tutorial CH32V003 CH32V006`、`UIAPduino WebHID RISC-V Arduino overseas GitHub`、`UIAPduino Pro Micro CH32V006 October 2026`、GitHub・Qiita・Zenn・note・YouTube・公開SNS・イベント・Shopの指定検索を実施。検索結果と既存登録・候補を照合し、一般的なCH32記事はUIAPduinoとの直接関係がない限り除外した。
- 10月16日のnote記事は公開本文を確認。サーボ工作の改札機・プラレール分岐、厚紙での取付位置・干渉確認を確認した。記事中の埋め込みSNS投稿の個人情報や画像は転載しない。記事中に製品型番は明示されないため製品は未指定とした。
- Windows向けHID手順、LED点滅教材、センサー・FFT記事を再確認。候補全体と比較し、今週はHIDの実装手順、サーボを使う制作記録、初心者向け教材を推薦。FFTとUFSS01は確認済み候補として保持。
- 全公開ページの外部URLは71件中70件到達、404/410なし、Zephyr資料1件は403で要再確認。リソース69件に加え、案内ページのGitHubリンク2件を含む。転送先はリンクチェック記録で確認し、不審な別サイト転送は検出されなかった。HTTP応答の確認は全ページの本文再読と同義ではない。
- YouTubeの動画内容、公開SNSの全投稿、販売店の在庫・価格、一般検索の網羅性は確認していない。これらの情報を推薦理由には使用しない。


## 週次調査記録 — 2026-11-01

- main（2688a9b）を基準に既存resources・candidates・weekly-picks、README、CHANGELOG、過去の推薦と10月18日までの調査記録を確認。前回PR #8は未マージのため、今回の変更はmainから別ブランチに作成。
- UIAP公式シリーズ一覧とイベント本文を確認。Pro Micro CH32V003 V1.4 GA、CH32V006 V1.1 Beta、Tiny CH32 Pad Lite V0.1 Alphaを確認。CH32V002、8Mduino、IchigoJanaiは準備中として扱う。イベントはNT名古屋2026（11月14〜15日）と電波文化祭7（11月22日）を今後の予定として確認し、10月31日のPicoRubyKaigiは実行日より前のため現行予定から外した。
- Qiitaの2026-10-30記事を元ページで確認。128×64 OLED、3ボタン、ブレッドボード構成、配線・コード参照、2KB SRAMで128バイト単位に描画する工夫を確認。記事は小型スピーカーのGPIO直結を推奨していないため、紹介文でも注意を維持。
- noteの2026-09-12センサー・FFT記事を再確認。HC-SR04、BME280、TCRT5000、LCDから4bit LED表示への変更、FFT結果の表示を本文で確認。子ども向けC++体験ワークショップ資料も既存候補から比較し、教材としてのまとまりと対象読者の明示を理由に推薦へ移動。
- CoderDojo Japanの2026-08-10寄贈記事を元ページで確認。UIAPduino計450台の寄贈、希望募集後の発送という概要を確認。公開済みの記事だが今週の推薦は新しい制作・技術記事と既存教材を優先し、教育コミュニティへの実機提供例として候補に保存。著者の個人名や受取先の詳細は転載していない。
- 検索語：UIAPduino November 2026 project GitHub、UIAPduino CH32V003 project after 2026-10-25、UIAPduino Qiita/Zenn/note after 2026-10-25、CH32V006 / Tiny CH32 Pad Lite、UIAPduino YouTube October-November 2026、UIAPduino X public post、UIAPduino BOOTH / Switch Science。GitHub、Qiita、Zenn、note、公開SNS、YouTube、イベント、販売ページの公開情報を検索。UIAP公式・Qiita・note・CoderDojo記事の本文は確認した。検索結果が見つからないサービスを「情報なし」と断定せず、全投稿・全商品を網羅したとは扱わない。
- 未確認範囲：YouTube動画は検索結果・リンクの発見にとどまり再生確認なし。公開SNSの全投稿は確認していない。販売店は商品ページを網羅して再確認していない。記事内のGitHub配線ガイド個別ページはリンク先の取得に失敗し未確認。元記事本文に記載の範囲を超える動作検証・回路安全性の追試はしていない。
- 選定理由：新着の制作手順と2KB SRAM制約の工夫、センサー信号をFFTまで扱う独立した技術例、子ども向けC++教材を組み合わせ、制作・技術・教育の対象を分けた。寄贈記事は教育・コミュニティ価値がある一方で公開時期が8月のため候補に残した。

## 週次調査記録 — 2026-11-08

- main（2026-11-01の推薦版を含む）と未マージPR #7・#8の変更内容を確認。今回の変更はmainから別ブランチに作成する。
- Zennの2026-11-02記事「UIAPduinoでRubyを動かすためのEEPROM基板 ― URB Block v1.3の組み立て方」を公式本文で確認。URB Block v1.3の用途、必要部品、基板の重ね方、ヘッダピンのはんだ付け、接続方向、I2C端子、短絡確認を確認した。
- 既存の「URB Block LabとUIAPduino / WebHIDの最近の投稿まとめ」（2026-10-03）と同じURB/Ruby/UIAPduino周辺だが、URL・公開日・本文の目的が異なる。既存記事は機能・投稿の総括、本件はEEPROM基板の組み立て手順として重複を限定できるため、別リソースとして登録した。
- Weekly Picksは、既存記事を再掲せず、本件1件のみを追加。良質な情報を3件に水増ししていない。採用済みIDは候補一覧に追加していない。
- 元記事本文の範囲を超える実機動作・回路安全性の追試は行っていない。記事内の画像・個人連絡先・非公開情報は転載していない。

## 週次調査記録 — 2026-11-15

- 最新の公開 `main`（569d01e）から作業ブランチを作成。resources、candidates、weekly-picks、README、CHANGELOG、過去の推薦と既存調査記録を照合した。main上の72件のリソース、59件の候補、11月8日までの推薦を確認。
- UIAP公式シリーズ一覧の日本語・英語本文を再確認。Pro Micro CH32V003 V1.4（GA）、Pro Micro CH32V006 V1.1（Beta）、Tiny CH32 Pad Lite V0.1（Alpha）、CH32V002（準備中）など現在の表示を確認。製品固有名検索に使用した。
- 検索語：`UIAPduino news project November 2026`、`UIAPduino Pro Micro CH32V003 V1.4 English project tutorial YouTube GitHub 2026`、`UIAPduino event workshop November 2026 shop`、`UIAPduino 2026年11月 X note YouTube Qiita Zenn`、`UIAPduino Pro Micro CH32V006`、`Tiny CH32 Pad Lite`。日本語・英語のWeb検索結果をGitHub、Qiita、Zenn、note、ProtoPedia、公開SNS、YouTube、イベント・ショップ情報と照合した。
- Zenn「Scratchで覚えたブロックで、もの作りへ」（2026-11-10）を本文確認。UIAPduinoとEEPROM、ブロックからRubyへ進む仕組み、CoderDojoでの使用と改善例を確認。価格記述は登録しなかった。
- ProtoPedia「部品代400円！SFCコントローラーをUSB-C化してiPhone・iPadで使う」（2026-11-12）およびリンク先GitHub READMEを確認。UIAPduino V1.4の組み込み、USB HID化、配線・ファームウェア・動作確認範囲と制約を確認。本文にある価格は登録しなかった。
- note「UIAPduinoによるプラレール自動分岐 3Dプリンターで台座製作、ついでにFEM解析」（2026-11-12）を本文確認。FreeCADによる台座設計、PrePoMaxの簡易FEM、3Dプリント後の調整工程を確認。10月に掲載した同一装置のサーボ工作記事とは、新しい機構設計・解析工程に範囲を限って区別した。
- GitHubの正十二面体キーボードREADMEを確認し、回路接続、3Dモデル、ビルドと書き込み手順があることを確認。今週の3件との分野重複を避け、候補に保存。
- 選定理由：新着・具体的な実装情報を重視しつつ、教育、USB HID応用、機構設計へ分野を分散。イベントページはConnpass上の本文が取得できず、検索結果からの採用はしない。公式イベント一覧は確認できたが、すでに掲載した総覧ページの再推薦は避けた。
- 未確認範囲：YouTubeの動画は検索結果と説明文までで再生確認していない。公開SNSの全投稿と全ショップ商品は網羅できていない。Connpassの該当ページは本文取得不可。一般検索は検索エンジンの索引範囲に限られ、全Webの網羅性は主張しない。新規3記事とGitHub READMEは元ページを開いて確認済み。

## 週次調査記録 — 2026-11-22

- 最新main（0c374c8）を取得し、既存76件、候補60件、過去6版の推薦と照合。過去採用済みのSFCコントローラー記事と、11月17日の展示振り返り記事は内容が重なるため今回の推薦から除外。
- UIAP公式シリーズページを確認。CH32V003 V1.4、CH32V006 V1.1 Beta、Tiny CH32 Pad Lite Alphaを製品の基準とし、CH32V002は準備中として扱った。
- 日本語・英語でUIAPduino、project、tutorial、CH32V003、CH32V006、Arduino、RISC-V、WebHIDと個別製品名を検索。GitHub、Qiita、Zenn、note、技術ブログ、YouTube、公開SNS、イベント、Shopの公開情報を探索し、検索結果は元ページへ進む入口として用いた。一般CH32記事はUIAPduinoとの直接関係を確認できなければ除外。
- ProtoPediaのソフトクリームファン作品本文を確認。UIAPduino（CH32V003F4）によるPWMモーター制御、小型ファン、公開GitHubリンクと公開日を確認。動画再生と実機動作は未確認。
- 保存済みの正十二面体キーボードの公開READMEを再確認。UIAPduinoへのスイッチ接続、3Dモデル、ch32funとWCH-LinkEを使うビルド・書き込み手順を確認。既存候補から推薦へ移動。
- CoderDojo末広町の11月28日ワークショップは検索結果に説明があるが、元イベントページ本文を十分に取得できなかったため、確認済みリソースには登録しない。11月17日のZenn展示記録は元記事を確認したが、既掲載のSFCコントローラー作品の再紹介が中心のため追加しない。
- 推薦は小型ファンと立体キーボードの2件。異なる出力・入力の工作例として独立した読者価値がある。3件目を埋めるためだけに既存の古い候補を再推薦しない。
- 公開SNSの全投稿、YouTube動画の再生、ショップの在庫・価格は確認していない。
- data validationは77 resources、59 candidates、7 editionsで成功。重複URL・必須項目・参照整合性を確認し、13件のテストが成功。一時コピーに依存関係を再導入してbuildとブラウザ検証が成功。元の作業コピーではAstro依存ファイルの読み込みが停滞したため、一時コピーを検証環境にした。
- 生成した全公開HTMLから抽出した79 URLを確認。78件到達、404/410は0件、不審な別ドメイン転送は0件。nRF ConnectのZephyr資料1件が403で要再確認。HTTP応答の確認は全リンク先本文の再読とは異なる。


## 週次調査記録 — 2026-11-29

- 公開main（`d96b70a`）から作業ブランチを作成。resources、candidates、weekly-picks、README、CHANGELOG、過去の推薦と調査記録を照合。開始時点で77リソース、59候補、7版。11月22日の推薦は小型ファンと正十二面体キーボードの2件で、今回再掲していない。
- UIAP公式のシリーズ一覧を確認。Pro Micro CH32V003 V1.4 GA、CH32V006 V1.1/V1.0 Beta、CH32V002準備中、Tiny CH32 Pad Lite V0.1 Alphaなどの表示を確認。公式の最新更新表示は2月20日で、新しい製品状態の変更は確認できなかった。
- 日本語・英語でUIAPduino、CH32V003、CH32V006と個別製品名、GitHub、Qiita、Zenn、note、技術ブログ、YouTube、公開SNS、イベント、Shopの検索を実施。noteの2記事、CoderDojo Japan記事、教材PDF、公式シリーズページは本文を開いて確認。
- note「AIと半日で間接照明を作った話（CH32V003 × WS2812B）」（2026-11-21）で、CH32V003 V1.4、WS2812B 8灯、3ボタン、明るさのフラッシュ保存、設計上の課題を確認。実機の再現試験はしていない。
- note「UIAPduinoでシリアル通信」（2026-11-25）で、CH340E変換モジュールのTX/RXクロス配線、IDE・基板・モジュールの接続とシリアルモニタ確認手順を確認。既存の2025年の別モジュールによる同種の解説と重なるため、CH340Eの配線・設定手順という差分に紹介範囲を限定。価格情報は記録しない。
- 保存済み候補のCoderDojo Japanによる450台寄贈記事を再確認し、教育コミュニティでの実機導入例として採用。個人名や受取先の詳細は転載しない。
- かがわけん科学体験フェスティバルの公開教材PDFは本文を確認したが、サーボのコードにあるピン番号と図・説明の表記が一致しない箇所があり、採用・候補登録を見送った。11月28日のCoderDojoイベント告知は元ページ本文を十分確認できず、収録しない。
- 選定は制作（照明）、実装手順（シリアル）、教育コミュニティの3分野。新規resource 2件、既存候補からの採用1件、未採用新規候補0件。採用後は79 resources、58 candidates、8 editionsとなる。
- GitHubの公開リポジトリ・最近のコミットも検索。公式UIAP-Devicesのリンク修正は既存候補と同一リソースの変更で、今回の新規推薦対象にはしなかった。board managerの更新コミットも内容を確認し、週次推薦に値する独立した新機能情報ではなかったため追加しない。
- 調査範囲の制約：一般Web検索は結果が不安定で網羅性を主張しない。YouTube動画の再生、公開SNSの全投稿、ショップの商品・在庫の網羅確認はしていない。確認できなかった結果を「情報なし」とは判断していない。
- 検証結果：`npm run build`、`npm run validate`（79 resources / 58 candidates / 8 editions、重複URLなし）、`npm test`（13件成功）は成功。`npm run check:links`は80件到達、0件404/410、X公開投稿1件が403で要再確認。PRのGitHub ActionsではChromiumを導入後、build・validate・test・`npm run test:browser`がすべて成功。ローカルのブラウザ実行はChromium実行ファイルが存在せず起動できなかった。
- 公開情報チェック：変更差分と生成HTML 5ファイルを確認。認証情報らしい文字列、資格情報入りURL、メールアドレスは検出なし。数値表現の候補は日付・型番・本文中の数で、個人連絡先に該当する内容はなかった。secret scannerは利用可能な実行ファイルがなく未実施。未追跡ファイルはなし。
- GitHub PagesのトップURLは2026-11-29にHTTP 200を確認。最終更新ヘッダーは11月22日で、今回のPR内容は未反映。PRのマージとPages反映は別に確認する。

## 週次調査記録 — 2026-12-06（12月10日 補完）

- 定例の対象日を12月6日（JST）として記録。GitHub Actionsの[実行](https://github.com/tana1980/UIAPduino_Watch/actions/runs/47690422174)はGemini APIの前払い残高不足（402）で提案作成前に停止。再実行や課金変更は行わず、本文を手動で確認した。
- mainの正本79リソース・58候補・週次履歴8版と未マージPRを確認。11月29日版を再掲せず、同じURL、翻訳表示、同じ作品の別ページを別件にしない。
- 日本語と英語でUIAPduino・CH32V003・CH32V006と制作／Arduino／GitHubを検索。UIAP公式製品ページも参照。作者のnote原文でWOM12864J5とV1.4、信号電圧の違い、デバッグ端子との共用、画面が出たという記録を確認。既存のOLEDゲーム機・SHARPメモリ液晶記事とはモジュールと焦点が異なる。実機は追試していない。
- 保存済み候補のch32fun + Makefile開発テンプレートは、元READMEのセットアップとビルド、CLion利用例を再確認。既掲載のPlatformIO記事とは環境が異なる。候補から推薦に移動し、同じリソースを増やさない。
- 12月6日の秋月OLED配線記事は電源と信号レベルを含む適合確認が残るため見送り。CoderDojo伊佐の報告はUIAPduino活用が準備段階のため実施事例として扱わない。動画、SNS、販売先の在庫は網羅確認していない。
- 追加1件・既存候補からの採用1件。更新後は80リソース、57候補、週次履歴9版。

## 週次調査記録 — 2026-12-15（AGY移管試験・候補追加）

- 最新の公開 `origin/main`（`8e0fab4`）、`README.md`、`CHANGELOG.md`、データ3種（80リソース・57候補・週次履歴9版）、`docs/discovery-backlog.yml`、および未マージPR全5件（#21, #18, #17, #13, #11）の差分を確認した。`AGENTS.md` は存在しない。
- 未マージPR #21（`weekly/uiapduino-2026-12-13`）が12月13日分のWeekly Picks（`yoshida-taisei-uia-agent-led`）と秋月OLED配線候補（`note-protobench-uiapduino-akizuki-oled`）を提案中のため、12月13日分の再作成および同週の推薦重複を避け、`data/weekly-picks.yml` は変更せずに競合しない新情報3件のみを正本と候補一覧に追加した。
- UIAP公式のシリーズ一覧（`https://www.uiap.jp/uiapduino/`）、イベント一覧（`https://www.uiap.jp/event`）、CH32V003 V1.4公式資料（`https://www.uiap.jp/uiapduino/pro-micro/ch32v003/v1dot4`）、および `YuukiUmeta-UIAP` のGitHubリポジトリ一覧を確認。シリーズ構成（CH32V003 V1.4 GA、CH32V006 V1.1 Beta、Tiny CH32 Pad Lite V0.1 Alpha、CH32V002/8Mduino/IchigoJanaiは準備中）とイベントページ（最終更新 2026/09/02）に新たな製品・予定変更は確認できなかった。
- 検索範囲：GitHubリポジトリ検索（`UIAPduino` 更新順）、日本語・英語Web検索（`"UIAPduino" 2026年12月`、`"UIAPduino" after:2026-11-25`、`"UIAPduino" after:2026-12-10`、Qiita/Zenn/note/elchika/ProtoPedia/Hatena/Speaker Deck/Connpass指定、CH32V006・Tiny CH32 Pad・PlatformIO・TUTTI INDUSTRIES関連）。検索結果は発見用のみとし、採用判断は公開一次情報の本文・README照合で行った。
- 追加登録した3件（いずれも `published_at` はGitHubリポジトリについてREADME方針どおり `null`、記事は記載公開日を採用。価格・在庫・個人連絡先は未収録）：
  - `community-pio-ch32v-arduino-core-uiap-hid`（`https://github.com/Community-PIO-CH32V/arduino-core-uiap-hid`）：2026年12月5〜6日に追加・更新されたPlatformIO（`platform-ch32v`）向けUIAPduino HID Arduinoコア（MITライセンス）。`README.md`・`PLATFORMIO.md`（SHA-256 `199a178caa7ffd7e7aef076e806b3a51ced85ec4bb306f83e38ca239f20710d3`）・`platform-ch32v` の `examples/webhid-arduino-uiapduino/platformio.ini` を本文確認。既掲載の3〜4月PlatformIO手動回避記事やArduino IDE向けボードマネージャとは用途・構成が異なる。
  - `tarosay-uiapduino-programs`（`https://github.com/tarosay/uiapduino-programs`）：2026年11月30日作成・12月3日更新（MITライセンス）。Arduino IDE不要でChromebook等のChrome/EdgeからWebHIDでビルド済み `.bin` を書き込むプログラム集およびパスワード保護配布ツール。`README.md`・`docs/index.html`・`docs/programs/index.json`（HID Graph系プログラム収録）を確認。既掲載の `tarosay-uiap-hid-web`（ブラウザ開発環境）や `tarosay-urb-gallery`（URB作品ギャラリー）とは役割が異なる。
  - `fabscene-tutti-controller-mark1`（`https://fabscene.com/new/news/tutti-industries-tutchi-controller-kit-mark1-soldering-pc-game-controller/`）：2026年11月5日公開。UIAPduino Pro Micro CH32V003 V1.4を採用した5段階学習型の電子工作コントローラーキット「ツッチーコントローラーキットMARKⅠ」のニュース記事。記事本文と製品公式ページ（`https://tutti-controller.pages.dev/`）を照合し、価格や初回限定数は保存していない。
- 見送り・保留とした主な候補：
  - `https://qiita.com/taiyyytai/items/4f04dfc3df3f892c3249`（2026-12-12）：未マージPR #21で提案中の `Yoshida-Taisei/uia-agent-led` と同一作品のQiita解説記事のため、PR #21との重複回避で見送り。
  - `https://github.com/ProtoBenchJP/uiapduino-oled-sketches`（2026-12-14作成）：未マージPR #21の保留候補 `note-protobench-uiapduino-akizuki-oled` と同一作者・同一配線（3.3V電源・PC1/PC2）で、I2C信号レベル適合性の未確認点およびライセンス未記載のため見送り。
  - `https://github.com/otitbridge/retro-gamepad-ch32v003-uiapduino`（v2.4.0まで拡張・2026-12-13更新）：既掲載 `protopedia-snes-controller-uiapduino` のリンク先 `otitbridge/snes-controller-uiapduino` が本リポジトリへリダイレクト（改名・機能拡張）されることを確認。同一作品の別ページ重複を避けるため新規登録を見送り（大幅な拡張として記録）。
  - `https://github.com/thomasleftwite/UIAPduinoScratch`（2026-12-13作成・12-15更新）：READMEに「起動コードとビルド済みVMは本リポジトリに含まれない」「従来の `make flash` 手順による再現は未確認」と明記され、ライセンス未記載のため見送り。
  - `https://github.com/vestige/nasunozaki_uiap`（2026-12-06更新）：ブラウザ開発環境の試作段階であり、ライセンス未記載・独自erase経路の停止履歴記載があるため今回は見送り。
  - `https://github.com/open-ep/arduino-user-space-examples`（2026-11-29更新）：未マージPR #11のOpen-EP電子ペーパー事例と主題が重なるため、PR整理前の重複回避で見送り。
  - `https://btoshop.jp/products/jm00008`（2026-12-05）：未マージPR #11のCP2102N USBシリアル変換モジュールと同一製品の別販売先のため見送り。
  - `https://qiita.com/pokibon/items/5972da0a946c7ec7ffd1`（2026-12-10）：ESP32（CYD）向けの実装でありUIAPduinoは過去ベース言及のみのため除外。
  - `https://note.com/papico_2020/n/nd32bade0f3a7`（2026-12-13）：スーパーファミコン修理記事中でUIAPduino利用を構想言及したのみで未実装のため除外。
  - `https://note.com/kuktonian/n/n8828212cb638`（2026-12-03）：イベント参加エッセイであり技術手順・作品資料ではないため除外。
  - `https://docs.zephyrproject.org/latest/boards/uiap/uiapduino_pro_micro_ch32v003/doc/index.html`（2026-12-05）：既掲載のnRF Connect SDK版Zephyrボード資料と同一内容の上流ミラーのため重複回避で除外。
- 未確認範囲：実機でのビルド・書き込み・回路動作確認、YouTube動画の再生、XなどSNSの全投稿、全ショップの在庫・価格、一般検索エンジン全体の網羅性は未確認。
- 更新後は83リソース、60候補、週次履歴9版。

## 週次調査記録 — 2026-12-27

- 最新の公開 `origin/main`（`30c8957`）、`README.md`、`CHANGELOG.md`、データ3種（83リソース・60候補・週次履歴9版）、`docs/discovery-backlog.yml`、および未マージPR全6件（#23, #21, #18, #17, #13, #11）の差分を確認した。`AGENTS.md` は存在しない。
- 同一週（2026-12-21〜2026-12-27 JST）の既存成果物・PR・ブランチを照合した結果、PR #23（`agy/weekly-2026-12-20`、前週日曜 2026-12-20 作成）は前週分かつ未マージ、PR #22（2026-12-15）は候補追加のみであるため、今週（2026-12-27）の週次推薦版は未作成であることを確認した。未マージPR（#23, #21, #18, #11）が提案中の全項目および推薦候補（#23の `community-pio-ch32v-arduino-core-uiap-hid`・`tarosay-uiapduino-programs` 等）との重複・競合を回避した。
- UIAP公式のシリーズ一覧（`https://www.uiap.jp/uiapduino/`、最終更新 2026/02/20）、イベント一覧（`https://www.uiap.jp/event`、最終更新 2026/09/02）、CH32V003 V1.4公式資料（`https://www.uiap.jp/uiapduino/pro-micro/ch32v003/v1dot4`）、CH32V006 V1.1公式資料（`https://www.uiap.jp/uiapduino/pro-micro/ch32v006/v1dot1`）、および `YuukiUmeta-UIAP` のGitHubリポジトリ一覧（最新UIAPduino関連プッシュ `UIAP-Devices` 2026-11-29）を再確認。製品構成（CH32V003 V1.4 GA / CH32V006 V1.1 Beta / Tiny CH32 Pad Lite V0.1 Alpha、CH32V002・8Mduino・IchigoJanai準備中）および今後のイベント予定に新たな変更は確認されなかった。
- 検索範囲：GitHubリポジトリ検索（`UIAPduino` 更新順）・GitHub READMEコード検索、日本語・英語Web検索（`"UIAPduino" 2026年12月`、`"UIAPduino" after:2026-12-15`、`"UIAPduino" after:2026-12-20`、Qiita/Zenn/note/ProtoPedia/elchika/Hatena/Connpass/YouTube/Reddit/Hackaday/Hackster/Booth/X指定、CH32V006・Tiny CH32 Pad・ArduinoCore-CH32RV関連）。検索結果は発見用にのみ用い、採用可否は一次情報本文・READMEを直接照合して判断した。
- 新規追加した3件（GitHubリポジトリの `published_at` はREADME方針どおり `null`、記事は記載公開日を採用。価格・在庫・個人連絡先は未収録）：
  - `ch32-riscv-ug-arduinocore-ch32rv`（`https://github.com/ch32-riscv-ug/ArduinoCore-CH32RV`、2026-12-22 v0.37.0リリース・2026-12-27プッシュ、MITライセンス）：コミュニティ製CH32 RISC-V Arduinoコア。`boards.txt` に `UIAPDUINO_V003_V14` を専用ボードとして収録し、`bootloaders/uiapduino/` に `uiapduino-softreboot.bin`（`SerialSoftUSB` / DFU連携でRESETボタンなしUSB書き込みに対応）と `UIAPduinoProMicroBootloader` スケッチ・日本語解説を備えることを `README.md`（SHA-256 `22035c226a3d839e7d97c133ce9e754f749d0be88fa6ed963dd64a4ed89e3811`）・`README.ja.md`・`bootloaders/uiapduino/README.ja.md`（SHA-256 `7f8a0ca7ef4600e6cd2fb56729a7b86b5605484652ee8879d5f79c31c434cce2`）で確認。既掲載の公式コア・HID特化パッケージ・PR #23のPlatformIO対応とは別系統の開発基盤。
  - `elchika-uiapduino-ntsc-video`（`https://elchika.com/article/b7053a2c-eefc-4644-8447-fdbf4b1879b4/`、2026-03-25公開、MITライセンス）：著者は `chrmlinux03`。UIAPduino（CH32V003）と1kΩ・470Ωの抵抗2本による簡易DAC、SPI＋DMAを組み合わせて240pのNTSCコンポジット映像信号を出力する技術記事。3値論理、水平同期・垂直同期、DMAバス競合対策（`while(DMA1_Channel3->CNTR > 0)`）とソースコード抜粋を本文確認。
  - `elchika-uiapduino-printf-demo-terminal`（`https://elchika.com/article/13559e7a-8ecc-4511-98c0-5fb0a86d6acf/`、2026-03-17公開、MITライセンス）：著者は `chrmlinux03`。外付けUSBシリアル変換器なしでUSBケーブル1本から `printf` 出力を確認するため、公式 `rv003usb` の `demo_terminal`、WSL2 `usbipd`、`minichlink -kT`＋PythonでDMDATA経由のHIDパケットを読む手順を本文確認。
- 今週のWeekly Picks（`2026-12-27`、3件）選定と保存済み候補の再確認：
  - `ch32-riscv-ug-arduinocore-ch32rv`（新着・2026-12-27更新）：ボタンなし書き込みを可能にする `softreboot` ブートローダーやコンパクトなバイナリ出力など開発体験を大きく広げる新規基盤（`Global / GitHub / Library / Tool / Documentation`）。
  - `elchika-uiapduino-ntsc-video`（新着発掘）：抵抗2本とSPI・DMAだけでNTSC映像を出す独自性の高い低レイヤ工作事例（`Japan / Article / Project / Hardware`）。
  - `fabscene-tutti-controller-mark1`（12/15追加候補・PR #23未採用分、2026-12-27に本文再確認）：はんだ付けからオームの法則、半導体、ジョイスティック、折り紙3Dケースまで5段階で学ぶPCゲームコントローラー教材キット（`Japan / Article / News / Education / Hardware`）。価格・限定数量は非収録。
  - 12月6日版・未マージPR（#23, #21, #18, #11）の提案項目と重複せず、開発基盤・低レイヤ制作・教育ニュースの3軸でバランスを確保した。採用した `fabscene-tutti-controller-mark1` は `data/candidates.yml` から除外し、過去推薦と既存IDを保持した。
- 主な見送り・除外対象：
  - `https://note.com/isaji_shinji/n/n086d0965e855` 〜 `n92b6099a6eef`（「UIAPduinoを自作 その１〜その５」、2026-12-19〜12-20）：有料設定（返金可）により外部から本文全体を取得できないため、スニペットのみでは登録せず見送り。
  - `https://www.youtube.com/watch?v=XDEQ0KEjiNY`（「UIAPduinoで枕元照明〜１０００円でできるプログラミング教材」、2026-12-27、JA教育研究会）：本環境から動画再生による内容確認ができず、関連の `https://hidapio.jp/uiap/uiap.html` も教材販売カタログ・価格表中心のため見送り（PR #23でも同趣旨で見送り）。
  - `https://www.ipc.shimane-u.ac.jp/weda/SetupDiary/2026/20261220/`（2026-12-20）：CH32V006用 `rv003usb` 更新に関する技術記録だが、実機確認はWeAct Studio基板で行われUIAPduino Pro Micro CH32V006への言及は比較考察にとどまるため、直接のUIAPduino制作記事とは区別し見送り。
  - `https://note.com/greedyoldman/n/ndd0ac38ba32d`（2026-12-16）：Arduino Nano中心のU8g2lib記事であり、UIAPduinoはFlash容量不足（overflow）の比較確認のみのため除外。
  - `https://github.com/vestige/nasunozaki_uiap`（2026-12-26更新）・`https://github.com/thomasleftwite/UIAPduinoScratch`（2026-12-21更新）・`https://github.com/x-yas0107/Gemini_AI`（2026-12-26更新）：いずれもライセンス未記載（`license: null`）であり、`nasunozaki_uiap` は独自erase経路の停止注記が残るため見送り。
  - `https://protopedia.net/prototype/8539`（PROJECT TRIMANX、2026-06-11）：開発中構想でありUIAPduino側の具体的な実装・回路資料が公開されていないため見送り。
  - `https://speakerdeck.com/tsutsui/osc2026kagawa`（2026-04-18）：既掲載 `tsutsui-uiap-psgplayer`・`tsutsui-uiap-adafruit-sharp-lcd` と同一制作物の発表スライドのため重複回避で見送り。
  - `https://elchika.com/article/de549316-970d-47f3-aaa8-ba6f9c9d33a9/`・`f3e0d77a-99cc-4fe1-bc75-4a2f9bf3bbec/`・`a3b21bd2-e779-4e27-83f2-5afa9436f212/`・`https://pclive.mobi/2026/09/11/...`：既掲載のOLEDページバッファ、Mac導入、スイッチ入門との主題重複または具体実装不足のため見送り。
  - `https://github.com/open-ep/arduino-user-space-examples`：未マージPR #11のOpen-EP電子ペーパー事例との整理待ちのため引き続き見送り。
- 未確認範囲と検証制約：
  - 本VM環境のシェルは外部通信がGitHub API等に制限されており、`npm ci` が `registry.npmjs.org` へのDNS解決エラーで停止したため、ローカルでは `npm ci`・`npm run build`・`npm run check:links`・`npm run test:browser` を完了できなかった。代替として既存導入済み `js-yaml` を用いた `scripts/validate-data.mjs` / `tests/data.test.mjs` 相当のスクリプト検証と `git diff --check` を実施し、PR作成後に自動実行される GitHub Actions（`Validate pull request`）で公式 `npm ci` / `build` / `validate` / `test` / `test:browser` を確認する。
  - 実機での書き込み・回路動作・映像出力・YouTube動画再生・X投稿検索の網羅性・全ショップ在庫・一般検索網羅性は未確認。
- 更新後は86リソース、60候補、週次履歴10版。
