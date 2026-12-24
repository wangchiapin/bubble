# 泡泡字詞 · Burbujas de palabras

上課小工具：字詞變成泡泡在畫面裡飄，老師後台直接操作，學生用連結同步看。

- 老師：打開網頁 → Google 登入（登入過就直接進後台）→ 設定輸入字詞 → 開啟連線 → 複製學生連結
- 學生：開連結（或在登入頁下方輸入 4 位房號），不用登入
- 模式：學生念・老師戳；老師念・學生戳；配對（`你好=hola`）
- 計時：整輪倒數（預設或自訂秒數）、碼表；時間到自動結束並產生複習清單
- 後端：Firebase subscription-48d3c，集合 `bubble_rooms`、`bubble_users/{uid}/data/lists`（規則在 game-kit 私有 repo）
- 方案：任何 Google 帳號都能登入當老師。訂閱（或試用、管理員）才能儲存字詞清單、分隊計分；免費版不存任何字詞（雲端和瀏覽器都不存）
- 測試：`?local=1&free=1` 模擬免費老師
- 測試：`python3 tests/test_bubbles.py`（Playwright，143 項）

## 使用次數紀錄
- 正式網站會載入 `profesor` repo 的 `js/usage.js`，記「開啟」和「使用」次數，在老師管理中心「管理後台 → 使用次數」看。
- 算一次「使用」的動作：開始一輪。學生用房間連結進來的不算。
- 工具代號：`bubble`（寫進 memorma-24dab 的 `visits`／`plays`，`game` 是 `tool_代號`）。
