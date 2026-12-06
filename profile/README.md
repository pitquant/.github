<p align="center">
  <img src="https://raw.githubusercontent.com/pitquant/.github/main/assets/pitquant-banner.svg" alt="PitQuant — Point-in-Time Quant Engineering & Programmatic Research Lab" width="100%" />
</p>

<p align="center">
  <strong>English</strong> · <a href="#简体中文">简体中文</a>
</p>

<p align="center">
  <a href="https://github.com/pitquant/pit-backtest-bench"><img src="https://img.shields.io/badge/Bench-pit--backtest--bench-EA580C?style=flat-square&logo=github" alt="pit-backtest-bench"/></a>
  <a href="https://github.com/pitquant/ai-native-video"><img src="https://img.shields.io/badge/Video-ai--native--video-0284C7?style=flat-square&logo=github" alt="ai-native-video"/></a>
  <img src="https://img.shields.io/badge/Focus-Point--in--Time%20Engineering-1E3A8A?style=flat-square" alt="PIT Engineering"/>
  <img src="https://img.shields.io/badge/Policy-Open%20Engineering%20Only-64748B?style=flat-square" alt="Policy"/>
</p>

---

### What is PitQuant?

Most viral trading strategies look like a 45° rocket ship in backtests — **until you restore delisted constituents, trade at the next-day open, charge realistic transaction costs, and strip out look-ahead leakage.**

**PitQuant** is an open-source engineering lab focused on **strict Point-in-Time (PIT) quantitative auditing, publication-grade financial visualization, and deterministic Code-as-Video pipelines**:

- **Reproducible PIT Backtest Audits**: Re-running popular public strategies on the exact same historical universe under both naive ("illusion") and strict PIT ("reality") assumptions so every source of inflation is isolated and quantified.
- **Zero-Browser Financial SVG Charts**: Node.js + ECharts 5 SSR rendering equity curves and underwater drawdowns directly to crisp vector SVGs (landscape and portrait) with zero animation artifacts.
- **Deterministic Code-as-Video Engine**: Zero-build HTML/CSS/Canvas (`window.render(t)`) + multi-process isolated Chromium CDP `image2pipe` + Whisper-to-script phrase anchoring for high-throughput technical & financial motion graphics.

---

### Featured Repositories

| Repository | Focus | Highlights |
|---|---|---|
| **[pitquant/pit-backtest-bench](https://github.com/pitquant/pit-backtest-bench)** | Strict Point-in-Time backtest audit benchmark & ECharts SSR SVG renderer | 8 classic/viral strategies re-run on S&P 500 historical constituents (incl. delistings, 2018–2025) with one-trap-at-a-time attribution + standalone SVG curve generator |
| **[pitquant/ai-native-video](https://github.com/pitquant/ai-native-video)** | Headless AI-Native Programmatic Video (Code-as-Video) | Architectural theses, CPU throughput benchmarks (30–95 fps via multi-process CDP), DOM layout proofs (`--proof`), and zero-hand-coded-timestamp script alignment |

---

### Our 5 PIT Engineering Rules

1. **Survivorship-Free Universe**: Historical cross-sections must include delisted and removed constituents — never backtest 10 years on today's survivors.
2. **Zero Look-Ahead Leakage**: No full-sample `fit_transform`, no misaligned filing timestamps, no future-extremum filtering.
3. **Causally Executable Fills (T+1)**: Signals computed after the close never fill at the same close or an unreachable intraday touch.
4. **Explicit Transaction Friction**: Model real two-way commissions and slippage to expose 100×/yr turnover illusions.
5. **Full Underwater Disclosure**: Every equity curve ships with an underwater drawdown panel and side-by-side metrics — no cherry-picked screenshots.

---

### Contribute

- Have a public trading strategy or paper you want audited under strict PIT rules? Open an issue in [pit-backtest-bench/issues](https://github.com/pitquant/pit-backtest-bench/issues) with the rule specification or source link.
- Interested in headless programmatic video or Agent-driven motion graphics? Join architectural discussions in [ai-native-video/issues](https://github.com/pitquant/ai-native-video/issues).

---

<a id="简体中文"></a>

### 关于 PitQuant

全网流传的量化策略，回测曲线大多 45° 直冲天际——**直到你补上退市股、改成次日开盘成交、扣掉真实交易摩擦、去掉前视泄露。**

**PitQuant** 是一个专注于**严格时点（Point-in-Time, PIT）量化回测审计、金融级静态矢量可视化，以及确定性代码视频渲染（Code-as-Video）**的开源工程实验室：

- **[pitquant/pit-backtest-bench](https://github.com/pitquant/pit-backtest-bench)**：把 8 个经典/热门公开策略在同一套标普 500 历史成分股（含退市）上同时跑出「非 PIT 幻觉 vs 严格 PIT 真相」，附带逐项剥离归因与开箱即用的 ECharts 5 SSR 静态 SVG 净值/回撤绘图工具。
- **[pitquant/ai-native-video](https://github.com/pitquant/ai-native-video)**：面向数据与技术类短视频的无头代码视频管线——零构建 HTML/Canvas `window.render(t)`、多进程隔离 Chromium CDP 管道（30–95 fps CPU 直出）、DOM 自动化排版断言与 Whisper 原文短语锚点对齐。

所有仓库坚持**纯工程、可复现、不造假**：不晒实盘、不构成投资建议。欢迎直接在对应仓库的 Issues 中提交待测公开策略或架构建议。

---

> *Disclaimer: All repositories under PitQuant are strictly for quantitative engineering research, software tooling, and educational backtest auditing. Nothing here constitutes financial or investment advice.*
