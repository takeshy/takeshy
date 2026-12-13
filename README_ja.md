<h1 align="center">takeshy です 👋</h1>

<p align="center"><a href="https://github.com/takeshy">English</a> · <b>日本語</b></p>

<p align="center">
  横浜のソフトウェアエンジニアです。<br>
  Obsidian、ターミナル、デスクトップ向けに <b>ローカルファーストな AI ツール</b> を作っています。<br>
  Obsidian プラグインの累計ダウンロード数は <b>97,000 回以上</b> です。
</p>

<p align="center">
  <a href="https://zenn.dev/takeshy"><img alt="Zenn" src="https://img.shields.io/badge/Zenn-3EA8FF?style=for-the-badge&logo=zenn&logoColor=white"></a>
  <a href="https://note.com/takeshy"><img alt="note" src="https://img.shields.io/badge/note-41C9B4?style=for-the-badge&logoColor=white"></a>
  <a href="https://x.com/takeshy"><img alt="X" src="https://img.shields.io/badge/@takeshy-000000?style=for-the-badge&logo=x&logoColor=white"></a>
</p>

---

### 🧭 取り組んでいること

- 🧠 **手元で完結する AI** — 自分の Vault、自分のファイル、自分の API キーで動く LLM チャット、RAG、ワークフロー自動化。
- 🔌 **Obsidian プラグイン** — チャット、MCP サーバー、セマンティック検索、ダッシュボード、WYSIWYG 編集を Vault に持ち込む「Hub」系プラグイン群。
- 🛠️ **依存の少ない小さな Go ツール** — MCP サーバー、ログ監視、ファイル監視、PDF 分割。単一バイナリでランタイム不要。
- ⌨️ **日本語入力とエディタまわり** — ブラウザ、デスクトップ、Omarchy、Neovim で使える軽量 SKK。仕事はキーボードの上で進むので。

---

### 🔌 Obsidian プラグイン

Vault で使う AI エンジンを選べます。どれも Discussion Hub と Dashboard Hub に対応しています。Obsidian プラグインの累計ダウンロード数は 97,000 回を超えました。

<table>
<tr>
<td width="33%" valign="top">

#### ✨ [Gemini Helper](https://github.com/takeshy/obsidian-gemini-helper)

![](https://img.shields.io/github/stars/takeshy/obsidian-gemini-helper?style=flat-square&label=%E2%98%85&color=E3B341) ![](https://img.shields.io/badge/downloads-32k%2B-7C3AED?style=flat-square)

Google Gemini をデスクトップでも **モバイルでも**。AI チャット、ワークフロー自動化、RAG、LLM Wiki (OKF)。

</td>
<td width="33%" valign="top">

#### 🔀 [LLM Hub](https://github.com/takeshy/obsidian-llm-hub)

![](https://img.shields.io/github/stars/takeshy/obsidian-llm-hub?style=flat-square&label=%E2%98%85&color=E3B341) ![](https://img.shields.io/badge/downloads-13k%2B-7C3AED?style=flat-square)

バックエンドは自由に選べます。Gemini、OpenAI、OpenRouter、Grok、Ollama、CLI を一つの UI で。

</td>
<td width="33%" valign="top">

#### 🔒 [Local LLM Hub](https://github.com/takeshy/obsidian-local-llm-hub)

![](https://img.shields.io/github/stars/takeshy/obsidian-local-llm-hub?style=flat-square&label=%E2%98%85&color=E3B341) ![](https://img.shields.io/badge/downloads-35k%2B-7C3AED?style=flat-square)

クラウド不要で完全にプライベート。Vault ツール、MCP サーバー、RAG、暗号化、編集履歴。

</td>
</tr>
</table>

🗣️ **[Discussion Hub](https://github.com/takeshy/obsidian-discussion-hub)** — AI プラグインが実行時にモデルを登録するので、*別々のプロバイダー* のモデル同士を一つの構造化された議論で戦わせられます。役割を割り当ててターンを回し、結論を出させたら、別の投票役が勝者を選びます。

🔗 **[LLM Connect Hub](https://github.com/takeshy/obsidian-llm-connect-hub)** — デスクトップの Obsidian で、Discord と Kakeratta を LLM Hub につなぎます。Discord のチャンネルごとにモデル、検索インデックス、スキルを選べます。Kakeratta のペルソナには、選んだ Vault フォルダのノートを使って質問に答えさせられます。

✍️ **[Wysimark Editor](https://github.com/takeshy/obsidian-wysimark)** — ノートはプレーンな Markdown のまま、見たまま編集できます。表を作り、Vault の画像を挿入し、コールアウトや Mermaid 図を書きながらプレビューできます。

📱 **[Obsidian Mobile Test](https://github.com/takeshy/obsidian-mobile-test)** — 開発中のプラグインをスマホで試せます。スクリプトがプラグインをビルドして別リポジトリに push し、GitHub Actions が公開したリリースを、別のプラグイン ID で BRAT からインストールできます。

#### 📓 そのほかのプラグイン

<table>
<tr>
<td width="50%" valign="top">

#### 📊 [Dashboard Hub](https://github.com/takeshy/obsidian-dashboard-hub)

![カンバンボード、カレンダー、アクティビティのタイムラインを並べた Dashboard Hub](https://raw.githubusercontent.com/takeshy/obsidian-dashboard-hub/main/docs/images/dashboard-overview.png)

カンバンボード、カレンダー、読書メモを **一つのダッシュボード** に並べます。タスクを *Done* に移したり PDF の引用を保存したりすると、Dashboard Hub がデイリーの Markdown タイムラインに記録できます。

AI プラグインをつなぐと、文章の一節について質問したり、タイムラインのスレッドで `@ai` を使ったりできます。

</td>
<td width="50%" valign="top">

#### 🔄 [kiokuflow – Drive Sync for Obsidian](https://github.com/takeshy/obsidian-kiokuflow)

![各ノートを開いたり、取り込む前に変更を比べたりできる Drive Sync のプレビュー](https://raw.githubusercontent.com/takeshy/obsidian-kiokuflow/main/docs/images/gemihub_connection/pull_to_local.png)

Obsidian の Vault と、Google Drive 上の kiokuflow ワークスペースとの間で、ノート、PDF、画像を **双方向に** 同期します。

push や pull の前に変更をプレビューできます。両方で同じノートを編集していたら、行ごとに比べてどちらを残すか選べます。

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🧾 [Accounting](https://github.com/takeshy/obsidian-accounting)

![最近の取引と、収入・支出・純資産の月次推移を表示した Accounting](https://raw.githubusercontent.com/takeshy/obsidian-accounting/main/docs/accounting.png)

Vault の中のプレーンテキストの Beancount ファイルで **複式簿記** の帳簿をつけます。デスクトップでも **モバイルでも** 使えます。取引を記録すると、収入、支出、純資産がどう変わるかをその場で確認できます。

銀行の明細は CSV から取り込めます。デスクトップなら [LLM Hub](https://github.com/takeshy/obsidian-llm-hub)、デスクトップとモバイルなら [Gemini Helper](https://github.com/takeshy/obsidian-gemini-helper) と連携すると、文章や領収書から AI が仕訳案を作り、確認してから保存できます。Gemini Helper と連携すれば、スマホでも AI 入力が使えます。

</td>
<td width="50%" valign="top">

#### 🎼 [Audio Score](https://github.com/takeshy/obsidian-audio-score)

![再生と書き出しの操作がついた楽譜を表示した Audio Score](https://raw.githubusercontent.com/takeshy/obsidian-audio-score/main/docs/images/obsidian-score.png)

デスクトップで、録音を **再生できる楽譜** に変えます。Basic Pitch がオフラインで採譜するので、音声は手元から出ません。

デスクトップでもモバイルでも、保存した楽譜や MIDI ファイルを開き、好きな小節から再生し、印刷用の PDF に書き出せます。

</td>
</tr>
</table>

---

### 🧩 注目プロジェクト: kakeratta

<p align="center">
  <a href="https://github.com/takeshy/kakeratta"><img src="https://raw.githubusercontent.com/takeshy/kakeratta/main/frontend/public/logo.svg" alt="kakeratta" width="304" height="80"></a>
</p>

<p align="center">
  <b>存在を忘れたものは、検索できない。</b><br>
  それを思い出させてくれる、自分だけの AI タイムライン。
</p>

<table>
<tr>
<td width="60%" valign="top">

**カケラッタ** — *カケラ*（断片）を放り込む、という名前です。
一日のカケラをテキスト、写真、URL、音声で放り込みます。気にかけている人や関心ごとに一人ずつの **ペルソナ** が、それぞれにとって大事なことを覚えておき、必要なときに声をかけてくれます。

- 🧠 **ペルソナごとに別々の記憶** — 関心ごとが互いに薄まりません。人物には LLM の推測ではなく、名前とキーワードの一致で届きます。
- 🤫 **基本は黙っている** — ペルソナは言う価値があるときだけ返信します。タイムラインが静かなのは、アプリがちゃんと動いている証拠です。
- 🔍 **たどれて見直せる記憶** — 事実は元の投稿にリンクし、記録は「残す？後回し？忘れる？」と聞きながら戻ってきます。
- 🌱 **一緒に育つペルソナ** — 新しい話題がたまってくると、ペルソナがそれを独立させようと提案します。
- 🔌 **ほかのツールともつながる** — Alexa からの音声投稿、セルフホストのブリッジ経由の Google カレンダー / Gmail、MCP 経由の外部エージェントやツール、Bluesky への共有、プッシュのリマインダー、オフライン投稿。

Go と React で作り、Google Cloud（Firestore、Pub/Sub、Cloud Tasks）で動かしています。

<p>
  <a href="https://kakeratta.net/lp/?lang=ja"><img alt="試してみる" src="https://img.shields.io/badge/▶_試してみる-kakeratta.net-FF7A59?style=for-the-badge"></a>
  <a href="https://youtu.be/7BB3MnY8uBI"><img alt="デモ" src="https://img.shields.io/badge/デモ-YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white"></a>
  <a href="https://devpost.com/software/kakeratta"><img alt="Devpost" src="https://img.shields.io/badge/Devpost-003E54?style=for-the-badge&logo=devpost&logoColor=white"></a>
</p>

→ [リポジトリ](https://github.com/takeshy/kakeratta) · [マニュアル](https://kakeratta.net/manual/?lang=ja) · [設計メモ](https://github.com/takeshy/kakeratta/blob/main/docs/design/technical_ja.md) · [AI が間違えたことからの教訓](https://github.com/takeshy/kakeratta/blob/main/docs/design/ai-lessons_ja.md)

</td>
<td width="40%" valign="top" align="center">

<a href="https://youtu.be/7BB3MnY8uBI"><img src="https://raw.githubusercontent.com/takeshy/kakeratta/main/docs/captures/ja/timeline.png" alt="kakeratta のタイムラインに並ぶカケラとペルソナの返信" width="300"></a>

</td>
</tr>
</table>

---

### 🏪 注目プロジェクト: gemihub

<p align="center">
  <a href="https://github.com/takeshy/gemihub"><img src="https://raw.githubusercontent.com/takeshy/gemihub/main/public/assets/gemihub-mark.svg" alt="gemihub" width="80" height="80"></a>
</p>

<p align="center">
  <b>人に頼むのと同じように、お店のシステムを AI に作ってもらい、動かしてもらう。</b><br>
  店頭ページ、予約、支払い、顧客情報を一か所で。
</p>

<table>
<tr>
<td width="60%" valign="top">

**gemihub** は、個人のお店やサロンが、予約とお店の管理システムを会話で作れるようにします。お店のことをテキストか音声で伝え、画面の一部を丸で囲んで *ここを変えて* と頼み、公開前にプレビューして承認します。

- 🖍️ **指して、頼んで、プレビュー** — ページ、画像、設定の案は AI が作ります。デザイン案が届く前に、デスクトップとモバイルのスクリーンショットで確認されます。
- 📅 **お店に合った予約** — 空き時間は、スタッフ、施術時間、オプション、Google カレンダーの予定を考慮します。PayPal の事前払いと、ポリシーに沿った自動返金にも対応します。
- ♻️ **キャンセルを取り戻す** — 条件を満たすキャンセル枠は割引で売り直します。誰かが予約して支払うと、元のお客様への返金額が増えます。
- ☎️ **作業中は AI 受付** — Twilio と Gemini Live が質問に答え、現金払いの予約を受け、問い合わせを記録します。顧客情報には、来店、メッセージ、メモ、写真がまとまります。
- 📂 **お店のデータは持ち出せる** — 業務データは JSON や CSV で書き出せます。画像、仕様、変更履歴は自分の Google Drive に残ります。日本語と英語の画面があります。

TypeScript、Node.js、React で作り、Google Cloud（Vertex AI、Firestore、Cloud Storage）で動かしています。

<p>
  <a href="https://gemihub.net/"><img alt="Web サイト" src="https://img.shields.io/badge/Web_サイト-gemihub.net-244D40?style=for-the-badge"></a>
  <a href="https://github.com/takeshy/gemihub"><img alt="ソースコード" src="https://img.shields.io/badge/ソースコード-GitHub-181717?style=for-the-badge&logo=github&logoColor=white"></a>
</p>

→ [リポジトリ](https://github.com/takeshy/gemihub) · [マニュアル](https://gemihub.net/manual) · [このプロジェクトについて（英語）](https://github.com/takeshy/gemihub/blob/main/docs/about_this.md) · [システムリファレンス（英語）](https://github.com/takeshy/gemihub/blob/main/docs/system/index.md)

</td>
<td width="40%" valign="top" align="center">

<a href="https://github.com/takeshy/gemihub#screenshots"><img src="https://raw.githubusercontent.com/takeshy/gemihub/main/public/manual/22-pen.jpg" alt="店主が店頭ページの見出しを丸で囲み、AI に大きくするよう頼んでいる画面" width="300"></a>

<a href="https://github.com/takeshy/gemihub#screenshots"><img src="https://raw.githubusercontent.com/takeshy/gemihub/main/public/manual/07-reservation.jpg" alt="メニュー、スタッフの希望、空き時間を選ぶお客様の予約画面" width="300"></a>

</td>
</tr>
</table>

---

### 🌟 いま作っているもの

#### 🌐 [kiokuflow](https://github.com/takeshy/kiokuflow) — Google Drive のための AI ワークスペース

**Gemini、OpenAI、OpenRouter、OpenCode Go** から選んで、ファイルについてチャットできます。Gemini か OpenAI なら、ドキュメントについて音声で話すこともできます。

<a href="https://kiokuflow.net"><img src="https://raw.githubusercontent.com/takeshy/kiokuflow/main/public/images/chat_rag_en.png" alt="左に Google Drive のファイル、中央に Markdown のプロジェクトノート、右に AI チャットを表示した kiokuflow" width="100%"></a>

PDF、EPUB、Markdown ノートの一節をハイライトして、その部分について質問したり、その箇所にリンクするメモを保存したりできます。

メモ、ダッシュボード、チャット履歴、ワークフローは **自分の Google Drive** に残ります。キャッシュしたノートはオフラインで編集でき、つながったときに同期します。Web アプリを自分でホストすることもできます。

→ **[kiokuflow を試す](https://kiokuflow.net)** · [ソースコード](https://github.com/takeshy/kiokuflow) · [Obsidian と同期](https://github.com/takeshy/obsidian-kiokuflow)

<table>
<tr>
<td width="50%" valign="top">

#### 🖥️ [kiokuflow-desktop](https://github.com/takeshy/kiokuflow-desktop)

![デスクトップアプリ](https://img.shields.io/badge/デスクトップアプリ-2563EB?style=flat-square)

PDF、EPUB、Markdown を並べて読めます。一節をハイライトして **元の箇所にリンクするメモ** を書き、すべてを手元のフォルダに保存します。

選んだ部分について、ローカルのモデル、クラウドの API、コーディング CLI に質問できます。[Google Drive Sync](https://github.com/takeshy/kiokuflow-gdrive) を足すと、Web アプリとワークスペースを共有できます。

</td>
<td width="50%" valign="top">

#### 🎙️ [speech-popup](https://github.com/takeshy/speech-popup)

![どこでも音声入力](https://img.shields.io/badge/🎤_どこでも音声入力-2E8B57?style=flat-square)

Windows、Linux、macOS で常駐する **音声入力ポップアップ** です。ホットキーを押して話し、文字起こしを直して Enter を押すと、使っていたアプリに貼り付けます。

ブラウザの音声認識のほか、OpenAI 互換、whisper.cpp、Microsoft MAI Transcribe、Gemini、Vertex AI のサービスも使えます。英語と日本語、音声コマンド、録音のやり直し、キーボード中心の編集に対応しています。

</td>
</tr>
</table>

---

### 🔌 MCP サーバー

AI エージェントに実際のツールやデータを安全に使わせる、小さな単一バイナリのサーバーです。自分のアプリでも同じものを動かしています。

<table>
<tr>
<td width="50%" valign="top">

#### 🛡️ [mcp-gatekeeper](https://github.com/takeshy/mcp-gatekeeper)

セキュリティを重視した MCP ゲートウェイです。AI アシスタントに **細かいポリシーのもとでシェルコマンドを実行** させます。引数の検証、環境変数のフィルタ、bubblewrap / WASM のサンドボックスに対応します。ブリッジモードでは、任意の stdio MCP サーバーを、認証、レート制限、OAuth 2.0 (PKCE) 付きの HTTP で公開できます。

</td>
<td width="50%" valign="top">

#### 🗺️ [geo-mcp](https://github.com/takeshy/geo-mcp)

セルフホストの OpenStreetMap と GeoNames のデータで **場所の検索と逆ジオコーディング** を行います。実行時に外部 API は呼びません。4 GiB の共有 VM 上で、kakeratta の位置情報機能を本番で支えています。

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 📚 [ragujuary](https://github.com/takeshy/ragujuary)

**Google Gemini で RAG** を行う CLI と MCP サーバーです。Gemini File Search のストアを管理するほか、テキスト、画像、PDF、音声、動画のローカルなマルチモーダル埋め込みを差分インデックスで作れます。Ollama / LM Studio にも対応します。

</td>
<td width="50%" valign="top">

#### 📅 [mcp-gcal](https://github.com/takeshy/mcp-gcal)

**Google カレンダーと Gmail** 用の単体の MCP サーバーです。一人で使うなら stdio、複数人ならユーザーごとの Google OAuth 付きの HTTP で動きます。

</td>
</tr>
</table>

---

### ⌨️ どこで打っても SKK

おなじみのキー操作と変換の流れのまま使える、軽量な **SKK 日本語入力ツール** も作っています。システム全体の IME は要りません。

<table>
<tr>
<td width="33%" valign="top">

#### 🌐 [chrome-skk-lite](https://github.com/takeshy/chrome-skk-lite)

Chrome の入力欄でそのまま SKK が使えます。拡張機能が届かない場所向けに、クリップボード入力ウィンドウもあります。

</td>
<td width="33%" valign="top">

#### 💬 [skk-popup](https://github.com/takeshy/skk-popup)

Linux、Windows、macOS（Omarchy を含む）で動くポップアップです。ホットキーで呼び出して SKK で書き、どのアプリにも貼り付けられます。

</td>
<td width="33%" valign="top">

#### 🌙 [skk-lite.nvim](https://github.com/takeshy/skk-lite.nvim)

Neovim の挿入モードとコマンドラインモードで使える、Pure Lua の SKK です。入力中に Node.js や Denops のランタイムは要りません。

</td>
</tr>
</table>

---

<details>
<summary>🧩 ピン留めしていないリポジトリ</summary>

<br>

**Obsidian / ナレッジツール** — [obsidian-work-log](https://github.com/takeshy/obsidian-work-log), [obsidian-gitlog-summary](https://github.com/takeshy/obsidian-gitlog-summary), [obsidian-gdrive-vault](https://github.com/takeshy/obsidian-gdrive-vault)

**kiokuflow まわり** — [kiokuflow-gdrive](https://github.com/takeshy/kiokuflow-gdrive)（デスクトップ版の Drive 同期）, [hub-ronginus](https://github.com/takeshy/hub-ronginus)（AI ディベート）, [hub-accounting](https://github.com/takeshy/hub-accounting)（Beancount 互換の帳簿）, [hub-audio-score](https://github.com/takeshy/hub-audio-score)（音声 → 楽譜）, [llm-hub-skills](https://github.com/takeshy/llm-hub-skills)

**Go とインフラ** — [logmon-go](https://github.com/takeshy/logmon-go), [minipdfsplit](https://github.com/takeshy/minipdfsplit)（標準ライブラリだけの PDF ページ分割。xref ストリーム、オブジェクトストリーム、RC4/AES 暗号化 PDF に対応）, [go-touch](https://github.com/takeshy/go-touch), [touch_and_go](https://github.com/takeshy/touch_and_go)

**エディタと Web** — [nvim-gemini-helper](https://github.com/takeshy/nvim-gemini-helper)（Neovim で Gemini + RAG）, [http-file.nvim](https://github.com/takeshy/http-file.nvim), [wysimark-lite](https://github.com/takeshy/wysimark-lite), [mdwys](https://github.com/takeshy/mdwys), [socket.io-reqev](https://github.com/takeshy/socket.io-reqev), [svg_canvas_chart](https://github.com/takeshy/svg_canvas_chart)

</details>

---

### 🧰 よく使う技術

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![Ruby](https://img.shields.io/badge/Ruby-CC342D?style=flat-square&logo=ruby&logoColor=white)
![Lua](https://img.shields.io/badge/Lua-2C2D72?style=flat-square&logo=lua&logoColor=white)
![Obsidian](https://img.shields.io/badge/Obsidian-7C3AED?style=flat-square&logo=obsidian&logoColor=white)
![Neovim](https://img.shields.io/badge/Neovim-57A143?style=flat-square&logo=neovim&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

---

### 📊 数字で見る

<p align="center">
  <img alt="公開リポジトリ" src="https://img.shields.io/badge/public_repos-80%2B-3178C6?style=for-the-badge&logo=github&logoColor=white">
  <img alt="フォロワー" src="https://img.shields.io/github/followers/takeshy?style=for-the-badge&logo=github&logoColor=white&label=followers&color=181717">
  <img alt="Obsidian ダウンロード数" src="https://img.shields.io/badge/obsidian_downloads-97k%2B-7C3AED?style=for-the-badge&logo=obsidian&logoColor=white">
  <img alt="スター数" src="https://img.shields.io/badge/⭐_stars_earned-350%2B-E3B341?style=for-the-badge">
  <img alt="2009 年から" src="https://img.shields.io/badge/on_github_since-2009-57A143?style=for-the-badge">
</p>

---

<p align="center">
  ✍️ AI ツールや開発のことを <a href="https://zenn.dev/takeshy"><b>Zenn</b></a> と <a href="https://note.com/takeshy"><b>note</b></a> に書いています。どのリポジトリでも Issue や PR を歓迎します。
</p>
