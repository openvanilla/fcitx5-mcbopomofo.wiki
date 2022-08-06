Ubuntu 20.04 LTS 安裝的 fcitx5 版本老舊。如果要編譯，在使用 `cmake` 指令時，要加上 `-DUSE_LEGACY_FCITX5_API=1` 才能用舊式 API：

```
mkdir -p build
cd build
cmake ../ -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_BUILD_TYPE=Debug -DUSE_LEGACY_FCITX5_API=1
make
```
