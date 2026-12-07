# ikegam1.com

モルック（Mölkky）のアプリの入口になる 1 枚もの。GitHub Pages で
`https://ikegam1.com/` に出している。

## 中身

| ファイル | |
|---|---|
| `index.html` | ページ本体。CSS も中に書いてある (外部依存なし) |
| `robots.txt` | sitemap の場所を示す |
| `sitemap.xml` | `/` の 1 件だけ |
| `CNAME` | GitHub Pages のカスタムドメイン (`ikegam1.com`) |

## なぜ作ったか

Search Console で score / live が **「登録済み 0」** のままだった
(2026-12-07)。原因のひとつが **根っこのドメインに何も無かったこと**。

サブドメイン (`easy-molkky-score` / `easy-molkky-live` /
`molkky-note`) はそれぞれ別サイトとして扱われることがあり、
互いにリンクも無かった。ここから各アプリへ張ることで、
**少なくとも孤立した状態ではなくなる**。

**外からのリンク (ストアの「ウェブサイト」欄など) ほど強くはない。**
同じドメインの中のリンクなので、票にはならない。それでも、
根っこに中身のあるページがあること自体は効く。

## DNS

GitHub Pages に向けるため、apex に A レコード 4 本。

```
ikegam1.com      A      185.199.108.153
ikegam1.com      A      185.199.109.153
ikegam1.com      A      185.199.110.153
ikegam1.com      A      185.199.111.153
www.ikegam1.com  CNAME  ikegam1.github.io.
```

AAAA を足すなら `2606:50c0:8000::153` 〜 `8003::153`。

## 直すとき

ビルドは無い。`index.html` を直して push すれば出る。
**アプリを増やしたら `sitemap.xml` ではなく `index.html` に節を足す**
(このサイト自体は 1 ページなので sitemap は増えない)。
