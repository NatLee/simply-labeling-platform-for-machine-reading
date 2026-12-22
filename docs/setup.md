[回到 README](../README.md)

# 安裝、設定與登入

## 快速開始

需要 Docker 和 Docker Compose。

```bash
git clone https://github.com/NatLee/simply-labeling-platform-for-machine-reading.git
cd simply-labeling-platform-for-machine-reading
docker compose up -d --build
```

打開 <http://localhost:8787>（和舊版一樣的 port；要換的話設 `MRC_PORT`，例如 `MRC_PORT=9000 docker compose up -d`）：

1. 第一次進來，左下角選「選擇標註者」，輸入你的名字。（啟用登入時，改成用帳號登入，見「登入」。）
2. 在「所有專案」新增一個專案。
3. 到「文章」貼上一篇文章，或到「匯入／匯出」上傳 [`docs/examples/sample-squad-v2.json`](examples/sample-squad-v2.json) 這個範例資料集。
4. 到「標註」開始框選答案；寫好的題目到「審核」通過或退回。
5. 到「匯入／匯出」選格式下載。

也可以全部用 API 做（完整規格見 [HTTP API](api.md)；下面是沒啟用登入的情況，啟用時每個 `curl` 加上 `-b cookies.txt`）：

```bash
# 建立專案，回傳的 id 用在下面
curl -s -H 'content-type: application/json' -d '{"name":"demo"}' http://localhost:8787/api/projects
# {"id":1,"name":"demo","description":"","created_at":"2026-11-04T00:20:22Z"}

# 匯入範例資料集
curl -s --data-binary @docs/examples/sample-squad-v2.json \
  -H 'content-type: application/octet-stream' http://localhost:8787/api/projects/1/import
# {"format":"SQuAD JSON","articles_created":2,"articles_merged":0,"questions_created":6,"questions_skipped":0,
#  "answers_exact":5,"answers_moved":0,"answers_dropped":0,"warnings":[]}

# 匯出成 Hugging Face 的 JSONL（一行一題）
curl -s -o demo.jsonl "http://localhost:8787/api/projects/1/export?format=jsonl"
head -1 demo.jsonl
# {"id":"zh-1","title":"台北 101","context":"台北 101 位於台北市信義區，高 508 公尺，…","question":"台北 101 有多高？",
#  "answers":{"text":["508 公尺"],"answer_start":[18]}}
```

匯出的 JSONL 可以直接用 Hugging Face 的 `datasets` 載入：

```python
from datasets import load_dataset

ds = load_dataset("json", data_files="demo.jsonl", split="train")
print(ds[0]["question"], ds[0]["answers"])
# 台北 101 有多高？ {'answer_start': [18], 'text': ['508 公尺']}
```

## 設定

都用環境變數，全部都有預設值。AI 相關的變數見「[AI 輔助標注](ai.md)」，登入相關的見「登入」。

| 變數 | 預設 | 說明 |
|---|---|---|
| `MRC_BIND` | `0.0.0.0:8787` | 監聽位址 |
| `MRC_DATA_DIR` | `data`（Docker 內是 `/app/data`） | 資料庫的資料夾 |
| `MRC_DATABASE_PATH` | `$MRC_DATA_DIR/mrc-label.db` | SQLite 檔案位置 |
| `MRC_STATIC_DIR` | `src/web/dist`（Docker 內是 `/app/web`） | 前端檔案 |
| `MRC_MAX_UPLOAD_MB` | `200` | 匯入檔案的大小上限（SQuAD 2.0 的訓練集約 40 MB） |
| `MRC_PORT` | `8787` | 只有 `docker-compose.yml` 用：對外的 port |

## 登入（選用）

預設不需要登入，和舊版一樣。設定 `ADMIN_PASSWORD` 就會啟用內建登入；要放到網路上，或開了 AI 功能（別人可能用掉你的 API 額度）時，建議打開。

| 變數 | 預設 | 說明 |
|---|---|---|
| `ADMIN_PASSWORD` | （空） | 設了才啟用登入，至少 8 個字元。沒有預設密碼 |
| `ADMIN_USERNAME` | `admin` | 管理員帳號 |
| `PUBLIC_URL` | （空） | 外部看到的網址，例如 `https://label.example.com`。是 https 時登入 cookie 會加 Secure |
| `COOKIE_SECURE` | 依 `PUBLIC_URL` | `true` 或 `false`，要自己決定 cookie 加不加 Secure 時才設 |

寫在 `.env` 再執行 `docker compose up -d`：

```dotenv
ADMIN_PASSWORD=換成一個長一點的密碼
PUBLIC_URL=https://label.example.com
```

- 啟動時，管理員帳號不存在就建立；已經存在的話，密碼會改成 `ADMIN_PASSWORD` 的值。忘記管理員密碼時，改這個變數再重新啟動就好（密碼改了會登出那個帳號所有的裝置）。
- 管理員在「設定」新增其他帳號、改角色、停用或重設密碼。帳號不能刪除，因為題目和答案上記著是誰標的。
- 登入後，標註者就是帳號本人，不能再用別人的名字標註。啟用登入前用某個名字標的資料，會歸到同名的帳號。

| 角色 | 可以做什麼 |
|---|---|
| 標註者（`annotator`） | 看資料、新增文章、標註、使用 AI 建議 |
| 審核者（`reviewer`） | 標註者能做的，加上審核和匯出 |
| 管理員（`admin`） | 全部，包括新增、修改、刪除專案，刪除文章，匯入，管理帳號 |

安全上的做法：密碼用 argon2 雜湊；登入狀態放在 HttpOnly、SameSite=Lax 的 cookie（網頁上的 JavaScript 讀不到）；寫入的 API 只接受同一個網站送來的請求，擋掉跨站請求偽造（CSRF）；同一個帳號 15 分鐘內登入失敗 5 次就暫停登入。密碼和 cookie 在網路上是明文傳送，所以**請放在 HTTPS 後面**（例如 Caddy、nginx 或 Cloudflare Tunnel 的反向代理），並把 `PUBLIC_URL` 設成 https 的網址。

啟用登入後，所有 API 都要登入，包括 AI 建議、匯入匯出和舊版的 3 個 API。用腳本呼叫時，先登入拿 cookie：

```bash
curl -s -c cookies.txt -H 'content-type: application/json' \
  -d '{"username":"admin","password":"你的密碼"}' http://localhost:8787/api/auth/login
curl -s -b cookies.txt http://localhost:8787/api/projects
```

<p align="center">
  <img src="https://raw.githubusercontent.com/NatLee/simply-labeling-platform-for-machine-reading/main/docs/images/screenshot-login-light.png" width="30%" alt="登入頁：帳號、密碼和登入按鈕">
  <img src="https://raw.githubusercontent.com/NatLee/simply-labeling-platform-for-machine-reading/main/docs/images/screenshot-accounts-light.png" width="66%" alt="設定頁的帳號管理：帳號列表有角色下拉選單、啟用狀態、重設密碼和停用按鈕，下面可以新增帳號">
</p>
