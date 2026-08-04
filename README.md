# 中文代码审查 · 样例版(code-review-cn-lite)

> 四维扫描挑英文 review 抓不到的中文坑——金额 float、缺幂等、时区硬编码、密钥写进 git、敏感信息打日志。免费样例版。

## 这是什么

一份针对国内技术栈与业务场景的中文代码审查 Claude Code skill,**公开免费的样例版**。它按 **四维扫描(正确性/安全/性能/可维护)→ 严重度分级 → 误报过滤 → 修复导向** 的固定流程审查代码,内置 **5 条最有代表性的中文项目高频坑样例规则**,产出按 critical/major/minor 分组、附修复代码的意见。

为什么不用英文通用审查?国内项目有自己的高频坑——金额用 `double`、时区硬编码 `Asia/Shanghai`、密钥写进 git、敏感信息打日志——这些坑需要专门的 checklist 才能系统捕捉,而不是泛泛的 "good practice"。本 lite 版用 5 条样例规则展示这套方法论的风格与价值。

> 这是免费样例版,适合体验方法论与风格。完整付费版 `code-review-cn` 另含六类坑(i18n/支付/并发/配置/依赖/日志)30+ 条完整规则库、严重度判定标准、可直发 PR 的分组报告模板、EXPLAIN 红绿灯、同函数多 critical 合并修复规则等。见文末 [lite vs 完整版](#lite-版-vs-完整版)。

## 30 秒上手

1. **安装**:把整个 `code-review-cn-lite/` 文件夹放到 `~/.claude/skills/` 下(或项目级 `.claude/skills/`)
2. **调用**:在 Claude Code 里输入 `/code-review-cn-lite <代码文件或路径> [重点维度]`
3. **拿结果**:按四维扫描 + 5 条样例规则产出分组意见,复制即用

```bash
# 安装
cp -r code-review-cn-lite ~/.claude/skills/

# 调用(也支持直接粘贴代码片段)
/code-review-cn-lite src/order/
/code-review-cn-lite src/auth/Service.java 安全
```

## 它能帮你做什么

- **四维独立扫描**:正确性、安全、性能、可维护逐维过,避免凭印象漏掉某一维
- **5 条中文高频坑样例**:金额 float、缺幂等、时区硬编码、密钥写进 git、敏感信息打日志——通用英文审查抓不到的国内必踩坑
- **三档严重度分级**:critical/major/minor 有客观判定标准,附"定级三问"防主观
- **误报过滤**:框架约定、生成代码、测试 mock 默认不报,让真正的 critical 更显眼
- **修复导向**:critical 附可直接替换的修复代码,不报了就没给方向

## 适合谁

- **提交前自检的开发者**:不想被 PR 评审反复打回,先自己扫一遍
- **国内电商 / 金融 / SaaS 团队**:通用英文审查抓不到的支付、i18n、合规坑,这里有专项 checklist
- **想体验完整版方法论再决定要不要上车的人**:lite 版就是完整版风格的切片

## 包含什么

- `SKILL.md` — 主文件:核心方法论概述 + 工作流程 + 5 条样例规则 + 输出格式 + 边界
- `LICENSE` — MIT

## lite 版 vs 完整版

| 能力 | lite(本仓库,免费) | 完整版 `code-review-cn`(付费) |
|------|-------------------|------------------------------|
| 四维扫描方法论 | 概述 | 完整(每维 checklist 全量项) |
| 中文高频坑规则 | **5 条样例** | **六类 30+ 条完整规则库** |
| 严重度判定 | 三档 + 定级三问 | 完整判定标准 + 临界情况示例表 |
| 报告模板 | 简化结构 | 可直发 PR 的完整模板(待确认清单/统一修复节/附注) |
| EXPLAIN 红绿灯 | ❌ | type/Extra 双表 + 索引失效清单 |
| 同函数多 critical 合并修复 | ❌ | 规则 A 防互斥签名 |
| 误报过滤 | 概述 | 四类约定 + 常见误报速查表 |

完整版 `code-review-cn` 在开发者工具店铺上架,覆盖提交前自检、PR 评审、外包验收、技术把关全场景。

## 更多原生中文 skill

这套 skill 是开发者日常质量闭环的一部分,**从提交 → 审查 → SQL 优化 → 技术方案** 一条龙:

| skill | 干什么 | 仓库 |
|-------|--------|------|
| **commit-pr-cn** | 读 git diff,30 秒出中文 commit + 可粘贴的 PR 描述 | [github.com/gudi565/commit-pr-cn](https://github.com/gudi565/commit-pr-cn) |
| **code-review-cn-lite**(本仓库) | 中文代码审查样例版 | 你在这里 |
| **sql-helper** | 把 DBA 的 SQL 纪律固化进每次回答——表结构/索引列序/防扇出/慢查询改写 | [github.com/gudi565/sql-helper](https://github.com/gudi565/sql-helper) |

**全量索引与更多 skill**: [github.com/gudi565/claude-skills](https://github.com/gudi565/claude-skills)

**内容创作者看过来**——同一家店铺还有「原生中文 + 本土场景」的内容创作线 skill(完整付费版),覆盖小红书爆款 / 短视频脚本 / 公众号长文 / 选题日历 / IP 定位;开发者线另有慢 SQL 急诊室、需求转技术设计(方案九段)。一条龙,从写代码到写内容都有原生中文工具。

## 常见问题

- **要不要联网?** 不要。skill 仅用 `Read`/`Glob`/`Grep` 与只读 git 命令(`git diff`/`git log`/`git show`)做本地静态分析。
- **支持什么语言?** 与语言无关,适用于 Java/Go/Python/Node 等主流栈;运行环境需要 Claude Code。
- **5 条规则不够用?** 这是样例版。完整版含六类 30+ 条中文高频坑 + 完整判定标准 + 报告模板,见上方对比表。

## License

MIT © 2026 gudi565
