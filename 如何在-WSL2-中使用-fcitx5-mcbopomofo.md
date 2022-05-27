在 Windows 上，我們可以使用 WSL 建立 Linux 環境，我們也可以在 WSL 中使用 fcitx5-mcbopomofo。由於 fcitx5-mcbopomofo 是在 fcitx5 下的輸入法，fcitx5 是一套在 GUI 環境下的輸入法框架，而微軟是在 WSL2 以上，才能夠執行具有 GUI 的 Linux 應用程式，以下說明所基於的環境，是在 Windows 11 上，透過 WSL2 使用 Ubuntu 22.04。

## 安裝 WSL2

* 請先用系統管理員權限打開一個命令提示視窗，然後輸入 `dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart`，啟用 WSL 功能。
* 請先參考 [微軟的官方說明](https://docs.microsoft.com/zh-tw/windows/wsl/install)，尤其是當中「從 WSL 1 升級至 WSL　2 的版本」這一段。在命令提示視窗中，輸入 `wsl --set-version 2`　指令，您也可能需要額外安裝的套件。
* 接著，打開 Microsoft Store，[安裝 Ubuntu 22.04 LTS](https://www.microsoft.com/store/productId/9PN20MSR04DW)。
* 在第一次啟動之後，先更新一次系統。請輸入 `sudo apt update` 與 `sudo apt upgrade`