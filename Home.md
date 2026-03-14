## 使用說明

- 基本使用，請參考 [使用手冊](wiki/使用手冊)，如有不足，也可以參考 [macOS 版本使用手冊](https://github.com/openvanilla/McBopomofo/wiki/%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8A#%E5%9F%BA%E6%9C%AC%E4%BD%BF%E7%94%A8)
- [常見問題](https://github.com/openvanilla/fcitx5-mcbopomofo/wiki/%E5%B8%B8%E8%A6%8B%E5%95%8F%E9%A1%8C)：自訂詞庫檔案位置、常見疑難雜症等等

## 安裝說明

小麥注音輸入法的 fcitx5 版本基於 fcitx5 框架，因此，只要是能夠執行 fcitx5 的環境，都可以使用小麥注音輸入法。包括多種的 Linux 發行版、FreeBSD、Raspberry Pi 等等。

- [Arch Linux/Manjaro](如何在-Arch-Linux-及-Manjaro-上安裝-fcitx5-mcbopomofo)
- [Fedora](如何在-Fedora-上安裝-fcitx5-mcbopomofo)
- [Flatpak](使用-Flatpak-安裝--fcitx5-mcbopomofo)：在 Ubuntu、Fedora、Manjaro …等許多發行版本上，可以使用 Flatpak 安裝小麥注音輸入法
- [FreeBSD](如何在-FreeBSD-上安裝-fcitx5-mcbopomofo)
- [NixOS](如何在-NixOS-上安裝-fcitx5-mcbopomofo)
- [Raspberry Pi](如何在-Raspberry-Pi-OS-上安裝-fcitx5-mcbopomofo)
- [Slackware](如何在-Slackware-上安裝-fcitx5-mcbopomofo)
- Ubuntu
  - 在安裝小麥輸入法之前，需要先安裝 fcitx5，請參考：[如何在 Ubuntu 中安裝 fcitx5](如何在-Ubuntu-中安裝-fcitx5)
  - Ubuntu 21.10 以上版本: 請參考 [README](https://github.com/openvanilla/fcitx5-mcbopomofo/blob/master/README.md#%E5%AE%89%E8%A3%9D%E6%96%B9%E5%BC%8F) 從原始碼編譯安裝
  - Ubuntu 20.04 的 fcitx 版本比較舊，請參考 [Ubuntu 20.04 LTS 上編譯](wiki/如何在-Ubuntu-20.04-LTS-上編譯)
  - 除了 Ubuntu 之外，以上安裝方式適用其他 Ubuntu 發行版本，像是 Xubuntu、Lubuntu、Ubuntu Mate…
  - 以上安裝方式也適用於 [Debian](https://www.debian.org/)、[Zorin](https://zorin.com/os/)、[Pop!\_OS](https://pop.system76.com/)、[Linux Mint](https://www.linuxmint.com/) 等發行版本
- [WSL2 (Windows Subsystem for Linux)](如何在-WSL2-中安裝-fcitx5-mcbopomofo)
- Crostini：在 Chromebook 上，也有一套 Linux 環境 Crostini，裡頭的發行版本是 Debian。雖然也可以用上述在 Debian/Ubuntu 上的方式安裝 fcitx5 再安裝 fcitx5-mcbopomofo，但小麥其實有 Chrome OS 版本，可以使用這個版本在 Crostini 中，在各種 Gnome 應用中打字。請參考 [在 Crostini 當中使用 Chrome OS 的輸入法](https://github.com/openvanilla/McBopomofoWeb/wiki/%E5%9C%A8-Crostini-%E7%95%B6%E4%B8%AD%E4%BD%BF%E7%94%A8-Chrome-OS-%E7%9A%84%E8%BC%B8%E5%85%A5%E6%B3%95)

## 問題回報

由於這個版本的詞庫，與 macOS 版本共用，因此，詞庫相關的問題，請回報到 [McBopomofo 的 issue tracker](https://github.com/openvanilla/McBopomofo/issues)

## 開發相關

- 小麥注音 fcitx 版本的鍵盤事件邏輯、演算法以及狀態機設計，大致與其他平台上的版本相同，請參考 macOS 版本的 [程式架構](https://github.com/openvanilla/McBopomofo/wiki/%E7%A8%8B%E5%BC%8F%E6%9E%B6%E6%A7%8B)
- 詞庫相關部分，請參見 [詞庫開發說明](https://github.com/openvanilla/McBopomofo/wiki/%E8%A9%9E%E5%BA%AB%E9%96%8B%E7%99%BC%E8%AA%AA%E6%98%8E)
