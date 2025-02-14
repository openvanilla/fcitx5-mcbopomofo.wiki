（感謝 [@ltlnx](https://github.com/ltlnx) 提供以下內容）

在 Slackware 中，`fcitx5-mcbopomofo` 為 SlackBuilds.org（SBo）上的第三方套件。您可以使用熟悉的 SlackBuild 套件管理器安裝，或是從 SBo 網站上下載壓縮檔自行安裝。以下將說明 sboui、sbotools、sbopkg 與自行安裝的方法。

以下所有指令都需先用 `sudo su` 成為 root。

## 使用 sboui 安裝

在 sboui 中搜尋「fcitx5-mcbopomofo」（或是「fcitx5」），找到該套件後按下 Enter 選取 Install。

## 使用 sbotools 安裝

```sh
sboinstall fcitx5-mcbopomofo
```

## 使用 sbopkg 安裝

```sh
sqg -p fcitx5-mcbopomofo -o fcitx5-mcbopomofo.sqf
sbopkg -i fcitx5-mcbopomofo.sqf
```

如果您是第一次安裝 fcitx5，請編輯 /etc/environment，加入以下內容：

```sh
GTK_IM_MODULE=fcitx
QT_IM_MODULE=fcitx
XMODIFIERS=@im=fcitx
SDL_IM_MODULE=fcitx
GLFW_IM_MODULE=fcitx
```

然後登出，或是重新啟動系統。

### 自行安裝

如果您對自行編譯安裝 SlackBuild 並不熟悉，請使用上述 SBo 套件管理員。如果您要自行安裝，請先安裝 fcitx5 與依賴套件。接下來：

1. 前往 [fcitx5-mcbopomofo 的 SBo 頁面](http://slackbuilds.org/repository/15.0/misc/fcitx5-mcbopomofo/)。
2. 下載 fcitx5-mcbopomofo-[版本].tar.gz 與 fcitx5-mcbopomofo.tar.gz。
3. 解壓縮 fcitx5-mcbopomofo.tar.gz。
4. 將 fcitx5-mcbopomofo-[版本].tar.gz 複製到 fcitx5-mcbopomofo 資料夾內。（不需解壓縮）
5. 進入 fcitx5-mcbopomofo 資料夾，並執行 `./fcitx5-mcbopomofo.SlackBuild`。

接著請重新啟動 fcitx5。

### 在 fcitx5 設定中啟用小麥注音輸入法

請輸入 `fcitx5-configtool`，然後在「Input Method」中，點選「+ Add Input Method」，然後選擇「小麥注音」。

[[images/manjaro.png|alt=小麥注音輸入法設定]]