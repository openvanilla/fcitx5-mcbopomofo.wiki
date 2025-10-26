Ubuntu 20.04 LTS 安裝的 fcitx5 版本老舊。fcitx5-mcbopomofo 最後一個支援該舊式 fcitx5 API 的版本為 [2.9.2](https://github.com/openvanilla/fcitx5-mcbopomofo/releases/tag/2.9.2)。請 checkout 該版本，並在編譯前、在使用 `cmake` 建置時，加上 `-DUSE_LEGACY_FCITX5_API=1` 方能舊式 API：

```
mkdir -p build
cd build
cmake ../ -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_BUILD_TYPE=Debug -DUSE_LEGACY_FCITX5_API=1
make
```
