---
name: career-ops-cn
description: 国内求职指挥中心 -- JD评估、简历优化、面试准备、Offer对比、申请追踪
arguments: mode
user-invocable: true
argument-hint: "[jd | resume | interview | offer | tracker | scan | deep | setup]"
license: MIT
---

# career-ops-cn -- 国内求职 CLI

## 模式路由

根据 `$mode` 参数确定执行模式：

| 输入 | 模式 |
|------|------|
| (空/无参数) | `discovery` -- 显示命令菜单 |
| JD文本或URL | **`auto-pipeline`** -- 自动评估并生成报告 |
| `jd` | `jd` -- JD评估 |
| `resume` | `resume` -- 简历优化 |
| `interview` | `interview` -- 面试准备 |
| `offer` | `offer` -- Offer评估与对比 |
| `tracker` | `tracker` -- 申请状态追踪 |
| `scan` | `scan` -- 扫描招聘平台 |
| `deep` | `deep` -- 公司深度调研 |
| `setup` | `setup` -- 初始化配置 |

**自动检测：** 如果 `$mode` 不是已知子命令，且包含 JD 关键词（职责、要求、任职资格、岗位职责、我们寻找、公司名+职位），执行 `auto-pipeline`。

---

## Discovery 模式

显示此菜单：

```
career-ops-cn -- 国内求职指挥中心

可用命令:
  /career-ops-cn {JD}     → 自动流水线: 评估JD + 生成报告 + 追踪录入
  /career-ops-cn jd       → JD评估: 匹配度分析 + 薪资解读 + 公司背景
  /career-ops-cn resume   → 简历优化: 关键词匹配 + 项目亮点提炼
  /career-ops-cn interview→ 面试准备: 八股文 + 算法题 + 项目深挖问题
  /career-ops-cn offer    → Offer评估: 年包计算 + 五险一金对比 + 排序
  /career-ops-cn tracker  → 申请追踪: 状态总览 + 待办提醒
  /career-ops-cn scan     → 扫描平台: BOSS直聘/猎聘/智联 (需配置)
  /career-ops-cn deep     → 公司调研: 业务/竞品/财报/舆情
  /career-ops-cn setup    → 初始化: 个人信息 + 简历 + 求职目标

数据目录: data/
  - profile.json    个人画像
  - resume.md       简历源文件
  - tracker.json    申请追踪记录
  - offers/         Offer文件目录
```

---

## 上下文加载

### 需要 `_shared.md` 的模式：
- `auto-pipeline`, `jd`, `resume`, `interview`, `offer`, `scan`

执行前读取 `modes/_shared.md` + `modes/{mode}.md`

### 独立模式：
- `tracker`, `deep`, `setup`

仅读取 `modes/{mode}.md`

---

## 子代理委托

对于 `scan` 模式（需要浏览器自动化），启动子代理：

```
Agent(
  subagent_type="general-purpose",
  prompt="[modes/_shared.md]\n\n[modes/scan.md]\n\n[用户参数]",
  description="career-ops-cn scan"
)
```

---

## 数据文件说明

| 文件 | 用途 | 创建时机 |
|------|------|----------|
| `data/profile.json` | 个人画像（技能、经验、期望） | setup 模式 |
| `data/resume.md` | 简历源文件 | setup 或 resume 模式 |
| `data/tracker.json` | 申请追踪记录 | 首次申请时自动创建 |
| `data/offers/*.md` | Offer评估报告 | offer 模式 |
| `data/jd-cache/*.md` | JD缓存 | jd/auto-pipeline 模式 |
