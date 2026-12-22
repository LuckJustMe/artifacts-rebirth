# Artifacts: Rebirth

**三尊 Boss、三把神器、四种自定义附魔，以及一套会流动彩虹的新生装备。**

A boss-driven adventure mod: three artifacts, three bosses with their own dungeons, three armour sets, shields, custom enchantments and a skill system you can rebind in vanilla Controls.

- Modrinth：<https://modrinth.com/mod/artifacts-rebirth>
- 下载（GitHub Releases）：<https://github.com/LuckJustMe/artifacts-rebirth/releases>

## 支持版本

| 平台 | Minecraft | 版本 | 状态 |
| --- | --- | --- | --- |
| Fabric | 26.2 | 3.0.2 | 最新主线 |
| Fabric | 26.1 / 26.1.1 / 26.1.2 | 3.0.2 | 维护中 |
| Forge | 1.20.1 | 3.0.2 | 与主线同步更新 |

1.20.1 Forge 版是因为市面上大部分冒险 RPG 整合包都停在这个版本，内容与 26.1 Fabric 版一致。

## 下载

每个版本页底部「Assets」里是可直接放进 `mods` 的 jar：

| 版本 | 游戏版本 | 说明 |
| --- | --- | --- |
| [3.0.2 Fabric (26.2)](../../releases/tag/v3.0.2-mc26.2) | 26.2 Fabric | 最新，26.2 移植版 |
| [3.0.2 Fabric](../../releases/tag/v3.0.2-fabric) | 26.1.x Fabric | 400 格击飞修复 |
| [3.0.2 Forge](../../releases/tag/v3.0.2-forge) | 1.20.1 Forge | 400 格击飞修复 |
| [3.0.1 Fabric](../../releases/tag/v3.0.1-fabric) | 26.1.x Fabric | Boss 平衡修复 |
| [3.0.1 Forge](../../releases/tag/v3.0.1-forge) | 1.20.1 Forge | Boss 平衡修复 |
| [3.0.0 Forge](../../releases/tag/v3.0.0-forge) | 1.20.1 Forge | 首个 1.20.1 正式版（Boss 强度过高） |
| [2.0](../../releases/tag/v2.0) | 26.1.x Fabric | 26.1 线的旧正式版 |
| [1.0New](../../releases/tag/v1.0New) | 26.1.x Fabric | 仅修 bug |
| [1.0New-1.21.11](../../releases/tag/v1.0New-1.21.11) | 1.21.11 Fabric | 移植版，不再维护 |

## 内容

### 三尊 Boss

每尊 Boss 两个阶段，独立紫色血条，机制各不相同：

| Boss | 结构 | 说明 |
| --- | --- | --- |
| 末影弓之王 | 末影弓塔（末地外岛，1200 格外） | 骑骷髅马，箭伤约为末影长弓两倍；每 60 秒一次冲撞把你撞飞，之后硬直 10 秒 —— 那是你的剑窗口 |
| 烈焰勇者 | 烈焰角斗场（下界） | 火焰免疫，熔岩喷泉、旋斩；二阶段放出双引燃法阵 |
| 元素法师 | 元素圣殿（主世界） | 保持 12 格距离，元素弹、符文阵；二阶段十六格大仪 |

每座结构都有 Boss 刷怪笼，Boss 死后 120 tick 重新武装，可以无限次再战。

### 装备线

- 三把神器：末影长弓、烈焰长枪、重剑
- **王者·神器终焉**：三神器横排合成，四档技能轮盘（N 换槽 / V 释放），终焉一击 300 伤害、100 格半径；先用元素核心融合才能变成完全体
- 三套护甲：末影心、烈焰心、新生（彩虹流动、无限耐久、满级附魔）
- 三面盾牌、18 件工具、11 件普通武器
- 四种自定义附魔：格挡、透击、重击、万箭齐发
- 41 个成就，按「Boss 线 / 装备线 / 其他」分组
- 内置帕秋莉手册（不装 Patchouli 也不会崩）

### 战利品

- 长弓之心、烈焰枪心、元素核心只从 Boss 本体掉落，不会出现在宝箱里
- 三座结构的宝箱在 Boss 真正死亡后才出现，各有 15% 概率开出一把神器

## 安装

**Fabric（26.1.x）**

1. 安装 Fabric Loader ≥ 0.19.5
2. 放入依赖：Fabric API ≥ 0.144.0+26.1、GeckoLib ≥ 5.5（必选）
3. 可选：Patchouli（游戏内手册）
4. 把模组 jar 放进 `mods` 目录

**Forge（1.20.1）**

1. 安装 Forge 47.3.0 或更新
2. 放入依赖：GeckoLib 4.4.9（必选）
3. 可选：Patchouli（游戏内手册）
4. 把模组 jar 放进 `mods` 目录

两个平台都是客户端与服务端都需要安装。

## 反馈

遇到 bug 请在 [Issues](../../issues) 里反馈，附上 `latest.log` 和相关截图。1.20.1 Forge 版会持续同步更新。

## 许可证

MIT
