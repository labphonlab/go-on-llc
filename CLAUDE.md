# CLAUDE.md — goonresearch-web

このリポジトリで作業するときの前提・規約・タスク。Claude Code はまずこれを読むこと。

## プロジェクト概要

言叢出版（げんそう しゅっぱん）の公式サイト。運営は石原　健の個人事業（屋号：言叢出版、2026-11-16 決定。旧称「語音研究所」）。英語名は未定のため、英語ページでも「言叢出版」と日本語表記のまま書く（`src/i18n/index.ts` の TODO 参照。英語名を勝手に作らない）。静的ページを主体とし、音声学のインタラクティブ部品だけを React の island として埋め込む。将来はバックエンド（`api.goonresearch.jp` の別サーバ）を `fetch()` で呼ぶ構成に拡張する。

## 技術スタック（バージョンは package-lock.json で固定）

- Astro 7（出力は static。MPA なので各ページが実HTML→SEO良好・ディープリンク404が起きない）
- React 19 + @astrojs/react 6（島のみ。サイト全体をSPA化しない）
- Tailwind CSS v4.3 ＋ `@tailwindcss/vite`
- Node.js 20.19+ / 22.12+

## 重要な決定（破らないこと）

- **Tailwind は `@tailwindcss/vite` プラグイン方式**。古い `@astrojs/tailwind` 統合や `tailwind.config.js` は使わない。設定は `src/styles/global.css` の `@theme` に CSS-first で書く。
- **インタラクティブ化は island に限定**。`.astro` から `.tsx` を読み、`client:visible`（基本）/ `client:load` / `client:idle` で水和。ページ全体を React 化しない。
- **デプロイは GitHub Actions 一本**（`.github/workflows/deploy.yml`：`withastro/action@v6` → `actions/deploy-pages@v4`）。ブランチ公開方式と混在させない（CNAME 消失事故の原因）。Pages の build_type は `workflow`。
- **配信先はDNSから自動判定する**。`deploy.yml` が `goonresearch.jp` の A レコードを見て、GitHub Pages を向いていれば独自ドメイン向け（CNAME 同梱）、向いていなければプロジェクトURL向け（CNAME 除去）でビルドする。名前解決しないまま CNAME を置くとサイトごと到達不能になるため、この判定を人手に委ねない。
- **公開URLは `https://goonresearch.jp/`**（2026-08-19開通）。A 4本＋`www` CNAME をお名前.comに登録、Pages側の custom domain と Enforce HTTPS を設定済み。**MX（ImprovMX）とSPFのTXTは同じゾーンに同居している。DNSを触るときは消さないこと**——消すと `info@goonresearch.jp` が止まる。
- **独自ドメインは2か所で管理**：`public/CNAME` と `astro.config.mjs` の `site`。変更時は両方直す。現在は `goonresearch.jp`。
- **内部リンクは必ず `u()`（`src/lib/url.ts`）を通す**。素の `/about` はプロジェクトパス公開（`/go-on-llc/`）で404になる。`astro.config.mjs` は `SITE_URL` / `SITE_BASE` 環境変数で2通りのデプロイ先に対応する。
- **掲載プロダクト・公開データの真実源は `src/data/catalog.ts`**。index / products / tools / support はここを読む。状態変更は1か所だけ直す。`status` は `released`（今すぐ入手できる）と `development`（未公開）の2値で、開発中のものを「公開中」と書かない。
- **未完成・開発途中のものは公開しない**。まだ無い機能・ツール・刊行物の予告（「今後追加予定」「準備しています」）を書かないだけでなく、開発中の製品そのものをサイトに出さない。`catalog.ts` の `status: "development"` の項目はどのページからもレンダリングしていない（公開待ちの控え）。
- **アプリが参照するURLは変えない**。SpeechLab のバイナリは設定画面から `https://goonresearch.jp/privacy/` と `https://goonresearch.jp/speechlab/` を開く。提出済みのため、サイト側をアプリに合わせる（逆はしない）。`/privacy` はプライバシーポリシーの正典ページ、`/speechlab` はアプリのサポートページ。
- **アプリごとのサポートページ**は `/speechlab` `/gotan-ko` `/hanbun` `/osaat-en`。App Store のサポートURLがここを指すので、**パスは変えない**。中身は `src/components/AppSupport.astro` が共通で描画し、文面は `src/i18n/pages.ts`（`satisfies AppSupportCopy`）に置く。冒頭に開発中である旨を明記したうえで公開している（ナビには置かず、`/products` と `/support` の開発中一覧から辿る）。増やすときは pages.ts に文面を足し、薄いページを1枚作り、`catalog.ts` の `supportPath` とサイトマップに登録する。
- **書籍は刊行を確認したものだけ載せる**。`bookAreas` に追加してよいのは、KDPの「出版されました」通知かストアの掲載で刊行を確認できたものだけ。原稿があるだけ・刊行準備中のものを「出版しています」と並べると景品表示法の優良誤認にあたりうる（2026-08-18に21点→実際に刊行済みの7点へ訂正した）。
- **ソフトウェアはサイトから配布しない**。`catalog.ts` の `tools` は内容の紹介にとどめ、入手先へのリンクを持たせない。利用希望は問い合わせで受ける。書籍も同様に分野別の紹介のみで、販売リンクは置かない。
- **手書きCSSは必ず `@layer base` / `@layer components` に入れる**。レイヤー外に書くと、レイヤー内の Tailwind ユーティリティを常に上書きしてしまい、`<a>` に `text-muted` や `text-paper` を当てても効かなくなる（実際にこれで問い合わせボタンの文字が消えた）。
- **日英2言語**。日本語が既定（`/`）、英語は `/en/`。ページは `src/pages/[...lang]/` の1ファイルで両言語を生成する（`getStaticPaths = localePaths`）。テンプレートを言語ごとに複製しない。
- **利用者に見える文字列は必ず `L`（`{ja, en}`）で持ち、`t(value, lang)` で取り出す**。本文は `src/i18n/pages.ts`、UI語彙は `src/i18n/index.ts`、掲載物は `src/data/catalog.ts`。`.astro` に生の文言を書かない。
- **内部リンクは `u(path, lang)`**。`path` は言語プレフィックスを含まないルート（`/products`）を渡す。`BaseLayout` にも同じ `path` を渡すと canonical・hreflang・言語切り替えが揃う。
- アクセシビリティの床（キーボードフォーカス可視・`prefers-reduced-motion` 尊重・スキップリンク）を維持。

## デザイントークン（`src/styles/global.css` の `@theme`）

- 色：`ink #16181d` / `paper #fbfbf8` / `teal #0e7c6b` / `teal-700 #0a5d50` / `amber #d98a2b`（差し色は控えめに）/ `line #e6e5df` / `muted #6a6e76`
- フォント：display=Newsreader、body=Noto Sans JP、**ipa=Gentium Plus（音声表記の署名フォント。`.ipa` クラス）**、mono=system
- 署名要素：ホームの見出しに屋号「言叢出版」と読み（げんそう しゅっぱん）を出す。派手な装飾は増やさない。

## ディレクトリ

```
src/pages/[...lang]/   index / products / books / research / support / about / legal
                       contact/index.astro, contact/thanks.astro
                       lang=undefined → 日本語（/products）、lang="en" → 英語（/en/products）
src/pages/      404.astro（1枚だけなので日英併記）
                sitemap.xml.ts, robots.txt.ts（動的生成のエンドポイント）
src/i18n/       index.ts（Lang・t・localePaths・UI語彙）, pages.ts（ページ本文の対訳）
src/layouts/    BaseLayout.astro（head・OGP・JSON-LD・hreflang・Header/Footer）
src/components/ Header.astro（言語切り替え込み）, Footer.astro, PageHeader.astro
src/components/islands/  SupportForm.tsx（問い合わせ）
                         VowelChart.tsx, Spectrogram.tsx（現在どこからも読んでいない）
src/data/       catalog.ts（tools / inDevelopment / datasets / bookAreas の真実源）
src/lib/        url.ts（base・言語対応の内部リンク u(path, lang)）
scripts/        build_og.py, check-links.mjs, health-check.mjs
public/         CNAME, favicon.svg, og.png
```

## 言語を1つ足すとき

1. `src/i18n/index.ts` の `LANGS` に足す。
2. `L` 型の全定義（`i18n/pages.ts`・`data/catalog.ts`）に対訳を足す。型が通らない箇所が漏れになる。
3. `localePaths()` にルートを足す。ページ側の変更は不要。

## レイアウト（PC / タブレット / スマホ）

- **器は `.container-page`（64rem）と `.container-prose`（48rem）**。左右余白は 1.25rem → 2rem（640px〜）→ 2.5rem（1024px〜）と広がる。`mx-auto max-w-* px-5` を素で書かない。
- **段組の切り替えは `md`（768px）以降**。`sm`（640px）で3列にすると和文の見出しが不自然に折れる。カードは `md:grid-cols-2 lg:grid-cols-3`、出版の2段組は `lg:` から。
- **ヘッダーは `md` 未満で `<details>` に畳む**。6項目＋言語切り替えを横に並べると、スマホで3行（171px）になり sticky が画面の2割を占めていた。開閉はJS不要。実高さは `--header-h` に流し、`scroll-padding-top` がそれを見てアンカーの着地位置を合わせる。
- **見出しは固定級数でなく変数**：`--text-page-title` / `--text-section-title` / `--text-hero` / `--text-lead`。和文の長い題（特商法など）は固定 `text-4xl` だとスマホで4行になる。
- **本文の行長を 800px 以下に保つ**。英語は同じ幅で文字数が和文の倍近くになるため、`max-w-2xl` / `max-w-3xl` を付ける。カード内の段落は特に伸びやすい。
- **タップ標的は 40px 以上**。フッターのリンクは行の高さしかなく小さかったので `py-2` を持たせている。
- 崩れの検査はブラウザで機械的に回せる（iframe に各ページを読み込み、`scrollWidth > clientWidth` と、はみ出し要素と、幅800px超の段落と、高さ40px未満のリンクを数える）。全ページ×375/768/1280 で0件を保つ。

## タイポグラフィ

- 本文は 17px（`--text-base`）。和文は欧文より小さく見えるため Tailwind 既定より一段大きい。副次テキストも `text-sm`（15px）までにとどめ、説明文を 14px に落とさない。
- 見出しは `palt` で詰めたうえで `letter-spacing: 0.015em` を戻す。本文にも 0.012em の浅いトラッキング。
- **フォントは自己ホスト**（`public/fonts` ＋ `global.css` の `@font-face`）。外部CDNを使わない——閲覧のたびに接続元の情報が第三者へ渡るのを避けるため（Google Fonts の外部読み込みはEUで争点になっている）。欧文の Newsreader（可変フォント1本で400–600）と、音声表記の Gentium Plus のみを配信し、latin と latin-ext に絞って計284KB。IPA拡張（U+0250–02AF）と修飾文字（ˈ ː）は latin-ext のレンジに入る。
- **和文は端末のフォントにまかせる**（ヒラギノ→游→Noto の順）。CJKを配ると数MBになるため。macOS では従来とほぼ同じ見た目になる。
- 主要ボタンは墨色（`bg-ink` / `text-paper`）。teal・amber は島の中と注記に限る。

## コマンド

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # dist/ に静的生成（変更後は必ず通す）
npm run preview

# GitHub Pages のプロジェクトパスで確認する場合（独自ドメイン未開通時）
SITE_URL=https://labphonlab.github.io SITE_BASE=/go-on-llc/ npm run build

python3 scripts/build_og.py   # OGP画像を作り直す（macOSのシステムフォントを使用）
```

## 既存の実コンテンツ（勝手に変えない）

- 運営者：石原　健（個人事業主・屋号 言叢出版）。**住所・電話番号はサイトに載せない**——特商法の表記で「請求があれば遅滞なく開示」と定めた経路（`/legal`）に一本化してあるので、about や JSON-LD へ書き戻さないこと。
- **法人表記を復活させない**。以前の法人は清算済み。その法人名や「合同会社」「LLC」など会社の種類を示す語は、会社でない者が名乗ると誤認を招くため、サイトにも文書にも書かない。一人称は「当方」。
- お問い合わせ：`src/pages/contact.astro` は Formspree `https://formspree.io/f/mvgeylky` に POST
- 特商法（簡易）・プライバシー（要約）は `src/pages/legal.astro`

## 今後のタスク（着手順の目安）

3. IPA子音チャート（pulmonic）を island 化。
4. フォルマント分析ツール。
5. プロダクトが App Store で公開されたら `src/data/catalog.ts` の `status` を `released` にし、ストアURLを `links` に追加する。
6. 決済・ログインが必要になった段階でバックエンド（`api.goonresearch.jp`）を分離。

## 自動化

- `.github/workflows/ci.yml` — main 以外への push と PR で、2通りの配信先どちらでもビルドが通り、リンクが切れていないことを確かめる。
- `.github/workflows/deploy.yml` — main への push で本番へ自動デプロイ。配信先はDNSから自動判定する。
- `.github/workflows/monitor.yml` — 毎日 07:00 JST に公開中のサイトを外から確認する。全ページの200確認・外部リンクの生存確認を行い、異常があれば `site-monitor` ラベルの Issue を立て、復旧したら自動でクローズする。あわせてDNSの開通を検出したら deploy を起動し、独自ドメインへ自動で切り替える。
- 問い合わせの受付そのものも自動化してある。`SupportForm.tsx` が用件に応じて項目を出し分け、動作環境を `navigator` から自動入力し、件名（`_subject`）を用件と製品から組み立てる。受信箱の時点で仕分けでき、再現手順が揃った状態で届く。サポートページのFAQは絞り込み付きで、`/support#purchase` のような直リンクでその項目が開く。
- 手元で同じ検査を回す:

```bash
npm run build && node scripts/check-links.mjs              # 内部リンク
node scripts/check-links.mjs --external                    # 外部リンクも
LIVE_URL=https://labphonlab.github.io/go-on-llc/ node scripts/health-check.mjs
```

## 作業規約

- 変更後は `npm run build` と `node scripts/check-links.mjs` を通してから完了とする。
- 依存を増やすときは island 内に閉じ込め、トップレベルJSを増やさない。
- 大きめの変更は小さいコミットに分け、コミットメッセージは日本語可。
