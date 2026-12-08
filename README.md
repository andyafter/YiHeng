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

## 一手牌看懂策略

六人桌，按钮位拿 **A♠ K♥** 加注，大盲跟注。翻牌 **K♣ 7♦ 2♠** 双方过牌。转牌发出 **9♣**，大盲再次过牌。面对 **5.5 BB** 的底池，按钮位会打多大？

这手实测回放中，Pluribus 以 **69.58%** 的频率下注两倍底池，以 **29.96%** 的频率下注一个底池。训练工具可以据此展示同一局面下多种下注尺度的使用频率。

[![转牌实测动作分布：下注 11 BB 占 69.58%，下注 5.5 BB 占 29.96%，下注 2.75 BB 占 0.40%，过牌占 0.06%。](assets/pluribus-turn-replay.png)][demo]

手牌实验室另有四个历史训练局面，各提供两组可对照的底牌。例如在「转牌发出第三张黑桃」中，可以把 6♠ 5♠ 换成 6♣ 5♣，观察同一条行动线上成花与未成对手牌的策略差异。[打开手牌实验室][lab]

## 对战表现与研究起源

项目方报告，在 **120,000 手**六人桌对战中，Pluribus 单席对阵五个由 RoboPoker 训练的基础策略席位，平均净收益为 **+32.14 BB/100 手**。官网盈亏曲线的终点按报告成绩折算为约 **+38,568 BB**。原始逐手记录尚待核验，曲线中途的波动和回撤为模拟值。[查看对战基准][benchmark] · [对手训练框架](https://github.com/krukah/robopoker)

2019 年，Noam Brown 与 Tuomas Sandholm 在《Science》发表 *Superhuman AI for multiplayer poker*，展示了自我对弈蓝图与有限深度搜索在六人桌中的表现。河牌研究所沿用这条公开研究路线，独立提供这里的策略与训练方案。[原始论文](https://doi.org/10.1126/science.aay2400) · [图解与原研究对局回放][origin]

**联系河牌研究所**　微信 `steph_chen99` · [snowlong2013@gmail.com](mailto:snowlong2013@gmail.com) · [官网咨询表单][contact]

[demo]: https://riverbed-poker-api.andyafter.chatgpt.site/
[lab]: https://riverbed-poker-api.andyafter.chatgpt.site/#lab
[pricing]: https://riverbed-poker-api.andyafter.chatgpt.site/#pricing
[contact]: https://riverbed-poker-api.andyafter.chatgpt.site/#access
[benchmark]: https://riverbed-poker-api.andyafter.chatgpt.site/#benchmark
[origin]: https://riverbed-poker-api.andyafter.chatgpt.site/#origin
