<p align="center">
  <img src="../.github/assets/cafe.webp" width="100%" alt="ICS2 Multiplayer — Internet Cafe Simulator 2">
</p>

<p align="center">
  <a href="../README.md">English</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.de.md">Deutsch</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (BR)</a> · <strong>简体中文</strong>
</p>

<p align="center">
  在 <strong>Internet Cafe Simulator 2</strong> 中与好友一起经营网吧，两人共享资金。<br>
  <a href="https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.0"><strong>1.0 Public Preview</strong></a> · Windows / Steam · <a href="https://github.com/BepInEx/BepInEx/releases">BepInEx 5</a>
</p>

<p align="center">
  <a href="https://github.com/huntspiree/ICS2-Multiplayer/releases/download/v1.0/ICS2_Multiplayer_1.0.zip"><img width="31%" src="../.github/assets/download-zh-CN.svg" alt="下载模组 ICS2_Multiplayer_1.0.zip"></a>
  <a href="#安装和联机"><img width="31%" src="../.github/assets/play-zh-CN.svg" alt="如何联机"></a>
  <a href="../BOOSTY.md"><img width="31%" src="../.github/assets/boosty.svg" alt="Boosty"></a>
</p>

<p align="center">
  <a href="#功能">功能</a> · <a href="#操作">操作</a> · <a href="#存档">存档</a> · <a href="https://github.com/huntspiree/ICS2-Multiplayer/issues/new?template=bug_report.md">问题反馈</a> · <a href="RELEASE_NOTES.md">1.0 版本说明</a>
</p>

> [!IMPORTANT]
> **1.0.0 · UDP 27880** — 两位玩家须安装相同版本。请先备份联机存档并使用空存档位。睡眠后重新连接可能导致房主无法操作。 模组菜单为俄语。

## 安装和联机

[下载 · **ICS2_Multiplayer_1.0.zip**](https://github.com/huntspiree/ICS2-Multiplayer/releases/download/v1.0/ICS2_Multiplayer_1.0.zip)

1. 两位玩家均需拥有 Windows（Steam）版游戏、BepInEx 5 和相同版本的模组。关闭游戏，备份联机存档，将旧 DLL 移出 plugins 文件夹。
2. 如果获得模组压缩包，将其中的 BepInEx 文件夹合并至 `windows_content`（与 `Internet Cafe Simulator 2.exe` 同级）。如果仅获得 DLL，请放在 `BepInEx/plugins/ICS2Coop/ICS2Coop.dll`。只保留一份插件。
3. **房主：**主菜单选择 «Сетевая игра»（多人游戏）→ «Создать комнату»（创建房间），选择存档槽和角色、昵称、端口，以及可选的密码、PvP 和碰撞设置；点击 «Открыть комнату»（打开房间），完成世界初始化。
4. **访客：**«Сетевая игра» → «Подключиться»（连接）。输入房主 IPv4 地址、相同端口及密码（如有）。选择角色后点击 «Войти в кафе хоста»（进入房主网吧）。无需加载自己的网吧。
5. 退出前放下手中的物品，两人共同睡觉，等待日期切换和存档完成。

**网络：**默认端口 `27880/UDP`。局域网使用房主的局域网 IPv4 地址；Porthole 等共享虚拟网络使用房主在该网络中的 IPv4 地址。`127.0.0.1` 仅适用于一台电脑上的两个游戏进程。模组不会自动设置 Porthole，也不加密网络流量。请使用可信网络，不要向公网开放端口。

## 功能

以下功能在 1.0 中具有相应网络逻辑。部分操作由房主执行、访客接收结果；并非所有情况均已充分测试。

### 房间与玩家
- 创建房间、直接连接、可配置 UDP 端口、可选密码、协议兼容性检查、连接状态/延迟/人数指示、断线提醒和超时后一次自动重连尝试。
- 房主控制世界，访客获得临时内存副本；可离开房间，房主关闭房间后访客返回主菜单。房主控制共同暂停，访客可以单独打开菜单。
- 昵称、12 个可选角色及 3D 预览、保存选择和游戏内切换模型；同步视线、移动、蹲下、挥拳、动作、手持物及乘电梯位置；遮挡时隐藏名字。
- 房主可选开启玩家碰撞和友军伤害（PvP）；独立生命值、受击、击倒与恢复、NPC 交互。
- 共同睡眠和准备状态；双方同意后才进入下一天。

### 网吧、资金和客户
- 共享余额、消费和收入；房主确认网络操作，支持的请求带编号以避免重复执行。
- 网吧开关、招牌、车库门、照明、配电箱。
- 顾客电脑使用申请、时长、续时、接受/拒绝、座位分配和占用。
- 顾客付款、金额通知、小费；未付钱离开的状态和计时器；评价文本和评分。
- 游戏订单、确认/取消、等待时间、交付正确光盘及付款；食物订单、准备、上菜、结算。

### 家具、设备与采购
- 拿起、搬运、投掷和放置物品，位置、旋转、手持状态及重新加入时恢复摆放。
- 桌椅、显示器、主机、键鼠、电视、游戏主机和手柄；设备与桌子关联。
- Catch Up 街机：房主确认具体实例、安装后固定位置、列表同步；断电中断服务。
- 实体店和二手商品、购买提示、共享库存和商品更新；Zamazor 网购购物车、订单确认、送货队列、箱子和拆包。
- 饮料及零食售货机、满足解锁条件的挖矿设备购买；网吧及存档物品标识。

### 管理、成长与员工
- 管理电脑电源、部分窗口状态、应用下载、购买游戏、座位价格；杀毒扫描/清除、Premium 和自动接受申请功能购买。
- 两种成长系统；在测试游戏版本中有 28 个技能树节点和 5 项可升级能力。同步点数、解锁及等级，购买由房主验证。
- 升级、装修、LED 颜色；雇佣、解雇、工作状态及工作日。
- 第二家网吧、额外隔间与升级、照明、经理；游戏内挖矿设备、矿机状态、显卡及供电。
- 游戏音乐播放器状态、曲目、循环及随机播放。

### 城市、NPC 与日常生活
- 房主控制城市人群：生成、移动、旋转、动画、生命值和行为；移动平滑、延迟时备用坐标、恢复前往电脑座位的路线。
- 猫、狗和骆驼的相关状态；强盗、设备失窃、爆炸、火灾和灭火。
- 时间、日期、天气和温度；雨效考虑各玩家是否位于屋檐下。
- 门、击倒后家门、电梯及楼层/门；部分声音按距离播放（门、电脑、风扇、空调、动物和 NPC）。
- 污垢、清洁、气味及喷雾；空调手动/自动设置、风扇和室温。
- 厨房柜门、烤箱和披萨、面包及烤面包机、咖啡机、咖啡壶和杯子。
- 房屋升级、冰箱食物及部分家庭状态（配偶工作、资金、心情）；教程、部分城市任务、阶段和标记。

### 小游戏
- 二十一点：共享庄家、各自手牌与决策、共用资金下注、房主结算。
- 赛马：共享比赛、参与者、时间、移动及胜者；每次点击增加 100 游戏币，每匹马共同限额 1000 游戏币，由房主结算。
- 俱乐部老虎机：滚轮动画和占用状态；尚未验证所有结算情况。所有下注仅使用游戏内货币。

## 操作

**E**：按原版提示交互（购买、收款、上菜、交付光盘、游戏币下注）。**Esc**：标准菜单，房主可以共同暂停。**F8**：联机面板，查看角色职责、连接、延迟、资金、NPC、电梯、订单和家具移动；可接受电脑请求、切换角色/模型、保存诊断报告和退出。

## 存档

房主拥有三个独立联机存档槽，可以开始新世界、打开现有世界，或导入单人存档的独立副本。首次测试建议使用空存档槽。

```text
%USERPROFILE%\AppData\LocalLow\Cheesecake Dev\Internet Cafe Simulator 2\ICS2Multiplayer\
```

联机文件为 `coop-1.save` 至 `coop-3.save`。打开已有存档槽时更新 `.save.bak`；开房前删除存档会保留 `.deleted-….bak`。恢复时关闭游戏、移开当前存档，将备份复制为 `coop-N.save`。不要覆盖原版 `save-data.save`。回退版本时双方使用相同旧 DLL，房主必要时恢复更新前备份。

## 测试状态与限制

项目测试记录：同一电脑使用两个游戏进程。抢购最后一个鼠标仅获得一件并扣款 $152；四台相同 Catch Up 重连后位置一致；断电时顾客停止使用电脑；睡觉并重启后日期、余额、35 件物品一致；随后重连 37 件物品、$14,736、125 项库存一致；模拟断线 19 秒后自动返回；强制赛马结束仅结算一次；关闭房间后访客返回主菜单且鼠标可用。购买场景使用 E 输入，多数其他场景通过测试代码调用游戏方法。

仍在测试：双机 Porthole 长时间联机、网络延迟、搬运中断线、相隔较远时 NPC/动物同步、手动拆包和摆放相同街机、自然赛马结束、击倒后家门、手持模型、动画和声音。Unity 照明/对象卸载错误是否与模组有关尚未确定。暂不支持 Steam 匹配、四人房间或网吧竞争模式。

## 故障排查与反馈

若多人菜单未出现，检查 BepInEx 与 DLL 路径；若连接失败，确认双方版本、房主 IPv4、端口、密码及共享网络。在 [Issues](https://github.com/huntspiree/ICS2-Multiplayer/issues/new/choose) 中提供版本、房主/访客身份、网络方式、游戏日期、复现步骤及双方看到的结果。重新启动前保存两台电脑的 `BepInEx/LogOutput.log`，在 F8 保存 `BepInEx/ICS2Coop_RuntimeDump.txt`。公开前删除个人资料、网络地址与密码。

本模组为使用 AI 辅助开发（vibe coding）的非官方社区项目，运行需要原版游戏，不包含原版游戏文件。

## 开发者

[@huntspiree](https://github.com/huntspiree) · [@furikDev](https://github.com/furikDev) · [Boosty](../BOOSTY.md)
