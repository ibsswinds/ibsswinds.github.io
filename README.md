# 群風國企材棒球數據

## 上架（GitHub Pages）
1. 建立新的 repository，把 index.html、data.js、README.md 上傳到最外層。
2. Settings → Pages → Source 選「Deploy from a branch」，Branch 選 main 和 / (root)，按 Save。
3. 等幾分鐘，同一頁會顯示網址。

## 更新
資料都在 data.js，版面和功能在 index.html。更新時上傳新的 data.js 覆蓋舊的即可。
- G：單場資料（來自 box score PDF）
- A：進階數據（來自盃賽 CSV）
- FD：守備數據（來自盃賽 CSV）

盃賽名稱在三處要一字不差。學年依比賽日期自動判斷（8 月起算新學年）。

## 注意
GitHub Pages 的網站任何拿到網址的人都能看。免費帳號需要公開 repository，data.js 內的姓名與成績也會公開。
noindex 只是請搜尋引擎不要收錄，不是密碼保護。
