以下說明在 Raspberry Pi OS (Debian version 11 "bulleye") 安裝小麥注音的方式：

## 從原始檔組譯安裝

在 Raspberry Pi 上面安裝，跟在 Ubuntu 21 上一樣，請參考 [README 說明](https://github.com/openvanilla/fcitx5-mcbopomofo#%E5%AE%89%E8%A3%9D%E6%96%B9%E5%BC%8F)，先用 `sudo apt install` 安裝相關開發套件，再從原始碼編譯就可以安裝。

## 已知問題

1. fcitx5 可能無法正確啟用小麥注音，原因是 `~/.local/share/fcitx5` 這個目錄不存在。請執行 `mkdir -p ~/.local/share/fcitx5` 再重新啟動 fcitx5 應該就能排除這個問題。
2. 編譯時有許多 gcc 警告，可能跟 Raspberry Pi OS 附的 C++ 程式庫版本有關，但不影響組譯安裝。

## 螢幕截圖

![mcbopomofo-on-raspberry-pi](https://user-images.githubusercontent.com/25210/161346123-8b82412e-186b-4ff0-8306-7d24f82898fe.png)
