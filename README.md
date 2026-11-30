<p align="center"><img src="docs/images/banner.png" alt="Reports.Web for Rust" width="100%"></p>

# Reports.Web — Rust サンプル

[![crates.io](https://img.shields.io/crates/v/reports-web?label=crates.io%20reports-web)](https://crates.io/crates/reports-web)
[![engine](https://img.shields.io/badge/docker-ghcr.io%2Freportsweb%2Fengine-2563eb)](https://github.com/ReportsWeb/engine)
[![Live demo](https://img.shields.io/badge/demo-www.pao.ac-ffd166)](https://www.pao.ac/demo/reports.web/samples/rust/)

**Reports.Web** は、ブラウザで帳票をデザインし、いろいろな言語から PDF を作る帳票ツールです。このリポジトリは、**Rust** から使うサンプル（製品の配布 ZIP に入っているもの）です。

請求書・見積書・納品書・宛名ラベル・名刺など、日本の業務帳票をそのまま作れます。帳票のレイアウトはブラウザのデザイナーで作り、アプリは値を入れて「印刷データ（PREPEJ）」を作るだけです。描画は C++ WebAssembly の帳票エンジンが行います。

- 製品サイト：https://www.pao.ac/reports.web/
- オンラインデモ：https://www.pao.ac/demo/reports.web/samples/rust/
- クレート：[`reports-web`](https://crates.io/crates/reports-web)（crates.io）
- 帳票エンジン（Docker）：[`ghcr.io/reportsweb/engine`](https://github.com/ReportsWeb/engine)

| デザイナー（ブラウザ） | Rust のサンプル（プレビュー） |
|---|---|
| <img src="docs/images/designer.png" alt="Reports.Web Designer"> | <img src="docs/images/rust-demo.png" alt="Rust sample"> |

## サンプルを選ぶ

| # | フォルダー | 内容 | ポート |
|:-:|---|---|---|
| 01 | [01.あっという間に帳票出力](01.あっという間に帳票出力/README.md) | 短い Rust（axum）のコードで、1 ページの帳票を表示・PDF 出力 | http://127.0.0.1:19240/ |
| 02 | [02.全帳票をWebでプレビュー](02.全帳票をWebでプレビュー/README.md) | Rust と PostgreSQL で 8 種類の帳票（請求書・見積書・郵便番号 81 ページなど）を作る Web アプリ | http://127.0.0.1:19241/ |
| 03 | [03.Web API・REST連携](03.Web%20API・REST連携/README.md) | 02 と同じ帳票処理を Web API にし、別の利用側 Web アプリから呼ぶ | http://127.0.0.1:19242/ |

迷ったら 01 から順にどうぞ。各フォルダーは独立していて、別々に起動・停止できます。

Apple シリコンでもそのまま動く Docker イメージ（`ghcr.io/reportsweb/engine:1.3`）を使います。

`1.3` は 1.3.x の最新を指します。

## クイックスタート

必要なのは Docker（Docker Desktop など）だけです。Rust や PostgreSQL をパソコンに入れる必要はありません。

```sh
git clone https://github.com/ReportsWeb/wasm-rust.git
cd "wasm-rust/01.あっという間に帳票出力"
docker compose up -d --build --wait --wait-timeout 300
# ブラウザで http://127.0.0.1:19240/ を開く
docker compose down --volumes   # 終わったら停止・削除
```

Dockerを使わずに動かしたいときは、製品サイト（https://www.pao.ac/reports.web/）の体験版「WASM・7 言語セット」のZIPに入っている同じサンプルをお使いください。GitHubのこのリポジトリには、サンプルが使う帳票エンジンとデザイナー・プレビュー画面のファイル（Runtime）が入っていないため、ここではDockerで動かします。

## コードの要点

```rust
use reports_web::{PrintData, ReportsWebEngine};

let mut report = PrintData::new();
report.set_definition(&definition)?.page_start()?;   // ブラウザのデザイナーで作った .prepdj
report.set_value("Title", "あっという間に帳票出力")?;
report.set_value("CustomerName", "株式会社パオ")?.page_end()?;

let pdf = ReportsWebEngine::new("http://engine:3107")?.render_pdf(&report).await?;
```

## しくみ

```
Rust アプリ ──(印刷データ PREPEJ / JSON)──▶ 帳票エンジン ghcr.io/reportsweb/engine ──▶ PDF
     ▲                                             （C++ WebAssembly、Docker）
 帳票定義 .prepdj（ブラウザのデザイナーで作成）
```

各サンプルの `compose.yaml` は、帳票エンジンのイメージを起動し、同じイメージからデザイナー・プレビュー画面のファイルを取り出して使います。

## 体験版と製品版

クレートと帳票エンジンは**体験版**で、出力には赤い「SAMPLE」の印が付きます。ご購入後に納品するライセンスファイルを帳票エンジンに設定すると印が消えます（開発用パソコン 1 台につき 1 ライセンス、運用環境はランタイムライセンスフリー）。

- ご購入・お見積もり：https://www.pao.ac/reports.web/buy.html
- 使用許諾：https://www.pao.ac/reports.web/manual/index.html#16

このリポジトリのサンプルコードは [MIT License](LICENSE) です。クレートと帳票エンジンには Reports.Web の使用許諾が適用されます。

## ほかの言語

同じ帳票定義・印刷データを、PHP・Java・.NET・Go・Ruby・Rust・Node.js から使えます。Pure Java・WPF 版もあります。→ https://github.com/ReportsWeb

`Manual/` のプログラマーズガイドは配布 ZIP 向けに書かれています。このリポジトリでは、`PrintData` を同梱ファイルではなくクレート `reports-web` から読み込みます。

---

## English

**Reports.Web** is a report designer and PDF engine. Design report layouts (invoices, estimates, delivery slips, address labels, business cards) in the browser, then build print data (PREPEJ JSON) from your application and render PDF with the C++ WebAssembly engine. This repository contains the **Rust** samples shipped in the product ZIP.

- Crate: [`reports-web`](https://crates.io/crates/reports-web) (crates.io)
- Engine: [`ghcr.io/reportsweb/engine`](https://github.com/ReportsWeb/engine) (Docker)
- Live demo: https://www.pao.ac/demo/reports.web/samples/rust/

Quick start: install Docker, then

```sh
git clone https://github.com/ReportsWeb/wasm-rust.git
cd "wasm-rust/01.あっという間に帳票出力"
docker compose up -d --build --wait --wait-timeout 300   # open http://127.0.0.1:19240/
```

Without Docker: this repository does not include the runtime (engine, designer and previewer files) that the samples need. Use the same samples in the trial ZIP "WASM・7 言語セット" (Reports-Web-WASM.zip) from https://www.pao.ac/reports.web/, which includes the runtime.

The crate and the engine are trial builds; output carries a red "SAMPLE" mark until a purchased license file is configured. Sample code: MIT. Crate and engine: Reports.Web license.

Pao@Office — https://www.pao.ac/ — info@pao.ac
