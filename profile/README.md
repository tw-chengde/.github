<div align="center">

# 誠得有限公司｜CHENG DE CO., LTD.

**We do what you need.**

整合行銷 · 創意製作 · 程式開發 · 電商營運

[官方網站](https://tw-chengde.com/) · [關於誠得](https://tw-chengde.com/about/) · [合作洽詢](https://tw-chengde.com/contact/)

</div>

---

誠得是一支位於臺灣雲林虎尾的整合服務團隊，協助品牌從策略規劃走到實際執行。我們也把日常營運中的需求做成網站、管理後台與自動化工具，這個 GitHub 組織記錄了這些開發與實作。

## 公開工具與專案

### 🌐 線上工具

開啟瀏覽器即可使用，不需安裝。

| 工具 | 功能 | 入口 |
| --- | --- | --- |
| **主動式 ETF 持股追蹤** | 彙整各投信公告的台股主動式 ETF 持股，追蹤每日新增、加碼、減碼與出清，並可依個股查詢。 | [線上使用](https://etf.johnwang.app/) |
| **郵局物流單套印** | 在瀏覽器填寫郵寄資料，支援單張／整頁列印與套印位置校正。 | [線上使用](https://post-label.tw-chengde.com/) |
| **蝦皮縮網址產生器** | 將蝦皮商品網址轉為短連結，支援備註、複製與分享。 | [線上使用](https://shopeeurl.tw-chengde.com/) |
| **誠得隨機抽籤系統** | 輸入抽獎名單、自訂獎項與數量，隨機產生中獎結果。 | [線上使用](https://luckdraw.tw-chengde.com/) · [原始碼](https://github.com/tw-chengde/lucky-draw) |
| **JPG / PNG 轉 PLT** | 將圖片轉為 HP-GL 向量輪廓，支援尺寸調整、路徑預覽與 PLT 下載。 | [線上使用](https://plotline.tw-chengde.com/) |
| **滑鼠雙擊連點測試** | 分別統計左鍵、中鍵與右鍵的點擊及連點次數，協助檢查異常重複點擊。 | [線上使用](https://mousedoubleclick.tw-chengde.com/) |
| **折讓單產生器** | 填寫退回或折讓資料，自動計算金額與稅額，下載二聯或四聯 A4 PDF。 | [線上使用](https://creditnote.tw-chengde.com/) |
| **我的 IP 查詢** | 自動顯示目前 IP 位址、地理位置、網路業者與時區。 | [線上使用](https://findip.tw-chengde.com/) |
| **IG 影片下載** | 貼上公開 Instagram Reels 或影片貼文網址，解析並下載 MP4，支援手機與電腦瀏覽器。 | [線上使用](https://igdownload.tw-chengde.com/) |
| **Emoji 好好用（表情符號搜尋與複製）** | 依分類瀏覽表情符號，支援 12 種語言搜尋、一鍵複製、收藏與膚色切換。 | [線上使用](https://emoji.tw-chengde.com/) |
| **PDF Studio｜PDF 工具箱** | 提供 28 種 PDF 工具，支援合併、拆分、格式轉換、OCR 文字辨識與數位簽署，檔案在瀏覽器內處理。 | [線上使用](https://pdf.tw-chengde.com/) |
| **KFC 優惠券查詢** | 每天自動整理肯德基台灣的優惠代碼，可依品項、外帶外送、餐期與預算篩選，一鍵複製或分享代碼。 | [線上使用](https://kfc.johnwang.app/) |
| **必勝客優惠碼** | 每天自動檢查必勝客台灣官網優惠，依官網分類列出優惠碼，一鍵複製或直接前往訂購。 | [線上使用](https://pizzahut.tw-chengde.com/) |

### ⚙️ 開源自動化專案

以雲端排程執行的例行作業，原始碼公開。

| 專案 | 功能 | 入口 |
| --- | --- | --- |
| **便利帶自動叫件**<br>`call-courier` | 透過雲端排程自動登入並呼叫快遞，依政府辦公日曆跳過放假日。 | [查看原始碼](https://github.com/tw-chengde/call-courier) |
| **LINE 禮物待填地址提醒**<br>`line-gift-pending-address` | 找出 LINE 禮物已付款、收禮人尚未填寫地址的訂單，於下單滿 5 天、8 天時寄信提醒送禮人，並彙整成每日統整信。 | [查看原始碼](https://github.com/tw-chengde/line-gift-pending-address) |

## 我們還做什麼

除了上面公開的工具，我們也為自己與合作品牌開發內部系統，更多案例可參考[程式開發服務](https://tw-chengde.com/development)：

- **[CC 生鮮線上訂購網站](https://cc-fresh-blond.vercel.app/)**：為冷凍生鮮品牌建置的線上訂購網站，支援定點自取、宅配／7-11 取貨、優惠自動計算、即時庫存扣減，以及以聯絡電話查詢與修改訂單。
- **[Twentygo 線上訂購網站](https://twentygo.vercel.app/)**：為冷凍海鮮、肉品與調理包品牌建置的線上訂購網站，免註冊下單、到店自取或冷凍宅配、中文與越南文雙語介面，並可用聯絡電話查詢、修改或取消訂單。
- **電商管理系統**：整合 momo、mo 店+ 等多通路訂單與銷售統計，支援併單、揀貨、出貨與商品 SKU 對照。
- **LINE 訂單轉單機器人**：在 LINE 查詢 momo、mo 店+ 與樂天的未出貨訂單及本月營收，支援出貨確認、列印並寄送出貨單，以及推播處理結果。[了解 LINE 訂單轉單機器人](https://tw-chengde.com/momo)
- **行銷內容排程**：[PTT 自動排程系統](https://tw-chengde.com/ptt-system)等推文與發文排程工具。
- **品牌網站**：建置品牌資訊、服務介紹與合作洽詢入口。

**使用技術**：TypeScript、React／Next.js、Vue／Nuxt · Python、Rust、Playwright、Electron · Cloudflare、Google Cloud

## 合作與聯絡

我們提供[整合行銷](https://tw-chengde.com/integrated-marketing)、商業攝影、影片與動畫製作，以及 [momo 購物代操](https://tw-chengde.com/momo)。可從單一服務開始，或依品牌目標與預算，整合內容製作、系統開發與電商營運。

歡迎提供品牌介紹、合作目標與目前遇到的流程問題，讓我們協助評估合適的合作方案。

[合作洽詢](https://tw-chengde.com/contact/) · 電話：[0902-159-131](tel:+886902159131)
