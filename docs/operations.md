# chipcom.org 運用設定・判断メモ

`https://chipcom.org/` 全体（ルートおよび傘下サブサイト群）の Cloudflare・Google AdSense・Google Search Console の設定値と、その判断根拠をまとめたドキュメントです。  
※公開リポジトリのため、アカウントID・メールアドレス・具体的な収益額・個別ブロック企業名などのプライベート情報は記載しません。

---

## 1. Cloudflare（`chipcom.org` ゾーン）

### クローラー・Bot 対策

| 設定項目 | 現在の値 | 判断根拠・注意点 |
| :--- | :--- | :--- |
| **AI Crawl Control (`bot_management.ai_training`)** | **`disallow`**（`policy_only`） | **絶対に `block` にしない**。`block` にすると Cloudflare のマネージドルールにより正規の Googlebot・Bingbot・Applebot・`/ads.txt`・全 `sitemap.xml` が HTTP 403 でブロックされる。`disallow`（`bot_preference_sync_enabled: true`）を維持すれば、`robots.txt` の `Content-Signal` / `Disallow` で AI 学習拒否を示しつつ検索クローラーの巡回を守れる。 |
| **Bot Fight Mode (`fight_mode` / `enable_js`)** | **OFF** | 静的サイト（Workers Static Assets）のためオリジン負荷懸念がなく、無料版は WAF カスタムルールで個別バイパスできない。全 HTML への `/cdn-cgi/challenge-platform/scripts/jsd/main.js` 自動挿入と、Google（ASN `15169`）・SNS の OGP クローラー・計測ツールへの誤チャレンジを防ぐため OFF とする。 |

### SSL/TLS・リダイレクト・セキュリティヘッダー

| 設定項目 | 現在の値 | 判断根拠・注意点 |
| :--- | :--- | :--- |
| **SSL/TLS 暗号化モード** | **Full (Strict)** | 通信経路の厳格な証明書検証を維持するため。 |
| **Always Use HTTPS** | **ON** | HTTP アクセスを HTTPS に統一するため。 |
| **Minimum TLS Version** | **1.2** | 非推奨の TLS 1.0/1.1 を無効化（主要ブラウザ・クローラーすべて対応済み）。 |
| **HSTS** | **ON**（6ヶ月 / `nosniff`） | `max-age=15552000`。サブドメイン含めず（`includeSubDomains: false`）、`preload: false` で安全側運用。 |
| **`www` リダイレクト** | **301 → `https://chipcom.org`** | 動的リダイレクトルールで `www.chipcom.org` を apex へ正規化（クエリ文字列維持）。 |
| **セキュリティヘッダー変換ルール** | **ON** | `Referrer-Policy: strict-origin-when-cross-origin`、`Permissions-Policy: camera=(), microphone=(), geolocation=()`、`X-Content-Type-Options: nosniff` を全レスポンスに付与。 |

### パフォーマンス・HTML 書き換え・計測

| 設定項目 | 現在の値 | 判断根拠・注意点 |
| :--- | :--- | :--- |
| **Rocket Loader / Speed Brain / Auto Minify** | **OFF** | AdSense やサイト内 JS との競合・プリフェッチによる計測ズレを防ぐため OFF（HTML/CSS 圧縮は各 Hugo サイトのビルド時に `--minify` で実施）。 |
| **Hotlink Protection** | **OFF** | OGP 画像や検索エンジンの画像取得を阻害しないため OFF。 |
| **Replace insecure JS libraries** | **OFF** | 対象となるレガシー外部 CDN（`polyfill.io` 等）を使用しておらず、不要な HTML パース負荷を避けるため OFF。 |
| **Email Address Obfuscation** | **OFF** | ページ本文内に直書きメールアドレスを掲載していないため OFF。 |
| **Cloudflare Web Analytics** | **ON**（自動挿入） | Cookie レス・軽量で、実ユーザーベースの Core Web Vitals（LCP / INP / CLS）を確認できるため GA4 と併用。 |

---

## 2. Google AdSense

### 広告配信方式・Core Web Vitals 対策

| 設定項目 | 現在の値 | 判断根拠・注意点 |
| :--- | :--- | :--- |
| **自動広告（Auto Ads）** | **OFF** | 各サイト側で手動配置（記事上部・記事内・記事下部・PC サイドバー）を設計済み。手動広告と自動広告を併用すると広告過多・導線分断・CLS 悪化を招くため OFF。 |
| **自動最適化 / モバイル広告サイズ自動最適化** | **OFF** | レイアウト崩れや意図しない枠変更を避け、テンプレート側で一貫制御するため OFF。 |
| **記事上部広告の CLS 対策** | **CSS で最小高さ予約** | ファーストビュー付近（最初の `<h2>` 直前）の `.ad-unit--top ins.adsbygoogle` に最小高さ（PC `90px` / モバイル `100px`）を予約してレイアウトシフトを抑制。未配信（`data-ad-status="unfilled"`）時は CSS で枠ごと非表示にする。 |
| **`ads.txt`** | **`public/ads.txt` で配信** | ルート直下で一元管理し、AdSense 管理画面で「承認済み」であることを維持する。 |

### ブランド保護・プライバシー設定

| 設定項目 | 現在の値 | 判断根拠・注意点 |
| :--- | :--- | :--- |
| **デリケートなカテゴリ / 一般カテゴリ** | **不快・コンプレックス系を厳選ブロック** | ショッキングな画像や過度なコンプレックス煽り広告を抑えるため、直近の収益割合に影響がないことを確認した範囲で、センセーショナル・医薬品/サプリ・美容整形・減量・性と生殖に関する健康・一攫千金および健康/美容の該当サブカテゴリをブロック。一方でゲーム攻略サイトと親和性が高い漫画・ゲームアプリ広告等が含まれるカテゴリは収益影響を考慮して許可を維持。 |
| **広告レビューセンター** | **ON** | カテゴリブロックをすり抜ける不快広告を個別・広告主アカウント単位で止められるよう有効化。 |
| **販売者情報の公開設定 (`sellers.json`)** | **機密（Confidential）** | 個人運営のため、公開 JSON ファイルへの個人名露出を避けて機密を維持。 |
| **プライバシーとメッセージ** | **独自メッセージ 0 件** | 広告ブロック回復ポップアップ等は直帰率悪化につながるため未設定。欧州規制（GDPR）は Google の自動フォールバック設定のみ有効。 |

---

## 3. Google Search Console

- **プロパティ**: ドメインプロパティ（`chipcom.org`）で管理。
- **サイトマップ**: `https://chipcom.org/sitemapindex.xml` に加え、個別状況の把握のため主要サブサイトの `sitemap.xml` も個別登録。
- **取得エラー時の確認手順**:
  - URL 検査のライブテスト（HTTP 200）だけでは通常クローラーに対する 403 ブロックを見逃すことがある。
  - サイトマップが「取得できませんでした」になった場合は、必ず **サイトマップ詳細画面の HTTP ステータス** と **Cloudflare Security Events（Googlebot の ASN `15169` や `sitemap` 向け 403）** を確認する。

---

## 4. 主な変更履歴

| 日付 | 対象 | 変更内容・理由 |
| :--- | :--- | :--- |
| 2026-12-30 | Cloudflare | XREA から Cloudflare Workers Static Assets へ移行。SSL Strict・Always Use HTTPS・`www` 301 リダイレクト・Web Analytics を設定。 |
| 2027-01-01 | Cloudflare | HSTS（6ヶ月）およびセキュリティヘッダー変換ルールを追加。 |
| 2027-01-01 | Google AdSense | 不快・コンプレックス系広告の抑止を目的に、収益影響のない範囲でカテゴリブロックを設定し、広告レビューセンターを有効化。 |
| 2027-01-02 | Cloudflare | `bot_management.ai_training` を `block` → `disallow` に変更（Googlebot・全 `sitemap.xml`・`/ads.txt` への HTTP 403 を解消し、Search Console 全サイトマップの取得成功を確認）。 |
| 2027-01-02 | Cloudflare | Bot Fight Mode（`fight_mode` / `enable_js`）・`replace_insecure_js`・`email_obfuscation` を OFF、`min_tls_version` を `1.2` に変更。 |
| 2027-01-02 | 各サイト CSS | `.ad-unit--top ins.adsbygoogle` に最小高さを確保し、ファーストビューの CLS を抑制。 |
