<p align="center">
  <img src="https://raw.githubusercontent.com/pitquant/.github/main/assets/pitquant-banner.svg" alt="PitQuant — Point-in-Time Quant Engineering Lab" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/pitquant/pit-backtest-bench"><img src="https://img.shields.io/badge/Core%20Repo-pit--backtest--bench-EA580C?style=flat-square&logo=github" alt="pit-backtest-bench"/></a>
  <img src="https://img.shields.io/badge/Focus-Point--in--Time%20Audit-1E3A8A?style=flat-square" alt="PIT Audit"/>
  <img src="https://img.shields.io/badge/Charts-ECharts%205%20SSR%20SVG-0F172A?style=flat-square" alt="ECharts SSR"/>
  <img src="https://img.shields.io/badge/Policy-Educational%20Engineering%20Only-64748B?style=flat-square" alt="Disclaimer"/>
</p>

---

### 我们做什么 / What is PitQuant?

全网流传的量化策略，回测曲线几乎个个 45° 直冲天际——**直到你补上退市股、改成次日开盘成交、扣掉真实手续费与滑点、去掉前视泄露。**

**PitQuant** 是一个专注于**严格时点（Point-in-Time, PIT）量化工程复现、回测审计与金融级可视化**的开源实验室：

- **开源策略“照妖镜”**：批量收集全网高星 / 热门公开策略，在同一套真实美股数据上同时跑出「原始网传非 PIT 口径」与「严格 PIT 工程口径」两条真实曲线，把幻觉拆给你看。
- **开箱即用的金融级 SVG 曲线引擎**：基于 Node + ECharts 5 SSR 零动画出图，2 条命令把任意净值 JSON 渲染成机构研报级纯矢量双曲线 + 水下回撤图（同时支持 GitHub 横版与移动端 3:4 竖版）。
- **只谈工程，不搞玄学**：绝不晒实盘、不荐股、不卖焦虑，所有审计代码与脱敏曲线全部公开透明、可复现。

---

### 核心开源项目 / Featured Repository

| 仓库 | 定位 | 亮点 |
|---|---|---|
| **[pitquant/pit-backtest-bench](https://github.com/pitquant/pit-backtest-bench)** | **全网热门公开量化策略 PIT 复现合集 + 高颜值 SVG 曲线生成器** | 首批 8 大经典/网红策略「非 PIT 幻觉 vs 严格 PIT 真相」全量真实回测对比 + 内置 ECharts 5 SSR 曲线渲染工具 |

---

### PIT 工程底线清单 / Our 5 PIT Audit Rules

1. **含退市标的（Survivorship-Free）**：历史截面必须包含已退市股票，绝不用“今天还活着的成分股”倒推 10 年收益。
2. **严格因果（Zero Lookahead）**：拒绝全样本 `fit_transform` 标准化、未来财报公告日对齐错误与未来极值过滤。
3. **真实成交时点（T+1 Execution）**：收盘后才生成的信号，绝不假装在当日收盘价或当日盘中最低价成交。
4. **实打实的交易摩擦（Real Costs）**：计入真实双边佣金与滑点，戳破年换手 100x+ 在 0 成本假设下的暴利假象。
5. **拒绝“好看截图”（Full Underwater View）**：每一条净值曲线必须配齐水下回撤副图与关键指标对照表。

---

### 参与与贡献 / Contribute & Issues

- **提交待测公开策略**：欢迎在 [pit-backtest-bench Issues](https://github.com/pitquant/pit-backtest-bench/issues) 贴出你在网上看到的公开策略链接或代码，我们按严格 PIT 口径复现并补进合集。

> *Disclaimer: All repositories under PitQuant are strictly for quantitative engineering research and educational backtest auditing. Nothing here constitutes financial or investment advice.*
