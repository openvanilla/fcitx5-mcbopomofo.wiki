小麥注音從 2023 年五月開始提供 Flatpak 的安裝套件。如果你用的 Linux distro 上面沒有 fcitx5 的現成套件，可以考慮透過 Flatpak 來安裝。

要安裝 Flatpak，請參閱 [Flatpak 官網上的說明](https://flatpak.org/setup/)。以下假定你已經有 `flatpak` 指令可用。

## 透過 flatpak 安裝 fcitx5 以及小麥注音

要將 fcitx5 裝到 user space 中，請輸入：

```bash
# 將 flathub 這個 repo 加到 flatpak 的 user space remote 設定中，這個步驟只需要做一次：
flatpak remote-add --if-not-exists --user flathub https://flathub.org/repo/flathub.flatpakrepo

flatpak install --user flathub org.fcitx.Fcitx5
```

然後就可以安裝小麥注音了：

```bash
flatpak install --user flathub org.fcitx.Fcitx5.Addon.McBopomofo
```

（上述 flatpak 指令，如果省略 `--user` 選項，flatpak 會將 fcitx5 以及小麥注音安裝到系統空間，供所有機器上的用戶使用。）

## 設定 fcitx5

從 flatpak 安裝的 fcitx5，可能需要手動更改設定檔，才能將小麥注音加入啟用的輸入法列表中。以下是修改 `~/.config/fcitx5/profile` 的範例，注意我們如何加入一個新的 `[Groups/0/Items/1]` 群組：

```
[Groups/0]
# Group Name
Name=Default
# Layout
Default Layout=us
# Default Input Method
DefaultIM=keyboard-us

[Groups/0/Items/0]
# Name
Name=keyboard-us
# Layout
Layout=

[Groups/0/Items/1]
# Name
Name=mcbopomofo
# Layout
Layout=

[GroupOrder]
0=Default
```

然後就可以執行 fcitx5 了：

```bash
flatpak run --user org.fcitx.Fcitx5
```

## 手動更改小麥注音的設定

小麥注音預設使用標準鍵盤配置。如果 flatpak 安裝的 fcitx5 沒有 GUI 設定工具，要更改小麥注音設定，就得手動更改（或新增）`~/.config/fcitx5/conf/mcbopomofo.conf` 檔案。例如以下設定，可將鍵盤配置改為倚天：

```
BopomofoKeyboardLayout=eten
```

## X Desktop 輸入法設定

近期許多 Linux distro 安裝起來後，已經將 X 桌面的輸入法模組，預設為 `ibus`。fcitx5 可以直接在該設定下執行使用。

如果你的 distro 上沒有 ibus 或者沒有任何輸入法設定，那可能得將下述環境變數設定起來（以下假定將設定放在 `~/.bashrc` 中，fcitx5 也可在 `xim` 設定下使用）：

```bash
export XMODIFIERS=@im=xim
export GTK_IM_MODULE=xim
export QT_IM_MODULE=xim
```





