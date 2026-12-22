[回到 README](../README.md)

# 開發

後端是 Rust（axum）加 SQLite，前端是 React 和 Tailwind CSS，整套打包成一個 Docker 映像檔。

## 架構

```mermaid
flowchart LR
  subgraph Browser["瀏覽器"]
    UI["React + Tailwind<br/>標註・審核・匯入匯出"]
  end
  subgraph Image["Docker 映像檔"]
    API["Rust（axum）<br/>/api/…、舊版 /article"]
    DB[("SQLite<br/>/app/data/mrc-label.db")]
    LLM["LLM 介面<br/>答案位置檢查"]
  end
  UI -- "JSON、上傳檔案" --> API
  API --> DB
  API --> LLM
  LLM -- "Messages API" --> Claude["Claude API"]
  LLM -- "/chat/completions" --> OAI["OpenAI 相容服務<br/>OpenAI・Ollama・vLLM・LM Studio"]
```

- `src/api`：Rust 後端。HTTP API 在 `routes/`；文章和答案位置的處理在 `text.rs`；SQuAD 和其他格式在 `dataset.rs`；一致程度在 `metrics.rs`；兩種模型服務在 `llm/`，提示詞和「答案是原文片段」的檢查在 `suggest.rs`；舊版相容的部分集中在 `legacy.rs`。
- `src/web`：React 前端。選取範圍換算成字元位置的邏輯在 `src/lib/span.ts`。
- 前端 build 好的檔案由後端直接提供，所以只有一個服務、一個 port。

<p align="center">
  <img src="https://raw.githubusercontent.com/NatLee/simply-labeling-platform-for-machine-reading/main/docs/images/screenshot-review-light.png" width="49%" alt="審核頁：每一題列出原文裡的答案位置、作答者和一致性 F1，可以通過或退回">
  <img src="https://raw.githubusercontent.com/NatLee/simply-labeling-platform-for-machine-reading/main/docs/images/screenshot-overview-light.png" width="49%" alt="專案概覽：標註和審核進度條，以及問題數、待審核、無法回答、一致性 F1、AI 建議接受率和每位標註者的數量">
</p>

## 開發

這個專案的開發機沒有裝 Rust 和新版 Node，所以都在 Docker 裡跑；有裝的話直接在 `src/api`、`src/web` 執行一樣的指令。

```bash
# 後端：格式、lint、測試（整合測試會啟動假的 Claude 和 OpenAI 相容伺服器，不需要 API key）
docker run --rm -v "$PWD/src/api:/src" -w /src rust:1-trixie \
  sh -c 'rustup component add rustfmt clippy && cargo fmt --check && cargo clippy --all-targets -- -D warnings && cargo test'

# 前端：測試和 build
docker run --rm -v "$PWD/src/web:/src" -w /src node:24-slim \
  sh -c 'corepack enable && pnpm install && pnpm test && pnpm build'

# 前端開發伺服器：/api 會轉給 http://127.0.0.1:8787 的後端（要換就設 MRC_API_URL）
cd src/web && pnpm dev
```

CI（GitHub Actions）會跑後端的 fmt、clippy、測試，前端的測試和 build，再 build Docker 映像檔、啟動它，匯入範例資料集再匯出，並確認舊版 API 還在。
