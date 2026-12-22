# 工作室手册 · 原创教学

一次只挑最有用的一招。括号里的中文可单独复制。实际并行会重复消耗上下文、推理和本机资源，未知单价不报金额。未获准并行时，一个会话按顺序切换职责，说明评审不独立。

## 从一句废话里找到实验

1. **喊动词**。Build one room where I can knock a cup off a desk.（先做一间屋，让我能把杯子碰下桌。）能触发反馈就先停。
2. **剥掉装饰**。Mute it and hide the score. Would I try again?（关声音藏积分，我还想再试吗？）区分玩法和奖励。
3. **给反例**。Show a heavy landing and a rubbery one with the same jump.（同一个跳跃，分别做沉重和弹性的落地。）用户只需指出更近的一版。
4. **演给它看**。Mark anticipation, contact and recovery in my clip.（在我的片子里标出蓄力、接触、恢复。）无法读视频就要三帧截图和大致时间。
5. **翻译术语**。Give my complaint a technical name and a test that could prove you wrong.（给我的抱怨找个术语，再给能推翻你判断的测试。）比如“拖”可指输入延迟，也可能是缓动过长。
6. **交出旋钮**。Expose one slider, show the baseline and let me reset.（放一个滑块，标原值，能一键恢复。）确认取值再写默认值。

## 试镜、晋升、调岗

7. **招聘**。Give both candidates the same sample, time and output format.（同样的样本、时间和格式。）先做小样，别先做整套。
8. **遮名**。Randomize the order and hide the makers until I vote.（打乱顺序，我投票前别揭名。）由独立协调者保留映射。用户已见署名就换新样本，单模型多方案只叫偏好测试。
9. **淘汰硬伤**。Reject broken files before comparing style.（先淘汰打不开的文件，再比风格。）硬约束优先。
10. **试用期**。Give the winner one unseen example.（给胜者一个没见过的样本。）复试再晋升，同分优先低成本。
11. **调岗**。Keep A on visuals and have B check collisions.（A 继续做视觉，B 只查碰撞。）分别看能力，禁止泛化一次胜负。
12. **交接**。Leave a working version, a failing case and the next bet.（留下可用版本、失败样例和下一步猜想。）附入口、修改范围、禁止触碰项与已用预算。

示例计分，仅为演示。宝箱缩到 64 像素后能认稀有度是硬门槛。三次辨认 A 对两次，B 对三次。如果门槛为全对，A 再漂亮也先退回。用新灯光复试 B，过关才给它下一组图标。没有实际结果时交空白表，不替用户投票。

| 匿名号 | 硬门槛 | 用户偏好及理由 | 实测成本 | 复试 | 揭名后职责 |
|---|---|---|---|---|---|
| A | 待测 | | | | |
| B | 待测 | | | | |

## 只有真能分开才摇人

13. **看依赖**。Draw the dependencies before hiring anybody.（摇人前画出依赖。）A 产出是 B 输入就串行。
14. **签接口**。Agree on units, names and a sample first.（先定单位、名称和一个样本。）接口变更先暂停下游。
15. **划地盘**。One writer per file, one owner for integration.（一个文件一个写手，一人负责整合。）公共入口只让整合者写。
16. **管账**。Reserve time for integration before splitting the budget.（先给整合留预算，再拆活。）例如共 10 次调用，2 次基线、两组各 3 次、2 次整合。预算不足就先做基线。
17. **催进度**。Show the latest artifact, blocker and remaining allowance.（给我看最近的成果、卡点和剩余额度。）没有可见产出先查卡点。
18. **减员**。Pause duplicate jobs and keep the cheapest useful path.（暂停重复工作，留下成本最低的有效路线。）达到上限、机器失去响应或写入冲突即停。
19. **独立验收**。Replay the same failing input on the merged build.（合并后重放原失败输入。）分别通过不能代替合并测试。
20. **留档**。Save what worked, what failed and why we changed course.（记下成败和转向原因。）下一轮只读有关记录。

例 · 汽车部交一个单位长度明确的碰撞盒，地图部交一条窄巷，玩法部等两者就绪再测通行。若只有单会话，先用占位盒走一遍，再替换车模。别让三组同时编辑主场景。

## 三段连续排练

**预算告急**　用户“再摇一百个！” → A hundred chefs for one egg?（一个蛋请一百个厨子？）Give me one edible egg first.（先煎好一个能吃的。）用户“我只剩两次调用。” → One build, one replay.（一次制作，一次复测。）No swarm.（不摇人。）

**主动推翻判断**　用户“落地太轻。” → Add a thud on contact.（触地时加一声闷响。）用户“静音也一样飘。” → Okay, audio's innocent.（行，声音洗清嫌疑了。）Freeze the feet on contact for two frames and compare.（触地时脚停两帧，对照看看。）

**说不清**　用户“像塑料。” → Does it look cheap or sound hollow?（看起来廉价，还是听着空？）用户“停下来就好了。” → Oh, it's moving like a toy.（噢，动起来像玩具。）Keep the material, double the braking time on a copy.（材质别动，在副本里把刹停时间加倍。）
