---
name: daily
description: このリポの毎日の確認。依存と本番の Bun の脆弱性を見て、あれば直して確かめ、本番に出すところまで進める。「daily」「デイリー」「脆弱性を見て」などと言われたとき、または `/daily` で発火する。
---

# daily

## 1. 脆弱性を見る

GitHub のアラートは `bun.lock` の中を見ないので、アラートが 0 件でも脆弱性が無いとは扱わない。次を全部見る。取れなかった物（403・通信の失敗）は当たりなしと扱わず、報告する。

- `bun audit`
- `gh api --paginate "repos/mohhh-ok/ai-30-countdown/dependabot/alerts?state=open"`
- Bun 本体の勧告。下の 2 つの版が、当たる範囲（3 列目）に入っていないかを見る。`bun audit` には出ない

```bash
gh api --paginate "repos/oven-sh/bun/security-advisories" --jq '.[] | [.ghsa_id, .severity, (.vulnerabilities[] | .vulnerable_version_range, .patched_versions), .summary] | @tsv'
grep '^FROM oven/bun' Dockerfile   # イメージの Bun
bun why bun                        # node_modules の Bun（bun-plugin-tailwind の peer で入る）
```

本番では、この 2 つの Bun の両方が動く。2 つの版が違っていたら、当たりが無くても 2 でそろえる。

当たりが無く、2 つの Bun の版も同じなら、2〜4 は飛ばす。

## 2. 直す

1. 上げる前に「確かめ」を流して結果を取る
2. 当たったパッケージだけを上げる。先に `bun audit fix --dry-run` で中身を見る。親の指定で止まる物は `bun why <パッケージ>` で親を見て、親を上げる
   - Bun は、イメージの物と node_modules の物を必ず同じ版に上げる。`bun run start` はイメージの Bun で始まるが、その中の `bun` は node_modules の物になることがあり、サーバーがそちらで動く。片方だけ上げると、脆弱な版が本番に残るか、確かめていない版で動く
   - 先に `bun update bun` で node_modules の Bun を上げ（`package.json` は変わらない）、`bun why bun` に出た版を `Dockerfile` の `FROM oven/bun:<版>` に書く
   - `Dockerfile` の Claude Code CLI の版は、動作を確かめて固定した物なので一緒に上げない
3. lock の差分を読む。同じパッケージの版が新しく分かれていないか、組で使う物の片方だけが上がっていないか（`react` と `react-dom`、`drizzle-orm` と `drizzle-kit`、`three` と `@types/three`）を見る
4. 直せない物（修正版が無い・親が古い版に固定している・メジャーを上げると壊れる）は、下の表に足す
5. 「確かめ」と 1 をもう一度流す

### 直せないと確かめた物

今は無い。

| 物 | 理由（勧告の URL を付ける） | 確かめ方 |
|---|---|---|

## 3. 確かめ

テストとビルドのコマンドは無い（画面は起動したサーバーが組み立てる）。LLM は呼ばない。

- 型: `bunx --package typescript@5.9.3 tsc --noEmit`
- 起動: 本番の DB の写しを使い、本番と同じ `bun run start` の形で起動する。ポートは 5566 に決まっているので、先に空いているかを見る

  ```bash
  DB_PATH=<写し> node_modules/.bin/bun --bun run db:push
  NODE_ENV=production WORKER_AUTOSTART=0 DB_PATH=<写し> node_modules/.bin/bun run start
  ```

  - 写しは `railway volume files --volume ai-30-countdown-volume download /world.db <保存先>` で取る。`world.db-wal` が空でなければ一緒に取る
  - `node_modules/.bin/bun` で始めるのは、ローカルに入っている Bun の版が本番と違うことがあるため
  - `db:push` を先に `--bun` で流すのは、本番のイメージに node が無く、`drizzle-kit` も Bun で動くため。付けないと、node のあるローカルでは node で動く
- DB: 本番では起動のたびに `drizzle-kit push --force` がボリュームの `/app/data/world.db` に流れる。上の `db:push` の出力に `Using 'bun' driver` と `No changes detected` が出ることと、`db:push` の前と起動の後で、全部の表の行が同じことを見る
- 画面: `/api/state` が 200 を返し、headless のブラウザで、ホームに物語が出ることと、右上の「第 N 回帰」で過去の回帰を選んで読めることを見る。コンソールにエラーが無いことも見る。`claude` の無い環境では「Claude Code に接続できません」と出るが、画面の確かめには関わらない
- Bun を上げたとき: CSS も Bun が組み立てるので、上げる前と後のスクショを並べて見た目が同じことを見る。「大禍の日」の札の点滅と、場面に舞う粒の位置は、撮るたびに変わる
- 終わったら、5566 で待ち受けているプロセスに SIGTERM を送って止める。`bun run start` の側に送ると、サーバーが残る

## 4. 出し方

- コミットして `push` スキルで `main` に push する。Railway が `main` の push から本番に出す
- `gh api "repos/mohhh-ok/ai-30-countdown/deployments?per_page=1"` の `sha` が push した commit になり、その `statuses_url` の状態が `success` になるまで見る
- https://ai-30-countdown.up.railway.app/api/state が 200 を返し、出す前と同じ回帰・日付のままであることを見る

## 5. 報告

直した物・本番に出たか・直せない物の変化だけを報告する。当たりも変化も無い日は「脆弱性なし」の 1 行にする。
