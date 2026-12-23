# ESTIMATE プラグイン

使うには ESTIMATE のアカウントが必要です。

## Claude Code

```
claude plugin marketplace add https://github.com/trfzzrrg7fyk/x1ytytp54nann0md.git
claude plugin install sekisan@estimate
```

入れたあと、`/mcp` から `sekisan` にログインします。

## Claude の画面

プラグインの画面の「マーケットプレイスを追加」に `https://github.com/trfzzrrg7fyk/x1ytytp54nann0md` を貼ります。入れたあと、コネクタ `sekisan` にログインします。

同じプラグインをすでに入れている場合は、どちらか一方だけにしてください。

## 配管拾い（haikan）

管工事の図面から、配管の長さ・材質・口径・保温を拾うプラグインです。上と同じマーケットプレイスから入れます。

```
claude plugin install haikan@estimate
```

使うには接続先の URL が別に必要です。詳しくは [plugins/haikan/README.md](plugins/haikan/README.md) を見てください。
