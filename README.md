# 柏みらい法律事務所（架空）デモサイト

note記事「AIで士業サイトを自作する」のサンプルとして作成した、**架空の法律事務所**の静的サイトです。
実在の事務所・人物・住所・料金とは一切関係ありません。

- 純粋な静的サイト（HTML / CSS / 最小限のJS）。**ビルド不要**
- Cloudflare Pages でそのまま公開できます
- デモ公開中は誤認防止のため、全ページ `noindex` ＋ 冒頭に「架空デモ」バナーを表示しています

## フォルダ構成

```
index.html            トップ
lawyer.html           弁護士紹介
services.html         取扱業務（一覧）
service-souzoku.html  取扱業務：相続
service-rikon.html    取扱業務：離婚
service-kigyo.html    取扱業務：企業法務
fees.html             料金
access.html           アクセス
contact.html          お問い合わせ（フォームはデモのため送信されません）
privacy.html          プライバシーポリシー
404.html              404ページ
assets/style.css      共通スタイル
assets/favicon.svg    ファビコン（柏の葉モチーフ）
assets/og-image.png   OGP画像（1200x630）
sitemap.xml / robots.txt / _headers
```

## ローカルで確認する

ビルドは不要です。次のいずれかで表示できます。

```bash
python3 -m http.server 8000   # → http://localhost:8000
# または
npx serve .
```

`index.html` をブラウザで直接開いても表示できます。

## 公開手順（Claude Code に任せる場合のコピペ用依頼文）

```
このフォルダは公開準備済みの純静的サイトです（ビルド不要）。以下を実行してください。

1. git リポジトリを初期化し、全ファイルをコミットする
2. GitHub に公開リポジトリ kashiwa-mirai-law を作成して push する
   （gh CLI を使用。未認証なら gh auth login の手順を案内して）
3. 次のどちらかで Cloudflare Pages に公開する
   A. npx wrangler pages deploy . --project-name=kashiwa-mirai-law
      （未認証なら npx wrangler login を案内して。ブラウザでの認証は私が行う）
   B. Cloudflare ダッシュボードで GitHub 連携する場合は、接続手順を一覧で示して案内する
4. 公開URL（https://xxxx.pages.dev）を報告する
```

## Cloudflare Pages のビルド設定（GitHub連携の場合）

| 項目 | 設定値 |
|---|---|
| Framework preset | None |
| Build command | （空欄） |
| Build output directory | `/` |

## サイトの更新方法

「初回相談料を5,500円から11,000円に変更して」のように Claude Code へ依頼し、
差分を確認して push すれば、Cloudflare Pages が自動で再デプロイします。

## デモ → 実際の事務所サイトに転用するときのチェックリスト

- [ ] 全HTMLの `<meta name="robots" content="noindex">` の行を削除（コメントで場所を明示してあります）
- [ ] デモ注記バナー（`.demo-note`）と本文中の「架空」「デモ」「サンプル」表記を削除
- [ ] 事務所名・住所・電話番号・メールアドレス・受付時間を実際の情報に差し替え
- [ ] 経歴（lawyer.html）を**事実のみ**で記載する（AIに補完させない）
- [ ] 料金（fees.html）を実際の報酬基準に差し替え
- [ ] アクセスの地図プレースホルダーを、実際の事務所のGoogleマップ埋め込みに差し替え
- [ ] フォームの送信先を設定（メール転送サービス／Cloudflare Workers 等）
- [ ] `canonical`・`sitemap.xml`・`robots.txt` のドメインを独自ドメインに変更
- [ ] `assets/og-image.png` を実際の事務所名で作り直し
- [ ] 所属弁護士会・日弁連の業務広告規程を確認し、文言を最終チェック（誇大・比較・断定表現がないか）
- [ ] プライバシーポリシーの内容を事務所の運用に合わせて確認
- [ ] 公開後：Search Console／Google Business Profile／独自ドメインメールを設定

## 補足

- Cloudflare Registrar では `.jp` ドメインを取得できません。国内レジストラで取得し、
  ネームサーバーを Cloudflare に向ける構成にします（note記事本文を参照）。
