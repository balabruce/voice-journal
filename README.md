# AI 語音工作日誌

每天用語音和 Claude 聊工作進度、心得和當天發生的事。結束後，錄音會存到 Google Drive，並整理成一份當天的工作日誌。

## 功能

- AI 用語音提問，一次問一個問題，並參考前一份日誌追問後續
- 全程免按對談：開啟後自動進入語音問答與全程錄音（瀏覽器首次要求手勢授權時輕點畫面任意處即可），說完停頓約 1.5 秒自動送出，AI 說完會自動繼續聽；聊完直接說「今天就到這裡，幫我整理日誌」就會自動存檔
- 手機友善版面與防休眠：對談時自動精簡上方日曆區塊、保持螢幕常亮，並支援在切換 App 時即時暫存錄音避免遺失
- 顯示麥克風名稱與音量，沒收到聲音或無法轉成文字時會提示原因
- 從開始到結束全程錄音，存到 Google Drive 的「AI 語音工作日誌」資料夾
- 整理成工作日誌（Google 文件），附逐字稿
- 可以修改日誌、翻看過去的日期
- 上傳失敗時，錄音會留在瀏覽器裡，可以重新上傳或下載

## 執行環境

整個 App 只有一個 `index.html`，不需要編譯。它是 claude.ai 的 Artifact，AI 對談、資料儲存和 Google Drive 連線都由 claude.ai 提供。直接開啟檔案或放在 GitHub Pages 上，只會看到畫面，這些功能不能用。

Artifact 需要宣告的功能：

```json
{
  "microphone": {}, "speech": {}, "dictation": {}, "sample": {}, "tts": {},
  "downloads": true, "user": {}, "db": {},
  "mcp": {"servers": [{"server": "Google Drive", "tools": ["search_files", "create_file"]}]}
}
```

## 已知限制

- 電腦建議用 Chrome 開啟；手機上若 Claude App 內建視窗限制麥克風錄音，請改用手機瀏覽器（Chrome 或 Safari）開啟 claude.ai 使用
- AI 的聲音要用喇叭播放才會被麥克風錄到；戴耳機時只會留在逐字稿
- 很長的錄音能不能順利上傳還沒測過
- 目前只用模擬資料測試過，還沒用真實的麥克風和 Google Drive 驗證
