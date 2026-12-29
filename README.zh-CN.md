# AI Competitions · 战绩与方法复盘

[English](README.md) · **简体中文**

**Zindi · 天池 · 和鲸** —— 真实赛题上的数据科学 / 机器学习 / 应用 AI 记录。  
原则：**进行中的比赛只写方法摘要与成绩，不公开代码、数据与提交文件**；已结束的项目把可复现的部分放进独立仓库。

![zindi](https://img.shields.io/badge/platform-Zindi-2f6f4e) ![tianchi](https://img.shields.io/badge/platform-%E5%A4%A9%E6%B1%A0-ff6a00) ![status](https://img.shields.io/badge/status-6%20competitions%20%2B%201%20benchmark-1f6feb)

---

## 1. 竞赛总表

| 赛事 | 平台 / 主办 | 任务 | 结果 | 状态 |
|---|---|---|---|---|
| **AMD Global Physical AI · Behavioral Safety** | Zindi · AMD | 机器人周围安全风险：3 动作 × 3 时域的 9 个概率 | Public LB **0.8505** | 🟢 进行中 |
| **TelcoRetrieve Challenge** | Zindi · ITU × GSMA | 3GPP Rel-19 规范检索问答（多选 / 判断） | Public Score **0.9281**（acc **97%** · TE 83.0%） | 🟢 进行中 |
| **AI4E 2026 · CAD2BIM** | 天池 · 国际工程智能大赛 | 从 CAD 图纸（DXF）自动重建建筑 IFC 模型 | 线上 **80.44**（V22） | 🟢 进行中 |
| **AI4E 2026 · PNG2SVG** | 天池 · 国际工程智能大赛 | 工程图纸 PNG → 语义 SVG | 线上 **72.62** · 第 **78** 名 | 🟢 进行中 |
| [**GenAI for Good: Cities Edition**](https://zindi.world/competitions/GenAI-for-Good-Challenge) | Zindi · IEEE Humanitarian Technologies × UNDP | 600 道市政问答 + 可核查证据定位 | **600/600 题** · **1,886** 条证据 · 引用 **149** 个源文件 | ✅ 已结束 |
| **Financial Stress Prediction** | Zindi | 对象的财务压力概率预测（0–1） | Public LB **0.7445** · 队内最高 **0.7464**（快照第 4） | ✅ 已结束 |
| **自主数据科学竞赛 · READMIT-30** | 和鲸 · 清华大学数据库组李国良教授团队 | 有限随访资源下的 30 天再入院风险分层基准 | 任务定义 + 数据集 + 解决方案基准包（v1.0） | ✅ 已交付 |

> 所有数字来自本地项目记录；进行中比赛的成绩为最近一次记录值（AMD 2026-11-22、TelcoRetrieve 2026-12-24、CAD2BIM 2026-12-28）。

---

## 2. 进行中比赛 · 方法摘要

### 2.1 AMD Global Physical AI · Behavioral Safety

- **赛题**：给定 9 帧 RGB-D 观测与机器人遥测，预测三种动作（forward / slow / stop）× 三个时域（1 / 2 / 3 秒）的安全事件概率；评分 = `1 − mean(9 列 RMSE)`。
- **方法**：官方 864 集训练数据 + 官方 Habitat 模拟器自生成数据扩充；从深度图、相机位姿与遥测构造掩码几何 / 运动 / 时序特征，树模型（ExtraTrees）与深度 CNN 多成员集成，按列校准与融合。
- **成绩**：Public LB **0.8505**（2026-11-22 本地记录）。
- **合规**：只记录方法与成绩；代码、特征、提交文件不公开。

### 2.2 TelcoRetrieve Challenge

- **赛题**：从 3GPP Rel-19 规范中回答问题；只能使用指定的 Gemma 3n E4B 生成模型与 OTel-Embedding / OTel-Reranker，限制 prompt 长度；分数 = `0.7 × Accuracy + 0.3 × TokenEfficiency`。
- **方法**：用题干中的规范号做文档键过滤，FTS5 BM25 召回 top-60 → OTel-Reranker 重排 top-8 → 把证据压缩到约 90 token → Gemma 3n E4B 取选项首 token 概率作答。
- **成绩**：v23 Public Score **0.928111015**，公开 100 题准确率 **97%**，Token Efficiency **0.8304**。
- **合规**：只记录方法与成绩；代码、数据、提交不公开。

### 2.3 天池 AI4E · CAD2BIM

- **赛题**：从每题的 architecture.dxf / structure.dxf 自动重建建筑 IFC（IFC2X3 / IFC4），八类构件（梁、板及基础、柱、墙、门、窗及幕墙、楼梯及平台、栏杆）等权评分。
- **方法**：解析 CAD 图层与图元，把墙 / 柱 / 梁 / 板 / 门窗 / 楼梯 / 栏杆映射为 IFC 挤出实体；用可泛化的几何与图层规则修复窗框缺口、浅基础墙下延、孤立楼梯栏杆与斜扶手合并等问题，不按题号硬编码。
- **成绩**：V22 线上 **80.44**（2026-12-28）。
- **合规**：只记录方法与成绩；代码、数据、提交不公开。

### 2.4 天池 AI4E · PNG2SVG

- **赛题**：把工程图纸 PNG 转换为语义 SVG。
- **方法**：图纸预处理 → 线条 / 几何图元检测 → 语义分类与矢量重建。
- **成绩**：线上 **72.62**，第 **78** 名。
- **合规**：只记录方法与成绩；代码、数据、提交不公开。

---

## 3. 已结束 / 已交付 · 可复现仓库

| 项目 | 做了什么 | 结果 | 仓库 |
|---|---|---|---|
| **GenAI for Good: Cities** | 188 个源文件 → 文本画像 → 63 个源包 → 85 个工作块并行作答；证据定位与一致性 QA | 600/600 题 · 1,886 条证据（3.14 条/题，79% 带引文）· 149 个源文件 · 0 题无证据数字 | [zindi-genai-for-good-cities](https://github.com/lgdlxh/zindi-genai-for-good-cities) |
| **Financial Stress Prediction** | 七因子结构基线 → 结构 probit + 有限队列边际概率 → 交易残差修正；最终锁榜 CX22 + B38 | Public LB 0.7445；队内最高 0.7464（快照第 4） | [zindi-financial-stress-prediction](https://github.com/lgdlxh/zindi-financial-stress-prediction) |
| **READMIT-30** | 任务定义 / 数据集 / 解决方案基准包；按患者隔离 60/20/20，固定容量 K=2,008 | 主基线 AUPRC 0.2181 · Recall@10% 0.2228 · Brier Skill 0.0407 | [readmit-30](https://github.com/lgdlxh/readmit-30) |

---

## 4. 说明

- 进行中比赛的官方规则通常禁止公开代码或测试数据；本页只保留**方法摘要与成绩**，不复述实现细节。
- 历史赛题的成绩以当时平台页面为准；复现结果可能因环境与随机种子略有差异。
- 更多主页项目见 [@lgdlxh](https://github.com/lgdlxh) · 个人站：[lgdlxh.github.io](https://lgdlxh.github.io) · 小游戏：[2048-minimal](https://lgdlxh.github.io/2048-minimal/)

---

## 结果口径与贡献（中文补充）

- **排名 / 基线只在本地日志有记录时列出**：Financial Stress 有公开榜快照第 4；PNG2SVG 有第 78 名（早期记录，未重核）；其余没有记录就不猜。
- **团队条目与个人贡献分开**：本地日志未保留逐人分工，因此本页不单独归因；个人分数仅在 Financial Stress 明确记录为 0.7445。
- **不编造基线或总队伍数**：本地没有的数字留空，不用估计值填充。
- **进行中比赛**：只保留方法摘要与成绩，不复述实现细节。
