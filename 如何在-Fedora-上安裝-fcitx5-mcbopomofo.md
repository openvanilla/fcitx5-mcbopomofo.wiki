# 使用 Copr 第三方套件庫安裝

感謝 [apicalshark 提供 Copr 套件](https://github.com/openvanilla/fcitx5-mcbopomofo/discussions/178)。

```bash
sudo dnf install fcitx5  # 還沒安裝 fcitx5 的話，先安裝 fcitx5

sudo dnf copr enable apicalshark/fcitx5-mcbopomofo
sudo dnf install fcitx5-mcbopomofo
```

詳細套件資訊可參閱: https://copr.fedorainfracloud.org/coprs/apicalshark/fcitx5-mcbopomofo/

# 從原始碼安裝

- [安裝相關套件](#安裝相關套件)
- [編譯](#編譯)
- [在 Fedora 的 Gnome 桌面環境中使用 fcitx5](#在-fedora-的-gnome-桌面環境中使用-fcitx5)

![Fedora](images/fedora.png)

感謝 [@jimchen5209](https://github.com/jimchen5209) 提供的[安裝說明](https://github.com/openvanilla/fcitx5-mcbopomofo/issues/124)：

在 Fedora (包括 Fedora 37 及以上版本) 安裝小麥輸入法，方法跟 [README](https://github.com/openvanilla/fcitx5-mcbopomofo#%E5%AE%89%E8%A3%9D%E6%96%B9%E5%BC%8F) 上的差不多，只差在相依安裝的方式不同。步驟如下：

## 安裝相關套件

安裝 fcitx5, CMake, 以及以下開發用模組：

```sh
sudo dnf install fcitx5 fcitx5-configtool fcitx5-devel \
                 cmake extra-cmake-modules gettext fmt-devel \
                 libicu-devel json-c-devel
```

有些機器上面可能沒有 gcc，如果沒有的話，請安裝：

```sh
sudo dnf install gcc g++
```

## 編譯

然後在本專案的 git 目錄下執行以下指令：

```sh
mkdir -p build
cd build
cmake ../ -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_BUILD_TYPE=Debug
make
sudo make install
```

## 在 Fedora 的 Gnome 桌面環境中使用 fcitx5

以 Fedora Workstation 40 來說，預設使用 Gnome 桌面環境，但是預設的輸入法並不是 fcitx5，我們可以加裝 fcitx5-autostart

```sh
sudo dnf install fcitx5-autostart
```

只要重新啟動一次，在開機的時候，就會自動啟動 fcitx5。然後就可以使用 fcitx5-configtool 設定輸入法，加入我們已經編譯好的小麥注音，就可以用 Ctrl+Space 或是其他自訂的快速鍵，切換到小麥注音輸入法。

另外，在 Gnome 桌面環境中，建議安裝 [kimpanel](https://extensions.gnome.org/extension/261/kimpanel/)，可以有更好的輸入法 UI 體驗。首先安裝 gnome-extensions-app：

```sh
sudo dnf install gnome-extensions-app
```

接著打開瀏覽器，瀏覽 [kimpanel](https://extensions.gnome.org/extension/261/kimpanel/) 的頁面，就可以下載並安裝這個擴充功能。
