# 久喜ローンテニスクラブ掲示板（本番）

会員向けの掲示板の本番用リポジトリです。画面は GitHub Pages、データと処理は Google Apps Script（GAS）で動きます。

開発と動作確認は検証用リポジトリ（`kuki-lawn-tennis/notice-board-develop`）で行い、確認できた内容をこのリポジトリへ反映します。このリポジトリでは、直接コードを修正しません。

## フォルダ構成

| パス | 内容 |
| --- | --- |
| `index.html` / `style.css` / `manifest.json` / `images/` | GitHub Pages に公開する画面 |
| `gas/Code.js` / `gas/ApiBridge.html` | GASに反映するファイル |
| `.github/workflows/deploy.yml` | GASとGitHub Pagesへの自動反映 |

## 検証用リポジトリからの受け取り

検証用リポジトリのActionsで **Promote to production** を手動実行すると、次のファイルがこのリポジトリの `main` にコピーされます。

- `index.html`
- `style.css`
- `manifest.json`
- `gas/Code.js`
- `gas/ApiBridge.html`

`images/` と `.github/workflows/` はコピーされません。変更したときは、このリポジトリで手動更新してください。

## デプロイの流れ

`main` へのコピー（push）を受けて、`deploy.yml` が変更したファイルに応じて反映します。

1. `gas/` が変わった場合: GASへ `clasp push` と `clasp deploy` を実行します。
2. `index.html`、`style.css`、`manifest.json`、`images/` が変わった場合: GitHub Pages を公開します。
3. 両方が変わった場合: 1 が成功してから 2 を実行します。1 が失敗したときは、2 は実行しません。

Actionsの **Deploy** から手動実行すると、両方を反映します。

## 設定

**GitHub（Settings → Secrets and variables → Actions）**

| 種類 | 名前 | 内容 |
| --- | --- | --- |
| Secret | `CLASPRC_JSON` | `clasp login` でできる `~/.clasprc.json` の中身 |
| Secret | `GAS_SCRIPT_ID` | 本番のGASのスクリプトID |
| Secret | `GAS_DEPLOYMENT_ID` | 更新するウェブアプリのデプロイID |
| Variable | `GAS_WEB_APP_URL` | 本番のウェブアプリの `/exec` URL |

**GitHub Pages**: Settings → Pages → Source を **GitHub Actions** にします。

**GAS**: スクリプトプロパティの設定は、検証用リポジトリのREADMEを参照してください。
