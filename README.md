# 簡易電子琴 (Simple Electronic Keyboard)

## 📖 專案簡介
這是一個簡易電子琴程式。專案也實作了「動態調整控制項大小」的功能，讓琴鍵能隨著視窗的縮放自動調整比例。

### ✨ 主要功能與技術亮點
* **共用事件處理 (Shared Event Handler)**：8 個琴鍵按鈕共用同一個 `Click` 事件，透過讀取觸發按鈕的 `TabIndex` (0~7) 來對應陣列中不同的音符頻率，大幅減少重複的程式碼。
* **動態響應式介面 (Dynamic Resizing)**：
  * 在 `Load` 事件中記錄視窗與控制項的初始長寬比。
  * 在表單的 `SizeChanged` 事件中，根據視窗縮放的比例，動態重新計算並設定所有琴鍵按鈕的大小與位置。
---

## 🚀 執行說明

### 操作步驟
1. 啟動程式後，畫面會顯示 8 個琴鍵（分別標示 Do, Re, Mi, Fa, Sol, La, Si, Do）。
2. **彈奏測試**：使用滑鼠點擊任意琴鍵，電腦將會發出對應頻率的聲音，每個音符持續 0.3 秒。
3. **介面縮放測試**：使用滑鼠拖曳視窗的邊緣或右下角來放大、縮小視窗，可以觀察到內部的琴鍵按鈕會跟著視窗大小自動等比例縮放。

---

## 📸 程式截圖

*(📝 提示：請將下方的圖片路徑換成你實際截取的圖片檔名)*

### 1. 程式初始主介面
<img width="794" height="346" alt="image" src="https://github.com/user-attachments/assets/0fa3c2fe-3ec8-48c2-b8c3-00ba40058d0e" />


### 2. 動態縮放測試 (視窗放大後)
<img width="1021" height="522" alt="image" src="https://github.com/user-attachments/assets/766c783a-3fd5-4f15-9cb9-4c9a5bfe577f" />
---
