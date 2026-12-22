# ミニマリストじゅん｜タイアップのご案内

YouTubeチャンネル「ミニマリストじゅん」の、企業さま向けのページです。

- ページ：`index.html`
- 数字：開いたとき、まず控えの数字（`data` ブランチの `snapshot.json`）をすぐに出し、裏で Google Apps Script（ウェブアプリ）から最新の数字を読んで差し替えます
- 控えの数字は、GitHub Actions（`.github/workflows/snapshot.yml`）が30分ごとに作り直します
- どちらも読めないときは、`data/snapshot.json` を表示します
