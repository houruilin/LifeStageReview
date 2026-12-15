# LifeStageReview · 人生阶段评估

![LifeStageReview · 人生阶段评估](banner.png)

一个 Claude Code 技能(skill),帮助一个人看清自己已经走到了哪里、哪些因素限制下一步、哪些成果值得保护。衡量尺度由当事人的目标和现实条件决定,允许不同方面同时处于不同阶段——不按年龄、头衔或社会时钟给人生排位。

## 它是怎么工作的

评估分三个阶段,见 [Workflows/Review.md](Workflows/Review.md):

1. **收集信息** —— 只使用当次对话中明确提供或授权的内容,建立一份简明事实表。材料不足时缩减为简短访谈,不发放完整问卷。
2. **针对缺口提问** —— 只提"答案不同会影响结论"的问题,一般一至两轮,最多三轮。信息足够即停,用户说"跳过"或"直接分析"时立即停止追问。
3. **综合结论** —— 按 [Assessment.md](Assessment.md) 判断,按 [Report.md](Report.md) 成稿。证据不足的维度允许不判断,绝不虚构答案。

## 特点

- **有证据的结论**:区分事实、推断、未知与信心。重要结论都能回答"哪一条新事实会使我改判"。
- **十二个观察维度**:自我认知、学习与迁移、专业能力、价值创造与回报、职业机会、执行与交付、经济安全、时间与自主权、身体与精力、亲密与家庭、社交支持、生活意义与方向。材料稀少的领域合并为"未评估",不逐项盘问。
- **不用单一尺度**:探索、积累、独立实践、外部验证、稳定复现、维持、恢复都是有效描述。自主选择的放慢或退出不当作失败。
- **可复评**:只重开受新信息影响的部分,标明哪些结论保留、哪些撤回。

## 什么时候用

- 我目前处于什么阶段?
- 多维度评估我的现状
- 帮我做人生阶段复盘
- 结合我的经历分析发展瓶颈
- 我很忙却感觉没进展,帮我看问题在哪
- Assess my current life or career stage

## 不适用范围

单纯改简历、制定日程、评估项目进度、临床诊断、人格测验,或抽象讨论成功学。

## 安装

将本仓库克隆到 Claude Code 的技能目录:

```bash
git clone https://github.com/houruilin/LifeStageReview.git ~/.claude/skills/LifeStageReview
```

Windows(PowerShell):

```powershell
git clone https://github.com/houruilin/LifeStageReview.git "$env:USERPROFILE\.claude\skills\LifeStageReview"
```

之后在对话中说出上面的触发语句即可使用。

## 文件结构

```
LifeStageReview/
├── SKILL.md              # 技能入口:触发条件、路由、隐私约定
├── Assessment.md         # 评估依据:十二维度、判断强度、首要限制
├── Report.md             # 成稿约定:报告结构、语言质感、示例
├── Workflows/
│   └── Review.md         # 阶段评估访谈:三阶段工作流
├── banner.png
└── README.md
```

## 隐私

只使用当次任务明确提供或授权的内容。默认只在会话内工作,不搜索个人身份,不遍历私人目录,不外发,不将评估内容写入技能、示例、记忆或档案。分享版报告会去掉身份线索和可拼接识别的细节。

---

版本 v1.0.0
