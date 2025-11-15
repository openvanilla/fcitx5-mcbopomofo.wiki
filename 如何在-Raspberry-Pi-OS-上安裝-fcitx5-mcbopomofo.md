- [從原始檔組譯安裝](#從原始檔組譯安裝)
- [螢幕截圖](#螢幕截圖)
- [移除編譯時的大量警告](#移除編譯時的大量警告)

以下說明在 Raspberry Pi OS (Debian version 11 "bullseye") 安裝小麥注音的方式：

## 從原始檔組譯安裝

在 Raspberry Pi 上面安裝，跟在 Ubuntu 22 上一樣，請參考 [README 說明](https://github.com/openvanilla/fcitx5-mcbopomofo#%E5%AE%89%E8%A3%9D%E6%96%B9%E5%BC%8F)，先用 `sudo apt install` 安裝相關開發套件，再從原始碼編譯就可以安裝。

## 螢幕截圖

![mcbopomofo-on-raspberry-pi](https://user-images.githubusercontent.com/25210/161346123-8b82412e-186b-4ff0-8306-7d24f82898fe.png)

## 移除編譯時的大量警告

在 Raspberry Pi 編譯小麥注音時，可能會看到大量類似的下列警告：

```
/usr/include/c++/10/bits/$FILE:$LOCATION: note: parameter passing for argument of
  type $SOME_TYPE_NAME changed in GCC 7.1
```

這是 gcc 在 version 6 到 7.1 之間，為了修正一個 ARM 上的問題（參見[此處討論](https://stackoverflow.com/questions/48149323/what-does-the-gcc-warning-project-parameter-passing-for-x-changed-in-gcc-7-1-m)、[GCC 版本公告](https://gcc.gnu.org/gcc-7/changes.html)）為可能受到影響的程式碼所發出的警告。這警告對小麥注音沒有影響。

我們可以在最頂層的 `CMakeLists.txt` 中加入以下 gcc flag 關閉警告：

```
include(ECMUninstallTarget)

# 加入這行即可關閉編譯警告
set (CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wno-psabi")

option(ENABLE_TEST "Build Test" On)
```
