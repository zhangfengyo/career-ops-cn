# career-ops-cn

> 国内求职指挥中心 - AI 辅助求职 CLI 工具

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 功能概览

| 命令 | 功能 |
|------|------|
| `/career-ops-cn` | 显示帮助菜单 |
| `/career-ops-cn setup` | 初始化个人配置 |
| `/career-ops-cn {JD}` | 自动流水线：评估 + 追踪 |
| `/career-ops-cn jd` | JD 评估分析 |
| `/career-ops-cn resume` | 简历优化 |
| `/career-ops-cn interview` | 面试准备 |
| `/career-ops-cn offer` | Offer 评估与对比 |
| `/career-ops-cn tracker` | 申请追踪 |
| `/career-ops-cn scan` | 扫描招聘平台 |
| `/career-ops-cn deep` | 公司深度调研 |

---

## 快速开始

### 1. 初始化配置

```bash
/career-ops-cn setup
```

按提示填写个人信息、技能、项目经历等。

### 2. 评估职位

直接粘贴 JD 文本即可自动评估：

```bash
/career-ops-cn
[粘贴 JD 内容]
```

### 3. 管理申请

```bash
/career-ops-cn tracker        # 查看申请状态
/career-ops-cn tracker add    # 添加新申请
```

---

## 数据目录

```
data/
├── profile.json           # 个人配置
├── resume.md              # 简历源文件
├── resume-{版本}.md       # 多版本简历
├── tracker.json           # 申请追踪
├── offers/                # Offer 评估
│   └── offer-{公司}-{日期}.md
├── jd-cache/              # JD 缓存
│   └── {公司}-{职位}-{日期}.md
├── companies/             # 公司调研
│   └── {公司名}.md
└── export/                # 导出文件
    └── applications-{日期}.csv
```

---

## 国内平台支持

| 平台 | 状态 | 说明 |
|------|------|------|
| BOSS直聘 | ✅ 支持 | 反馈快 |
| 猎聘 | ✅ 支持 | 高端岗位多 |
| 智联招聘 | ✅ 支持 | 传统企业多 |
| 前程无忧 | ✅ 支持 | 简历投递效率高 |
| 脉脉 | ✅ 支持 | 内推、社交 |
| 拉勾网 | 🔜 规划 | 互联网专注 |

---

## 技术栈支持

| 方向 | 支持的关键词 |
|------|-------------|
| 后端开发 | Python, Java, Go, MySQL, Redis, 分布式, 微服务 |
| 前端开发 | React, Vue, TypeScript, Node.js |
| 全栈 | 前端 + 后端组合 |
| 算法/AI | Python, PyTorch, TensorFlow, 推荐系统 |
| 数据 | SQL, Python, Spark, Hive |

---

## 薪资计算

### 五险一金 (北京)

| 项目 | 个人缴纳 |
|------|----------|
| 养老保险 | 8% |
| 医疗保险 | 2% |
| 失业保险 | 0.2% |
| 住房公积金 | 5-12% |

### 年包计算

```
年包 = 月薪 × 12 + 年终奖月数 × 月薪 + 股票/年 + 补贴 × 12
```

---

## 状态流转

```
待投递 → 已投递 → 简历通过 → 面试中 → 面试通过 → 已Offer → 已入职
                  ↓                              ↓
                简历挂                        面试挂
                  ↓                              ↓
                已拒                          已拒
```

---

## 版本历史

| 版本 | 日期 | 更新内容 |
|------|------|----------|
| 1.0.0 | 2026-06-07 | 初始版本 |

---

## License

MIT
