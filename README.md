# Portfolio

業務委託・副業案件向けのポートフォリオ集です。
業務上の機密保持のため、実際の社名・プロダクト名・業務固有のフレームワーク・数値等は伏せて、設計思想と技術判断のみを記述しています。
**実際のプロダクト画面・アウトプット例は面談時に画面共有でご提示可能** です。

## プロフィール

事業会社で、生成AIを活用した業務支援プロダクトの企画・設計・実装を行っています。
統計分析・調査設計の知見をベースに、生成AI / マルチエージェント / RAG を組み合わせ、「曖昧な業務課題を構造化して実装に落とす」ことを得意としています。

### 対応可能領域

要件整理 / Dify構築 / n8n構築 / API実装 / GAS自動化 / RAG設計 / マルチエージェント設計 / UI実装（Next.js）/ PM・ディレクション

### 技術スタック

| カテゴリ | 技術 |
|---|---|
| 言語 | TypeScript / Python / JavaScript（GAS） |
| フロント | Next.js / React / Tailwind |
| バックエンド | Node.js / Prisma / PostgreSQL / Google Apps Script |
| LLM | OpenAI / Anthropic / Google（Gemini） |
| RAG | ChromaDB / pgvector / 構造化データ蓄積 |
| 自動化 | Dify / n8n / GAS / clasp |
| インフラ | Vercel / Supabase / Cloudinary / Google Workspace API群 |

---

## 実績一覧

### [01. マルチエージェント型 ドキュメント自動生成システム](./01_multi_agent_proposal_system.md)

> 複数のAIエージェントが議論しながら長文ビジネスドキュメントを構造化生成。
> ハイブリッドRAG（SQLタグ × ベクトル）で過去ナレッジを再利用。
> **Stack**: Next.js / Gemini / PostgreSQL / ChromaDB

### [02. 案件管理 × 議事録集約 × RAG連携プラットフォーム](./02_meeting_knowledge_platform.md)

> 案件発生→会議→ナレッジ化までを完全自動化。
> Web会議の議事録を案件単位で自動集約し、後工程のAIへ連携。
> **Stack**: Google Apps Script / Drive / Docs / Gemini

### [03. SNS自動投稿基盤（Instagram × Threads × 画像自動生成）](./03_sns_auto_posting.md)

> ネタ生成→画像生成→スケジューリング→投稿→トークン更新までを全自動化。
> **Stack**: GAS / Cloudinary / Instagram Graph API / Threads API / LLM

### [04. 別システム間のAIデータ連携基盤](./04_cross_system_data_integration.md)

> 別アーキテクチャで動く2つのAIプロダクトを連携。
> データモデル変換 + 整合性チェックで後段の生成品質を担保。
> **Stack**: GAS WebApp / Next.js / Prisma / Bearer Token

---

## 「曖昧な業務課題を実装に落とす」進め方

業務課題は「やりたいこと」ではなく「困っていること」の状態で持ち込まれることが多いです。
私は次のステップで整理します。

1. **誰が・どの瞬間に・何に詰まっているか** をユーザーの動線で言語化
2. 業務フローを **インプット → 判断 → アウトプット** の単位に分解
3. 「人がやるべき判断」と「AIや自動化で代替できる作業」を切り分け
4. **最小スコープのMVP** を定義してから実装に入る
5. 検索技術より **データの貯め方** に投資する（タグ付き構造化データの蓄積）

---

## 連絡

詳細・実物デモはお気軽にお問い合わせください。
