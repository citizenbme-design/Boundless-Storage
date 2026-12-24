# 无界仓储 · Boundless Storage

**1.11.1 公开测试版**　·　Minecraft Java 1.20.1　·　Forge 47.4.x　·　64 位 Java 17

在家搭好仓库，去下界挖矿时按 **B** 就能存东西。缺材料时可以调用家里的库存合成，和村民交易也能直接用仓库里的绿宝石。背包跨维度访问，无需天线或能源。

**[下载 1.11.1 安装包（JAR）](./boundless_storage-1.20.1-forge-1.11.1.jar?raw=true)**　·　[配方与使用指南](./GUIDE.md)　·　[测试和限制](./TESTS.md)　·　[源码（ZIP）](./boundless_storage-1.11.1-source.zip?raw=true)

> **从 1.1.0 升级请先备份。** 正常退出游戏或停服，备份整个世界、模组和配置，先在副本试用。客户端和服务端都只留同一版 JAR。新版默认保护工作站与原版木桶的交接，部分旧管道、箱子和自动化接口可能暂停。[查看升级步骤](./GUIDE.md) · [保留的 1.1.0 版本](https://github.com/citizenbme-design/Boundless-Storage/releases/tag/v1.1.0)

## 这一版有哪些变化

- **随身合成**　九宫格使用实物。右击配方图标，输入想要的成品件数，先看原料、缺口和中间步骤，再确认批量合成。
- **存取和查找**　按住 Shift 划过格子即可连续存取。按仓库记住排序和视图，可折叠同类装备、查看耐久。
- **村民交易**　在“随身”设置付款和收货方式，带主包打开原交易页即可看库存、连续成交。
- **大仓库和存档**　列表分批显示，后台压缩大账本，保存仍等待写入完成。改进交易与异常退出后的核对，修正离线工具漏算多份恢复文件的问题。大量经验球或磁盘写入延迟仍可能造成卡顿。

## 第一次开仓

1. 将 `boundless_storage-1.20.1-forge-1.11.1.jar` 放入 Forge 实例的 `mods` 文件夹，无需解压。实测 Forge 47.4.28。JEI 与 Curios 可选。
2. 按[入门配方](./GUIDE.md)制作仓储核心、物品存储单元 I、仓储终端和终端背包。把单元和终端分别贴在核心的面上。
3. 主手拿终端背包，按住潜行，在 6 秒内右键同一核心两次。松开潜行，按 **B** 打开仓库。
4. 游戏中点问号查配方。也可以用一本普通书和一个新做的空白仓储核心合成说明书，两件材料都会消耗。

![磁铁排除名单的旧版操作示意，界面以当前游戏为准](./magnet.png)

> **原创首发声明**　《无界仓储》由 [citizenbme-design](https://github.com/citizenbme-design) 原创并在本仓库首发，非搬运、非转载。玩法设计与功能取舍由作者确定，代码编写、测试和文档整理使用了 ChatGPT 与 Codex。

## 转载与源码

欢迎收录、介绍本模组并链接到本仓库。**允许注明作者及本仓库出处后，原样转载免费 JAR 安装包。** 转载时请保留文件原貌，方便玩家核对版本和校验值。

转载时可直接复制这行署名。

> 《无界仓储》Boundless Storage · 作者 citizenbme-design · [原始发布页](https://github.com/citizenbme-design/Boundless-Storage)

源码公开供查阅，构建说明在源码包内的 `README.md`。上述转载许可仅适用于未修改的免费 JAR 安装包，不涵盖源码转载或修改版分发。除已明确授权的用途外，作者保留所有权利（All Rights Reserved）。第三方组件沿用各自的许可。

## 下载校验与反馈

安装包的 SHA-256 校验值如下。源码的校验值见[测试说明](./TESTS.md)。

```text
05f3dc33b7c150773246befd3581d2fd75bdafae4e6cc194099fc000d623173c
```

如遇物品数量异常，请先停止相关机器并备份世界。可通过 [GitHub Issues](https://github.com/citizenbme-design/Boundless-Storage/issues) 联系发布者，附上模组版本、Forge 版本及复现步骤。请先移除日志里的个人信息。

本模组由 citizenbme-design 独立发布。它是非官方的 Minecraft 模组，未经 Mojang 或 Microsoft 批准，与两家公司均无关联。
