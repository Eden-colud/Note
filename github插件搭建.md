  ## 📋 系統架構

- **筆記軟體**：Obsidian
    
- **雲端儲存**：GitHub (Private Repository)
    
- **同步引擎**：Obsidian Git 插件 + 本地原生 Git
    
- **監控工具**：GitHub Desktop
    

---

## 🛠 安裝全過程

1. **雲端備份點建立**：
    
    - 在 GitHub 建立私人倉庫 (Private Repo)。
        
    - 透過 **GitHub Desktop** 將雲端倉庫下載 (Clone) 到電腦，並將 Obsidian 的資料夾指向這裡。
        
2. **內功心法 (插件安裝)**：
    
    - 安裝 Obsidian 社群插件：`Obsidian Git` (作者：Denis Olic)。
        
    - 開啟 **Auto commit and sync**，設定為 `30` 分鐘。
        
    - 開啟 **Push on commit and sync** 與 **Pull on startup**。
        

---

## ⚠️ 踩坑與出包紀錄 (Troubleshooting)

在設定過程中，我遇到了幾個關鍵問題，這是我最寶貴的經驗：

### 1. 「找不到工具人」錯誤

- **現象**：執行 Git Push 時跳出 `cannot run command, try to run git` 或 CMD 顯示 `找不到提供模式的檔案`。
    
- **原因**：GitHub Desktop 內建的 Git 是封閉的，系統其他軟體抓不到。電腦必須安裝 **「原生 Git (Git for Windows)」** 才能讓 Obsidian 調用。
    
- **解法**：去官網下載安裝 Git，並在 Obsidian 設定中手動填入路徑 `C:\Program Files\Git\bin\git.exe`。
    

### 2. 「認證關卡」彈窗

- **現象**：第一次 Push 時跳出登入視窗。
    
- **解法**：選擇 **Sign in with your browser**，在瀏覽器按一下授權 (Authorize)，讓電腦獲得上傳權限。
    

### 3. 「幽靈狀態列」

- **現象**：找不到 `Git: ready` 字樣，以為沒在跑。
    
- **解法**：確認 `Show status bar` 已開啟。其實只要手動 Push 成功，系統就會在背景默默運作。
    

### 4. 「官方同步」的干擾

- **現象**：右下角有紅色迴圈，點進去要我付錢買 Obsidian Sync。
    
- **解法**：那是官方付費服務，與我的 Git 方案無關。直接在「核心插件」關閉 `Sync` 功能，眼不見為淨。
    

---

## 💡 未來心得

- **Push** = 推上去（上傳至 GitHub）。
    
- **Pull** = 拉下來（從 GitHub 下載最新版）。
    
- **Commit** = 存檔紀錄（給變動一個理由）。
    

**目前的狀態：完美自動化中！每 30 分鐘自動備份，再也不怕資料弄丟。**

---

### 📝 給自己的小提醒

> 「遇到報錯不要慌，那是電腦在告訴你哪裡路不通。路通了，知識就流動了。」


																-Gimini-