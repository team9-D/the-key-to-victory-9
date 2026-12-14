# 致勝關鍵｜單機版

本版本移除跨裝置多人連線、房間建立／加入、Socket.IO 與伺服器端房間同步。
保留原本遊戲頁面、森林地圖、角色素材、單人 AI 與同一裝置多人玩法。

## Render 部署

1. 將本資料夾內的所有檔案放在 GitHub 專案根目錄。
2. 在 Render 建立或更新 Web Service，連接該 GitHub Repository。
3. Runtime：Python 3。
4. Build Command：

   ```bash
   pip install -r requirements.txt
   ```

5. Start Command：

   ```bash
   gunicorn app:app --workers 1 --threads 4 --timeout 120
   ```

6. 部署完成後開啟 Render 提供的網址。

## 本機執行

```bash
pip install -r requirements.txt
python app.py
```

開啟 http://127.0.0.1:5000

## 健康檢查

`/healthz` 會回傳簡單的 JSON 狀態。

## 注意

- 遊戲在瀏覽器端執行，不需要 Socket.IO 或 Eventlet。
- 單人模式為 1 位真人搭配 3 位電腦玩家。
- 同一裝置多人模式仍可使用原本的玩家人數及電腦玩家設定。
- Render 免費方案閒置後喚醒時仍可能有首次載入延遲。
