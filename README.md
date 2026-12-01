# self-sidestore-source

个人维护的 SideStore 源。

## 添加到 SideStore

在 iPhone 的 SideStore 中打开 **Sources（源）**，点 **＋**，粘贴下面的订阅地址并添加。

```text
https://raw.githubusercontent.com/Mizar004/self-sidestore-source/main/source.json
```

## 应用

| 应用 | 版本 | 最低系统 | 上游发布 |
| --- | --- | --- | --- |
| TauriTavern | 2.5.1，普通 iOS 版 | iOS 15.0 | [v2.5.1](https://github.com/Darkatse/TauriTavern/releases/tag/v2.5.1) |
| 知乎-- | 0.10.1，未签名版 | iOS 16.4 | [v0.10.1](https://github.com/huamurui/zhihu-minus-minus/releases/tag/v0.10.1) |

IPA 和图标直接从上游项目下载。

## 手动更新

在 `source.json` 中把新版本放到对应应用的 `versions` 第一项。按新 IPA 的 `Info.plist` 填写版本和最低系统，同时更新发布日期、下载地址、字节数、SHA-256 及权限声明。应用顶层的 `version`、`versionDate`、`downloadURL` 和 `size` 要与第一项对应，供旧版本客户端读取。最后更新上面的应用表并提交到 `main`。
