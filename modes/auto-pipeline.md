# auto-pipeline 模式

自动流水线：JD 粘贴 → 评估 → 报告 → 追踪录入，一键完成。

---

## 触发方式

```
/career-ops-cn {JD文本}                    # 直接粘贴 JD，自动执行
/career-ops-cn https://www.zhipin.com/... # 粘贴 URL，自动抓取 + 评估
```

---

## 自动检测规则

```text
判断是否为 JD:

关键词检测:
  ✅ 触发词: "岗位职责", "任职要求", "任职资格",
           "职位描述", "岗位要求", "招聘需求",
           "我们需要", "我们希望你", "加分项"

  ✅ 结构检测: 包含 "X年经验", "本科", "薪资范围",
             列表形式的职责描述

  ✅ URL检测: zhipin.com, liepin.com, 智联, 前程无忧 等招聘平台

  ❌ 排除: 新闻链接、GitHub项目、论文等
```

---

## 完整流程

```text
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🚀 自动流水线执行中...
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[1/5] 📥 解析JD...
      ✓ 提取: 公司、职位、薪资、地点、要求
      ✓ 保存: data/jd-cache/{公司}-{职位}-{日期}.md

[2/5] 🎯 匹配度评估...
      ✓ 技能匹配: 6/8 (75%)
      ✓ 经验匹配: 3年 ✓
      ✓ 薪资匹配: 25k-40k 覆盖期望
      ✓ 城市匹配: 北京 ✓

[3/5] 📊 生成评估报告...
      ✓ 匹配度: 78%
      ✓ 建议: 建议投递
      ✓ 简历优化: 3条建议
      ✓ 面试重点: 分布式系统设计

[4/5] 📝 简历匹配优化...
      ✓ 针对JD关键词优化简历
      ✓ 生成定制化项目描述
      ✓ 保存优化版本: data/resume-{公司}.md

[5/5] ✅ 添加到追踪...
      ✓ 状态: 待投递
      ✓ 优先级: 中
      ✓ 保存到: data/tracker.json

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✨ 完成！评估结果:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

某科技 - 高级后端开发
匹配度: 78% | 薪资: 30-50k | 北京

📊 评估摘要:
  ✓ 技能匹配度高
  ✓ 薪资符合预期
  ✓ 公司调研通过

💡 下一步:
  1. 投递前优化简历 → /career-ops-cn resume
  2. 公司深度调研 → /career-ops-cn deep 某科技
  3. 面试准备 → /career-ops-cn interview 某科技
  4. 查看追踪 → /career-ops-cn tracker

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## 流水线详情

### Step 1: JD 解析

```python
def parse_jd(text):
    """
    从 JD 文本中提取结构化信息
    """
    patterns = {
        "公司名称": r"公司[:：]\s*(.+?)(?:\n|$)",
        "职位名称": r"(?:职位|岗位)[:：]\s*(.+?)(?:\n|$)",
        "薪资范围": r"(\d+)[kK]-(\d+)[kK]",
        "工作地点": r"(?:工作地点|地点|位置)[:：]\s*(.+?)(?:\n|$)",
        "经验要求": r"(\d+)[-到](\d+)年.*经验",
        "学历要求": r"(?:本科|硕士|大专|学历)[:：]?\s*([^\n]+)",
    }

    # 提取列表形式的职责和要求
    responsibilities = extract_list(text, ["职责", "工作内容", "你需要"])
    requirements = extract_list(text, ["要求", "资格", "希望你"])

    return {
        "company": extract_company(text),
        "position": extract_position(text),
        "salary": extract_salary(text),
        "location": extract_location(text),
        "experience": extract_experience(text),
        "education": extract_education(text),
        "responsibilities": responsibilities,
        "requirements": requirements,
        "bonus": extract_bonus(text),
        "benefits": extract_benefits(text),
    }
```

### Step 2: 匹配度计算

```python
def calculate_match(jd, profile):
    """
    计算 JD 与用户的匹配度
    """
    score = 0
    details = []

    # 技能匹配 (40分)
    skill_matches = []
    skill_mismatches = []
    for skill in jd.get("required_skills", []):
        if skill in profile.skills:
            skill_matches.append(skill)
            score += 8
        else:
            skill_mismatches.append(skill)
            score += 3  # 部分匹配给3分

    # 经验匹配 (20分)
    if profile.years >= jd.exp_min and profile.years <= jd.exp_max:
        score += 20
    elif profile.years >= jd.exp_min:
        score += 10

    # 薪资匹配 (20分)
    if jd.salary_low >= profile.expected_low:
        score += 20
    elif jd.salary_low >= profile.current:
        score += 10

    # 城市匹配 (10分)
    if jd.location in profile.expected_cities:
        score += 10

    # 公司/规模 (10分)
    if jd.funding in ["上市公司", "D轮", "C轮"]:
        score += 5
    if jd.size in ["100-499", "500-999"]:
        score += 5

    # 风险扣分
    if "996" in jd.get("work_style", ""):
        score -= 5

    return {
        "total": min(score, 100),
        "skill_matches": skill_matches,
        "skill_mismatches": skill_mismatches,
        "details": details,
    }
```

### Step 3: 报告生成

```text
评估报告格式:

# {公司} - {职位}
日期: {日期}
匹配度: {分数}%

## 匹配分析
- 匹配项
- 风险项

## 薪资解读
- JD薪资
- 年包估算
- 与期望对比

## 投递建议
- 结论
- 简历优化建议
- 面试准备重点

## 原始JD
[JD原文]

## 追踪状态
- 状态: 待投递
- 优先级: 中
```

### Step 4: 简历优化（可选）

```python
def optimize_resume_for_jd(resume, jd):
    """
    针对特定 JD 优化简历
    """
    optimizations = []

    # 关键词补充
    for keyword in jd.required_skills:
        if keyword not in resume:
            optimizations.append({
                "type": "add_keyword",
                "keyword": keyword,
                "suggestion": f"在项目描述中融入 '{keyword}'"
            })

    # 项目量化
    for project in resume.projects:
        if not has_quantifiers(project):
            optimizations.append({
                "type": "quantify",
                "project": project.name,
                "suggestion": "添加量化数据（用户量、日活、QPS等）"
            })

    return optimizations
```

### Step 5: 追踪录入

```python
def add_to_tracker(jd, match_result):
    """
    添加到申请追踪
    """
    app = {
        "id": generate_id(),
        "company": jd.company,
        "position": jd.position,
        "platform": detect_platform(jd.source_url),
        "jd_link": jd.source_url,
        "match_score": match_result.total,
        "salary": jd.salary,
        "status": "待投递",
        "priority": "中" if match_result.total >= 70 else "低",
        "notes": "",
        "created_at": now(),
        "updated_at": now(),
    }

    save_tracker(app)
    return app
```

---

## 执行选项

```
> 流水线选项:

  1. 完整流程 (默认)
     - JD解析
     - 匹配度评估
     - 报告生成
     - 简历优化
     - 追踪录入

  2. 仅评估
     - JD解析
     - 匹配度评估
     - 报告生成

  3. 评估 + 追踪
     - JD解析
     - 匹配度评估
     - 追踪录入

  4. 评估 + 简历优化
     - JD解析
     - 匹配度评估
     - 简历优化
```

---

## 缓存机制

```text
避免重复处理相同的 JD:

规则:
  1. JD URL 去重: 相同 URL 不重复抓取
  2. JD 内容去重: 相似度 > 90% 视为重复
  3. 24小时刷新: 24小时前的评估可刷新

缓存文件:
  data/jd-cache/
  ├── {公司}-{职位}-{日期}.md
  └── cache-index.json  # 缓存索引
```

---

## 错误处理

```text
⚠️ 常见错误及处理:

1. JD 解析失败
   → 显示原始文本，让用户确认结构
   → 提供手动输入选项

2. 薪资范围不明确 (面议)
   → 标注"薪资待确认"
   → 基于市场数据估算

3. 公司名称提取失败
   → 使用 URL 中的公司信息
   → 或标注"待确认"

4. 网络请求失败 (URL 方式)
   → 提示用户粘贴 JD 文本
   → 提供手动输入选项
```

---

## 示例对话

```
用户: /career-ops-cn
[粘贴 JD 文本]

系统: 🚀 检测到 JD，正在分析...

系统: ✓ JD 解析完成
      公司: 某科技
      职位: 高级后端开发
      薪资: 30-50k
      地点: 北京

系统: 🎯 匹配度: 78%
      技能匹配: 75%
      薪资匹配: ✓
      建议: 投递

系统: 💡 简历优化建议:
      - 补充 "分布式系统" 关键词
      - 量化项目成果
      - 突出性能优化经验

系统: ✅ 已添加到追踪列表
      状态: 待投递
      优先级: 中

用户: 好的，帮我投了
系统: 请登录 BOSS直聘投递后，回复"已投递"
     我将更新状态为"已投递"
```
