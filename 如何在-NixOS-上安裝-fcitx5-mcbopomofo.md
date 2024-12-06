感謝 [@Shiphan](https://github.com/Shiphan) 提供[安裝說明](https://github.com/openvanilla/fcitx5-mcbopomofo/issues/157)：

這個[PR](https://github.com/NixOS/nixpkgs/pull/348712)將小麥輸入法加入了nixpkgs中了, 使用NixOS或nixpkgs可以直接安裝 (目前還在unstable channel)

這是安裝的方法:

- 對NixOS, 在`/etc/nixos/configuration.nix`中新增
```nix
i18n.inputMethod = {
  enable = true;
  type = "fcitx5";
  fcitx5.addons = with pkgs; [
    fcitx5-mcbopomofo
  ];
}
```
- 對Nix Home Manager, 在`home.nix`中新增
```nix
i18n.inputMethod = {
  enabled = "fcitx5";
  fcitx5.addons = with pkgs; [
    fcitx5-mcbopomofo
  ];
};
```

要啟用輸入法或進行設定, 可以直接看[使用手冊](https://github.com/openvanilla/fcitx5-mcbopomofo/wiki/使用手冊)中的說明, 或是參考[這裡](https://search.nixos.org/options?channel=unstable&query=i18n.inputMethod.fcitx5.settings)用nix設定

另外也可以參考NixOS Wiki上關於Fcitx5的[文章](https://nixos.wiki/wiki/Fcitx5)