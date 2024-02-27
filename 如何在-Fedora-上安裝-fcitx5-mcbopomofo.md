感謝 [@jimchen5209](https://github.com/jimchen5209) 提供的[安裝說明](https://github.com/openvanilla/fcitx5-mcbopomofo/issues/124)：

最近在嘗試 Fedora [Fedora 37 （含）以上] 然後想安裝小麥輸入法，目前有試出一個安裝的方案。
方法跟 [README](https://github.com/openvanilla/fcitx5-mcbopomofo#%E5%AE%89%E8%A3%9D%E6%96%B9%E5%BC%8F) 上的差不多，只差在相依安裝的方式不同

1. 安裝 fcitx5, CMake, 以及以下開發用模組：

```
sudo dnf install fcitx5 fcitx5-configtool fcitx5-devel \
                 cmake extra-cmake-modules gettext fmt-devel \
                 libicu-devel json-c-devel
```

2. 然後在本專案的 git 目錄下執行以下指令：

```
mkdir -p build
cd build
cmake ../ -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_BUILD_TYPE=Debug
make
sudo make install
```