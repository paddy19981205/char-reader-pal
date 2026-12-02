# 稿紙 OCR

將一至兩張繁體中文手寫稿紙圖片轉成可編輯、可複製的文字，並保留原圖供對照。

這是一個 AI 教育工具原型：把圖片輸入、辨識狀態、原圖檢視與文字修訂放在同一個操作流程中。它用來探索手寫稿紙的辨識與核對方式，不提供正式準確率保證。

## 操作流程

1. 上傳或拖入一至兩張 JPG／PNG 稿紙圖片，可依序提供正面與背面。
2. 後端逐頁辨識後合併文字，依剩餘處理時間嘗試第二輪校對。
3. 放大、縮小或拖動原圖，對照右側辨識結果。
4. 修改文字並複製；需要換稿時可重新上傳。

若第二輪校對逾時、失敗或辨識已花費較長時間，後端會回傳第一輪辨識結果，並以 proofread 欄位區分是否完成校對。

## 產品重點

- **讀序與結構**：辨識提示涵蓋直書由上到下、由右到左，以及題號和段落。
- **原圖對照**：保留圖片預覽與縮放操作，讓人可以核對文字。
- **可修訂輸出**：結果可直接編輯、複製。
- **狀態與失敗處理**：呈現處理中、完成與失敗狀態；第二輪失敗時保留第一輪結果。

提示詞中的要求是設計意圖，不能當成模型已正確遵守的證據。第二輪校對僅收到 OCR 文字，沒有重新看圖，因此仍可能誤改或漏字；使用結果需對照原稿。

## 程式結構

| 檔案 | 工作 |
| --- | --- |
| [src/pages/Index.tsx](src/pages/Index.tsx) | 圖片上傳、狀態、縮放與文字編輯 |
| [supabase/functions/ocr/index.ts](supabase/functions/ocr/index.ts) | 逐頁辨識、第二輪校對與失敗回退 |
| [src/integrations/supabase/client.ts](src/integrations/supabase/client.ts) | 前端呼叫後端服務 |

## 本機開發

前端使用 React、TypeScript、Vite、Tailwind CSS 與 shadcn/ui；OCR 透過 Supabase Edge Function 呼叫 AI 服務。

```sh
npm ci
npm run dev
```

前端需設定 VITE_SUPABASE_URL 與 VITE_SUPABASE_PUBLISHABLE_KEY。完整辨識流程另需部署 ocr Edge Function，並在後端設定 LOVABLE_API_KEY。只啟動前端不等於已備妥辨識服務。

```sh
npm test
npm run build
npm run lint
```

目前 repo 只有基本範例測試，尚未提供可重現的 OCR 準確率評估。

## 作者

[Philo Huang](https://github.com/paddy19981205) — Product Builder & Product Manager

[作品集](https://philohuang.lovable.app/) · [LinkedIn](https://www.linkedin.com/in/pei-ming-philo-huang-94a9b725b/)
