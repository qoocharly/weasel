# 【小狼毫】輸入法（卷軸模式實驗分支）
================

式恕堂 版權所無

本倉庫基於 [中州韻輸入法引擎／Rime Input Method Engine](https://github.com/rime) 及官方 Windows 前端 [Weasel（小狼毫）](https://github.com/rime/weasel) 開發。

本分支在保留小狼毫原有輸入法功能的基礎上，加入**卷軸式候選詞顯示（實驗功能）**，嘗試提供類似搜狗輸入法、QQ 拼音的多行候選詞瀏覽方式。

> 本倉庫為社群修改分支，並非 Rime／Weasel 官方發行版。卷軸模式仍屬實驗功能；不同 Windows 應用程式及輸入框的顯示、按鍵交互可能存在差異。使用前請備份個人 Rime 配置。

[![Latest release](https://img.shields.io/github/v/release/qoocharly/weasel)](https://github.com/qoocharly/weasel/releases/latest)
[![Build status](https://github.com/qoocharly/weasel/actions/workflows/commit-ci.yml/badge.svg)](https://github.com/qoocharly/weasel/actions)
[![Upstream](https://img.shields.io/badge/upstream-rime%2Fweasel-blue)](https://github.com/rime/weasel)

授權條款：GPLv3（請同時遵循上游及第三方依賴各自的授權條款）

項目主頁：https://rime.im

本分支項目頁面：https://github.com/qoocharly/weasel

您可能還需要 RIME 用於其他操作系統的發行版：

  * ibus-rime、fcitx5-rime 或 fcitx-rime 用於 Linux
  * 【鼠鬚管】用於 macOS（64 位）

卷軸式候選詞（實驗功能）
----------------------

### 功能介紹

卷軸模式旨在讓候選詞以**多行、多列**方式排列，使用者可以在同一個候選窗口中瀏覽更多候選詞，減少逐頁翻找候選詞的次數。

與小狼毫原有的單行候選欄不同，卷軸模式的設計目標包括：

  * 展開候選詞後，以多行方式顯示候選項目。
  * 每行排列多個候選詞，方便快速瀏覽。
  * 使用方向鍵在候選行之間移動，並透過數字鍵選取候選詞。
  * 保留原有小狼毫輸入方式；關閉卷軸模式後，恢復一般候選欄行為。

### 啟用與關閉

在 Windows 工作列通知區域找到小狼毫／輸入法圖示，按右鍵打開菜單，在「輸入法設定」附近找到「卷軸模式」選項，勾選即可啟用；再次點選可關閉。

不同版本的菜單文字或位置可能略有差異。若安裝後沒有看到「卷軸模式」，請先確認安裝的是本分支的卷軸模式構建版本，而非 Rime 官方原版安裝包。

### 預設按鍵操作

目前實驗版本的設計按鍵如下；若個別版本的實際行為與此處不同，請以該版本的程式實作及發行說明為準。

| 按鍵 | 預期操作 |
| --- | --- |
| `PageDown` | 展開卷軸候選列表，或切換至下一屏候選詞 |
| `PageUp` | 切換至上一屏候選詞 |
| `↑`／`↓` | 在候選行之間移動 |
| `1`～`5` | 選取目前行對應位置的候選詞 |
| `Space` | 選取目前行的首個候選詞 |
| `Esc` | 收起卷軸候選列表 |

目前版本以每行 5 個候選詞、每屏最多 4 行作為實驗布局；後續可能依實際使用體驗調整。

### 相容性與已知限制

卷軸模式屬於 Weasel Windows 前端的候選窗口顯示與按鍵交互修改，並非雾凇拼音或其他 Rime 輸入方案的詞庫功能。原則上可搭配不同 Rime 輸入方案使用，但實際效果取決於 Weasel、librime、輸入方案及目標應用程式。

部分瀏覽器網頁輸入框、Electron 應用程式或其他使用不同文字服務介面的程式，可能與一般 Windows 桌面程式呈現不同。若遇到候選詞重疊、仍顯示為單行、方向鍵行為異常等問題，請在提交 Issue 時附上：

  * Windows 版本及系統位元數
  * 小狼毫版本或 Release 標籤
  * 使用的 Rime 輸入方案
  * 發生問題的應用程式及版本（例如瀏覽器名稱）
  * 操作步驟與截圖

安裝輸入法
----------

本品適用於 Windows 8.1 ~ Windows 11。

初次安裝時，安裝程序將顯示「安裝選項」對話框。

若要將【小狼毫】註冊到繁體中文（臺灣）鍵盤佈局，請在「輸入語言」欄選擇「中文（臺灣）」，再點擊「安裝」按鈕。

安裝完成後，仍可由開始菜單打開「安裝選項」更改輸入語言。

### 下載卷軸模式版本

請前往本分支的 [GitHub Releases](https://github.com/qoocharly/weasel/releases) 頁面，下載最新發行版本中的 Windows 安裝包。

若尚未建立正式 Release，也可暫時從 [GitHub Actions](https://github.com/qoocharly/weasel/actions) 對應的成功構建記錄中，在頁面底部的 **Artifacts** 區域下載測試構建產物。Actions Artifact 是 CI 暫存構建產物，與 Releases 中的正式發行版本不同。

升級或覆蓋安裝前，建議備份使用者資料夾 `%AppData%\\Rime`。一般情況下，覆蓋安裝不需要刪除個人詞庫及配置；如安裝後功能或菜單未更新，可先退出並重新啟動小狼毫，必要時重新啟動 Windows。

使用輸入法
----------

選取輸入法指示器菜單裏的【中】字樣圖標，開始用小狼毫寫字。

可通過快捷鍵 <kbd>Ctrl+`</kbd> 或 <kbd>F4</kbd> 呼出方案選單、切換輸入方式。

定製輸入法
----------

通過 開始菜單 » 小狼毫輸入法 訪問設定工具及常用位置。

用戶詞庫、配置文件位於 `%AppData%\\Rime`，可通過菜單中的「用戶文件夾」打開。高水平玩家調教 Rime 輸入法常會用到。

修改詞庫、配置文件後，須「重新部署」方可生效。

定製 Rime 的方法，請參考 Wiki [《定製指南》](https://github.com/rime/home/wiki/CustomizationGuide)。如需定製 Weasel 獨有的樣式和行為，請參考上游倉庫 [Wiki 頁面](https://github.com/rime/weasel/wiki)。

從源碼構建與自動編譯
------------------

本分支沿用 Weasel 上游工程的構建方式。開發者可在 [GitHub Actions](https://github.com/qoocharly/weasel/actions) 查看工作流程及構建結果。

如需手動觸發卷軸模式構建，請在 Actions 中選擇名稱包含 Weasel Scroll 的工作流程，並依照該工作流程的觸發方式執行。成功後可從對應的 workflow run 頁面下載 Artifacts。

若要將安裝包發佈至 GitHub Releases，工作流程必須包含建立／更新 Release 及上傳附件的步驟；僅上傳 Actions Artifact 並不會自動建立 Release。發佈版本及下載檔案請以 [Releases 頁面](https://github.com/qoocharly/weasel/releases)實際顯示內容為準。

致謝
----

### 輸入方案設計：

  * 【朙月拼音】系列及【八股文】詞典
    - 部分數據來源於 CC-CEDICT、Android 拼音、新酷音、opencc 等開源項目
    - 維護者：佛振、瑾昀
  * 【注音／地球拼音】
    - 維護者：佛振、瑾昀
  * 【倉頡五代】
    - 發明人：朱邦復先生
    - 碼表源自 www.chinesecj.com
    - 構詞碼表作者：惜緣

【五筆】【粵拼】【上海／蘇州吳語】【中古漢語拼音】【國際音標】等衆多方案
不再以安裝包預裝形式提供。可由 <https://github.com/rime/plum> 下載安裝。

### 程序設計：

  * [佛振](https://github.com/lotem)
  * [鄒旭](https://github.com/zouxu09)
  * [Xiangyan Sun](https://github.com/wishstudio)
  * [Prcuvu](https://github.com/Prcuvu)
  * [nameoverflow](https://github.com/nameoverflow)
  * [fxliang](https://github.com/fxliang)
  * [Azuk 443](https://github.com/determ1ne)

查看更多 [代碼貢獻者](https://github.com/rime/weasel/graphs/contributors)。

本分支的卷軸模式修改及相關貢獻，請參考本倉庫的提交記錄。

### 美術：

  * 圖標設計／[Patricivs](https://github.com/Patricivs)
  * 配色方案／Aben、P1461、Patricivs、skoj、佛振、五磅兔

### 本品引用了以下開源軟件：

  * [Boost C++ Libraries](http://www.boost.org/)（Boost Software License）
  * [curl](https://curl.haxx.se/)（MIT/X derivate license）
  * [google-glog](https://github.com/google/glog)（BSD 3-Clause License）
  * [Google Test](https://github.com/google/googletest)（BSD 3-Clause License）
  * [LevelDB](https://github.com/google/leveldb)（BSD 3-Clause License）
  * [librime](https://github.com/rime/librime)（BSD 3-Clause License）
  * [marisa-trie](https://github.com/s-yata/marisa-trie)（BSD 2-Clause License, LGPL 2.1）
  * [OpenCC／開放中文轉換](https://github.com/BYVoid/OpenCC)（Apache License 2.0）
  * [plum](https://github.com/rime/plum)（GNU Lesser General Public License v3.0）
  * [WinSparkle](https://github.com/vslavik/winsparkle)（MIT License）
  * [yaml-cpp](https://github.com/jbeder/yaml-cpp)（MIT License）
  * [7-Zip](https://www.7-zip.org)（GNU LGPLv2.1+ with unRAR restriction）

問題與反饋
----------

如發現本分支卷軸模式或小狼毫程序有 bug，請到本分支 GitHub 回報：

<https://github.com/qoocharly/weasel/issues>

歡迎提交 pull request：

<https://github.com/qoocharly/weasel/pulls>

Rime 輸入法（不限於 Windows 平臺）功能、使用方法與配置相關的問題，請反饋到上游專案：

<https://github.com/rime/home/issues>

聯繫方式
--------

技術交流，歡迎光臨 [Rime 代碼之家](https://github.com/rime/home)，或致信 Rime 開發者 <rimeime@gmail.com>。

謝謝！
