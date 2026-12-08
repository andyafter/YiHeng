# Pluribus 翻前策略图册

六人桌无限注德州扑克，每人起始 100 BB，小盲 0.5 BB，大盲 1 BB。以下 15 个局面均从同一份本地蓝图逐手计算。每个局面枚举全部 1,326 种底牌组合，合并成 169 类起手牌。点击局面名称可打开原图，也可以在每组末尾展开图片，连续比较。

**[直接看六个多人底池局面](#multiway)** · [率先入池](#first-in) · [面对一次开池](#single-open) · [开池后面对再加注](#three-bet) · [返回项目首页](README.md)

每格的色带宽度表示模型持有这类牌、轮到它行动时选择各动作的概率。蓝色是弃牌，青色是跟注或过牌，黄、红色区分加注尺度，紫色是全下。加注金额为本街投入的总额，各图的尺度分界见图例。对角线是对子，上三角的 `s` 表示同花，下三角的 `o` 表示非同花。

<a id="first-in"></a>

## 率先入池

比较同一手牌在五个位置的选择。轮到前位时身后还有五人，轮到小盲时只剩大盲尚未行动。五图的底池均为 1.5 BB。

- [UTG 前位](assets/ranges/utg-open.png) · 全桌首个行动。
- [HJ 劫位](assets/ranges/hj-open.png) · UTG 弃牌，轮到 HJ。
- [CO 位（按钮右侧）](assets/ranges/co-open.png) · UTG 和 HJ 都弃牌，轮到 CO。
- [BTN 按钮位](assets/ranges/btn-open.png) · 前三家弃牌，轮到 BTN。
- [SB 小盲](assets/ranges/sb-open.png) · 前四家弃牌，小盲可补 0.5 BB 或加注。


<details>
<summary>展开五个位置的首入范围图</summary>

![前位率先入池。UTG 首先行动｜底池 1.5 BB｜六人桌，每人起始 100 BB](assets/ranges/utg-open.png)

![劫位率先入池。UTG 弃牌，轮到 HJ｜底池 1.5 BB｜六人桌，每人起始 100 BB](assets/ranges/hj-open.png)

![按钮右侧（CO）率先入池。UTG、HJ 弃牌，轮到 CO｜底池 1.5 BB｜六人桌，每人起始 100 BB](assets/ranges/co-open.png)

![按钮位率先入池。前三家弃牌，轮到 BTN｜底池 1.5 BB｜六人桌，每人起始 100 BB](assets/ranges/btn-open.png)

![小盲率先入池。前面四家弃牌，轮到 SB｜补齐需 0.5 BB｜底池 1.5 BB](assets/ranges/sb-open.png)

</details>

<a id="single-open"></a>

## 面对一次开池

- [BTN 面对 UTG 开池](assets/ranges/btn-vs-utg.png) · UTG 加注到 2.5 BB，HJ 和 CO 弃牌。底池 4 BB，按钮位跟注需付 2.5 BB，身后两名盲注玩家尚未回应。
- [BB 面对 BTN 开池](assets/ranges/bb-defense.png) · 前三家弃牌，BTN 加注到 2.5 BB，SB 弃牌。底池同为 4 BB，大盲只需再补 1.5 BB 即可跟注。


<details>
<summary>展开两个位置的开池防守图</summary>

![按钮位面对前位开池。UTG 开到 2.5 BB，HJ、CO 弃牌｜轮到 BTN｜底池 4 BB](assets/ranges/btn-vs-utg.png)

![大盲面对按钮位开池。BTN 加注至 2.5 BB，小盲弃牌｜大盲需补 1.5 BB｜底池 4 BB](assets/ranges/bb-defense.png)

</details>

<a id="three-bet"></a>

## 开池后面对再加注

以下两图都轮回最先开池的玩家。若他持某类底牌时，蓝图采用此前 2.5 BB 开池尺度的概率为零，该格用灰色斜纹标出。实心蓝格则表示这手牌确实会走到当前局面，并在这里弃牌。

- [UTG 开池，面对 BTN 再加注](assets/ranges/utg-vs-btn-3bet.png) · UTG 开到 2.5 BB，BTN 加到 9 BB，其余玩家弃牌。底池 13 BB，UTG 跟注需再补 6.5 BB。
- [BTN 开池，面对 BB 再加注](assets/ranges/btn-vs-bb-3bet.png) · BTN 开到 2.5 BB，SB 弃牌，BB 加到 10.75 BB。底池 13.75 BB，BTN 跟注需再补 8.25 BB。


<details>
<summary>展开两张开池后面对再加注的范围图</summary>

![前位开池后面对按钮位再加注。UTG 开到 2.5 BB，BTN 再加到 9 BB｜UTG 需补 6.5 BB｜底池 13 BB](assets/ranges/utg-vs-btn-3bet.png)

![按钮位开池后面对大盲再加注。BTN 开到 2.5 BB，BB 再加到 10.75 BB｜BTN 需补 8.25 BB｜底池 13.75 BB](assets/ranges/btn-vs-bb-3bet.png)

</details>

<a id="multiway"></a>

## 六个多人底池局面

在这六个翻前局面中，轮到图中座位行动时，至少两名玩家已经主动投入筹码。最终有几人进入翻牌，取决于后续行动。

**先对照按钮位的 76s。** HJ 开池、CO 跟注时，按钮位拿这手同花连张会以 **60.00%** 的频率弃牌、**7.06%** 跟注、**32.94%** 再加注。当开池者换成 UTG，且 HJ、CO 两家都跟注时，按钮位的同一手 76s **100% 弃牌**。[一开一跟原图](assets/ranges/btn-after-hj-co.png) · [一开两跟原图](assets/ranges/btn-after-utg-hj-co.png)

![HJ 开到 2.5 BB、CO 跟注后，按钮位的 169 类起手牌策略。](assets/ranges/btn-after-hj-co.png)

- [HJ 开池、CO 跟注，轮到 BTN](assets/ranges/btn-after-hj-co.png) · HJ 开到 2.5 BB，CO 跟注。底池 6.5 BB，按钮位身后的两名盲注玩家尚未回应。
- [CO 开池、BTN 跟注，轮到 SB](assets/ranges/sb-after-co-btn.png) · CO 开到 2.5 BB，BTN 跟注。底池 6.5 BB，小盲跟注需再补 2 BB，大盲仍可行动。
- [BTN 开池、SB 跟注，轮到 BB](assets/ranges/bb-after-btn-sb.png) · BTN 开到 2.5 BB，SB 跟注。底池 6 BB，大盲只需再补 1.5 BB，跟注后本轮下注结束。
- [UTG 开池、HJ 和 CO 跟注，轮到 BTN](assets/ranges/btn-after-utg-hj-co.png) · UTG 开到 2.5 BB，已有两家跟注。底池 9 BB，按钮位跟注需付 2.5 BB。
- [UTG 跛入、SB 补齐，轮到 BB](assets/ranges/bb-after-two-limps.png) · UTG 跟至 1 BB，中间三家弃牌，SB 补齐到 1 BB。底池 3 BB，大盲可免费过牌看翻牌，也可加注。
- [UTG 开池、HJ 跟注、BTN 挤压，轮回 UTG](assets/ranges/utg-vs-btn-squeeze.png) · UTG 开到 2.5 BB，HJ 跟注，CO 弃牌，BTN 加到 11.5 BB，两名盲注玩家弃牌。底池 18 BB，UTG 跟注需再补 9 BB，HJ 仍待回应。灰色斜纹沿用上面的开池条件。

<details>
<summary>展开其余五张多人底池范围图</summary>

![一开一跟后，小盲行动。CO 开到 2.5 BB，BTN 跟注｜轮到 SB｜底池 6.5 BB](assets/ranges/sb-after-co-btn.png)

![一开一跟后，大盲收尾。BTN 开到 2.5 BB，SB 跟注｜大盲需补 1.5 BB｜底池 6 BB](assets/ranges/bb-after-btn-sb.png)

![一开两跟后，按钮位行动。UTG 开到 2.5 BB，HJ、CO 依次跟注｜轮到 BTN｜底池 9 BB](assets/ranges/btn-after-utg-hj-co.png)

![两家平跟后，大盲免费过牌或加注。UTG 跛入，中间三家弃牌，SB 补齐｜轮到 BB｜底池 3 BB](assets/ranges/bb-after-two-limps.png)

![前位开池后，面对按钮位挤压加注。UTG 开到 2.5 BB，HJ 跟，BTN 加到 11.5 BB｜盲位弃牌，轮回 UTG｜底池 18 BB](assets/ranges/utg-vs-btn-squeeze.png)

</details>
