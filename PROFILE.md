# 中澤祐介（nynynakazawa） — エンジニアプロフィール

GitHub: https://github.com/nynynakazawa

## 概要

中澤祐介（nynynakazawa）。青山学院大学大学院 理工学研究科 電気電子工学系 修士2年。合同会社ジダイノベーションCTO。

ビジネス要件の整理から、技術選定、アーキテクチャ設計、Web・モバイル実装、インフラ構築、運用改善まで一気通貫で担当するフルスタックエンジニア。起業、研究、受託・事業開発、インターンを並行し、「事業として成立する形」まで落とし込むことを強みとする。

主な領域は、AI／LLM組み込み、Web・モバイルアプリ、AR/XR、リアルタイム信号処理、生体センシング、業務自動化。

2027年からは国内最大手級の企業でITコンサルタント／エンジニアとして勤務予定。

## 代表実績

### MUGEN POCKET／大阪・関西万博出展

株式会社ブランド高知の技術責任者として、スマホAR/XRプロダクト「MUGEN POCKET」の企画、システム開発、CG制作、Webサイト制作、現地導入をリード。高知県などの地方自治体と連携し、大阪・関西万博2025の出展プロジェクトとして展開した。

一般ユーザーが観光地でそのまま使える操作性と、実運用に耐える堅牢性を両立させるため、WebAR、NFC、3Dスキャン／モデリングを組み合わせた。

- サービス: https://mugenpocket.com
- 構成: PHP／JavaScript／MySQL、WebAR、model-viewer、NFC、Blender
- 担当: 技術責任者、企画、設計、開発、CG、導入

### 学割メシ

大学生向け学割グルメマップ／クーポンアプリ。合同会社ジダイノベーションCTOとして、技術戦略、設計、開発、インフラ、事業・営業面まで関与。

現在地周辺の店舗検索、学生認証、デジタルクーポンの発行・利用、店舗向け管理画面、メール認証、店舗向けGoogleマップ診断などを実装。2026年7月時点でダウンロード5,000超、学生認証1,000超、掲載店舗約25店舗まで成長した。

- サービス: https://gakuwarimesi.com
- iOS: https://apps.apple.com/jp/app/%E5%AD%A6%E5%89%B2%E3%83%A1%E3%82%B7/id6757522070
- 構成: Expo／React Native／TypeScript、Firebase Auth・Firestore、Google Cloud／Cloud Functions、Vercel、Google Maps API、Resend
- 状態管理・検証: Zustand、Zod
- 担当: CTO、要件定義、アーキテクチャ、アプリ・Web・管理画面、インフラ、運用

### トウキョウインターン

学生と企業をつなぐ長期インターンマッチング／支援サービス。リアルタイムチャット、面談・進捗管理、LLMによるES添削、LINE連携による自動案内などを開発し、事業運営と並行して改善を回した。

法規制を踏まえて募集情報掲載プラットフォームへ転換するなど、技術だけでなく事業モデルの設計にも関与。その後、事業譲渡まで進めた。

- サービス: https://tokyointern.com
- 構成: Next.js／TypeScript、Firebase Auth・Firestore、Cloud Functions、OpenAI API、LINE Messaging API、Resend、MUI、Tailwind CSS
- 担当: CTO、要件定義、設計、開発、事業モデル検討、運用

### ジダイノベーション公式サイト／マップ診断

企業サイトと、店舗向けGoogleマップ診断機能を開発。診断結果の生成、AIによる質問回答、申し込み導線、CRM連携、レポート生成を一つのWebサービスとして構築した。

- サービス: https://zidainnovation.tokyo
- 構成: Next.js／TypeScript、Vercel、Firebase、外部API連携、段階生成・キャッシュ、定期実行
- 担当: CTO、要件定義、アーキテクチャ、開発、デプロイ、運用

### 生体センシング研究

青山学院大学大学院で、スマートフォンのカメラを用いた非侵襲的な生体情報計測を研究。指尖PPG／顔面rPPGから心拍、IBI、血圧関連指標を推定するアルゴリズムと、リアルタイムに動作するモバイルアプリを開発している。

国内・国際学会で発表し、ECBIOS 2026ではBest Paper Awardを受賞。研究開発、データ解析、論文執筆、登壇発表まで一貫して担当。

- 代表リポジトリ: https://github.com/nynynakazawa/RealTime-IBI-BP
- iOS版: https://github.com/nynynakazawa/VITA-Realtime-HR-BP-iOS
- 構成: Android／Java／CameraX、iOS／Swift、リアルタイム信号処理、TensorFlow Lite、MPAndroidChart、強化学習フィードバック
- 担当: アルゴリズム設計、アプリ開発、実験、解析、論文・発表

### Bindery

Claude Code、Codexなど複数のコーディングエージェントで、開発判断やプロジェクト文脈を共有するためのOSS。

記録の原本はMarkdownで残し、SQLite／FTS5、埋め込み検索、MCPを組み合わせて、必要な文脈だけをトークン予算内で取得できるようにした。暗号化Git同期、競合検出、単一ライター運用まで含めて設計・実装。

- リポジトリ: https://github.com/nynynakazawa/bindery
- 構成: Python、SQLite／FTS5、FastEmbed、sqlite-vec、MCP、Git同期、daemon
- 担当: 企画、設計、実装、運用

### その他の開発

- PrivAI: Expo／React Nativeとllama.rnによるオンデバイスLLMチャット。モデル自動ダウンロード、任意のWeb検索に対応。 https://github.com/nynynakazawa/privai
- claude-multi／codex-multi: Claude Code／Codex CLIを複数アカウントで並列利用するためのラッパー生成ツール。 https://github.com/nynynakazawa/claude-multi https://github.com/nynynakazawa/codex-multi
- SaborenaAI: フードデリバリー効率化を目的としたReact Native／FirebaseベースのSaaS試作。 https://github.com/nynynakazawa/SaborenaAI
- 青山個別／Kanpai: 学生起業として、学習支援サービスやフードデリバリー関連サービスの企画・開発・運営を担当。

## インターン・ハッカソン

- 2025年12月 野村総合研究所 DXエキスパートコース（インターン）: MaaS×マッチングアプリをReact／ViteとPythonで開発。AWSをバックエンドに、課題分析、企画、要件定義、開発、発表まで一気通貫で経験。
- 2025年9月 CyberAgent インターン: チームで、Goによる広告配信サーバーの開発とAWSのインフラ構築に取り組んだ。
- 2025年9月 KDDI インターン: ソリューションエンジニアとして、営業職志望のチームメイトと一緒に、技術面から提案を組み立てた。
- 2025年8月 GMO ハッカソン優勝: チームで「ConoHa for Game」ゲームサーバーコントロールパネルを開発。 https://github.com/nynynakazawa/GMO_Team_B

## 技術スタック

### 言語

TypeScript、JavaScript、Python、Java、Swift、PHP、Go、SQL、Shell

### フロントエンド／モバイル

React、Next.js、React Native、Expo、Vite、Tailwind CSS、MUI、Zustand、Zod、Android Studio、Xcode、CameraX

### バックエンド／インフラ

Node.js、Firebase Auth、Firestore、Cloud Functions、Google Cloud、Vercel、AWS、MySQL、Supabase、Resend、LINE Messaging API、Google Maps API

### AI／データ／研究開発

OpenAI API、Gemini、LLM組み込み、MCP、オンデバイスLLM、TensorFlow Lite、リアルタイム信号処理、PPG／rPPG、SQLite／FTS5、埋め込み検索

### AR/XR／制作

WebAR、model-viewer、NFC、Blender、3Dスキャン／モデリング、Fusion 360

### 開発運用

Git、GitHub、CI、Previewデプロイ、複数AIエージェントの役割分担、別モデル系統によるレビュー、動作を確かめてからの完了報告

## 強み

- 事業課題を聞き取り、要件、優先順位、技術構成、運用方法まで落とし込む上流設計
- Web、モバイル、バックエンド、インフラ、外部APIを横断したフルスタック開発
- AI／LLMを単体機能ではなく、業務フローやプロダクト体験に組み込む設計
- 小規模チームで、企画、開発、営業資料、導入、運用改善まで前に進める推進力
- 研究開発で培った、仮説、実験、解析、反証まで含めた検証姿勢
- 複数AIエージェントを役割分担し、Gitを軸に実装、レビュー、テスト、デプロイを回す開発運用

## 対応できる案件

- LP／Webサイトの企画、構成、実装
- Webアプリ、業務システム、管理画面の要件定義・開発
- iOS／Androidアプリ開発
- AIチャット、文書整理、問い合わせ対応、業務自動化のLLM組み込み
- Firebase／Google Cloud／Vercel／AWSを用いた小〜中規模サービスの構築
- 既存サービスの技術調査、改善提案、プロトタイプ開発
- AR/XR、NFC、位置情報、地図連携を伴うプロダクト開発

## 連絡先

nynynakazawa@gmail.com
