
# Elevator3DAndroidAPKplugins {
    id 'com.android.application' version '8.5.2' apply false
}

org.gradle.jvmargs=-Xmx2048m -Dfile.encoding=UTF-8
android.useAndroidX=false
android.nonTransitiveRClass=true

# 3D 電梯材質設定器 — 免裝任何軟體，雲端 1 分鐘自動產出 Android APK

本專案專為**電腦沒有安裝 UE5、Visual Studio 或 Android Studio** 的使用者設計：
- 內含完整 **Android 原生硬體加速 WebGL2 專案** 與 **100% 離線運作的 3D 電梯 PBR 引擎**（支援外門／門框／內門獨立換材質、四大電梯廠商風格預設、20 種寫實 PBR 材質、條狀視窗玻璃門、**手機左下角虛擬搖桿第一人稱漫遊**）。
- 已內建 **GitHub Actions 雲端自動打包設定**，只要上傳到免費的 GitHub 倉庫，GitHub 雲端伺服器會在約 **1 分鐘內自動編譯出可安裝的 `.apk`（約 1.5 MB）**！

---

## 電腦免裝任何軟體，4 步驟直接拿到 APK

1. **建立免費 GitHub 倉庫**
   - 登入 [GitHub](https://github.com) → 點擊右上角 **`+`** → **New repository（新增儲存庫）** → 名稱輸入 `Elevator3DAndroidAPK` → 點 **Create repository（建立儲存庫）**。

2. **把本資料夾上傳到 GitHub（用瀏覽器拖拉即可）**
   - 在剛建好的倉庫頁面，點擊 **`uploading an existing file`（上傳現有檔案）**。
   - 打開本機資料夾 `C:\Users\brian\.gemini\antigravity\scratch\Elevator3DAndroidAPK`，把裡面的全部資料夾與檔案（包含隱藏資料夾 `.github`、`app`、`build.gradle`、`settings.gradle`、`gradle.properties`）一起拖曳進網頁中。
   - > **注意**：Windows 檔案總管請確認上方 **檢視 > 顯示 > 隱藏的項目** 已勾選，確保 `.github` 資料夾有一起上傳！
   - 捲到頁面最下方點擊綠色按鈕 **Commit changes（提交變更）**。

3. **等待 1 分鐘自動編譯並下載 `.apk`**
   - 點擊倉庫上方的 **Actions（動作）** 分頁。
   - 您會看到名為 **`Build Android APK`** 的工作正在執行，約 40–60 秒後會變成**綠色打勾（✅）**。
   - 點進去該次記錄，捲到最下方 **Artifacts（建置產物）**，點擊 **`Elevator3DStudio-Android-APK`** 即可下載壓縮檔，解壓縮裡面就是 **`Elevator3DStudio-Android.apk`**！

4. **傳到 Android 手機安裝**
   - 把 `Elevator3DStudio-Android.apk` 用 USB、LINE 或 Google Drive 傳到手機。
   - 在手機上點擊該檔案（若系統提示安全性警告，請允許「安裝未知來源應用程式」），安裝完成後桌面就會出現 **「3D 電梯材質設定器」** App，**完全離線也能隨時開啟展示**！

---

## 手機操作重點

- **360° 展示模式（預設）**：單指拖曳旋轉、雙指縮放、直接點擊 3D 電梯上的外門／內門／牆面／地板即可快速換材質；點右上角 **「換材質」** 開啟完整材質與四大廠預設面板。
- **第一人稱漫遊模式**：點上方 **「第一人稱漫遊」** 按鈕，左下角會出現**觸控虛擬搖桿**，可從大廳往前走近電梯、按 **「全開」** 走進電梯車廂內，再用右半螢幕拖曳 360° 環視！

pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}

dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
    }
}

rootProject.name = "Elevator3DStudio"
include(":app")
