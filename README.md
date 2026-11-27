# renovate-config

komechan-rh の全リポジトリで共有する [Renovate](https://docs.renovatebot.com/) の設定（preset）です。

Mend Renovate app は、オンボーディング時に同じアカウント直下の `renovate-config` リポジトリにある `default.json` を見つけると、それを extends する設定を提案します。各リポジトリの `renovate.json` は次の1行だけにし、方針はこのリポジトリで一元管理します。

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["local>komechan-rh/renovate-config"]
}
```

## 方針（`default.json`）

| 設定 | 内容 |
|---|---|
| `config:recommended` | Renovate 公式の推奨設定。更新状況を一覧する Dependency Dashboard（Issue）も作られる |
| `:timezone(Asia/Tokyo)` + `schedule:earlyMondays` | 日本時間の月曜 0〜4 時にだけ更新 PR を作る |
| `group:allNonMajor` | minor / patch の更新を1つの PR にまとめる。major は依存ごとに個別の PR |
| `:automergeMinor` | minor / patch は、すべてのステータスチェックが通ったら自動マージする。major は手動 |
| `rangeStrategy: bump`（npm のみ） | 新しいバージョンが既存の範囲内でも、範囲の下限を上げる（例: `^1.0.0` → `^1.1.0`）。lockfile だけでなく `package.json` や pnpm の catalog の表記も最新に揃える。GitHub Actions の `node-version: 22` のような指定は固定しない |
| `minimumReleaseAge: 7 days` | 公開から7日経っていないバージョンは自動マージしない（問題のあるリリースや取り下げを踏みにくくする） |
| `platformAutomerge: false` | GitHub のネイティブ auto-merge は使わず、Renovate 自身がチェック通過を確認してからマージする。ブランチ保護を設定していないリポジトリでも、テスト前にマージされない |

CI（ステータスチェック）が無いリポジトリでは自動マージされません。Renovate は自分のチェック（`renovate/stability-days`）だけが緑の状態では自動マージしないため、PR は作られますが手動でマージする必要があります。
