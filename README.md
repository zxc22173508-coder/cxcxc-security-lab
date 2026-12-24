# cxcxc-security-lab

雲育鏈「上線前資安檢查的主流路線-Trivy｜跟著打」課程的練習環境。

公司部落格 cxcxc-web 要正式上線，資安規定上線前要交出一份掃描結果，有修補方法的嚴重問題要先處理。這門課用 Trivy 從系統層、軟體專案層、封裝層一路檢查並修補，最後產出可留存的掃描報告。

## 開始

1. 按右上角 **Use this template** → **Create a new repository**，建立你自己的 repo。
2. 在你的 repo 按 **Code** → **Codespaces** → **Create codespace on main**。
3. Codespace 開好後，跟著影片步驟安裝指定版本的 Trivy 並建置映像檔：

   ```bash
   docker compose build
   ```

4. 啟動網站後，到下方的「連接埠」分頁打開 `8080`，就會看到公司部落格。

## 資料夾

| 位置 | 內容 |
|---|---|
| `compose.yaml` | 服務設定，建置並啟動 `cxcxc-web` |
| `web/Dockerfile` | 部落格映像檔建置檔（初版含有待修補的漏洞與設定問題） |
| `web/default.conf` | nginx 設定（自動補 `.html`、提供 `/healthz`） |
| `content/` | 公司部落格文章（Markdown） |
| `.env` | 測試時留下的設定檔（含假金鑰，需移出 repo） |
| `solution/` | 修好的完整版，卡住時對照用 |

## 卡住時

`solution/` 裡是全部修完的樣子，可以打開對照自己哪裡不一樣。
