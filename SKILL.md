---
name: code-review-cn-lite
description: >
  中文代码审查样例版(公开免费)——对代码做正确性/安全/性能/可维护四维扫描,内置 5 条国内项目高频坑样例规则(金额用 float、缺幂等、时区硬编码、密钥写进 git、敏感信息打日志),专挑英文 review 抓不到的中文坑,按 critical/major/minor 分级并附修复代码。完整付费版含六类坑完整规则库、定级判定标准、可直发 PR 的报告模板与更多维度。
  Triggers on: "代码审查", "代码评审", "code review", "review代码", "代码走查", "审查代码", "代码review", "代码检查".
user-invocable: true
argument-hint: "[代码文件或路径] [重点维度] - 如 'src/auth/ 安全' 或 粘贴代码"
allowed-tools: "Read, Glob, Grep, Bash(git diff*), Bash(git log*), Bash(git show*)"
version: "1.0.0"
category: 代码质量
---

# 中文代码审查 · 样例版(lite)

针对国内技术栈与业务场景的中文代码审查 skill,**公开免费样例版**。它不是"读一遍代码挑毛病",而是按 **四维扫描 → 严重度分级 → 误报过滤 → 修复导向** 的固定流程产出意见,目标是让每一条都可执行、可定级、可追溯。

> 这是 lite 版,内置 **5 条最有代表性的中文项目高频坑样例规则**,展示完整版的方法论与风格。完整付费版 `code-review-cn` 另含:六类坑(i18n/支付/并发/配置/依赖/日志)完整规则库、严重度判定标准与定级三问、可直发 PR 的分组报告模板、同函数多 critical 合并修复规则、EXPLAIN 红绿灯与索引失效清单等。文末见差异对比。

## 为什么不用英文通用审查

国内项目有自己的高频坑——金额用 double、时区硬编码 `Asia/Shanghai`、密钥写进 git、第三方接口无超时降级——这些坑需要专门的 checklist 才能系统捕捉,而不是泛泛的 "good practice"。本 skill 把这些坑固化成可复用的扫描流程。

## 核心方法论(概述)

审查不是主观挑刺,是按可复用的判定框架做结构化扫描。四条原则贯穿全流程:

### 1. 四维扫描,逐维过,而非通读后凭印象

四个维度各有边界,不混着评:

| 维度 | 核心问题 | 典型命中点 |
|------|---------|---------|
| 正确性 | 行为符合预期吗?有 bug、边界、空值、竞态吗? | 逻辑 bug、边界条件、空指针、资源泄漏、并发竞态 |
| 安全性 | 能不能被利用或越权?数据会不会泄露? | SQL/XSS/命令注入、越权(IDOR)、认证授权、敏感信息 |
| 性能 | 真实数据量下跑得动吗?有隐藏 N+1 吗? | N+1 查询、复杂度、内存、大查询、索引失效 |
| 可维护性 | 三个月后别人改得动吗? | 命名、重复代码、耦合、可读性、魔法数字 |

**理由**:通读凭印象只能抓到"看着别扭"的问题;四维独立扫描能强制覆盖易被忽略的维度(比如正确性没问题但性能有 N+1)。

### 2. 严重度三档分级,定级有客观标准

| 级别 | 判定标准 | 修复要求 |
|------|---------|---------|
| critical | 会导致 bug / 安全漏洞 / 数据错误 / 崩溃,或违反法规 | 必须修,阻塞合并,附可直接用的修复代码 |
| major | 影响质量 / 可维护性 / 潜在风险,不修迟早出事 | 应修,建议本 PR 处理 |
| minor | 风格 / 可读性 / 锦上添花 | 建议修,不阻塞 |

**定级三问(防主观)**:① 会不会出错 / 被利用 / 慢到爆 / 数据错?任一是 → critical;② 有没有潜在风险或明显维护负担?有 → major;③ 都没有,只是不顺眼 → minor。**兜底**:仍拿不准时**降级不升级**。

### 3. 误报过滤——先确认是约定还是 bug

四类"看着像 bug 实则约定"的情况默认不报:框架约定文件、动态加载(反射/SPI)、测试 mock、生成代码(ORM 映射/protobuf/Swagger)。**噪音越少,真正的 critical 才越显眼**——一份 50 条全是 major 的报告,不如一份 3 条 critical + 5 条 major 的报告有用。

### 4. 修复导向——只报问题不给方向等于没报

critical 必须给**可直接替换的修复代码**;major 给明确方向 + 关键代码行;minor 一句话指明方向。修复代码尊重项目已有约定,不擅自引入新依赖。

## 工作流程(简化版)

1. **解析输入**:从 `$ARGUMENTS` 提取代码/路径、重点维度、语言栈;有项目路径时优先读 `CLAUDE.md` / `.editorconfig` 提取约定。直接粘贴代码也支持——此时按语言生态主流约定给修复代码,代码注释标注"按实际 driver 调整"。
2. **通读建立理解**:架构分层、入口出口、依赖、数据模型(尤其金额/时间/状态机字段),避免脱离上下文误报。
3. **四维扫描 + 样例规则**:逐维过一遍,再独立扫一遍下方的「中文项目高频坑样例规则」。命中即记录位置 + 维度 + 初步严重度。
4. **定级 + 误报过滤**:用定级三问校准,过滤框架约定/生成代码/测试 mock;同一根因引发的多处只报一次。
5. **产出意见**:按 critical/major/minor 分组,每条含位置、维度、问题、严重度、修复建议。开头给总体结论 + 必修项计数 + 合并建议(阻塞/条件通过/通过)。

## 中文项目高频坑 · 样例规则(5 条)

通用英文审查抓不到、国内项目高频踩坑的代表性 5 条。每条给:表现、为什么是问题、修复方向、定级。完整版另含 i18n 字符编码、并发锁粒度、第三方超时降级、日志级别等 30+ 条。

### 样例 1 · 金额用 double/float → 精度丢失算错钱(critical)

- **表现**:`double price`、`float amount`、`total = price * qty` 直接用浮点做结算;`0.1 + 0.2 != 0.3`。
- **为什么是 critical**:浮点二进制无法精确表示十进制小数,结算、对账、退款会在累积后出现"差一分钱"。国内电商/金融场景这几乎必踩,且生产事故频发。
- **修复方向**:金额统一存 **int(分)**,从根上避开浮点;或用 **BigDecimal**——但**禁用 `new BigDecimal(double)`**(它把 double 的二进制误差原样带进来,`new BigDecimal(0.1)` 会得到 `0.1000000000000000055...`),必须 `BigDecimal.valueOf(double)` 走字符串中间态,或直接 `new BigDecimal("0.10")` 字符串构造。
- **定级**:critical(算错钱 = 数据错误)。

```java
// 修复前
double total = price * qty;

// 修复后:源头最好直接存 int(分);若必须用 BigDecimal,valueOf 而非 new
// 注:driver/框架写法按实际项目约定调整(粘贴场景默认走主流约定)
BigDecimal total = BigDecimal.valueOf(price).multiply(BigDecimal.valueOf(qty));
```

### 样例 2 · 下单/扣款缺幂等 → 可重复扣款(critical)

- **表现**:`create_order` / `charge` 接口没有幂等键,前端重试、网络重发、MQ 重复投递都会重复下单或扣款。
- **为什么是 critical**:支付链路最怕重复扣款——用户点一次"支付"网络抖动重试两次,余额扣两遍。这是合规与客诉高危区。
- **修复方向**:幂等键(订单号 + 操作 + nonce/request_id)+ **DB 唯一约束兜底**(仅业务判重不算修复,并发下仍会穿透)。幂等是函数级关注点,修复要给完整函数而非行片段。
- **定级**:critical(重复扣款 = 资金事故)。

```python
# 修复:幂等键 + DB 唯一约束兜底,命中既有订单则返回
# key 模板固定:create_order:{user_id}:{amount_cents}:{nonce}
# driver/占位符按实际项目调整(粘贴场景默认 %s / psycopg2 风格)
def create_order(amount_cents: int, user_id: int, nonce: str) -> int:
    idem_key = f"create_order:{user_id}:{amount_cents}:{nonce}"
    try:
        db.execute(
            "INSERT INTO orders (amount_cents, user_id, status, idem_key) "
            "VALUES (%s, %s, %s, %s) RETURNING id",
            (amount_cents, user_id, OrderStatus.INIT.value, idem_key),
        )
        return db.lastrowid
    except UniqueViolation:  # 命中幂等,返回既有订单,不重复下单
        row = db.query("SELECT id FROM orders WHERE idem_key = %s", (idem_key,))
        return row["id"]
# 配套 DDL:ALTER TABLE orders ADD UNIQUE KEY uk_idem (idem_key);
```

### 样例 3 · 时区硬编码 Asia/Shanghai → 跨地区/跨季节出错(major)

- **表现**:`TimeZone.getTimeZone("Asia/Shanghai")` 写死、`new Date()` 当本地时间用存库、`SimpleDateFormat` 不设时区。
- **为什么是 major**:跨地区业务(出海、海外用户、跨时区协作)会算错时间;夏令时地区直接错一小时。国内单体业务未必立刻爆,但跨地区即 critical。
- **修复方向**:统一存 **UTC**,展示层按用户时区转;时区走配置而非硬编码。
- **定级**:major(国内单体潜在风险;出海业务升 critical)。

```java
// 修复前:时区写死
SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
sdf.setTimeZone(TimeZone.getTimeZone("Asia/Shanghai"));

// 修复后:统一 UTC 存库,展示层再转;时区走配置
Instant now = Instant.now();  // UTC,与时区无关
```

### 样例 4 · 密钥/密码硬编码进源码 → 进 git 即泄露(critical)

- **表现**:AK/SK、DB 密码、第三方 token、JWT secret 直接写进源码或配置文件,`secret=123456`、`debug=true` 类不安全默认值。
- **为什么是 critical**:进了 git 历史就等于公开——即使后续删除,历史记录里仍可被检索。一旦仓库泄露或依赖供应链被攻破,生产凭证立刻暴露。这是合规红线。
- **修复方向**:环境变量 / 配置中心 / Vault 注入;不安全默认值生产环境强制覆盖,缺失即报错退出;已泄露的密钥必须**轮换**(改代码不够,旧密钥作废)。
- **定级**:critical(凭证泄露 = 安全漏洞)。

```python
# 修复前:写进源码,进了 git
DB_PASSWORD = "Prod@2026!"
JWT_SECRET = "mysecret"

# 修复后:环境变量注入,缺失即报错,不静默回落到弱默认值
import os
DB_PASSWORD = os.environ["DB_PASSWORD"]        # 缺失直接 KeyError,不回落
JWT_SECRET = os.environ["JWT_SECRET"]
```

### 样例 5 · 敏感信息打日志 → 合规违规(critical)

- **表现**:`log.info("user login: {}", password)`、把身份证号/手机号/银行卡号明文打日志、响应体里带 token。
- **为什么是 critical**:《个人信息保护法》《数据安全法》下,明文记录敏感信息即违规;日志系统访问权限往往低于数据库,泄露面更大。
- **修复方向**:敏感字段脱敏(掩码,如手机号 `138****0000`)或干脆不下发;日志只记业务关键参数 + traceId,不记原始凭证。
- **定级**:critical(合规违规 + 数据泄露)。

```java
// 修复前:明文打日志
log.info("login: phone={}, idCard={}, password={}", phone, idCard, password);

// 修复后:脱敏,密码不打
log.info("login: phone={}, idCard={}", mask(phone), mask(idCard));

static String mask(String s) {  // 138****0000
    if (s == null || s.length() < 7) return "***";
    return s.substring(0, 3) + "****" + s.substring(s.length() - 4);
}
```

## 输出格式(简化)

按严重度分组,每条含位置、维度、问题、严重度、修复建议。开头给总体结论 + 必修项计数 + 合并建议。形如:

```
## 审查结论
- 审查范围:src/order/
- 总体结论:发现 2 个 critical(金额用 float、密钥硬编码),建议修复后再合并
- 问题计数:critical 2 / major 1 / minor 0
- 合并建议:🔴 阻塞

## 🔴 Critical
### C1. 支付金额用 double 存在精度丢失
- 位置:src/order/Price.java:42 | 维度:正确性 | 严重度:critical
- 问题:浮点累积误差会导致结算错钱……
- 修复建议:(附可直接粘贴的修复代码)

## 🟡 Major
### M1. 时区硬编码 Asia/Shanghai
- 位置:src/util/Time.java:18 | 维度:正确性 | 严重度:major
- 问题:跨地区业务会算错时间……
- 修复建议:统一存 UTC,展示层转……
```

> 完整版的报告模板另含:待确认清单、跳过项、附注、同函数多 critical 的「统一修复后的完整函数」节等,可直接整段贴进 PR 评论,无需二次整理。

## 边界

- **不查业务规则对错**:skill 查"代码是否符合逻辑",不查"业务规则本身对不对"——后者要靠需求文档与产品确认。
- **性能结论需谨慎**:不跑 benchmark 不下"这里慢"的定论,只能说"存在 N+1 / O(n²) 风险,数据量大时放大"。
- **安全结论需给利用路径**:报 SQL 注入必须能给出"用户输入 → 拼接 → 执行"的路径;只看到拼接不等于可注入(内部常量拼接则降级)。
- **大型 PR**:不要一次扫几千行,按模块或 `git diff` 拆分,否则 critical 会被淹没。

## lite 版 vs 完整版

| 能力 | lite(本仓库,免费) | 完整版 `code-review-cn`(付费) |
|------|-------------------|------------------------------|
| 四维扫描方法论 | ✅ 概述 | ✅ 完整(含每维 checklist 全量项) |
| 中文高频坑规则 | 5 条样例 | 六类 30+ 条完整规则库 |
| 严重度判定 | 三档 + 定级三问 | 完整判定标准 + 临界情况示例表 |
| 报告模板 | 简化结构 | 可直发 PR 的完整模板(待确认清单/统一修复节/附注) |
| EXPLAIN 红绿灯 | ❌ | ✅ type/Extra 双表 + 索引失效清单 |
| 同函数多 critical 合并修复 | ❌ | ✅ 规则 A 防互斥签名 |
| 误报过滤 | 概述 | 四类约定 + 常见误报速查表 |

完整版适用于提交前自检、PR 评审、外包验收、技术把关的国内开发团队。
