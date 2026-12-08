# YiHeng · Pluribus 多人扑克策略解决方案

*Equilibrium computation with real-time search for games.*

Pluribus 为扑克训练工具和策略研究团队提供一套完整的六人桌无限注德州扑克解决方案。以每人 **100 BB** 为标准桌型，团队可以直接使用算好的全套蓝图，在自己的环境里训练策略，或委托河牌研究所为新的桌型重新训练。

**[咨询方案与交付][contact] · [体验手牌实验室][lab] · [按手复盘（15 美元 / 1,000 手）][pricing]**

A complete poker strategy solution for six-max no-limit hold’em. Choose a precomputed strategy blueprint, train your own with the source code and technical support, or commission a new blueprint for a different stack depth or player count.

## 你的团队需要哪种交付？

| 团队目标 | 交付内容 | 价格（美元） |
| --- | --- | ---: |
| 直接使用现成策略 | 标准六人桌的全套预计算蓝图，可在自己的复盘或训练工具里读取各局面的动作频率。 | **$3,999** |
| 掌握蓝图训练流程 | 计算 Pluribus 蓝图策略的全套训练源代码，含一个月训练技术支持，期间合计 **10 人时**。 | **$14,999** |
| 为新的桌型训练策略 | 按指定的起始筹码深度或参赛人数重新训练，包含训练服务器费用。此价适用于最多六人，七人及以上仍在研究，请单独咨询。 | **$2,199 / 次** |
| 按手复盘 | 提交已有牌谱，查看各个合法动作的策略频率。收到申请后按需启动实例，开通可能需要一天。 | **15 美元 / 1,000 手** |

## 经典局面的 13×13 策略热力图

**大盲怎样防守按钮位的 2.5 BB 开池？** 六人桌，每人起始 100 BB。小盲弃牌后，大盲再补 1.5 BB 就能看翻牌。本地蓝图中，**A5s（同花 A5）跟注 55.69%、再加注 44.31%**；同一局面的 AA 总是再加注。

![大盲对按钮位开池的 169 类起手牌热力图。蓝色为弃牌，青色为跟注，黄、红色为不同再加注尺度，紫色为全下。](assets/ranges/bb-defense.png)

每格对应一类底牌，色带宽度表示动作频率。对角线是对子，上三角是同花牌（s），下三角是非同花牌（o）。翻前三图各枚举了全部 **1,326 种**具体底牌组合，再归入 169 格。加注尺度按本街总投入计算，全下单独着色。

<details>
<summary><strong>对比前位与按钮位：同一手 K9o，为什么换个位置就能打？</strong></summary>

前位（UTG）行动时身后有五人，按钮位（BTN）在前三家弃牌后只需面对两名盲注玩家。这份蓝图里，K9o 在前位总是弃牌，在按钮位总是加注，其中 **93.33%** 的频率选择加注至 2.5 BB 或更小。可以对照两图中下三角的 K9o 一格。

![前位率先入池：六人桌 100 BB，UTG 的 169 类起手牌策略。](assets/ranges/utg-open.png)

![按钮位率先入池：前三家弃牌后，BTN 的 169 类起手牌策略。](assets/ranges/btn-open.png)

</details>

<details>
<summary><strong>翻牌持续下注：K♣ 7♦ 2♠ 上，按钮位拿同花 A4 怎么打？</strong></summary>

按钮位加注至 2.5 BB，大盲跟注，翻牌后过牌，底池为 **5.5 BB**。在这个三色牌面上，**A♥4♥** 总是下注，而 **A♠4♠** 以 **51.37%** 的频率过牌。图中的 A4s 汇总所有合法同花组合，过牌频率为 **38.53%**。

![按钮位在 K♣ 7♦ 2♠ 上的持续下注热力图，显示过牌及各下注尺度。灰色斜纹为该起手牌在翻前从未选择此开池尺度。](assets/ranges/btn-flop-k72r.png)

扣除三张公共牌后，计算遍历全部 **1,176 种**合法底牌组合。按钮位以正概率开到 2.5 BB 的有 **548 种，覆盖 96 类**。格内按各花色组合采用该翻前动作的概率加权；其余 73 类以灰色斜纹标出。

</details>

[打开手牌实验室，比较更多局面][lab]

## 对战表现与研究起源

项目方报告，在 **120,000 手**六人桌对战中，Pluribus 单席对阵五个由 RoboPoker 训练的基础策略席位，平均净收益为 **+32.14 BB/100 手**。官网盈亏曲线的终点按报告成绩折算为约 **+38,568 BB**。原始逐手记录尚待核验，曲线中途的波动和回撤为模拟值。[查看对战基准][benchmark] · [对手训练框架](https://github.com/krukah/robopoker)

2019 年，Noam Brown 与 Tuomas Sandholm 在《Science》发表 *Superhuman AI for multiplayer poker*，展示了自我对弈蓝图与有限深度搜索在六人桌中的表现。河牌研究所沿用这条公开研究路线，独立提供这里的策略与训练方案。[原始论文](https://doi.org/10.1126/science.aay2400) · [图解与原研究对局回放][origin]

**联系河牌研究所**　微信 `steph_chen99` · [snowlong2013@gmail.com](mailto:snowlong2013@gmail.com) · [官网咨询表单][contact]

[lab]: https://riverbed-poker-api.andyafter.chatgpt.site/#lab
[pricing]: https://riverbed-poker-api.andyafter.chatgpt.site/#pricing
[contact]: https://riverbed-poker-api.andyafter.chatgpt.site/#access
[benchmark]: https://riverbed-poker-api.andyafter.chatgpt.site/#benchmark
[origin]: https://riverbed-poker-api.andyafter.chatgpt.site/#origin
