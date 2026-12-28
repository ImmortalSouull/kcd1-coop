<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="kcd1-coop" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/kcd1-coop/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/kcd1-coop?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Kingdom%20Come:%20Deliverance-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/kingdomcomedeliverance/mods/2571"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · [Polski](README.pl.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · **简体中文**

**Kingdom Come Co-Deliverance** — 初代 **Kingdom Come: Deliverance**（天国：拯救）的合作模组：和朋友一起经历房主的剧情，最多 4 人。

> **首个公开测试版（v0.4.11）— 难免有错误。** 到目前为止只在一台电脑上测试过，1 到 3 名朋友由程序扮演。还没有人用多个真实玩家通过 Steam 试过，所以你可能是最早的一批。如果出了问题，请按 F7 →“把日志发给作者”，或者在 Nexus 页面留言，这会帮上大忙。

## 已经可以用的
- 最多 4 名玩家。通过 Steam 邀请或房间代码加入，游戏中途也可以。房主离开后由另一名玩家接替。
- **房主的剧情是共享的：** 任务和目标在你的游戏里也会开始、推进和完成。房主对话时，站在旁边的人投票决定回答。
- 你能看到朋友走路、骑马、战斗、举着火把，穿着自己的衣服，拿着自己的武器。
- NPC、动物、敌人和时间与附近的朋友共享；战利品也可以共享，你还能得到身边朋友一半的经验。
- 敌人会分散攻击所有玩家，并且在每个人的屏幕上都和同一名玩家战斗。
- 被打倒时不会直接死亡，而是倒地 60 秒，朋友可以把你扶起来。
- 走到朋友身边按 **E**：交易、带赌注的决斗、骰子、赛跑、射箭，甚至可以偷他的口袋。
- “情谊”：只有一起玩才会成长的技能分支，8 个等级，8 个技能。
- 朋友入狱时，你有 60 秒时间向任意一名卫兵交保释金。
- 聊天、标记、罗盘上的标识、语音聊天（默认关闭）。
- **合作存档放在单独的游戏线中**，你的单人存档保持不变。
- 新游戏可以跳过序章。
- 菜单和提示支持英语、俄语、波兰语、德语、捷克语、西班牙语、葡萄牙语（巴西）和简体中文。

## 目前还没有的
- 一起睡觉和等待：一名玩家睡觉时，所有人的时间都可能跳动，有时限的任务可能失败。
- 一起看过场动画：只有触发的玩家能看到，其他人会收到提示。
- DLC 剧情没有在合作模式下测试过。
- 任务中的拳斗输了，目前仍算作被敌人打倒。修正正在进行中。

## 安装
1. 把压缩包解压到任意位置，并关闭游戏。
2. 运行 `install.bat`。它会通过 Steam 找到游戏，并先把存档备份到 `Saved Games\kingdomcome_backups`。
3. 像平常一样从 Steam 启动游戏。所有人的模组版本必须相同。

卸载：`uninstall.bat`。不会改动你的存档。

## 怎么玩
1. 所有人载入序章之后的存档，或者用“跳过序章：是”开始新游戏。**新游戏可能会删除该游戏线中的旧存档：** 请先备份，并看清游戏的提示。
2. 一名玩家按 **F7**（或 Esc →“合作”），选择“创建好友房间”，房间代码会显示在那里。
3. 其他人选择“用代码加入”，或者接受 Steam 邀请。你们必须和房主是 Steam 好友；想和其他人一起玩，房主请选择“创建公开房间”。
4. 离得太远？F7 → 玩家 → 朋友的名字 → 前往他身边。

按键：
- **F7** — 合作之书（菜单）
- 在朋友身边按 **E** — 和他交谈
- **Y** — 聊天
- **鼠标中键** — 标记
- **F8** — 朋友快速旅行后跟随他（30 秒内）

书中还有“测试者套装”：最好的装备、100000 格罗申，所有技能 20 级。它会永久改变你的角色，如果想正常游玩，请不要领取。

## 报告和日志
这个测试版会把日志发给作者：启动和退出时、合作时每分钟一次（单人时每 3 分钟一次），以及出错时。名字、聊天、房间代码、Steam ID、地址和文件夹会先被删除，内存转储从不发送。启动时模组还会向 GitHub 查询是否有新版本。要关闭报告，请在 `Bin\Win64\co_deliverance.ini` 中写入：
```
[telemetry]
send_reports=0
```
如果改写 `send_logs=0`，则只关闭日志，错误报告仍会发送。

## 要求
Steam 版 Kingdom Come: Deliverance，当前版本（1.9.8）。所有人的模组版本必须相同。其他模组：只有房主也安装了的模组才能带着加入。

## 许可
© 2026 ImmortalSouull。保留所有权利 — 本模组**不是开源软件**。它只发布在 GitHub 和 [Nexus Mods](https://www.nexusmods.com/kingdomcomedeliverance/mods/2571) 上。你可以游玩它，在视频和直播中展示它（请注明模组名称、作者 ImmortalSouull 以及你下载它的页面并附上链接），也可以把它加入 Nexus 合集。重新上传、修改版本、翻译和复用代码需要获得我的许可 — Discord：**immortal_souul**。完整条款：[LICENSE](LICENSE)；第三方部分：[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)。
