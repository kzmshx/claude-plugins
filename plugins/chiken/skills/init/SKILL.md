---
name: init
description: chiken のデータフォルダを新しく作る - 置き場所と題を決め、雛形を作り、コンテキスト（組織・プロジェクト）と領域を聞いて areas.md に書き、点検と書き出しまで通す
allowed-tools: Read, Write, Edit, Bash
argument-hint: "[<フォルダ>]"
---

# chiken のデータフォルダを作る

[chiken](https://github.com/kzmshx/chiken) は、知見・課題・アクションを Markdown のフォルダ（データフォルダ）に置き、つながりをたどれる地図を 1 枚の HTML に書き出す CLI。構造は [data-layout.md](https://github.com/kzmshx/chiken/blob/main/docs/data-layout.md)、語の意味は [glossary.md](https://github.com/kzmshx/chiken/blob/main/docs/glossary.md) にある。

## ステップ 0: CLI を用意する

- `chiken --version` が動くかを見る。動かないか 0.2 より古ければ、以下の `chiken` を `npx -y @kzmshx/chiken@^0.2` に読み替える。よく使うなら `npm install -g @kzmshx/chiken` を勧める（Node 22 以上）。このスキルは 0.2 系の CLI に合わせてある
- 命令の使い方は `chiken <名詞> <動詞> --help`。結果は `--json` で読み、`ok` と `error.code` で判断する

## ステップ 1: 置き場所と題を決める

- 置き場所を聞く。引数があればそれを使う。git で管理するフォルダや、同期しているノートのフォルダの中でもよい
- 題（地図の名前）を聞く。決まらなければ `chiken` のままでよい
- `chiken init <フォルダ> --title <題>` で雛形を作る。すでに `chiken.yaml` があれば止まるので、そのときは作らずに既存のフォルダを使う

## ステップ 2: コンテキストと領域を決める

`areas.md` の frontmatter に書く。雛形にはコンテキスト `main` と領域 `general` が 1 つずつ入っている。

- **コンテキスト** : 課題が属する組織やプロジェクト（勤め先、チーム、個人の開発など）。1 つのデータフォルダに複数置ける。ID は英小文字の短い名前
- **領域** : 課題の分類（アーキテクチャ、データベース、リリース、組織など）。どれかのコンテキストに属する。並びの順が画面の並びと色の順になる
- 利用者に、いま向き合っている課題をいくつか挙げてもらい、それを分ける軸として領域を 3〜6 個提案する。決めるのは利用者
- 決まったら `areas.md` を書き直す。雛形の `main`・`general` は、使わなければ消す。後から領域を足すときは `chiken area add --id … --name … --sum … --context …`
- 本文の見出しを英語など別の言葉で書きたいときは、`chiken.yaml` の `sections` に書く（data-layout.md の「設定」）

## ステップ 3: 最初の課題を足す（任意）

利用者が挙げた課題を、`chiken problem add --name <名前> --area <領域> --now <今の状態> --origin self` で足す。

- 名前は「〜したい」「〜で困っている」の形にする。「〜する方法」のような、やり方の形にしない
- `--now` は今の状態をカンマ区切りで書く。利用者の言葉をそのまま使い、言い換えない
- 利用者が出したものは `--origin self`、AI が補ったものは `--origin ai`（省けない）

## ステップ 4: 点検して書き出す

1. `chiken --root <フォルダ> check` を流す。エラーがあれば直す
2. `chiken --root <フォルダ> build` で `exports/all.html` に書き出し、開き方を伝える
3. 利用者に、データフォルダ固有の決まり（CLI の呼び方、メモの引き方、見せたくないものの扱い）があれば、データフォルダの `AGENTS.md` に書けることを伝える。`/chiken:ingest` はそれを読む
4. 次にやること: 知見の取り込みは `/chiken:ingest`。人に配る地図を作るときは、`chiken.yaml` の `exports` にエクスポートを足し、見せたくないものに `groups: [private]` を付けて `exclude: [private]` で外す（data-layout.md の「設定」）
