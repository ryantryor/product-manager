# 🚀 执行落地 Execution

> 把已验证的方案变成有节奏、可交付的迭代计划，避免范围蔓延。

::: info 这一类在 AI 时代的位置
AI 项目的执行节奏与传统软件不同：模型迭代是「一拨一拨」的，与功能迭代不同步；评估搭建是隐性成本但决定迭代速度；prompt 调优可能比 UI 改版还耗时。这一类框架在 AI 项目里要做的最大调整：把模型迭代当作独立的工作流，而非附庸。
:::

本类共 **15 个框架**：[用户故事地图](#user-story-map)、[RICE 优先级模型](#rice)、[MoSCoW 方法](#moscow)、[Impact Effort 矩阵](#impact-effort-matrix)、[Sprint 冲刺框架](#sprint)、[Google Design Sprint](#google-design-sprint)、[Shape Up](#shape-up)、[NOW-NEXT-LATER 路线图](#now-next-later)、[DACI 决策框架](#daci)、[ICE 评分模型](#ice)、[OGSM 战略规划](#ogsm)、[SNAP 决策框架](#snap)、[特性优先级金字塔](#feature-priority-pyramid)、[需求优先级四象限](#priority-quadrant)、[用户反馈闭环](#user-feedback-loop)。

---

### 1. 用户故事地图 {#user-story-map}

> **Jeff Patton** · 2005 · 需求规划

**一句话** · 用二维矩阵规划产品功能：横轴是用户活动序列，纵轴是实现深度，帮助团队平衡广度与版本计划。

**适用场景** · 敏捷迭代 · 版本规划 · 需求梳理

**步骤**

1. 梳理用户活动序列
2. 在每个活动下拆分任务
3. 在任务下列出故事点
4. 画出版本切割线
5. 对齐迭代计划

::: tip AI Native 视角
AI 产品的 story map 要为每个故事写「AI 介入度」标签（自动 / 辅助 / 手动），否则交付边界混乱。
:::

### 2. RICE 优先级模型 {#rice}

> **Intercom** · 2018 · 优先级模型

**一句话** · 用触达（Reach）×影响（Impact）×信心（Confidence）÷投入（Effort）对需求打分排序，让优先级有数字依据。

**适用场景** · 需求排序 · 路线图规划 · 资源分配

**步骤**

1. 列出所有待评估需求
2. 评估每项的 Reach
3. 评估 Impact（0.25~3）
4. 评估 Confidence（%）
5. 估算 Effort（人月）并计算分数

::: tip AI Native 视角
RICE 的 Confidence 一栏对 AI 功能要打折：模型效果不可预测，C ≥ 80% 通常是过度自信。详见 [tools/rice-calculator](../tools/rice-calculator)。
:::

### 3. MoSCoW 方法 {#moscow}

> **Dai Clegg** · 1994 · 优先级分类

**一句话** · 将需求快速分为必须有（Must）、应该有（Should）、可以有（Could）、这次不会有（Won't）四类。

**适用场景** · 需求管理 · Sprint 规划 · 版本定义

**步骤**

1. 收集所有需求
2. 分配 Must 核心需求
3. 分配 Should 重要需求
4. 分配 Could 锦上添花
5. 明确 Won't 的边界

::: tip AI Native 视角
MoSCoW 在 AI 项目里要按「模型成功 vs 模型失败」分别列：失败模式的 Must 不能漏。详见 [tools/moscow-matrix](../tools/moscow-matrix)。
:::

### 4. Impact Effort 矩阵 {#impact-effort-matrix}

> **Unknown** · N/A · 决策矩阵

**一句话** · 将任务按影响力（高/低）与投入（大/小）放入四象限，优先执行高影响低投入的「快速赢」任务。

**适用场景** · 任务优先级 · 项目规划 · 快速决策

**步骤**

1. 列出所有待做任务
2. 评估每项的影响力
3. 估算每项的投入成本
4. 放入四象限矩阵
5. 优先推进高影响/低投入区

::: tip AI Native 视角
AI 项目 Effort 估算要包含「数据准备 + 模型调优 + Eval 搭建」，工程师常只算前端。
:::

### 5. Sprint 冲刺框架 {#sprint}

> **Ken Schwaber / Jeff Sutherland** · 1995 · 敏捷执行

**一句话** · Scrum 的核心执行节奏：以 2 周为一个冲刺，通过规划→执行→评审→回顾的循环持续交付价值。

**适用场景** · 产品迭代 · 软件开发 · 团队协作

**步骤**

1. Sprint 规划会：选定目标
2. 每日站会：同步进度
3. Sprint 执行：专注交付
4. Sprint 评审：展示成果
5. Sprint 回顾：改进流程

::: tip AI Native 视角
AI 产品的 sprint 要把「模型评估」作为独立验收项，与功能完成解耦。
:::

### 6. Google Design Sprint {#google-design-sprint}

> **Jake Knapp / GV** · 2016 · 快速验证

**一句话** · Google Ventures 提出的 5 天快速方法：在一周内完成从问题定义到用户测试的完整验证循环。

**适用场景** · 产品创新 · 快速原型 · 概念验证

**步骤**

1. 周一：理解与定义问题
2. 周二：发散草图方案
3. 周三：决策与故事板
4. 周四：构建高保真原型
5. 周五：真实用户测试

::: tip AI Native 视角
GV 的 5 天 sprint 在 AI 产品上压缩为 3 天可行：v0 + Cursor 让原型阶段从 1 天变 1 小时。
:::

### 7. Shape Up {#shape-up}

> **Ryan Singer / Basecamp** · 2019 · 产品开发

**一句话** · Basecamp 的产品开发方法：先「塑形」清晰的工作范围，再「下注」资源，最后在 6 周内完整交付。

**适用场景** · 小团队产品 · 固定周期交付 · 远程团队

**步骤**

1. 塑形 Shaping：模糊变清晰
2. 下注 Betting：资源分配决策
3. 构建 Building：6 周自主交付
4. 无限期拖延一律砍掉
5. 冷却期复盘与规划下轮

::: tip AI Native 视角
Shape Up 6 周节奏适合 AI feature，但模型迭代要单独排期；强烈建议给 AI 团队独立 cycle。
:::

### 8. NOW-NEXT-LATER 路线图 {#now-next-later}

> **Janna Bastow** · 2017 · 路线图

**一句话** · 用时间视野规划产品方向：Now 是当前执行中的，Next 是近期要做的，Later 是远期方向。

**适用场景** · 产品路线图 · 战略对齐 · 相关方沟通

**步骤**

1. 确认 Now 正在做什么
2. 规划 Next 近期优先级
3. 展望 Later 战略方向
4. 与相关方对齐共识
5. 定期滚动更新路线图

::: tip AI Native 视角
AI 产品 Now/Next/Later 要按「基础模型升级」重新排：Later 区会被基础模型升级吃掉。
:::

### 9. DACI 决策框架 {#daci}

> **Intuit** · 2000s · 决策框架

**一句话** · 为每个决策明确 Driver（推动者）、Approver（审批者）、Contributor（贡献者）、Informed（知情者）四类角色。

**适用场景** · 跨部门决策 · 职责明确 · 项目管理

**步骤**

1. 识别需要决策的事项
2. 指定唯一 Driver
3. 确认 Approver
4. 列出 Contributors
5. 告知所有 Informed 方

::: tip AI Native 视角
AI 决策的 DACI 中 Approver 必须包含懂模型的人，否则签字的人不知道自己签了什么。
:::

### 10. ICE 评分模型 {#ice}

> **Sean Ellis** · 2010 · 评分模型

**一句话** · 用 Impact（影响）×Confidence（信心）×Ease（容易度）快速为实验和想法打分，适合快速迭代阶段。

**适用场景** · 增长实验 · 快速迭代 · A/B 测试

**步骤**

1. 列出所有实验想法
2. 评分 Impact（1~10）
3. 评分 Confidence（1~10）
4. 评分 Ease（1~10）
5. 计算 ICE = I×C×E / 3

::: tip AI Native 视角
ICE 比 RICE 更适合 AI 早期阶段（数据不足时用直觉打分），但 Confidence 校准更重要。
:::

### 11. OGSM 战略规划 {#ogsm}

> **Procter & Gamble** · 1950s · 战略规划

**一句话** · 从目标（Objective）到具体目标（Goals）到策略（Strategies）到衡量（Measures），打通战略与执行。

**适用场景** · 年度规划 · 战略落地 · OKR 替代

**步骤**

1. 设定鼓舞人心的 Objective
2. 制定可衡量的 Goals
3. 规划达成的 Strategies
4. 定义 Measures 指标
5. 定期复盘闭环

::: tip AI Native 视角
战略层用 OGSM 时，Strategy 一栏要明确「用 AI 还是不用 AI」，避免 AI 变成默认选项。
:::

### 12. SNAP 决策框架 {#snap}

> **Janna Bastow** · 2019 · 流程

**一句话** · 面向现代用户的销售与产品决策框架：简单（Simple）、有价值（iNvaluable）、对齐（Aligned）、优先（Priority）。

**适用场景** · 功能决策 · 需求筛选 · 优先级判断

**步骤**

1. Simple：保持极度简洁
2. iNvaluable：体现核心价值
3. Aligned：与用户目标对齐
4. Priority：出现在决策优先时刻
5. 验证四要素是否同时满足

::: tip AI Native 视角
SNAP「快速—简化—对齐—进展」在 AI 项目敏捷迭代中尤其有效，避免决策被模型评估卡住。
:::

### 13. 特性优先级金字塔 {#feature-priority-pyramid}

> **Noriaki Kano (adapted)** · 2012 · 金字塔

**一句话** · 从底层功能性基础到顶层差异化创新，分层规划功能路线图，确保基础坚实后再追求差异化。

**适用场景** · 功能分层 · 体验策略 · 产品规划

**步骤**

1. 底层：核心功能性基础
2. 二层：可靠性与稳定性
3. 三层：可用性与易用性
4. 四层：体验细节优化
5. 顶层：差异化创新亮点

::: tip AI Native 视角
特性金字塔顶层要为「AI 体验差异化」留位，否则做出来的都是同质化套壳。
:::

### 14. 需求优先级四象限 {#priority-quadrant}

> **Dwight Eisenhower** · 1954 · 矩阵

**一句话** · 将用户需求按「重要性」与「紧迫性」放入四象限，区分立即做、计划做、委托做和不做。

**适用场景** · 任务管理 · 时间分配 · 团队排期

**步骤**

1. 列出所有待处理需求
2. 评估每项重要性（高/低）
3. 评估每项紧迫性（高/低）
4. 放入艾森豪威尔矩阵
5. 按象限制定行动策略

::: tip AI Native 视角
AI 任务的「重要紧急」四象限里，「模型评估搭建」经常被错放在第二象限其实属第一。
:::

### 15. 用户反馈闭环 {#user-feedback-loop}

> **Lean Startup Community** · 2011 · 循环

**一句话** · 建立从收集反馈→分类归因→排期处理→告知用户的完整闭环，让用户感受到被倾听，提升留存。

**适用场景** · 持续改进 · 用户驱动 · 敏捷迭代

**步骤**

1. 建立多渠道反馈收集
2. 按类型与严重度分类
3. 关联到产品路线图
4. 优先处理高频高痛反馈
5. 处理后主动通知反馈用户

::: tip AI Native 视角
AI 产品的反馈闭环必须自动化：低评分对话自动入数据集 → 重新评估 → 修复 prompt / 数据。
:::


## 延伸阅读

- 返回 [设计框架总览](./overview)
- 学习路径：[AI Native PM 学习路径](../guide/learning-path)
- 工具实战：[产品经理工具箱](../tools/overview)
