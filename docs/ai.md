[回到 README](../README.md)

# AI 輔助標注

用環境變數設定。把值寫在 repo 資料夾的 `.env`（和 `docker-compose.yml` 同一層，已經被 `.gitignore` 和 `.dockerignore` 排除），再執行 `docker compose up -d`。沒設定 `LLM_PROVIDER` 時 AI 功能關閉，畫面上會說明原因。

| 變數 | 預設 | 說明 |
|---|---|---|
| `LLM_PROVIDER` | （空） | `anthropic` 或 `openai`；沒設定就關閉 AI 功能 |
| `ANTHROPIC_API_KEY` | （空） | 用 Claude API 時必填 |
| `ANTHROPIC_MODEL` | `claude-opus-5-5` | Claude 的模型 |
| `ANTHROPIC_BASE_URL` | `https://api.anthropic.com` | 走代理或測試時才需要改 |
| `OPENAI_BASE_URL` | `https://api.openai.com/v1` | OpenAI 相容服務的網址，例如 Ollama 是 `http://ollama:11434/v1` |
| `OPENAI_API_KEY` | （空） | 本機的 Ollama、vLLM 通常不需要 |
| `OPENAI_MODEL` | （空） | 用 OpenAI 相容服務時必填 |

API key 只從環境變數讀，不會寫進資料庫，也不會傳到瀏覽器；網頁只看得到用哪一家和哪個模型。

**Claude API**：直接呼叫 Messages API，用 structured outputs 要求模型照 JSON Schema 回答，`effort` 設 `medium`。模型的安全機制拒絕時，會自動改用 Anthropic 建議的備援模型（server-side fallback）；還是拒絕的話，畫面會顯示「模型拒絕回答」。

```dotenv
LLM_PROVIDER=anthropic
ANTHROPIC_API_KEY=sk-ant-...
```

**本機的 Ollama**：`docker-compose.yml` 裡有一個選用的 `ollama` 服務。

```bash
docker compose --profile ollama up -d
docker compose exec ollama ollama pull qwen2.5:1.5b
LLM_PROVIDER=openai OPENAI_BASE_URL=http://ollama:11434/v1 OPENAI_MODEL=qwen2.5:1.5b docker compose up -d
```

小模型出的題目品質不穩（例如問題用錯語言、答案不對題），這也是每一題都要人確認的原因。答案不是原文片段的建議會被後端擋掉，不會出現在畫面上。

驗證狀態：OpenAI 相容 API 用 Ollama 0.40.5 加 `qwen2.5:0.5b`、`qwen2.5:1.5b` 實際跑過；Claude API 的請求格式、重試和錯誤處理只用本機的假伺服器測過，還沒有用真的 API key 呼叫。
