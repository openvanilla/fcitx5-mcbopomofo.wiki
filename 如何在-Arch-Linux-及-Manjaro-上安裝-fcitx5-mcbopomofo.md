- [使用 PKGBUILD 安裝](#使用-pkgbuild-安裝)
- [從程式碼編譯安裝](#從程式碼編譯安裝)
  - [安裝相關套件](#安裝相關套件)
  - [編譯](#編譯)
  - [在 fcitx5 設定中啟用小麥注音輸入法](#在-fcitx5-設定中啟用小麥注音輸入法)

## 使用 PKGBUILD 安裝

感謝 [@xatier](https://github.com/xatier) 提供 Arch Linux 上的 `PKGBUILD`。

根據 [PR #22 的說明](https://github.com/openvanilla/fcitx5-mcbopomofo/pull/22#issuecomment-1079863533)，只要在 git clone 本專案後，執行以下命令，就可以了：

```sh
# within the git working directory
cd distro/archlinux/
sudo pacman -Syy
makepkg -si
```

## 從程式碼編譯安裝

您也可以直接從程式碼編譯安裝。以下以 Manjaro 的 KDE 版本為例。

### 安裝相關套件

請使用以下命令，安裝必要的套件，包括編譯工具以及 fcitx5 相關套件。

```sh
sudo pacman -S gcc cmake make pkg-config extra-cmake-modules fmt fcitx5 fcitx5-chinese-addons fcitx5-gtk fcitx5-qt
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

### 編譯

就跟其他平台一樣，使用以下命令編譯：

```sh
mkdir -p build
cd build
cmake ../ -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_BUILD_TYPE=Debug
make
sudo make install
```

接著請重新啟動 fcitx5。

### 在 fcitx5 設定中啟用小麥注音輸入法

請輸入 `fcitx5-configtool`，然後在「Input Method」中，點選「+ Add Input Method」，然後選擇「小麥注音」。

[[images/manjaro.png|alt=小麥注音輸入法設定]]
