<p align="center">
  <img src="../.github/assets/cafe.webp" width="100%" alt="ICS2 Multiplayer — Internet Cafe Simulator 2">
</p>

<p align="center">
  <a href="../README.md">English</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.de.md">Deutsch</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (BR)</a> · <strong>简体中文</strong>
</p>

<p align="center">
  <strong>Internet Cafe Simulator 2</strong> · 最多 4 人联机 · 共享资金<br>
  <a href="https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.3.4"><strong>1.3.4 Preview</strong></a> · Windows x64 / Steam · <a href="https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.6">BepInEx 5</a>
</p>

<p align="center">
  <a href="https://github.com/huntspiree/ICS2-Multiplayer/releases/download/v1.3.4/ICS2_Multiplayer_1.3.4.zip"><img width="31%" src="../.github/assets/download-zh-CN.svg" alt="下载模组 ICS2_Multiplayer_1.3.4.zip"></a>
  <a href="#安装和联机"><img width="31%" src="../.github/assets/play-zh-CN.svg" alt="如何联机"></a>
  <a href="../BOOSTY.md"><img width="31%" src="../.github/assets/boosty.svg" alt="Boosty"></a>
</p>

<p align="center">
  <a href="#功能">功能</a> · <a href="#操作">操作</a> · <a href="#存档">存档</a> · <a href="https://github.com/huntspiree/ICS2-Multiplayer/issues/new?template=bug_report.md">问题反馈</a> · <a href="RELEASE_1.3.4.md">1.3.4 版本说明</a>
</p>

> [!IMPORTANT]
> 更新前请备份存档并使用空的联机存档位。

免费、非官方的多人合作社区模组。所有玩家都需要各自的 Internet Cafe Simulator 2 Steam 正版授权、在线 Steam 客户端和相同的模组版本 **1.3.4.0**。菜单为俄语。

### 1.3.4 · Public Preview

最多可与三位好友一起经营网吧。安装显卡、共同挖矿，按房主端的汇率兑换 BTC。读档时恢复灯光、已完成的任务和办公室等级。房主端会校验出售手中旧设备的交易。

## 安装和联机

1. 在每台电脑上通过 Steam 启动一次游戏并退出。把 [BepInEx 5.4.23.6 Windows x64 版](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.6) 解压到游戏主程序所在的 `windows_content` 文件夹。启动到主菜单后退出。
2. 将旧版模组移出插件目录。合并压缩包和游戏中的 `BepInEx` 文件夹。只保留一份 `BepInEx/plugins/ICS2Coop/ICS2Coop.dll`。
3. 选择 **Сетевая игра → Steam**。房主点击 **Создать комнату**，选择空存档并设置密码。默认的 **Друзья** 仅限 Steam 好友。点击 **Открыть комнату**，加载后通过 **Esc → Сетевая игра → Копировать код комнаты** 复制房间码，私下发给好友。
4. 访客选择 **Подключиться**，输入房间码和密码，点击 **Войти в кафе хоста**。要公开房间，房主在创建前选择 **Публичная** 并填写不含密码的名称。访客通过 **Список комнат Steam → Обновить** 刷新列表，输入密码后点击 **Войти**。
5. 使用 UDP / Porthole 时，所有玩家手动切换模式，在同一个可信网络中使用房主的 IPv4 地址和 UDP 端口 27880。UDP 流量未加密。F8 也能打开联机面板。

## 功能

以下功能在 1.3.4 中具有相应网络逻辑。部分操作由房主执行、访客接收结果；并非所有情况均已充分测试。

### 房间与玩家
- **UDP** · 创建房间、直接连接、可配置 UDP 端口、可选密码、协议兼容性检查、连接状态/延迟/人数指示、断线提醒和超时后一次自动重连尝试。
- 房主控制世界，访客获得临时内存副本；可离开房间，房主关闭房间后访客返回主菜单。房主控制共同暂停，访客可以单独打开菜单。
- 昵称、可选角色及 3D 预览、保存选择和游戏内切换模型；同步视线、移动、蹲下、挥拳、动作、手持物及乘电梯位置；遮挡时隐藏名字。
- 房主可选开启玩家碰撞和友军伤害（PvP）；独立生命值、受击、击倒与恢复、NPC 交互。
- 共同睡眠和准备状态；所有玩家同意后才进入下一天。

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

联机文件为 `coop-1.save` 至 `coop-3.save`。打开已有存档槽时更新 `.save.bak`；开房前删除存档会保留 `.deleted-….bak`。恢复时关闭游戏、移开当前存档，将备份复制为 `coop-N.save`。不要覆盖原版 `save-data.save`。回退版本时所有玩家使用相同旧 DLL，房主必要时恢复更新前备份。

## 测试状态与限制

尚未确认四台电脑通过 Steam 联机的测试结果。新的交易校验不适用于从背包直接出售的设备。存档保存在房主电脑上，不支持中途更换房主。

## 开发者

[@huntspiree](https://github.com/huntspiree) · [@furikDev](https://github.com/furikDev) · [Boosty](../BOOSTY.md)

[v1.3.4](https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.3.4) · [v1.2](https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.2) · [v1.1](https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.1) · [v1.0](https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.0)
