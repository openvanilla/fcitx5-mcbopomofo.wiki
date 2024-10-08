- [安裝相關套件](#安裝相關套件)
- [編譯](#編譯)
- [在 fcitx5 設定中啟用小麥注音輸入法](#在-fcitx5-設定中啟用小麥注音輸入法)

以下以 Manjaro 的 KDE 版本為例。

## 安裝相關套件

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

## 編譯

就跟其他平台一樣，使用以下命令編譯：

```sh
mkdir -p build
cd build
cmake ../ -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_BUILD_TYPE=Debug
make
sudo make install
```

接著請重新啟動 fcitx5。

## 在 fcitx5 設定中啟用小麥注音輸入法

請輸入 `fcitx5-configtool`，然後在「Input Method」中，點選「+ Add Input Method」，然後選擇「小麥注音」。

[[images/manjaro.png|alt=小麥注音輸入法設定]]
