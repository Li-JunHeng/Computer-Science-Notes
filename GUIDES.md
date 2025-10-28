# 管理与书写指南（GUIDES）

本指南定义笔记的组织方式、分类体系、模板、入库与核验流程，以及索引与历史记录规范。后续如需调整，我将更新本文件并在 `history/` 留痕。

## 目标与范围
- 以「知识类别」为主线组织计算机相关内容。
- 现阶段重点：`computer-organization-design`（计算机组成与设计）。
- 后续可新增：`operating-systems` 等二级目录，仍遵循分类优先。

## 分类体系（computer-organization-design）
- `architecture-basics`：性能指标、Amdahl 定律、层次化设计等
- `instruction-set-architecture`：RISC-V/MIPS 指令、寻址方式、异常/中断模型
- `datapath-and-control`：单周期/多周期/微架构、控制器设计
- `pipelining`：流水线结构、冒险、转发、预测
- `memory-hierarchy`：缓存、主存、虚拟存储
- `arithmetic-and-alus`：定点/浮点、Booth、加法器、乘除法
- `io-and-peripherals`：总线、DMA、中断、外设
- `parallelism-and-multiprocessing`：多核、Cache 一致性、加速器
- `reliability-and-errors`：容错、校验、ECC
- `case-studies`：微架构与平台案例
- `labs-and-exercises`：实验与习题
- `references`：教材/论文/规范与链接

如需扩展新领域（例如 `operating-systems`），在 `categories/` 下创建二级目录并采用相似子分类结构。

## 文件模板
- 文件命名：`kebab-case`，如 `pipeline-hazards.md`
- 建议在文件开头加入 YAML 前置：
```yaml
---
title: 主题标题
category: computer-organization-design
subcategory: pipelining
tags: [标签1, 标签2]
keywords: [关键词A, 关键词B]
created: 2025-10-28
updated: 2025-10-28
source: 教材/论文/规范/链接
author: 用户
summary: 一句话摘要
---
```
- 推荐结构：摘要 / 核心要点 / 推导细节 / 示例与代码 / 参考资料
- 图片：与笔记同级建立 `assets/` 放置，引用使用相对路径。
- 代码：在必要时使用代码块，注明语言。

## 真实性与入库流程
1. 对内容真实性存疑时，不直接入库；先与您确认，必要时联网核验。
2. 通过后纳入正式笔记，并更新 `index/` 与 `history/`。
3. 需要暂存的工作放入 `remain/`，待 `/rewrite` 命令恢复。

## 索引规范（index/）
- 存储索引记录，按时间顺序维护。
- 记录字段建议：`id, title, category, subcategory, tags, keywords, path, created, updated, author, source, summary, type(init|add|update|move|delete), change_summary`。
- 示例：
```json
{
  "id": "init-README",
  "title": "README.md",
  "category": "root",
  "tags": ["init"],
  "path": "README.md",
  "created": "2025-10-28",
  "updated": "2025-10-28",
  "author": "用户",
  "source": "初始化指令",
  "summary": "创建根级说明",
  "type": "init",
  "change_summary": "新增文件"
}
```

## 历史规范（history/）
- 记录每次重要变更的缘由、内容、影响、参考与责任人。
- 建议以 Markdown 文件按日期存放：`YYYY-MM-DD-*.md`。
- 最少包含：时间、变更项、原因、依据、参考资料、影响/风险、后续计划。

## remain 工作流
- 用于暂存未完成或需确认的事项。
- 创建条目建议命名：`YYYYMMDD-简述.md`，包含：背景、已做、剩余、所需资料、预计方案与阻塞点。
- 使用 `/rewrite` 指定需要恢复的条目名称，我将按条目继续执行。

## 命令
- `/init`：初始化笔记库
- `/index`：重新组织全文所有索引
- `/rollback`：按 `history/` 回退版本
- `/rewrite`：恢复 `remain/` 中的工作
