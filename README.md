# Windows Android-Style Font & Smooth Rendering Pack
**Windows 安卓字體與平滑渲染優化包（思源黑體 Noto Sans TC + MacType）**

[繁體中文](#-繁體中文說明-traditional-chinese) | [简体中文](#-简体中文说明-simplified-chinese) | [English](#-english-instructions)

---

### 📦 檔案清單 / 文件列表 / Package Contents

| 檔案名稱 (File Name) | 用途說明 (Description) |
| :--- | :--- |
| `MacTypeInstaller_2025.6.9.exe` | MacType 字體渲染引擎安裝程式 (Font Rendering Engine Installer) |
| `AndroidFont_Install.reg` | 一鍵套用思源黑體與無顆粒平滑渲染登錄檔 (Apply Font & Clean Render) |
| `AndroidFont_Uninstall.reg` | 一鍵還原 Windows 原廠預設字型登錄檔 (Restore Windows Default Font) |

---

## 繁體中文說明 (Traditional Chinese)

### 💡 專案簡介
解決 Windows 10/11 預設「微軟正黑體」筆畫過細、邊緣銳利刺眼與現代介面扁平化的問題。透過 **登錄檔替換思源黑體（Medium / Bold 黃金比例）** 搭配 **MacType（`Chawye Hsu` 設定檔）**，讓全系統介面呈現如 Android 手機般圓潤、立體且零顆粒的閱讀體驗。

### 🚀 安裝步驟

#### 前置準備：安裝思源黑體
1. 前往 [Google Fonts 思源黑體頁面](https://google.com "Google Fonts Noto Sans TC") 下載完整字型包。
2. 解壓縮後開啟 **`static`**（靜態字型）資料夾，全選所有 `.ttf` 檔案。
3. 點擊滑鼠右鍵 ➔ 選擇 **「為所有使用者安裝」**（務必包含 `Regular`、`Medium`、`Bold` 字重）。

#### 步驟 1：套用系統登錄檔
1. 雙擊執行 **`AndroidFont_Install.reg`**，一路點擊「是」與「確定」。
> **原理說明**：解除系統對微軟正黑體與 `Segoe UI`（含 WinUI 可變字型）的鎖定，全系統轉向思源黑體 `Medium/Bold`，並將底層 `Gamma` 歸零為 `1000`，避免與 MacType 疊加產生顆粒毛刺。

#### 步驟 2：安裝與設定 MacType
1. 執行 **`MacTypeInstaller_2025.6.9.exe`** 完成安裝，並開啟「MacType 用戶精靈」。
2. **載入模式**：選擇 **「服務模式 (Service)」** 或 **「登錄檔模式 (Registry)」**。
3. **設定檔 (Profile)**：選擇 **`Chawye Hsu`**。

#### 步驟 3：重新啟動電腦（關鍵）
* 完成後請點擊開始功能表的 **「重新啟動」** 讓系統刷新字型快取。（⚠️ 請勿只做「登出」或「關機再開機」，快速啟動會保留舊快取）。

### 🔄 如何還原 Windows 原廠預設值
1. 透過 MacType 精靈停用服務，或直接解除安裝 MacType。
2. 雙擊執行 **`AndroidFont_Uninstall.reg`** 並確認匯入。
3. **「重新啟動」** 電腦，系統即 100% 恢復出廠預設字型與渲染。

### ⚠️ 常見問題排解
* **遊戲反作弊衝突**：若個別線上遊戲啟動閃退，請在 MacType 設定檔編輯器中，於 `[ExcludeModule]` 區塊下加入該遊戲主程式的 `.exe` 檔名（例如 `VALORANT.exe`）即可排除。

---

## 简体中文说明 (Simplified Chinese)

### 💡 项目简介
解决 Windows 10/11 默认“微软正黑体/雅黑”笔画过细、边缘锐利刺眼与现代界面扁平化的问题。通过 **注册表替换思源黑体（Medium / Bold 黄金比例）** 搭配 **MacType（`Chawye Hsu` 配置文件）**，让全系统界面呈现如 Android 手机般圆润、立体且无颗粒的阅读体验。

### 🚀 安装步骤

#### 前置准备：安装思源黑体
1. 前往 [Google Fonts 思源黑体页面](https://google.com "Google Fonts Noto Sans TC") 下载完整字体包。
2. 解压缩后打开 **`static`**（静态字体）文件夹，全选所有 `.ttf` 文件。
3. 点击鼠标右键 ➔ 选择 **“为所有用户安装”**（务必包含 `Regular`、`Medium`、`Bold` 字重）。

#### 步骤 1：应用系统注册表
1. 双击运行 **`AndroidFont_Install.reg`**，一路点击“是”与“确定”。
> **原理说明**：解除系统对微软正黑体与 `Segoe UI`（含 WinUI 可变字体）的锁定，全系统转向思源黑体 `Medium/Bold`，并将底层 `Gamma` 归零为 `1000`，避免与 MacType 叠加产生颗粒毛刺。

#### 步骤 2：安装与设置 MacType
1. 运行 **`MacTypeInstaller_2025.6.9.exe`** 完成安装，并打开“MacType 用户向导”。
2. **加载模式**：选择 **“服务模式 (Service)”** 或 **“注册表模式 (Registry)”**。
3. **配置文件 (Profile)**：选择 **`Chawye Hsu`**。

#### 步骤 3：重新启动电脑（关键）
* 完成后请点击开始菜单的 **“重新启动”** 让系统刷新字体缓存。（⚠️ 请勿只做“注销”或“关机再开机”，快速启动会保留旧缓存）。

### 🔄 如何还原 Windows 原厂默认值
1. 通过 MacType 向导停用服务，或直接卸载 MacType。
2. 双击运行 **`AndroidFont_Uninstall.reg`** 并确认导入。
3. **“重新启动”** 电脑，系统即 100% 恢复出厂默认字体与渲染。

### ⚠️ 常见问题排解
* **游戏反作弊冲突**：若个别联机游戏启动闪退，请在 MacType 配置文件编辑器中，于 `[ExcludeModule]` 区块下加入该游戏主程序的 `.exe` 文件名即可排除。

---

## English Instructions

### 💡 Overview
Fixes the thin, jagged, and flat font rendering on Windows 10/11. By combining **Registry Font Substitution (Noto Sans TC Medium/Bold)** with **MacType (`Chawye Hsu` profile)**, this pack delivers smooth, rounded, and crisp Android-like typography across both legacy Win32 apps and modern WinUI interfaces.

### 🚀 Installation Guide

#### Prerequisites: Install Noto Sans TC
1. Download the full font family from [Google Fonts Noto Sans TC](https://google.com "Google Fonts Noto Sans TC").
2. Extract the archive, open the **`static`** folder, and select all `.ttf` files.
3. Right-click ➔ Select **"Install for all users"** (Ensure `Regular`, `Medium`, and `Bold` weights are installed).

#### Step 1: Apply the Registry Patch
1. Double-click **`AndroidFont_Install.reg`** and confirm with **Yes** ➔ **OK**.
> **How it works**: Unlocks default system fonts (`Microsoft JhengHei` & `Segoe UI` variable fonts), maps UI weights to `Noto Sans TC Medium/Bold`, and resets native Windows `Gamma` to `1000` to prevent grainy over-sharpening when paired with MacType.

#### Step 2: Install & Configure MacType
1. Run **`MacTypeInstaller_2025.6.9.exe`** and launch the **MacType Wizard**.
2. **Loading Mode**: Choose **Service** or **Registry** mode.
3. **Profile**: Select **`Chawye Hsu`**.

#### Step 3: Restart Your PC (Required)
* Click **Restart** from the Windows Start Menu to flush the system font cache. *(⚠️ Do not just Sign out or Shut down, as Windows Fast Startup retains old font caches).*

### 🔄 How to Restore Defaults
1. Disable the service via MacType Wizard, or uninstall MacType.
2. Double-click **`AndroidFont_Uninstall.reg`** and confirm.
3. **Restart** your PC to completely restore original Windows fonts and rendering settings.

### ⚠️ Troubleshooting
* **Anti-Cheat Game Compatibility**: If an online game crashes on launch, open your MacType profile editor and add the game's executable name (e.g., `Game.exe`) under the `[ExcludeModule]` section.
