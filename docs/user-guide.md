# User guide

[中文](#使用說明)

## First run

1. Extract `GameAutomation-win-Portable.zip` completely and run `GameAutomation.exe`.
2. Choose **Start Fresh** (使用新設定). If you used an older version, choose **Import Existing Data** (匯入舊版資料) and select its `user-data` folder, or the folder containing the old `GameAutomation.exe` if there is none.
3. Enter the activation code.
4. Open **Windows**, choose how many game windows to use and select **Set up windows**.
5. Select **Open all** and sign in to the game inside each window the first time. Each window remembers its own sign-in.
6. Create tasks on **Auto tasks**, or start one from **Quick actions** on the home page.

After importing old data, schedules stay paused until you check them and reopen the app.

## Pages

| Page | Use |
|---|---|
| Home | Today's tasks, next schedule and quick actions |
| Windows | Set up, open, rename and refresh game windows; set the FPS of each |
| Auto tasks | Create, edit, duplicate, enable or run scheduled tasks |
| Combat | Set cities and teams, and enable auto dispatch per window |
| Shop, Security | Run shop purchases and bounty missions with saved presets |
| 過關斬將 (Challenge) | Select windows, set a target stage, and arrange talents and skill priorities |
| Tools | Redeem codes in batches; view the book collection and draw records |
| Settings | Language, appearance, windows, schedule and updates |

War, mail and label tasks, Hulao, Collect and the operation log are hidden until **Management features** is enabled in Settings.

## Updating

Go to **Settings → About**, check for updates and confirm the restart. The app downloads a smaller delta package when it can, or the full package otherwise. Keep the whole program folder together when moving it.

## Common questions

**Windows shows a warning.** The program has no Windows code-signing certificate. Compare the download's hash with `SHA256.txt` in the release.

**Can I use it offline?** Once activated, the app accepts the last valid activation for up to three days without a connection to the activation service. The game itself still needs a connection.

**Where is my data?** In `user-data`, beside the program. Do not share this folder; it holds your settings and activation data.

---

# 使用說明

## 首次使用

1. 完整解壓 `GameAutomation-win-Portable.zip`，執行 `GameAutomation.exe`。
2. 選「使用新設定」。用過舊版就選「匯入舊版資料」，選擇 `user-data`；沒有這個資料夾，就選舊版 `GameAutomation.exe` 所在的資料夾。
3. 輸入啟用碼。
4. 在「遊戲視窗」選擇數量並建立。
5. 按「開啟全部」，首次要在每個視窗內登入遊戲，之後各視窗會記住自己的登入。
6. 在「自動任務」新增任務，或從主頁「快速操作」直接開始。

匯入舊資料後排程會先暫停，確認設定後重新開啟助手。宣戰、發信、城標、收集、虎牢及操作日誌預設隱藏，在設定開啟「管理功能」後才會顯示。

## 過關斬將

在「過關斬將」選擇要執行的視窗，設定目標關卡、天賦與秘笈優先順序，再開始執行。各視窗可同時進行，打過目標關卡後會暫停並結算。

## 更新

到「設定 → 關於」檢查更新，下載後確認重新啟動。有相容的舊包時使用較小的差異包，否則下載完整包。搬移程式時要連同整個資料夾。

## 常見問題

- **系統顯示警告：** 程式沒有 Windows 程式碼簽章，可用 release 內的 `SHA256.txt` 核對下載檔。
- **離線使用：** 啟用後，連不上驗證服務時最多沿用最近的有效資格 3 天；遊戲本身仍要連線。
- **資料位置：** 設定、排程和啟用資料放在程式旁的 `user-data`，不要分享這個資料夾。
