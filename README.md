<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NatLee/simply-labeling-platform-for-machine-reading/main/docs/images/hero-dark.png">
    <img src="https://raw.githubusercontent.com/NatLee/simply-labeling-platform-for-machine-reading/main/docs/images/hero-light.png" alt="Simply Labeling Platform for Machine Reading（MRC 標注平台）：在文章上框選答案、讓 AI 先出題、多人審核一致性，匯出 SQuAD 2.0 和 LLM 評估、微調用的資料集。流程是匯入、AI 建議、人工確認、審核、匯出">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/NatLee/simply-labeling-platform-for-machine-reading/actions/workflows/ci.yml"><img src="https://github.com/NatLee/simply-labeling-platform-for-machine-reading/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <img src="https://img.shields.io/badge/backend-Rust%20%2B%20axum-b7410e" alt="Rust + axum">
  <img src="https://img.shields.io/badge/frontend-React%20%2B%20Tailwind-38bdf8" alt="React + Tailwind">
  <img src="https://img.shields.io/badge/dataset-SQuAD%20v1%20%2F%20v2-7c3aed" alt="SQuAD v1 / v2">
  <img src="https://img.shields.io/badge/docker-one%20image-2496ed" alt="Docker">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-16a34a" alt="License: MIT"></a>
</p>

自架的機器閱讀理解（MRC，讓模型讀文章回答問題）標注平台。用滑鼠在文章上框選答案，平台記下精準的字元位置，最後匯出成 SQuAD、Hugging Face 的 JSONL，或給 LLM 用的 RAG 評估和對話微調格式。

可以請模型先出題、框好答案，人再接受、修改或拒絕。AI 這部分是選用的：接 Claude API 或任何 OpenAI 相容的服務（OpenAI、Ollama、vLLM、LM Studio）都行，沒設定時其他功能照常。

## 功能

- **框選就是答案**：一題可以有多個答案，也可以標成「無法回答」（SQuAD 2.0）；文章裡有 emoji 位置也不會算錯。
- **AI 先出題**：答案一定要是原文裡一字不差的片段，不是的直接丟掉；每一題都要人確認才會存。
- **盲標**：別人已經作答的題目，會先藏起他的答案，你標完再顯示。
- **審核**：多人作答時用 SQuAD 官方的算法算一致程度，由審核者通過或退回。
- **看得到進度**：標註和審核的進度、一致程度、AI 建議接受率，以及每個人標了多少。
- **格式齊全**：匯入 SQuAD v1.1／v2.0 和 JSONL，匯出五種格式；同一個檔案匯入兩次不會重複。
- **登入可開可關**：預設不用登入，設一個密碼就啟用帳號和角色。
- **和舊版相容**：Flask 版的資料庫 `mrc.label` 可以[直接匯入](docs/data.md#從舊版升級)，舊的 3 個 API 也還在。

## 畫面

<table>
  <tr>
    <td width="50%" valign="top">
      <picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/screenshot-annotate-dark.png"><img src="docs/images/screenshot-annotate-light.png" alt="標註頁：中間是文章和問題卡，文章上選取的「雲海」等著加成答案；右側是 AI 建議面板，列出模型出的題目和答案，可以接受、修改或拒絕" width="100%"></picture>
      <br><b>標註</b><br>在文章上選取文字，右邊是 AI 出的題目
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/screenshot-review-light.png" alt="審核頁：每一題列出原文裡的答案位置、作答者和一致性 F1，可以通過或退回" width="100%">
      <br><b>審核</b><br>每一題的答案、作答者和一致程度
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/screenshot-overview-light.png" alt="專案概覽：標註和審核進度條，以及問題數、待審核、無法回答、一致性 F1、AI 建議接受率和每位標註者的數量" width="100%">
      <br><b>概覽</b><br>做到哪裡了，誰標了多少
    </td>
    <td width="50%" valign="top">
      <a href="docs/images/screenshot-accounts-light.png"><img src="docs/images/gallery/accounts.webp" alt="設定頁的帳號管理：帳號列表有角色下拉選單、啟用狀態、重設密碼和停用按鈕，下面可以新增帳號" width="100%"></a>
      <br><b>帳號</b><br>啟用登入後，在設定頁管理角色和密碼
    </td>
  </tr>
</table>

## 標注流程

```mermaid
flowchart LR
  A["匯入<br/>SQuAD・JSONL・舊版 mrc.label"] --> D
  A --> B["AI 建議<br/>模型出題、框答案"]
  B --> C{"後端檢查<br/>答案是原文片段？"}
  C -- 不是 --> X["丟掉，告訴你原因"]
  C -- 是 --> D["人工確認<br/>接受・修改・拒絕，或自己框選"]
  D --> E["審核<br/>多人作答、一致性 F1"]
  E -- 退回 --> D
  E -- 通過 --> F["匯出<br/>SQuAD v1／v2・JSONL・RAG・Chat"]
```

## 快速開始

需要 Docker 和 Docker Compose。

```bash
git clone https://github.com/NatLee/simply-labeling-platform-for-machine-reading.git
cd simply-labeling-platform-for-machine-reading
docker compose up -d --build
```

打開 <http://localhost:8787>，輸入你的名字、新增一個專案，再到「匯入／匯出」上傳範例資料集 [`docs/examples/sample-squad-v2.json`](docs/examples/sample-squad-v2.json)，就可以到「標註」框選答案了。

匯出的 JSONL（這裡存成 `demo.jsonl`）可以直接用 Hugging Face 的 `datasets` 載入：

```python
from datasets import load_dataset

ds = load_dataset("json", data_files="demo.jsonl", split="train")
print(ds[0]["question"], ds[0]["answers"])
# 台北 101 有多高？ {'answer_start': [18], 'text': ['508 公尺']}
```

> [!WARNING]
> 要放到網路上，或開了 AI 功能（別人可能用掉你的 API 額度）時，請[啟用登入](docs/setup.md#登入選用)並放在 HTTPS 後面。

## 文件

| 文件 | 內容 |
|---|---|
| [標註與審核](docs/usage.md) | 完整功能和鍵盤快捷鍵 |
| [AI 輔助標注](docs/ai.md) | 接 Claude API 或本機的 Ollama、實測過什麼 |
| [資料格式](docs/data.md) | 匯入和匯出的格式、從 Flask 版升級 |
| [安裝、設定與登入](docs/setup.md) | 一步步開始、用 curl 操作、環境變數、帳號和角色 |
| [HTTP API](docs/api.md) | 所有端點 |
| [開發](docs/development.md) | 架構圖、程式在哪裡、測試 |

## 授權

[MIT](LICENSE)。

## Contributors

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
  <tbody>
    <tr>
      <td align="center"><a href="https://github.com/NatLee"><img src="https://avatars.githubusercontent.com/u/10178964?v=3?s=100" width="100px;" alt="Nat Lee"/><br /><sub><b>Nat Lee</b></sub></a></td>
      <td align="center"><a href="https://github.com/h-alice"><img src="https://avatars.githubusercontent.com/u/16372174?v=3?s=100" width="100px;" alt="H-Alice"/><br /><sub><b>H-Alice</b></sub></a></td>
    </tr>
  </tbody>
</table>

<!-- markdownlint-restore -->
<!-- prettier-ignore-end -->

<!-- ALL-CONTRIBUTORS-LIST:END -->
