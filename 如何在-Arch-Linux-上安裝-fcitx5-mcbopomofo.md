感謝 [@xatier](https://github.com/xatier) 提供 Arch Linux 上的 `PKGBUILD`。

根據 [PR #22 的說明](https://github.com/openvanilla/fcitx5-mcbopomofo/pull/22#issuecomment-1079863533)，只要在 git clone 本專案後，執行以下命令，就可以了：

```sh
# within the git working directory
cd distro/archlinux/
sudo pacman -Syy
makepkg -si
```
