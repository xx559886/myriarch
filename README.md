<p align="center">
  <img src="https://img.shields.io/badge/%E6%A8%A1%E5%BC%8F%E6%8F%90%E5%8F%96-10k%2B-brightgreen?style=for-the-badge" alt="Patterns">
  <img src="https://img.shields.io/badge/%E4%BD%93%E7%B3%BB%E7%BB%93%E6%9E%84-8%E7%BB%B4%E5%88%86%E6%9E%90-blueviolet?style=for-the-badge" alt="Analysis">
  <img src="https://img.shields.io/badge/%E5%8F%AF%E8%A7%86%E5%8C%96-3D%E7%8E%89%E6%AF%92%E5%9B%BE-red?style=for-the-badge" alt="Visualization">
  <img src="https://img.shields.io/badge/MIT-%E5%BC%80%E6%BA%90-orange?style=for-the-badge" alt="MIT">
</p>

<h1 align="center">🪞 万象 Myriarch</h1>
<h3 align="center">AI 代码模式宇宙 — 以不变应万变</h3>

<p align="center">
  <b>万象归于道，万变不离宗。</b>
  <br><sub>输入任何代码库，自动透视图谱深处隐藏的设计秩序。</sub>
</p>

---

## 🌌 理念

每一行代码都不是孤立的。它属于某一个模式，遵从某一种结构，映射某一种思想。

万象所做的，就是**透视这层内在秩序**。

就像星图学家仰望星空——星星看似随机分布，但星图揭示了星座。万象从代码的混沌中，自动发现那些隐形的设计星座。

---

## 🏛️ 八维分析架构

万象从八个维度透视代码宇宙：

```
                      ┌─────────────┐
                      │  结构维度    │
                      │  架构分层    │
                      ├─────┬───────┤
              ┌───────┤     │       ├───────┐
              │  行为  │     │       │  状态  │
              │  维度  │     │       │  维度  │
              │  消息  │     │       │  数据  │
              │  流转  │     │       │  流动  │
              ├───────┤     │       ├───────┤
              │  接口  │     │       │  时序  │
              │  维度  │     │       │  维度  │
              │  契约  │     │       │  事件  │
              │  边界  │     │       │  序列  │
    ┌─────────┼───────┤     │       ├───────┼─────────┐
    │  模式   │       │     │       │       │  耦合   │
    │  维度   │       │     │       │       │  维度   │
    │  GoF    │       │     │       │       │  扇入   │
    │  模式   │       │     │       │       │  扇出   │
    └─────────┴───────┴─────┴───────┴───────┴─────────┘
```

### 1. 结构维度
自动识别项目的架构分层——领域层、应用层、基础设施层是否清晰，各层依赖方向是否正确。

### 2. 行为维度
追踪消息和调用如何在模块间流转，识别循环依赖、双向耦合、层次越界。

### 3. 状态维度
分析数据流经的路径，识别共享状态的聚集点、可变数据的辐射范围。

### 4. 接口维度
检查模块边界的契约清晰度——接口粒度、参数复杂性、内聚度。

### 5. 时序维度
重构事件的产生、传播、消费链路，识别异步边界是否合理。

### 6. 模式维度
自动匹配 23 种 GoF 设计模式、现代架构模式（CQRS、事件溯源）、以及框架特有的模式。

### 7. 耦合维度
计算模块间的扇入扇出，标记上帝对象、万能工具类、过度耦合的模块。

### 8. 进化维度
对比历史版本跟踪架构演变趋势，预测未来的重构方向。

---

## 🧩 模式识别引擎

万象内置了一个**分层模式匹配系统**：

```
原生层    →  语言惯用模式（Generator、ContextManager、RAII）
设计层    →  GoF 23 种设计模式（Factory、Observer、Strategy...）
架构层    →  架构风格（分层、微内核、管道、事件驱动）
框架层    →  框架特有模式（React Hooks、Spring DI、Django ORM）
反模式层  →  代码气味（上帝类、过长参数链、重复代码）
```

每一层独立匹配，交叉验证，最终输出一份**多维度模式全景图**。

---

## 📊 输出示例

输入一段代码后，万象生成的可视化输出：

```
模式报告：UserService.java（第 42-176 行）
─────────────────────────────────────────
🏛️ 结构：应用层 → 领域层 → 基础设施层（方向正确 ✅）
🧩 模式：发现 3 个设计模式
   ├─ Factory Method（第 68 行）— 用户对象创建
   ├─ Observer（第 112 行）— 用户事件通知
   └─ Repository（第 145 行）— 数据访问抽象
🔗 耦合：扇入 4，扇出 7（偏高 ⚠️）
⚠️ 反模式：过长参数链（第 89 行，6 个参数建议拆为对象）
📈 进化趋势：最近 5 个版本复杂度下降 12%（良好 ✅）
```

---

## 🚀 快速开始

```bash
git clone https://github.com/xx559886/myriarch.git
cd myriarch
pip install -r requirements.txt

# 分析你的代码库
myriarch analyze /path/to/your/project

# 输出：
# 📄 myriarch_report.md — 八维全景分析报告
# 🎨 pattern_map.html — 交互式模式映射图
# 📊 evolution_chart.html — 架构进化趋势
```

---

## 📂 项目结构

```
myriarch/
├── dimensions/          # 八维分析引擎
│   ├── structural.py    # 结构维度
│   ├── behavioral.py    # 行为维度
│   ├── stateful.py      # 状态维度
│   ├── interface.py      # 接口维度
│   ├── temporal.py       # 时序维度
│   ├── pattern.py        # 模式维度
│   ├── coupling.py       # 耦合维度
│   └── evolutionary.py   # 进化维度
├── matcher/             # 模式匹配器
│   ├── gof_patterns.py  # GoF 23 种设计模式
│   ├── idioms.py        # 语言惯用法
│   ├── anti_patterns.py # 反模式检测
│   └── framework.py     # 框架模式
├── visualizer/          # 可视化
│   ├── graph.py         # 依赖图
│   ├── heatmap.py       # 热度图
│   └── timeline.py      # 时间线
├── requirements.txt
├── LICENSE
└── README.md
```

---

## 📜 License

MIT

---

<p align="center">
  <b>🪞 万象 Myriarch — 以不变应万变</b><br>
  <sub>Built by xx559886</sub>
</p>
