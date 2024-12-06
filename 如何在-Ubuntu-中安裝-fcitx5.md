- [使用 apt 安裝 fcitx5](#使用-apt-安裝-fcitx5)
- [切換到 fcitx5](#切換到-fcitx5)
- [安裝小麥注音輸入法](#安裝小麥注音輸入法)

## 使用 apt 安裝 fcitx5

在安裝 fcitx5 版本的小麥注音之前，自然需要先安裝 [fcitx5](https://fcitx-im.org/wiki/Fcitx_5)。在 Ubuntu 下，您可以使用 apt 指令安裝，

- `sudo apt install fcitx5`
- 然後安裝 fcitx5-chinese-addons： `sudo apt install fcitx5-chinese-addons`，小麥注音使用了其中的簡繁轉換模組，如果沒有安裝這個套件，就會無法使用小麥注音

## 切換到 fcitx5

由於 Ubuntu 預設使用 ibus 輸入法，要改成 fcitx5，我們可以去 Ubuntu 設定中的「地區和語言」，點選「管理安裝的語言」，然後在「鍵盤輸入法系統」的下拉選單當中，選擇改用 fcitx5。

![地區和語言](images/ubuntu_settings_zh.png)

![語言支援](images/language_support_zh.png)

修改了這項設定之後，需要至少登出再重新登入，才會生效。

另外一種方式則是使用 im-config，您可以在終端機下，輸入 im-config 指令，就會顯示以下畫面。

![im-config](images/im_config_zh.png)

在這個畫面當中有很多選項，我們選擇 fcitx5 即可，然後按下確定。之後，請先登出，然後重新登入系統。

## 安裝小麥注音輸入法

接下來請參考以下步驟：

- Ubuntu 21.10 以上版本: 請參考 [README](https://github.com/openvanilla/fcitx5-mcbopomofo/blob/master/README.md#%E5%AE%89%E8%A3%9D%E6%96%B9%E5%BC%8F) 從原始碼編譯安裝
- Ubuntu 20.04 LTS: 請參考[這一則 wiki 頁面](https://github.com/openvanilla/fcitx5-mcbopomofo/wiki/如何在-Ubuntu-20.04-LTS-上編譯)的說明
