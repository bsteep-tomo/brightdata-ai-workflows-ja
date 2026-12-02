# Bright Data × AI でWebデータ収集を自動化するサンプル集（日本語）

ChatGPT や Claude に「最新の価格」「口コミ」「企業リスト」を頼んでも、一般論しか返ってこない――そんな経験はありませんか。
このリポジトリは、[Bright Data](https://get.brightdata.com/74rkxh)（※アフィリエイトリンク）を **Claude Code / Dify / n8n** と組み合わせて、AIが自分では取りに行けないWebデータを集める方法をまとめたものです。各サンプルには、手順と実際に測った数値を書いた記事へのリンクがあります。

## サンプル一覧

| やりたいこと | ツール | 実測の目安 | 解説記事 |
|---|---|---|---|
| Claude Codeでスクレイピングする | Claude Code × Bright Data | 仕組み作成 5〜10分 | [note](https://note.com/famous_ram5407/n/n3acae9a2c77a) |
| AIエージェントに最新Webデータを渡す（MCP） | Claude Code × Bright Data MCP | — | [note](https://note.com/famous_ram5407/n/nbbd0f6c3fd0a) |
| 商談前の企業リサーチを自動化 | Bright Data MCP | 約8分30秒 | [Qiita](https://qiita.com/bsteep1234/items/fb672b50d1e9f2a4cc93) / [note](https://note.com/famous_ram5407/n/n0899f52f5d7c) |
| 営業リストを自動で作る | Dify × SERP API | 1回 約1分 | [note](https://note.com/famous_ram5407/n/n765875757ccb) / [Difyワークフロー](dify/sales-list-linkedin.yml) |
| 営業リストを自動で作る（n8n版） | n8n × SERP API | — | [n8nワークフロー](n8n/sales-list-linkedin-serp.json) |
| SEO記事の構成案・本文を自動生成 | Dify × SERP API | 数十秒〜数分 | [初級](https://note.com/famous_ram5407/n/nbaf2a858b9ac) / [中級](https://note.com/famous_ram5407/n/n832e137d418a) |
| 相見積もり表を自動で作る | Claude Code × Bright Data CLI | 3品目 約14分 | [Qiita](https://qiita.com/bsteep1234/items/a089eb91209995da3547) / [note](https://note.com/famous_ram5407/n/nefbf9e73fa28) |
| Webサイトの更新を監視する社内AI | Claude Code × SERP API / Web Unlocker | 費用 約270円 | [Qiita](https://qiita.com/bsteep1234/items/c9fe0b2f85d5008adc5f) / [note](https://note.com/famous_ram5407/n/n420ae3f44896) |
| 社内RAGにWebの最新データを入れる | Scraper Studio × Claude Code | スクレイパー作成 約7分 | [Qiita](https://qiita.com/bsteep1234/items/ab260456d054d223fa4b) / [note](https://note.com/famous_ram5407/n/n28b5501b3c82) |
| LLMのトークンを削減する（HTML→JSON） | Scraper Studio | 約4.8万→88トークン（参考値） | [note](https://note.com/famous_ram5407/n/ne8fb98371150) |
| スクレイピングが止まる・0件になる原因と対策 | Scraper Studio（Self-Healing） | — | [止まる原因](https://note.com/famous_ram5407/n/nbd492680c202) / [403・0件](https://note.com/famous_ram5407/n/nef9a0d863680) |
| Bright Dataの料金を見積もる | — | 1,000ページ 1.50ドル（2026年11月） | [note](https://note.com/famous_ram5407/n/n2077dd6035c8) |

## ワークフローの使い方

- **Dify**：`dify/` の .yml を Dify の「DSLファイルをインポート」で読み込み、Bright Data プラグインのAPIキーを設定します。
- **n8n**：`n8n/` の .json を n8n の「Import from File」で読み込み、「Bright Data SERP APIで検索」ノードに Header Auth（`Authorization: Bearer <APIキー>`）を設定し、`zone` をご自身のSERPゾーン名に変更します。

## Difyテンプレート

- [Dify × Bright Data SEO記事生成ワークフロー](https://marketplace.dify.ai/template/tomo_lab/fb56a1dc-978c-40bf-aaeb-a0ba570b444a)
- [Dify × Bright Data テンプレート（その他）](https://marketplace.dify.ai/template/tomo_lab/a837d0f2-23bf-4382-875a-d463e58d6e0d)
- [Dify × Bright Data テンプレート（その他）](https://marketplace.dify.ai/template/tomo_lab/04414719-21c9-4acc-b956-fb9052834956)

## 資料・イベント

- ウェビナー資料「AIのリサーチ力をあげる方法」：[Speaker Deck](https://speakerdeck.com/omoriri/seminar-1119-small)
- イベントページ：[connpass](https://connpass.com/event/411387/)

## はじめ方

1. Bright Data のアカウントを作成する（[こちら](https://get.brightdata.com/74rkxh)）
2. 使いたいサンプルの記事を開き、手順どおりに API トークンやゾーンを設定する
3. APIキーはコードに直書きせず、環境変数や各ツールのシークレット管理に保存する

## 注意事項

- 収集は公開情報に限り、各サイトの利用規約・robots.txt を確認してください。日本では、情報解析のための利用は著作権法30条の4、公開されている個人情報の扱いは個人情報保護委員会のQ&Aが参考になります。社内で継続利用する前に法務へ確認すると安心です。
- 料金・無料枠は記事執筆時点の情報です。最新は Bright Data 公式の料金ページを確認してください。

## 作者

トモ（[株式会社B-Steep](https://b-steep.com/)）｜Bright Data・Claude Code・Difyの業務活用を検証・支援しています。
※B-SteepはBright Dataのアフィリエイトプログラムに参加しています。
