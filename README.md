# 抽屜鑑價所（第二輪）

盤點舊閱讀器、掌機、相機的範例行情與狀況健檢，算抽屜總身價，產生上架文案。

- 手機測試：https://t1ina2003.github.io/261212_R2_DrawerVault_TW/
- Hub 總覽：https://t1ina2003.github.io/261212_Trend_Apps_Hub/
- 純前端 HTML/CSS/JS、手機優先、localStorage、無後端/API key、無外連圖片。

## 為何是這一題（熱門但稀缺）
旋轉拍賣 2026 報告：台灣熱搜前四全是電子書閱讀器、遊戲機搜尋暴增 15 倍、相機翻 4 倍、賣家平均進帳逾 1.3 萬。稀缺：估價、狀況檢查與上架文案沒有輕量整合工具。
來源：https://press.carousell.com/2026/12/09/%e4%ba%8c%e6%89%8b%e9%a2%a8%e6%bd%ae%e6%ad%a3%e5%a4%af%ef%bc%8c%e7%9c%8b%e5%8f%b0%e7%81%a3%e4%ba%ba%e5%a6%82%e4%bd%95%e7%94%a8%e5%a5%bd%e7%89%a9%e7%8e%a9%e5%87%ba%e7%94%9f%e6%b4%bb%e6%96%b0%e6%85%8b/

## 三個 AI 分工
Claude 主導提案（抽屜鑑價所、身價卡、鑑價對決）；Antigravity 提出抽屜尋寶估價機與驗機防雷卡。協調者 Muse 實作。
使用者覺得第一輪題目「都還好」，本輪 brief 明確要求更吸睛、更想分享；三者以同一份研究 brief、固定回傳結構提案並交叉評選。

## Gitflow
`feature/mvp` 開發 → merge `develop` → merge `main`；GitHub Pages 由 `main` 發布。三分支皆保留於遠端。

## 注意
範例資料/示意評分僅供參考，非即時價格、官方視野或交易保證。
