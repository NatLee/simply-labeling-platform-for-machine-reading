[回到 README](../README.md)

# 資料格式與舊版升級

## 資料格式

**匯入**（格式自動判斷）：

- SQuAD v1.1／v2.0 JSON。同一個 `title` 底下的每一段 `context` 變成一篇文章，`id`、`is_impossible`、`plausible_answers` 都會保留。
- JSONL：Hugging Face squad／squad_v2 的欄位（`answers` 可以是 `{"text": [...], "answer_start": [...]}` 或 SQuAD 的陣列），或一行一篇 `{"title": …, "context": …}` 只匯入文章。
- 舊版平台的 SQLite 資料庫 `mrc.label`。

每個答案都會重新檢查位置。對不上的話，平台會在文章裡找同樣的文字，改用最近的位置；找不到就不匯入那個答案，並列在匯入結果的提醒裡。

**匯出**（退回的題目不匯出；可以只匯出審核通過的）：

| 格式 | 用途 |
|---|---|
| `squad-v2` | SQuAD 2.0 JSON，包含無法回答的題目和參考答案；這個平台的欄位都保留，可以再匯入 |
| `squad-v1` | SQuAD 1.1 JSON，只有可以回答的題目 |
| `jsonl` | Hugging Face `datasets` 的 squad／squad_v2 欄位，一行一題，可以直接拿去訓練抽取式問答模型 |
| `rag-jsonl` | RAG 評估資料集，用 Ragas 的欄位名稱：`user_input`（問題）、`reference`（參考答案）、`reference_contexts`（文章） |
| `chat-jsonl` | 對話格式的微調資料：`messages` 裡是 system、user（文章加問題）、assistant（參考答案） |

RAG 和對話格式的標準答案，優先用「參考答案」，沒寫的話用第一個答案片段。無法回答的題目要寫了參考答案（例如「文章沒有提到」）才會匯出，讓模型學會說不知道。可以回答但還沒有答案的題目，任何格式都不匯出。

## 從舊版升級

舊版是 Flask 程式，資料存在 `mrc.label`。新版可以直接匯入，答案位置會從瀏覽器的 UTF-16 位置換成字元位置；舊版前端沒選答案就送出的列（答案存成 `0`），會匯入成「還沒有答案」的問題，等人補上。

在網頁的「匯入／匯出」上傳 `mrc.label` 就可以。也可以用命令列：

```bash
docker compose cp mrc.label mrc-label:/app/data/mrc.label
docker compose exec mrc-label mrc-label import /app/data/mrc.label --project 舊資料
```

> 在 Windows 的 Git Bash 執行第二行時，前面要加 `MSYS_NO_PATHCONV=1`，不然 `/app/...` 會被改寫成 Windows 路徑。

舊版的 3 個 API 還能用，寫入最早建立的專案（沒有專案時會自動建立「預設專案」）：`GET /article`（隨機一篇）、`POST /article`（新增文章）、`POST /question-answer`（送出問題和答案）。啟用登入時，呼叫它們要帶登入的 cookie（見「[登入](setup.md#登入選用)」的 curl 範例）；原本的腳本不想改的話，就不要設 `ADMIN_PASSWORD`。
