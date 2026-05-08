---
theme: default
title: aegis-cli — 依存パッケージのサプライチェーンセキュリティ
highlighter: shiki
lineNumbers: false
transition: slide-left
mdc: true
---

# aegis-cli

**依存パッケージのサプライチェーンセキュリティ**

`npm install` や `pip install` の前に、<br>
パッケージの**中身**を自動でスキャンしてリスクを可視化する CLI ツール

<div class="absolute bottom-4 text-xs text-gray-400">次は：なぜパッケージは危険なのか →</div>

---

# 問題：パッケージは信頼できるか？

`npm install` するだけで、**見知らぬ人のコードがフルアクセスで動く**

<v-clicks>

- 📦 **event-stream (2018)** — postinstall で Bitcoin ウォレットを抜き取り
- 🔑 **ua-parser-js (2021)** — preinstall でクリプトマイナーを仕込む
- 🐍 **colourama (PyPI)** — `colorama` のタイポスクワット、1000万DL超
- 🦀 **rustdecimal** — `rust_decimal` の偽物、GitLab トークンを外部送信
- 🔓 **xz-utils (2024)** — ビルド依存にバックドア、2年以上検知されず

</v-clicks>

<v-click>

既存ツールは **既知CVEしか見ない**。aegis は **挙動パターン** を見る。

</v-click>

<div class="absolute bottom-4 text-xs text-gray-400">次は：aegis でできること →</div>

---

# aegis でできること

<v-clicks>

- 🔍 **ロックファイル解析** — npm / PyPI / Go / Rust / Ruby など9エコシステム対応
- 🌳 **AST スキャン** — tree-sitter で各パッケージのソースを静的解析
- ⚡ **挙動検出** — シェル実行、ネット通信、難読化コード、怪しいURLなど
- 🛡️ **CVE 照合** — OSV.dev に一括クエリ、認証不要
- 🚦 **CI ゲート** — 閾値以上の検出で exit 1、パイプラインをブロック

</v-clicks>

<div class="absolute bottom-4 text-xs text-gray-400">次は：デモ — スナップショット保存 →</div>

---

# デモ① スナップショット保存

```sh
cd my-node-project

# ロックファイルを解析して aegis.lock を書き出す
aegis snapshot save
```

```
[aegis] saved 41 deps → ./aegis.lock
```

```sh
# 各パッケージをダウンロード → AST スキャン + CVE 照合
aegis snapshot enrich
```

```
[aegis] [1/41] analyzing lodash
[aegis] [2/41] analyzing axios
...
[aegis] enriched 41 deps
```

<div class="absolute bottom-4 text-xs text-gray-400">次は：結果を確認する →</div>

---

# デモ② 結果を見る

```sh
aegis snapshot show --all
```

```
ECO  NAME          VERSION  DIRECT  CAPS                      ADVISORIES
npm  lodash        4.17.21  ✓       2                         1 (medium)
npm  axios         1.6.0    ✓       3 [unused]
npm  ua-parser-js  0.7.29   ✓       install-hook-suspicious
```

- **ECO** — エコシステム（npm / PyPI など）
- **DIRECT** — 自分のコードから直接使っているか
- **CAPS** — 検出されたリスク行動の数やラベル
- **ADVISORIES** — 既知CVEの件数と深刻度


<v-clicks>

- **`[unused]`** — ロックファイルにあるがソースからインポートされていない
- **`install-hook-suspicious`** — postinstall が `curl | bash` などを実行
- **`install-hook-suspicious`** で **`verdict=block`** → CI が自動ブロック

</v-clicks>

<div class="absolute bottom-4 text-xs text-gray-400">次は：CI ゲートでパイプラインを止める →</div>

---

# デモ③ CI ゲート

```sh
aegis ci --fail-on=block
```

```
[aegis] ✗ ua-parser-js@0.7.29  (direct)
        └─ verdict=block  risk=70
           + install-hook-suspicious — preinstall が curl|sh を実行 (+70)

[aegis] FAIL — 1 blocked • 2 review • 38 safe
```

<v-click>

```sh
# 間違えて検出されたパッケージを理由を書いて許可リストに追加
aegis allowlist add esbuild --capability=shell-spawn \
  --reason="ビルドツールなのでシェル実行はわざとやっている"
```

</v-click>

<div class="absolute bottom-4 text-xs text-gray-400">次は：使っていない依存のノイズを減らす →</div>

---

# 到達可能性 — ノイズを削減する

CVE の大半は**実際には使われていない間接パッケージ**（依存の依存）に起因する

<v-click>

```sh
aegis snapshot show --all

ECO  NAME    VERSION  CAPS   ADVISORIES
npm  lodash  4.17.21  2      1 (medium)   ← インポートあり
npm  axios   1.6.0    3      —  [unused]  ← インポートなし（ノイズ）
npm  zod     3.22.0   1                   ← インポートあり
```

</v-click>

<v-click>

```sh
# 未使用の依存を非表示
aegis snapshot show --all --used-only

# CI でも未使用依存のリスクを降格（オプトイン）
AEGIS_UNUSED_SUPPRESS=1 aegis ci --fail-on=block
```

</v-click>

<v-click>

**aegis-cli 自身で計測: 41依存中 5つが Used、36つが Unused — ノイズ 88% 削減**

</v-click>

<div class="absolute bottom-4 text-xs text-gray-400">次は：どうやって検出しているか →</div>

---

# 検出の仕組み

| 検出器 | 検出内容 |
|---|---|
| AST スキャナー | `shell-spawn`, `net-egress`, `dynamic-eval`, `binary-dropper` など |
| インストールフック | `curl\|sh`, `wget\|bash`, base64 パイプ、読み解きにくい postinstall |
| 読み解きにくいコード | `eval(atob(...))`, Ruby `eval(Net::HTTP.get(...))` など |
| 怪しい URL | Pastebin, Discord Webhook, Telegram Bot, ngrok など |
| 名前を似せた偽パッケージ | Levenshtein ≤ 2、npm / PyPI / crates.io 上位1000件と比較 |
| 管理者の乗っ取り | 新規公開 + 長期間隔 + 低DL数の組み合わせ |
| 既知CVE | OSV.dev 一括クエリ（9エコシステム、認証不要） |

<div class="absolute bottom-4 text-xs text-gray-400">次は：使い方 →</div>

---

# 使い方

**プレコミットフック**
```sh
aegis hook install
```

**GitHub Actions**
```yaml
- run: |
    aegis snapshot save
    aegis snapshot enrich
    aegis ci --fail-on=block
```

**単体パッケージ調査**
```sh
aegis analyze ua-parser-js@0.7.29 --evidence
```

<div class="absolute bottom-4 text-xs text-gray-400">次は：今後のロードマップ →</div>

---

# 今後のロードマップ

<v-clicks>

- 🔗 **`aegis pipe bash`** — `curl url | aegis pipe bash` で実行前スクリプトをスキャン
- 📋 **ライセンス検出** — 商用プロジェクトへの GPL ライセンス混入を検知
- 🏆 **OpenSSF スコアカード** — 依存パッケージのサプライチェーン健全性スコア
- 📊 **SARIF 出力** — GitHub PR にインライン表示

</v-clicks>

<div class="absolute bottom-4 text-xs text-gray-400">次は：さっそく試してみよう →</div>

---
layout: center
---

# まずは試してみてください

```sh
go install github.com/qwexvf/aegis-cli/cmd/aegis@latest

cd your-project
aegis snapshot save
aegis snapshot enrich
aegis snapshot show --all
```

**github.com/qwexvf/aegis-cli**

<div class="absolute bottom-4 text-xs text-gray-400">次は：Q&A →</div>

---
layout: center
---

# Q&A
