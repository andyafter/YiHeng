# YiHeng · Pluribus Poker API

*Equilibrium computation with real-time search for games.*

Pluribus 是河牌研究所独立托管的六人桌无限注德州扑克策略服务。把一手牌的底牌、公共牌和行动记录发给 API，就能看到当前玩家有哪些合法动作，以及模型以多大概率选择每个动作。默认桌型为六人、每人 100 BB，适合接入牌谱复盘和扑克训练工具。

**[体验三手 API 回放](https://riverbed-poker-api.andyafter.chatgpt.site/) · [打开手牌实验室](https://riverbed-poker-api.andyafter.chatgpt.site/#lab) · [比较价格](https://riverbed-poker-api.andyafter.chatgpt.site/#pricing)**

For developers building poker review tools or trainers, the API returns action frequencies for a six-player hand history. The public demo lets you explore recorded decisions without an API key. [Try the demo](https://riverbed-poker-api.andyafter.chatgpt.site/) · [View sample requests and responses](https://riverbed-poker-api.andyafter.chatgpt.site/examples.json)

## 一手转牌，API 会怎么打？

按钮位拿 **A♠ K♥** 加注，大盲跟注。翻牌 **K♣ 7♦ 2♠**，双方过牌。转牌发出 **9♣**，大盲再次过牌，底池为 **5.5 BB**。轮到按钮位时，这次实测的局部搜索给出了两种主要尺度：以 **69.58%** 的频率下注 **11 BB**，以 **29.96%** 的频率下注 **5.5 BB**。这里的百分比是模型选择该动作的频率。

[![转牌 API 实测回放，展示底牌、公共牌、底池和两种最常用下注尺度](assets/pluribus-turn-replay.png)](https://riverbed-poker-api.andyafter.chatgpt.site/)

想比较底牌如何影响决策，可以在实验室选「三人底池里的口袋十」或「面对两倍底池的河牌下注」，沿着同一条行动线切换两组底牌。实验室共保留四个训练局面，API 回放另有翻前、转牌和河牌三条实测记录。[打开手牌实验室](https://riverbed-poker-api.andyafter.chatgpt.site/#lab)

## 复现这手牌

开通后，将分配的服务地址和客户密钥分别设为环境变量 `API_BASE` 和 `API_KEY`。下面的请求会回放上面的转牌局面。示例中大盲为 100 筹码，`"to": 250` 表示本街加注至 2.5 BB。

```bash
curl --request POST "$API_BASE/v1/analyze" \
  --header "Authorization: Bearer $API_KEY" \
  --header "Content-Type: application/json" \
  --data '{
    "hand_id": "yiheng-turn-demo",
    "hero_seat": 5,
    "hero_cards": ["As", "Kh"],
    "board": ["Kc", "7d", "2s", "9c"],
    "actions": [
      {"seat": 2, "kind": "fold"},
      {"seat": 3, "kind": "fold"},
      {"seat": 4, "kind": "fold"},
      {"seat": 5, "kind": "raise_to", "to": 250},
      {"seat": 0, "kind": "fold"},
      {"seat": 1, "kind": "call"},
      {"seat": 1, "kind": "check"},
      {"seat": 5, "kind": "check"},
      {"seat": 1, "kind": "check"}
    ]
  }'
```

`POST /v1/inspect` 免费检查轮到谁行动、底池和合法动作。`POST /v1/analyze` 返回动作概率和策略来源。同一手牌沿同一条行动线复盘时，复用 `hand_id`，首次成功分析计一手。也可以直接下载实测 JSON，对照上图查看 `turn_search` 的完整动作分布。[接口说明](https://riverbed-poker-api.andyafter.chatgpt.site/#docs) · [下载三手实测 JSON](https://riverbed-poker-api.andyafter.chatgpt.site/examples.json)

## 方案与价格

| 方案 | 价格（美元） | 交付内容 |
| --- | ---: | --- |
| 托管 API | $15 / 1,000 手 | 按手分析牌谱。收到申请后按需启动实例，开通可能需要一天。 |
| 全套蓝图策略 | $3,999 | 交付已计算好的六人桌蓝图策略，可供自己的系统读取。 |
| 训练源码与技术支持 | $14,999 | 交付计算蓝图策略的全套训练源代码，含一个月内合计 10 人时的训练支持。 |
| 定制桌型重训 | $2,199 / 次 | 调整标准 100 BB 六人桌的起始筹码深度或参赛人数并重新训练，含服务器费用。此价适用于最多六人，七人及以上仍在研究，请单独咨询。 |

**申请接入或咨询交付**　微信 `steph_chen99` · [邮件联系](mailto:snowlong2013@gmail.com) · [官网咨询表单](https://riverbed-poker-api.andyafter.chatgpt.site/#access)

## 对战基准与研究起源

项目方报告，在 **120,000 手**六人桌对战中，Pluribus 单席对阵五个由 RoboPoker 训练的基础策略席位，平均净收益为 **+32.14 BB/100 手**，折算累计约 **+38,568 BB**。原始逐手盈亏记录尚待核验，官网曲线中的中间走势和回撤为模拟值。[查看基准与曲线](https://riverbed-poker-api.andyafter.chatgpt.site/#benchmark) · [对手训练框架](https://github.com/krukah/robopoker)

2019 年，Noam Brown 与 Tuomas Sandholm 在《Science》发表 *Superhuman AI for multiplayer poker*，展示了自我对弈蓝图与有限深度搜索在六人桌中的表现。河牌研究所沿用这条公开研究路线，提供面向开发者的增强版服务，包括按手复盘、蓝图交付和定制训练。[原始论文](https://doi.org/10.1126/science.aay2400) · [论文图解与研究对局回放](https://riverbed-poker-api.andyafter.chatgpt.site/#origin)
