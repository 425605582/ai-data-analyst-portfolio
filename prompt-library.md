# 电商数据分析 Prompt 模板库

## 使用目的
本文件用于沉淀可复用、可验证的电商数据分析 Prompt，覆盖三类场景：
1. 根据表结构生成 SQL
2. 解释陌生 SQL/Python 并指出风险
3. 根据统计结果写业务洞察

## GCSE 框架
每个模板必须写清四件事：
- **Goal**：要回答什么业务问题
- **Context**：表结构、关联链路、业务规则、时间范围
- **Scope**：输出边界，如只生成SELECT、禁止编造数据
- **Example**：可选，但建议给一个正确示例，降低AI出错率

## 验证纪律
- AI生成的SQL必须在真实或样本数据上跑一遍
- 至少检查：JOIN是否膨胀、状态过滤是否遗漏、聚合口径是否正确、小样本分组是否可靠
- 每个模板保留一次“AI初版输出 + 我的验证修正”记录
- API Key、账号、真实业务数据不得进入本仓库

## 模板清单（目标10个）
- [ ] 模板01：按商品品类统计完成订单销售额（场景一）
- [ ] 模板02：加购未购买用户数（场景一）
- [ ] 模板03：分渠道支付转化率拆解（场景一）
- [ ] 模板04：会员等级90天复购次数分布（场景一）
- [ ] 模板05：多表JOIN销售额汇总SQL审查（场景二）
- [ ] 模板06：窗口函数复购计算SQL审查（场景二）
- [ ] 模板07：退款率计算SQL审查（场景二）
- [ ] 模板08：GMV下滑渠道拆解洞察（场景三）
- [ ] 模板09：退款率异常品类定位洞察（场景三）
- [ ] 模板10：加购未购买再营销优先级洞察（场景三）
---

## 模板01：按商品品类统计完成订单销售额（场景一）

**适用场景**：需要按商品品类汇总有效订单的实付金额，用于品类销售排名或结构分析。

**Prompt**：

> 你是电商数据分析师。请根据以下表结构生成一条SQL，回答业务问题：统计每个商品品类在指定时间范围内的完成订单销售额，按销售额降序排列。
>
> 表结构：
> - `member(id, name, level, join_date)`
> - `orders(id, member_id, status, order_time, actual_amount)`
> - `order_item(order_id, product_id, quantity, unit_price)`
> - `product(product_id, category)`
>
> 关联关系：
> - `orders.member_id = member.id`
> - `order_item.order_id = orders.id`
> - `order_item.product_id = product.product_id`
>
> 业务规则：
> - 只有 `orders.status = 'completed'` 的订单算有效订单
> - 销售额使用 `orders.actual_amount`，不要用 `quantity * unit_price` 替代
> - 时间范围：`order_time >= '2026-11-01'` 且 `order_time < '2026-12-01'`
>
> 输出要求：
> - 只输出一条 SELECT SQL，不要解释
> - 必须使用 JOIN，并注意避免因订单明细导致金额重复计算
> - 结果字段：`category`、`gmv`
>
> 示例（仅示意格式，不要照抄）：
> SELECT m.level, SUM(o.actual_amount) AS gmv
> FROM orders o
> JOIN member m ON o.member_id = m.id
> WHERE o.status = 'completed'
> GROUP BY m.level;

**AI 初版输出**：
WITH order_category AS (
    SELECT
        oi.order_id,
        p.category,
        SUM(oi.quantity * oi.unit_price) AS category_line_amount
    FROM order_item oi
    JOIN product p ON p.product_id = oi.product_id
    GROUP BY oi.order_id, p.category
),
order_line_total AS (
    SELECT
        order_id,
        SUM(category_line_amount) AS order_line_amount
    FROM order_category
    GROUP BY order_id
)
SELECT
    oc.category,
    ROUND(SUM(o.actual_amount * oc.category_line_amount
              / NULLIF(olt.order_line_amount, 0)), 2) AS gmv
FROM orders o
JOIN order_category   oc  ON oc.order_id  = o.id
JOIN order_line_total olt ON olt.order_id = o.id
WHERE o.status = 'completed'
  AND o.order_time >= '2026-11-01'
  AND o.order_time <  '2026-12-01'
GROUP BY oc.category
ORDER BY gmv DESC;

**我的验证记录**：
- [ ] JOIN 链路是否正确：orders → order_item → product
- [ ] 是否因 order_item 多行导致 actual_amount 被重复累加？如何处理？
- [ ] status 过滤是否只保留 completed
- [ ] 时间窗口是否包含/排除当天符合业务定义
- [ ] 聚合口径：SUM(actual_amount) 是否应先去重订单？
- [ ] 是否在样本数据上跑通

**修正后的SQL**：（如果AI输出有问题，写你改后的版本；没问题就写“无需修正”）
---

## 模板02：加购未购买用户数（场景一）

**适用场景**：统计过去30天内有过加购行为、但没有产生完成订单的去重用户数，用于再营销人群圈选。

**Prompt**：

> 你是电商数据分析师。请根据以下表结构生成一条SQL，回答业务问题：统计过去30天内有过加购行为、且没有产生任何完成订单的去重用户数。
>
> 表结构：
> - `user_behavior(user_id, item_id, behavior_type, behavior_time)`
> - `behavior_type` 取值：'view'、'cart'、'buy'
> - `orders(id, member_id, status, order_time, actual_amount)`
>
> 业务规则：
> - 加购行为：`behavior_type = 'cart'`
> - 有效订单：`orders.status = 'completed'`
> - 时间范围：`behavior_time >= '2026-11-15'` 且 `behavior_time < '2026-12-15'`
> - 用户关联：`orders.member_id = user_behavior.user_id`
> - 输出：一个去重用户数 `unpaid_cart_users`
>
> 输出要求：
> - 只输出一条 SELECT SQL，不要解释
> - 必须处理“加购用户可能也下过有效订单”的情况
> - 使用 DISTINCT 或子查询，避免重复计数

**AI 初版输出**：
SELECT COUNT(DISTINCT ub.user_id) AS unpaid_cart_users
FROM user_behavior ub
WHERE ub.behavior_type = 'cart'
  AND ub.behavior_time >= '2026-11-15'
  AND ub.behavior_time <  '2026-12-15'
  AND NOT EXISTS (
        SELECT 1
        FROM orders o
        WHERE o.member_id = ub.user_id
          AND o.status = 'completed'
      )

**我的验证记录**：
- [ ] 是否正确使用去重用户数
- [ ] 是否排除了已完成订单用户
- [ ] 时间窗口是否一致
- [ ] 是否存在NULL导致 NOT IN 失效的风险
- [ ] 是否在样本或在线SQL环境跑通（没有环境则先做逻辑审查）

**修正后的SQL**：
---

## 模板03：分渠道支付转化率拆解（场景一）

**适用场景**：按渠道计算访问用户到完成订单用户的支付转化率，定位转化最低渠道。

**Prompt**：

> 你是电商数据分析师。请根据以下表结构生成一条SQL，计算每个渠道的支付转化率（完成订单用户数 / 访问用户数），按转化率升序排列。
>
> 表结构：
> - `user_visits(user_id, channel, visit_time)`
> - `orders(id, member_id, channel, status, order_time, actual_amount)`
>
> 业务规则：
> - 访问用户数：时间范围内该渠道的去重访问用户数
> - 完成订单用户数：时间范围内该渠道 `status = 'completed'` 的去重下单用户数
> - 时间范围：`visit_time >= '2026-11-15'` 且 `visit_time < '2026-12-15'`；订单用 `order_time` 同口径
> - 关联字段：`orders.member_id = user_visits.user_id`，且渠道一致
> - 输出字段：`channel`、`visit_users`、`paid_users`、`pay_conversion_rate`
>
> 输出要求：
> - 只输出一条 SELECT SQL，不要解释
> - 必须使用 COUNT(DISTINCT user_id)
> - 必须处理分母为0的情况
> - 转化率保留4位小数

**AI 初版输出**：
SELECT
    v.channel,
    COUNT(DISTINCT v.user_id)    AS visit_users,
    COUNT(DISTINCT o.member_id)  AS paid_users,
    COALESCE(
        ROUND(
            COUNT(DISTINCT o.member_id) * 1.0
            / NULLIF(COUNT(DISTINCT v.user_id), 0),
            4
        ),
        0
    ) AS pay_conversion_rate
FROM user_visits v
LEFT JOIN orders o
       ON o.member_id   = v.user_id
      AND o.channel     = v.channel
      AND o.status      = 'completed'
      AND o.order_time >= '2026-11-15'
      AND o.order_time <  '2026-12-15'
WHERE v.visit_time >= '2026-11-15'
  AND v.visit_time <  '2026-12-15'
GROUP BY v.channel
ORDER BY pay_conversion_rate ASC;

**我的验证记录**：
- [ ] 分子分母是否都用了 COUNT(DISTINCT)
- [ ] 是否处理了除以0（NULLIF 或 CASE WHEN）
- [ ] 订单和访问的时间窗口是否一致
- [ ] 渠道字段是否对齐，避免因渠道不一致导致JOIN丢失
- [ ] 转化率排序方向是否符合“找最低渠道”的业务目的

**修正后的SQL**：
---

## 模板04：会员等级90天复购用户占比（场景一）

**适用场景**：统计过去90天内，各会员等级中下单次数≥2次的用户占该等级有下单用户的比例。

**Prompt**：

> 你是电商数据分析师。请根据以下表结构生成一条SQL，统计过去90天内，每个会员等级中复购用户（完成订单次数≥2次）占该等级有完成订单用户的比例。
>
> 表结构：
> - `member(id, name, level, join_date)`
> - `orders(id, member_id, status, order_time, actual_amount)`
>
> 业务规则：
> - 有效订单：`status = 'completed'`
> - 时间范围：`order_time >= '2026-09-16'` 且 `order_time < '2026-12-15'`（过去90天）
> - 复购定义：同一会员在时间范围内完成订单次数 >= 2
> - 分母：该会员等级在时间范围内至少有1笔完成订单的用户数
> - 输出字段：`level`、`buyer_users`、`repurchase_users`、`repurchase_rate`
>
> 输出要求：
> - 只输出一条 SELECT SQL，不要解释
> - 先按会员聚合订单次数，再按等级汇总
> - 注意去重和分母口径
> - 保留4位小数

**AI 初版输出**：
SELECT
    m.level,
    COUNT(DISTINCT t.member_id) AS buyer_users,
    COUNT(DISTINCT CASE WHEN t.order_cnt >= 2 THEN t.member_id END) AS repurchase_users,
    COALESCE(
        ROUND(
            COUNT(DISTINCT CASE WHEN t.order_cnt >= 2 THEN t.member_id END) * 1.0
            / NULLIF(COUNT(DISTINCT t.member_id), 0),
            4
        ),
        0
    ) AS repurchase_rate
FROM (
    SELECT
        o.member_id,
        COUNT(DISTINCT o.id) AS order_cnt
    FROM orders o
    WHERE o.status = 'completed'
      AND o.order_time >= '2026-09-16'
      AND o.order_time <  '2026-12-15'
    GROUP BY o.member_id
) t
JOIN member m ON m.id = t.member_id
GROUP BY m.level;


**我的验证记录**：
- [ ] 是否先按 member_id 聚合再判断 >=2
- [ ] 分母是否是该等级有完成订单的用户数
- [ ] 是否避免把订单明细或重复行算成多次下单
- [ ] 时间窗口是否正确
- [ ] 占比是否处理除零

## ✅ AI 输出验证与加固案例 01

- **测试模板**：模板02
- **AI 初版输出**：（SELECT COUNT(DISTINCT ub.user_id) AS unpaid_cart_users
FROM user_behavior ub
WHERE ub.behavior_type = 'cart'
  AND ub.behavior_time >= '2026-11-15'
  AND ub.behavior_time <  '2026-12-15'
  AND NOT EXISTS (
        SELECT 1
        FROM orders o
        WHERE o.member_id = ub.user_id
          AND o.status = 'completed'
      )）
- **验证结论**：逻辑正确，未发现明显错误
- **我检查的关键点**：
  - 是否使用 COUNT(DISTINCT) 避免重复计数
  - 时间窗口边界是否一致
  - 分母为 0 / NULL 值场景是否处理
- **主动加固**：（AI已用 NULLIF / NOT EXISTS / COALESCE 处理）
- **业务影响说明**：如果不做上述检查，可能在小样本分组、NULL用户或重复订单场景下产生错误结论。
- ---

## 模板05：多表JOIN销售额汇总SQL审查（场景二）

**适用场景**：审查一段多表JOIN的销售额汇总SQL，识别金额重复计算、过滤遗漏、时间窗口不一致等风险。

**Prompt**：

> 你是电商数据分析师。请逐段解释以下SQL的业务含义，并重点检查这些风险点：
> 1. 是否可能因为JOIN导致行数膨胀，使 actual_amount 被重复累加？
> 2. status 过滤是否只保留 completed，且放在正确的表上？
> 3. 时间窗口边界是否清晰、是否与业务问题一致？
> 4. 是否应先去重订单再汇总金额？
> 5. 如果某个分组样本量很小，结论是否可靠？
>
> SQL：
> SELECT p.category, SUM(o.actual_amount) AS gmv
> FROM orders o
> JOIN order_item oi ON oi.order_id = o.id
> JOIN product p ON p.product_id = oi.product_id
> WHERE o.status = 'completed'
>   AND o.order_time >= '2026-11-01'
>   AND o.order_time < '2026-12-01'
> GROUP BY p.category
> ORDER BY gmv DESC;
>
> 输出格式：
> 1. 先用3句话说明这段SQL在回答什么业务问题
> 2. 按上述5点逐项给出风险等级（高/中/低）和具体原因
> 3. 给出修正后的SQL

**AI 初版输出**：
一、逐段解释业务含义
FROM orders o
JOIN order_item oi ON oi.order_id = o.id
JOIN product p     ON p.product_id = oi.product_id
意图：以订单为主表，向下打开订单明细，再通过商品表拿到品类，目的是给每笔订单“打上品类标签”。 实际发生的事：订单表的粒度是「1 行 = 1 笔订单」，order_item 的粒度是「1 行 = 1 个商品行」。这一步 JOIN 把粒度从订单级降到了明细级，一笔订单会变成 N 行（N = 该订单的商品行数）。这是后面所有的问题的根源。

WHERE o.status = 'completed'
  AND o.order_time >= '2026-11-01'
  AND o.order_time <  '2026-12-01'
只保留完成态订单，且下单时间落在 11 月这一整个自然月内（左闭右开）。

GROUP BY p.category
SELECT p.category, SUM(o.actual_amount) AS gmv
意图：按品类汇总实付金额。 实际发生的事：actual_amount 是订单级金额，却被放在明细级的行上求和 → 一笔订单的金额被累加了 N 次。

ORDER BY gmv DESC
按 GMV 从高到低排品类。不过由于上边的膨胀是不均匀的（多商品订单膨胀更多），排序本身也被污染了。

二、五个风险点逐条检查
表格
复制
#	风险点	结论	严重度
1
JOIN 行数膨胀导致金额重复累加
确实存在，且必然发生
🔴 致命
2
status 过滤位置与取值
写法正确，但语义需确认
🟢 基本 OK
3
时间窗口边界
边界写法正确，口径需确认
🟡 待确认
4
是否应先去重订单再汇总
必须处理，但“去重”不是唯一解
🔴 致命
5
小样本分组可靠性
当前 SQL 无法判断，缺辅助指标
🟡 需补充
风险点 1：行数膨胀 —— 这条 SQL 的 GMV 是错的 🔴
用一个具体例子看
假设 11 月只有一笔订单：

orders

表格
复制
id	status	actual_amount
1001
completed
300
order_item

表格
复制
order_id	product_id	quantity	unit_price
1001
A（手机壳）
1
50
1001
B（数据线）
2
50
1001
C（耳机）
1
150
product：A→配件，B→配件，C→数码

JOIN 之后的中间结果：

表格
复制
o.id	category	o.actual_amount
1001
配件
300
1001
配件
300
1001
数码
300
当前 SQL 输出：

表格
复制
category	gmv
配件
600
数码
300
合计
900
真实 GMV 只有 300，报表算出 900，虚增 3 倍。

两层错误要分清
同品类内重复：配件有 2 个明细行 → 300 被加了 2 次 = 600。
跨品类重复：一笔订单横跨 2 个品类 → 300 在两个品类里各算一次，各品类 GMV 之和 > 全站 GMV。
第 2 点尤其危险：即使你加了 DISTINCT（见风险点 4），也只能修好第 1 点，修不了第 2 点。

膨胀倍数不可控
虚增倍数 = 平均订单明细行数。更糟的是它因品类而异：

「配件」「快消」这类容易凑单、一单多件 → 膨胀严重，排名被人为抬高
「大家电」「家具」这类一单一件 → 几乎不膨胀
所以 ORDER BY gmv DESC 得到的不是真实品类排行，而是“凑单倾向排行”。

还有一个隐藏膨胀源
JOIN product p ON p.product_id = oi.product_id —— 如果 product 表的 product_id 不唯一（比如按天快照的拉链维表、或含多版本记录），这里会再乘一层。上线前务必验证 product_id 是主键/唯一键。

风险点 2：status 过滤 🟢
WHERE o.status = 'completed'
✅ 表对了：status 明确加了 o. 前缀，落在 orders 上，没误用到明细表。 ✅ 取值对了：只保留 completed，符合业务规则。 ✅ INNER JOIN 下 WHERE 位置安全：这里都是 INNER JOIN，过滤写 WHERE 不会改变语义。

⚠️ 但有两个业务语义要跟业务方确认：

completed 之后是否还有退款/退货？ 若订单完成之后发生退款而 status 仍为 completed，那这是下单 GMV 而非净 GMV。若要净口径，需要扣退款表或者排除 refunded 状态。
product 缺失会静默丢单：INNER JOIN 下，若某明细的 product_id 在 product 表里查不到（脏数据、下架商品被物理删除），该明细连带金额会凭空消失。建议改 LEFT JOIN + COALESCE(p.category,'未知')，让缺失暴露出来而不是被吞掉。
风险点 3：时间窗口 🟡
o.order_time >= '2026-11-01' AND o.order_time < '2026-12-01'
✅ 左闭右开写法完全正确，这是最佳实践：

覆盖 11/1 00:00:00.000 到 11/30 23:59:59.999…
不会漏掉 11/30 当天有时间的记录（<= '2026-11-30' 就会漏）
不会重复计入 12/1 零点
对 DATE 和 DATETIME/TIMESTAMP 两种类型都安全
⚠️ 需确认的三点：

order_time 是下单时间还是支付时间？ 业务问的是「完成订单销售额」，通常财务/经营看板按支付时间或完成时间归月。用 order_time 会导致「10/31 下单、11/2 支付完成」的订单被排除在 11 月之外。若表里有 pay_time/complete_time，需明确该用哪个。
时区：若 order_time 存 UTC 而业务看北京时间，月初月末会错 8 小时的量。
字段无函数包裹 ✅：没有写成 DATE_FORMAT(o.order_time,'%Y-%m')='2026-11'，能走索引，这点很好。
📌 另外提醒：本次问题是 11 月整月（30 天），而你以前几个问题是 11/15–12/15。跨报表对比时口径不一致会得出矛盾结论，需统一。

风险点 4：是不是应先去重订单再汇总？🔴
必须处理，但是要先想清楚“去重”能不能解决问题。

常见错误修法：SUM(DISTINCT o.actual_amount)
SUM(DISTINCT o.actual_amount)   -- ❌ 千万别这么写
DISTINCT 作用于金额值本身，不是订单。两笔不同订单恰好都是 300 元，会被合并成 300，真实 GMV 反而被少算。这是典型的“看起来修好了，其实换了个错法”。

半正确修法：先按 (订单, 品类) 去重
SELECT category, SUM(actual_amount) FROM (
  SELECT DISTINCT o.id, p.category, o.actual_amount ...
) t GROUP BY category
修好了「同品类内重复」，不过跨品类重复依然在，各品类之和依然 > 全站 GMV。

正确修法取决于业务口径，必须先定义
一笔 300 元订单含配件 200 + 数码 100，这 300 元该怎么归品类？三种口径：

表格
复制
口径	做法	各品类之和 = 全站 GMV？	适用场景
A. 金额分摊（推荐）
按明细金额占比把 actual_amount 拆到品类
✅ 是
经营分析、品类损益
B. 整单归属
整单归给主商品/首商品/金额最大品类
✅ 是
品类拉新、归因
C. 订单去重计数
每个涉及的品类都算整单金额
❌ 否（会超）
只能叫「品类触达 GMV」，不可加总
关键约束：题目要求「销售额必须用 orders.actual_amount，不能用 quantity*unit_price 替代」。所以正确做法是——用明细金额只作分摊权重，最终汇总的仍是 actual_amount。

推荐修正版（口径 A：按明细金额占比分摊）
WITH item_agg AS (              -- 明细聚到 (订单, 品类) 粒度，先消掉同品类内的多行
    SELECT oi.order_id,
           COALESCE(p.category, '未知') AS category,
           SUM(oi.quantity * oi.unit_price) AS cat_list_amt
    FROM order_item oi
    LEFT JOIN product p ON p.product_id = oi.product_id
    GROUP BY oi.order_id, COALESCE(p.category, '未知')
),
order_tot AS (                  -- 每单明细总额，作为分摊分母
    SELECT order_id, SUM(cat_list_amt) AS order_list_amt
    FROM item_agg
    GROUP BY order_id
),
valid_order AS (                -- 订单级唯一，先把有效订单圈定
    SELECT o.id, o.actual_amount
    FROM orders o
    WHERE o.status = 'completed'
      AND o.order_time >= '2026-11-01'
      AND o.order_time <  '2026-12-01'
)
SELECT ia.category,
       ROUND(SUM(vo.actual_amount * ia.cat_list_amt
                 / NULLIF(ot.order_list_amt, 0)), 2) AS gmv
FROM valid_order vo
JOIN item_agg  ia ON ia.order_id = vo.id
JOIN order_tot ot ON ot.order_id = vo.id
GROUP BY ia.category
ORDER BY gmv DESC, ia.category;
为何这个版是对的：同一订单各品类的权重之和恒为 1，所以 SUM(各品类 gmv) = SUM(actual_amount)，总额守恒。

⚠️ 分摊的固有局限（需向业务说明）：actual_amount 含运费、整单优惠、满减，这些无法真实归属到品类，按吊牌金额比例分摊是近似。若明细表有 discount_amount/pay_amount 等实付字段，用它作权重会更准。

必做的对账校验
-- 两个数必须相等（差异 < 0.01），否则口径有问题
SELECT
  (SELECT SUM(actual_amount) FROM orders
   WHERE status='completed'
     AND order_time >= '2026-11-01' AND order_time < '2026-12-01') AS truth_gmv,
  (SELECT SUM(gmv) FROM (上面的品类结果) x)                          AS report_gmv;
原 SQL 跑这个校验一定不通过，这是最快的自查手段。

风险点 5：小样本分组 🟡
当前 SQL 只输出 gmv 一列，无法判断可靠性——一个品类 GMV 排第一，可能是 10 万单撑起来的，也可能是1 笔 50 万的批发大单撑起来的。这两者的业务含义完全不一样。

小样本的典型陷阱
单笔主导：某品类只有 2 单，其中 1 单占 95% GMV → 该品类「表现好」是偶然，下月必然回落
异常值污染：测试订单、B 端批量采购、刷单混入，在小样本里权重极大
排名不稳定：ORDER BY gmv DESC 在长尾品类间几乎是随机排序
不可做同比/环比：基数 1~2 单时，增长率动辄 ±300%，毫无意义
建议：给结果加上「可信度上下文」
SELECT ia.category,
       ROUND(SUM(vo.actual_amount * ia.cat_list_amt
                 / NULLIF(ot.order_list_amt,0)), 2)     AS gmv,
       COUNT(DISTINCT vo.id)                            AS order_cnt,
       ROUND(SUM(vo.actual_amount * ia.cat_list_amt
                 / NULLIF(ot.order_list_amt,0))
             / NULLIF(COUNT(DISTINCT vo.id),0), 2)      AS gmv_per_order,
       ROUND(100.0 * SUM(vo.actual_amount * ia.cat_list_amt
                 / NULLIF(ot.order_list_amt,0))
             / NULLIF(SUM(SUM(vo.actual_amount * ia.cat_list_amt
                 / NULLIF(ot.order_list_amt,0))) OVER (), 0), 2) AS gmv_share_pct,
       CASE WHEN COUNT(DISTINCT vo.id) < 30 THEN '低样本-谨慎解读'
            ELSE '正常' END                             AS reliability_flag
FROM ...
GROUP BY ia.category
ORDER BY gmv DESC, ia.category;
解读原则：

看 GMV 必同时看 order_cnt，两者背离时优先怀疑大单
样本 < 30 单的品类单独标注，不参与「品类优劣」结论，只做明细排查
用 gmv_per_order 和中位数订单金额交叉验证是否被大单拉偏
长尾品类合并为「其他」，避免看板出现数十行噪声
涉及比率型指标（转化率、复购率）时，小样本应给置信区间或直接置灰，而非硬排名
三、总结
表格
复制
检查项	判定	处理动作
1. JOIN 膨胀重复累加
🔴 存在，GMV 虚增 N 倍且品类排名失真
明细先聚到 (订单,品类)，再按权重分摊 actual_amount
2. status 过滤
🟢 表/取值/位置均正确
确认是否需扣退款；product 改 LEFT JOIN 防丢单
3. 时间边界
🟡 左闭右开写法正确
确认 order_time vs 支付时间、时区、与其他报表口径统一
4. 订单去重
🔴 必须处理，SUM(DISTINCT 金额) 是错的
明确归属口径（推荐分摊），并做总额守恒对账
5. 小样本
🟡 当前无法评估
输出 order_cnt/gmv_per_order/占比 + 低样本标记
一句话结论：这条 SQL 的过滤条件和边界写法都没有问题，但度量粒度与 JOIN 粒度不匹配——把订单级金额放在明细级行上求和，是电商 SQL 里最高频、也最容易被忽视的致命错误。它的输出不能直接用于任何经营决策，必须先修口径再对账。

通用防御习惯：凡「订单级金额 + 明细级 JOIN」同时出现，立刻警觉；写完先跑一次 SUM(分组结果) vs SUM(订单表原始金额) 的守恒校验。

**我的验证记录**：
- [ ] AI是否识别出 order_item 多行会导致 actual_amount 重复累加
- [ ] AI是否正确建议先按订单去重或改用订单明细金额口径
- [ ] AI是否检查了 status 和时间窗口
- [ ] AI修正SQL是否真的可行、口径是否合理
- [ ] 我是否补充了AI漏掉的风险点

**修正后的SQL**：
WITH item_agg AS (              -- 明细聚到 (订单, 品类) 粒度，先消掉同品类内的多行
    SELECT oi.order_id,
           COALESCE(p.category, '未知') AS category,
           SUM(oi.quantity * oi.unit_price) AS cat_list_amt
    FROM order_item oi
    LEFT JOIN product p ON p.product_id = oi.product_id
    GROUP BY oi.order_id, COALESCE(p.category, '未知')
),
order_tot AS (                  -- 每单明细总额，作为分摊分母
    SELECT order_id, SUM(cat_list_amt) AS order_list_amt
    FROM item_agg
    GROUP BY order_id
),
valid_order AS (                -- 订单级唯一，先把有效订单圈定
    SELECT o.id, o.actual_amount
    FROM orders o
    WHERE o.status = 'completed'
      AND o.order_time >= '2026-11-01'
      AND o.order_time <  '2026-12-01'
)
SELECT ia.category,
       ROUND(SUM(vo.actual_amount * ia.cat_list_amt
                 / NULLIF(ot.order_list_amt, 0)), 2) AS gmv
FROM valid_order vo
JOIN item_agg  ia ON ia.order_id = vo.id
JOIN order_tot ot ON ot.order_id = vo.id
GROUP BY ia.category
ORDER BY gmv DESC, ia.category;
---

## 模板06：窗口函数复购计算SQL审查（场景二）

**适用场景**：审查一段按会员统计下单次数、判断复购的SQL，识别重复行、口径错误、窗口函数误用。

**Prompt**：

> 你是电商数据分析师。请审查以下SQL，回答业务问题：统计过去90天内，下单次数>=2的会员数。重点检查：
> 1. 是否有重复记录导致下单次数被高估？
> 2. 是否只统计 completed 订单？
> 3. 时间窗口是否一致？
> 4. 如果 orders 表一个会员有多条明细或重复行，COUNT(*) 是否合适？
> 5. 是否应先按 order id 去重再按会员计数？
>
> SQL：
> SELECT member_id, COUNT(*) AS order_cnt
> FROM orders
> WHERE status = 'completed'
>   AND order_time >= '2026-09-16'
>   AND order_time < '2026-12-15'
> GROUP BY member_id
> HAVING COUNT(*) >= 2;
>
> 输出格式：先解释业务含义，再逐项给风险等级和原因，最后给修正SQL。

**AI 初版输出**：
一、业务含义解释
FROM orders
WHERE status = 'completed'
  AND order_time >= '2026-09-16' AND order_time < '2026-12-15'
从订单表取「过去 90 天内、状态为完成」的订单。

GROUP BY member_id
HAVING COUNT(*) >= 2
按会员分组，数出每人在这段时间之内的订单行数，保留 ≥ 2 行的会员 —— 即复购会员。

SELECT member_id, COUNT(*) AS order_cnt
输出每个复购会员的 ID 及其订单数。

⚠️ 这里就是最大的问题：业务问的是「会员数」（一个数字），而这条 SQL 返回的是「会员明细清单」（N 行）。二者不是同一个东西。

二、逐项风险审查
表格
复制
#	检查项	风险等级	一句话结论
0
输出形态与业务问题不符
🔴 致命
返回明细清单，未回答「会员数」
1
重复记录导致次数高估
🟡 中（条件性）
无 JOIN 不会扇出，但取决于 orders 真实粒度
2
是否只统计 completed
🟢 低
过滤正确，但业务语义待确认
3
时间窗口是否一致
🟢 低
恰好 90 天，左闭右开，写法规范
4
COUNT(*) 是否合适
🟡 中
依赖 id 唯一性假设，建议防御性改写
5
是否应先按 order id 去重
🟡 中
推荐，成本极低收益明确
6
member_id 为 NULL / 脏数据
🟡 中
游客订单会被当成一个「会员」计入
🔴 风险 0：输出形态错误（本次最严重问题）
业务问题：统计……的会员数 → 期望 1 行 1 列。 当前输出：

表格
复制
member_id	order_cnt
101
3
102
2
105
7
…
…
要拿到答案，人还得手动数行数。这在报表/看板里是不可接受的：

若下游取第一行当结果，会得到 101（一个会员 ID），彻底错误
若结果有 5 万行，前端直接截断，COUNT 出来的数偏小
必须在外边再套一层聚合，把「会员清单」压成「会员数」。这是本次审查中唯一无条件成立、必须修的错误。

🟡 风险 1：重复记录造成下单次数高估
好消息：这条 SQL 没有任何 JOIN，因而不存在你上一个问题里那种「明细扇出」膨胀。单表 GROUP BY 不会自己产生重复行。

但仍需确认 orders 表的真实粒度，三种状况会让 COUNT(*) 高估：

表格
复制
场景	后果	判别方法
id 是主键，1 行 = 1 笔订单
✅ COUNT(*) 正确
id 有 PK/唯一约束
ETL 重跑 / 双写导致同一 id 出现多行
🔴 次数翻倍，假复购
下方校验 SQL
orders 实为订单明细/状态流水粒度（1 单多行）
🔴 严重高估
看 id 是否唯一
第三种最隐蔽：有一些数仓的 orders 是状态变更流水（下单→支付→发货→完成各一行），那么一笔订单天然有 4 行，COUNT(*) >= 2 会把几乎所有的单次购买用户都判成复购，复购率虚高到接近 100%。

必跑校验：

SELECT COUNT(*) AS total_rows,
       COUNT(DISTINCT id) AS distinct_ids
FROM orders
WHERE status = 'completed'
  AND order_time >= '2026-09-16'
  AND order_time <  '2026-12-15';
两值相等 → COUNT(*) 安全；不相等 → 必须去重。

🟢 风险 2：status 过滤
WHERE status = 'completed'
✅ 取值正确，只保留完成态，符合业务规则。 ✅ 单表查询，不存在「过滤放错表」的问题。

⚠️ 两点语义确认（不影响 SQL 正确性，影响结论解读）：

题目措辞冲突：业务问题写「下单次数 ≥ 2」，可是规则要求只算 completed。「下单」通常含未付款订单，而这里统计的实际是「完成订单次数 ≥ 2」。二者口径不同，需向业务方明确 —— 本次按规则以 completed 为准。
完成后退款：若订单完成后退款而 status 仍为 completed，则这是「毛复购」而非「净复购」，会稍微高估。
🟢 风险 3：时间窗口
order_time >= '2026-09-16' AND order_time < '2026-12-15'
✅ 左闭右开，规范写法，不会漏掉 12/14 当天带时间的记录，也不会重复计入 12/15 零点。 ✅ 确实是 90 天：9/16→10/16 为 30 天，10/16→11/16 为 31 天，11/16→12/15 为 29 天，合计 90 天，与「过去 90 天」一致。 ✅ 字段未被函数包裹，可走索引。 ✅ 与你此前那个「按会员等级算复购率」的问题窗口完全一致，两份结果可交叉对账。

⚠️ 仅需确认：order_time 是下单时间还是支付/完成时间；以及时区是不是与业务口径一致。

🟡 风险 4：COUNT(*) 是否合适
COUNT(*) 的语义是「数行数」，不是「数订单」。它正确的前提是 1 行 = 1 笔订单，而这前提没写在 SQL 里，只存在于假设中。

表格
复制
写法	语义	评价
COUNT(*)
行数
依赖粒度假设，脆弱
COUNT(id)
id 非 NULL 的行数
同样不去重，无改善
COUNT(DISTINCT o.id)
去重订单数
✅ 语义自解释，抗重复
即使当前 id 唯一、两者结果相同，也建议写成 COUNT(DISTINCT id)：

防御未来：上游哪天改成流水粒度或是出现重复，结果不会静默出错
表达意图：让读代码的人一眼知道「数的是订单，不是行」
成本极低：90 天单表聚合，去重开销可忽略
🟡 风险 5：是否应先按 order id 去重再按会员计数
推荐，但要说清「在哪一层去重」。

两种等价做法：

-- 做法 A：聚合内去重（简洁，推荐）
GROUP BY member_id
HAVING COUNT(DISTINCT id) >= 2

-- 做法 B：先去重成订单级，再按会员聚合（层次清晰，便于扩展）
WITH uniq_order AS (
    SELECT DISTINCT id, member_id
    FROM orders
    WHERE status='completed' AND order_time >= ... AND order_time < ...
)
SELECT member_id FROM uniq_order GROUP BY member_id HAVING COUNT(*) >= 2
⚠️ 一个必须避开的坑：不要用 SELECT DISTINCT * 或 DISTINCT member_id, order_time, actual_amount 来「去重」—— 那是按整行值去重，两笔金额和时间恰好相同的真实不同订单会被误合并，反而少算。

去重键必须是订单主键 id。

🟡 风险 6：NULL 与脏数据（补充项）
member_id IS NULL：游客/未登录订单会聚成一个 NULL 分组，若其行数 ≥ 2，就被当作一个复购会员计入，凭空多 1。必须显式排除。
测试账号 / 内部账号 / 已注销会员：若需口径干净，应 JOIN member 过滤。本次表结构未给标记字段，暂不强制，但需向业务确认。
三、修正 SQL
主版本（直接回答「会员数」）
SELECT COUNT(*) AS repurchase_member_cnt
FROM (
    SELECT o.member_id
    FROM orders o
    WHERE o.status = 'completed'
      AND o.order_time >= '2026-09-16'
      AND o.order_time <  '2026-12-15'
      AND o.member_id IS NOT NULL
    GROUP BY o.member_id
    HAVING COUNT(DISTINCT o.id) >= 2
) t;
改动说明：

表格
复制
改动	解决的风险
外层套 COUNT(*)
🔴 风险 0：输出 1 行 1 列的会员数
COUNT(DISTINCT o.id)
🟡 风险 1/4/5：按订单主键去重，抗重复行
member_id IS NOT NULL
🟡 风险 6：排除游客订单
保留原 status / 时间条件
🟢 风险 2/3：本来就正确，不动
外层用 COUNT(*) 是安全的：子查询已按 member_id 分组，每个会员恰好 1 行，不存在重复计数。

排查版（定位问题时用，输出明细 + 上下文）
SELECT o.member_id,
       COUNT(DISTINCT o.id)   AS order_cnt,
       COUNT(*)               AS raw_row_cnt,   -- 与 order_cnt 不等 → 存在重复行
       MIN(o.order_time)      AS first_order_time,
       MAX(o.order_time)      AS last_order_time,
       SUM(o.actual_amount)   AS total_amount
FROM orders o
WHERE o.status = 'completed'
  AND o.order_time >= '2026-09-16'
  AND o.order_time <  '2026-12-15'
  AND o.member_id IS NOT NULL
GROUP BY o.member_id
HAVING COUNT(DISTINCT o.id) >= 2
ORDER BY order_cnt DESC, o.member_id;
order_cnt 与 raw_row_cnt 并排输出，是最快的重复行探测器：一旦某会员两值不等，立即定位到脏数据。

上线前对账（两条必跑）
-- ① 粒度校验：两值必须相等
SELECT COUNT(*) AS total_rows, COUNT(DISTINCT id) AS distinct_ids
FROM orders
WHERE status='completed'
  AND order_time >= '2026-09-16' AND order_time < '2026-12-15';

-- ② 口径校验：复购会员数 必须 <= 有完成订单会员数
SELECT COUNT(DISTINCT member_id) AS buyer_cnt
FROM orders
WHERE status='completed'
  AND order_time >= '2026-09-16' AND order_time < '2026-12-15'
  AND member_id IS NOT NULL;
四、结论
过滤条件（status）和时间窗口（90 天、左闭右开）都是正确的，无需改动。

真正的问题按优先级排序：

🔴 必答项：输出的是会员清单而非会员数 —— 外层缺一次聚合，这是唯一确定毫无疑问的错误。
🟡 防御项：COUNT(*) → COUNT(DISTINCT id)，把「1 行 = 1 单」的隐含假设变为显式保证。
🟡 清洁项：排除 member_id IS NULL。
⚪ 确认项：「下单」vs「完成订单」的措辞冲突、order_time 语义与时区、是不是需扣退款。
通用习惯：凡看到「统计……的数量」，交付前确认结果是不是1 行 1 列；凡看到 COUNT(*) 用于业务计数，先问一句「这张表 1 行代表什么」。

**我的验证记录**：
- [ ] AI是否提到 COUNT(*) 可能受重复行影响
- [ ] AI是否建议 COUNT(DISTINCT id)
- [ ] AI是否确认 status 和时间过滤正确
- [ ] AI修正SQL是否保留 HAVING 逻辑
- [ ] 我是否理解了“订单表也可能有重复记录”的工程现实

**修正后的SQL**：
SELECT COUNT(*) AS repurchase_member_cnt
FROM (
    SELECT o.member_id
    FROM orders o
    WHERE o.status = 'completed'
      AND o.order_time >= '2026-09-16'
      AND o.order_time <  '2026-12-15'
      AND o.member_id IS NOT NULL
    GROUP BY o.member_id
    HAVING COUNT(DISTINCT o.id) >= 2
) t;
---

## 模板07：退款率计算SQL审查（场景二）

**适用场景**：审查退款率SQL，识别分子分母口径不一致、退款状态遗漏、退款时间与订单时间错配等风险。

**Prompt**：

> 你是电商数据分析师。请审查以下SQL，业务问题是：统计2026年11月各品类的退款率。重点检查：
> 1. 分子分母口径是否一致（订单数 vs 金额、时间窗口是否一致）
> 2. 退款是否应按 refund_time 还是 order_time 归属月份？
> 3. status 过滤是否遗漏已退款订单
> 4. JOIN 是否导致重复计算
> 5. 小样本品类是否应标注不可靠
>
> SQL：
> SELECT p.category,
>        COUNT(DISTINCT r.order_id) * 1.0 / COUNT(DISTINCT o.id) AS refund_rate
> FROM orders o
> JOIN order_item oi ON oi.order_id = o.id
> JOIN product p ON p.product_id = oi.product_id
> LEFT JOIN refunds r ON r.order_id = o.id
> WHERE o.order_time >= '2026-11-01'
>   AND o.order_time < '2026-12-01'
> GROUP BY p.category;
>
> 输出格式：解释业务含义、逐项风险等级、修正SQL。

**AI 初版输出**：
一、业务含义解释
FROM orders o
JOIN order_item oi ON oi.order_id = o.id
JOIN product p     ON p.product_id = oi.product_id
LEFT JOIN refunds r ON r.order_id = o.id
以订单为主表，打开明细拿到品类标签，再左连退款表。LEFT JOIN 的意图是「保留没有退款的订单」，方向是对的 —— 若写成 INNER JOIN，分母就只剩退款订单，退款率恒为 100%。

WHERE o.order_time >= '2026-11-01' AND o.order_time < '2026-12-01'
按下单时间圈定 11 月的订单，即「11 月下单的这批单」作为观察队列（cohort）。

COUNT(DISTINCT r.order_id) * 1.0 / COUNT(DISTINCT o.id) AS refund_rate
GROUP BY p.category
每一个品类内：有退款记录的订单数 ÷ 订单总数。

这条 SQL 实际算的是：「11 月下单、且截至查询时刻已发生过退款申请的订单占比，按品类拆分」。

而业务想要的「2026 年 11 月各品类退款率」通常是另外两种口径之一。语义错位是本次的核心问题，比语法层面的错误更严重。

二、逐项风险审查
表格
复制
#	检查项	风险等级	结论
1
分子分母口径一致性
🔴 致命
粒度错配：分子订单级、分母被明细摊到品类；跨品类重复计数
2
退款归属月份（refund_time vs order_time）
🔴 致命
只按 order_time 过滤，退款侧无任何时间约束，口径未定义
3
status 过滤遗漏
🔴 致命
完全没有 status 过滤，未支付/已取消订单进了分母
4
JOIN 重复计算
🟠 高
DISTINCT 挡住了扇出，但掩盖了跨品类归因错误；product 维表可能二次膨胀
5
小样本可靠性
🟡 中
无 order_cnt，无法判断；且存在右删失偏差
6
退款状态/部分退款未区分（补充）
🟠 高
申请≠成功；部分退款按整单计，高估
7
除零与精度（补充）
🟡 中
无 NULLIF 保护，无 ROUND
🔴 风险 1：分子分母口径不一致 —— 粒度错配
问题本质
o.id 是订单级主键，p.category 是明细级属性。一笔订单横跨多品类时，它会同时进入多个品类的分子与分母。

举例：11 月只有 2 笔订单

表格
复制
订单	品类构成	退款情况
1001
配件 + 数码
只退了数码商品
1002
配件
无退款
当前 SQL 输出：

表格
复制
category	分子	分母	refund_rate
配件
1（订单1001）
2（1001,1002）
50% ❌
数码
1（订单1001）
1（1001）
100%
配件的真实退款率是 0% —— 退的是数码，配件一件没退。但因为退款记录只挂在 order_id 上、无法区分退的是哪个商品，配件被连带判为退款。

这是退款分析里最为典型的归因污染：refunds.order_id 是订单级外键，而分析维度是商品级。只要存在跨品类订单，结论就是错的。

三个层次的口径不一致
表格
复制
层次	表现
粒度
分子 r.order_id（订单级）vs 分母 o.id（订单级），但分组键来自明细级 → 跨品类重复
可加总性
各品类分母之和 > 全站订单数，无法汇总出全站退款率
计量单位
用「订单数」而非「金额」。业务说「退款率」时，财务口径常指退款金额 / GMV，二者数值差异可能很大（高价商品退货倾向更高）
必须先定义口径
表格
复制
口径	分子	分母	适用
A. 订单退款率
有退款的订单数
完成订单数
运营/客服视角
B. 金额退款率
退款金额
GMV（actual_amount）
财务/经营视角
C. 件数退款率
退款件数
售出件数
供应链/质量视角
并且必须解决品类归因：要么退款表能下钻到 order_item_id/product_id（最准），要么明确采用「整单归属主品类」或「按金额分摊」。当前 SQL 两者都没有做。

🔴 风险 2：退款时间归属 —— 分子完全没时间约束
LEFT JOIN refunds r ON r.order_id = o.id   -- ← 没有任何时间/状态条件
WHERE o.order_time >= ... AND o.order_time < ...
退款侧一个过滤都没有。这意味着：11 月下单的订单，无论什么时候退款（12 月、次年 3 月）都被计入分子。

两种口径，结果完全不同
表格
复制
口径	定义	分子时间条件	回答的问题
① 下单月 cohort 口径
11 月下单的单，最终退了多少
不限（或限 T+30 等固定观察期）
「11 月卖出的货质量如何」
② 退款发生月口径
11 月实际发生的退款
refund_time 在 11 月
「11 月退款压力/资金流出多大」
财务月度报表几乎都用口径 ②（当期损益），商品质量分析用口径 ①。当前 SQL 是一个「无限观察期的口径 ①」，既不是 ① 的规范形式，也不是 ②。

更隐蔽的问题：右删失（right censoring）
即使选口径 ①，也有致命偏差：

11/1 下单 → 已有 45 天以上退款窗口
11/30 下单 → 只有几天窗口
月末订单的退款还没有来得及发生，导致：

整体退款率被系统性低估
品类间不可比 —— 决策周期长/物流慢的品类（家具、大家电）退款滞后更久，被低估更多，看起来「质量更好」
同一 SQL 今天跑和下月跑，结果不同，报表不可复现
正确做法：设固定观察期（如 T+30），并只纳入「已过完整观察期」的订单：

-- 只统计下单满 30 天的订单，保证每单观察窗口等长
AND o.order_time < DATE_SUB('2026-12-01', INTERVAL 30 DAY)
或在结果中标注「数据未成熟」。

🔴 风险 3：status 过滤完全缺失
WHERE o.order_time >= ... -- 只有时间，没有 status
分母混入了大量不该算的订单：

表格
复制
订单状态	是否该进分母	当前
completed
✅ 应计入
✅
pending / unpaid
❌ 从未付款，谈不上退款
🔴 混入
cancelled
❌ 已取消，通常走取消而非退款
🔴 混入
refunded
✅ 必须计入（否则分子丢失）
✅ 恰好包含
后果：未支付订单进分母 → 分母虚大 → 退款率被系统性低估。若某品类弃单率高（如高价数码），会被误判为「退款率低、质量好」。

⚠️ 这里有个反直觉的点值得强调：修这个 bug 时不能简单写 status='completed'。因为很多系统在退款后会把订单状态改成 refunded，若只留 completed，已退款订单会被从分母里剔除，分子也随之消失，退款率反而趋近 0。

正确写法应是「曾经支付成功过」：

AND o.status IN ('completed','refunded','partially_refunded')
具体取值需先跑一次分布确认：

SELECT status, COUNT(*) FROM orders
WHERE order_time >= '2026-11-01' AND order_time < '2026-12-01'
GROUP BY status ORDER BY 2 DESC;
🟠 风险 4：JOIN 重复计算
好消息：DISTINCT 确实挡住了扇出
与你以前那条 SUM(actual_amount) 的错误 SQL 不同，这里用了 COUNT(DISTINCT ...)，所以同品类内多明细行不会导致重复计数：

COUNT(DISTINCT r.order_id) / COUNT(DISTINCT o.id)   -- 扇出被 DISTINCT 吸收
这一点写法是对的，应予肯定。

但仍有三个残留风险
① DISTINCT 掩盖了归因错误，而非修复它 它解决了「同品类内重复」，解决不了风险 1 的「跨品类重复」。而且因为数字看上去正常（0~1 之间），错误更难被发现 —— 这比明显虚增 3 倍的 GMV 更危险。

② refunds 一对多放大中间结果 一笔订单可能有多条退款记录（多次部分退款、申请→驳回→再申请）。虽然 DISTINCT 保证了计数正确，但是中间行数 = 明细行数 × 退款行数，大表上是笛卡尔式膨胀，性能风险高。应先把 refunds 聚到订单级再 JOIN。

③ product 维表若不唯一会二次膨胀 若 product_id 不唯一（拉链维表/多版本），JOIN 会再乘一层。上线前须验证唯一性。

④ INNER JOIN 静默丢单 JOIN product 是 INNER，若明细的 product_id 在维表缺失（下架商品被物理删除），该订单凭空消失，分母偏小。建议 LEFT JOIN + COALESCE(category,'未知')，让脏数据暴露。

🟡 风险 5：小样本可靠性
当前只输出一列比率，无法判断可信度：

某品类 refund_rate = 100%，可能只是 1 单退了 1 单
某品类 0%，可能是只有 2 单，也可能 2 万单
长尾品类按比率排序，榜单前列几乎全是噪声
叠加风险 2 的右删失，小样本品类的比率方差极大且不可复现。

必须输出的辅助字段：order_cnt（分母）、refund_order_cnt（分子）、reliability_flag。经验阈值：分母 < 30 标注「低样本」，< 100 时比率波动依然需谨慎；正式结论建议给 Wilson 置信区间而非点估计。

🟠 风险 6（补充）：退款状态与部分退款
refunds 表的存在 ≠ 退款成功。 典型退款表含 status（applied/approved/rejected/success）、refund_amount、refund_time。当前无条件 LEFT JOIN 意味着：

被驳回的申请也算退款 → 高估
处理中的申请也算退款 → 口径不稳定
部分退款（退 1 件中的 1 件、只退运费）按整单计 → 高估
必须明确：分子是「退款成功」还是「发起申请」。前者用于财务，后者用于客服预警。且需确认 refunds 是否有 order_item_id —— 有的话就能够彻底解决风险 1 的品类归因问题。

🟡 风险 7（补充）：除零与精度
无 NULLIF 保护：某品类分母为 0 时，MySQL 返回 NULL、PG/SQL Server 直接报错
无 ROUND：输出 0.3333333333333333，看板不友好
* 1.0 ✅ 已正确处理整数除法，这点是对的
无 ORDER BY：结果顺序不确定，不可复现
三、修正 SQL
前置：必须先确认的三件事
-- ① orders 状态分布（确定"曾支付"的状态集合）
SELECT status, COUNT(*) FROM orders
WHERE order_time >= '2026-11-01' AND order_time < '2026-12-01' GROUP BY status;

-- ② refunds 表结构与状态（是否有 order_item_id / product_id？状态取值？）
SELECT status, COUNT(*), COUNT(DISTINCT order_id) FROM refunds GROUP BY status;

-- ③ product_id 唯一性
SELECT COUNT(*), COUNT(DISTINCT product_id) FROM product;
关键分支：若 refunds 有 order_item_id 或 product_id → 走版本 A（精确归因）；若只有 order_id → 只能走版本 B（整单归属，需在报表注明局限）。

版本 A：退款可下钻到商品（推荐，口径 = 退款发生月 + 金额退款率）
WITH valid_order AS (                    -- 订单级唯一：曾支付成功的 11 月订单
    SELECT o.id, o.actual_amount
    FROM orders o
    WHERE o.status IN ('completed','refunded','partially_refunded')
      AND o.order_time >= '2026-11-01'
      AND o.order_time <  '2026-12-01'
),
item_cat AS (                            -- 明细聚到 (订单,品类)，消扇出 + 算分摊权重
    SELECT oi.order_id,
           COALESCE(p.category,'未知') AS category,
           SUM(oi.quantity * oi.unit_price) AS cat_list_amt
    FROM order_item oi
    LEFT JOIN product p ON p.product_id = oi.product_id
    GROUP BY oi.order_id, COALESCE(p.category,'未知')
),
order_list AS (
    SELECT order_id, SUM(cat_list_amt) AS order_list_amt
    FROM item_cat GROUP BY order_id
),
gmv_by_cat AS (                          -- 分母：GMV 按明细金额占比分摊，总额守恒
    SELECT ic.category,
           SUM(vo.actual_amount * ic.cat_list_amt
               / NULLIF(ol.order_list_amt,0)) AS gmv,
           COUNT(DISTINCT vo.id)          AS order_cnt
    FROM valid_order vo
    JOIN item_cat  ic ON ic.order_id = vo.id
    JOIN order_list ol ON ol.order_id = vo.id
    GROUP BY ic.category
),
refund_by_cat AS (                       -- 分子：11 月退款成功的金额，按商品精确归因
    SELECT COALESCE(p.category,'未知') AS category,
           SUM(r.refund_amount)        AS refund_amt,
           COUNT(DISTINCT r.order_id)  AS refund_order_cnt
    FROM refunds r
    JOIN order_item oi ON oi.id = r.order_item_id      -- ★ 精确到商品行
    LEFT JOIN product p ON p.product_id = oi.product_id
    WHERE r.status = 'success'
      AND r.refund_time >= '2026-11-01'
      AND r.refund_time <  '2026-12-01'
    GROUP BY COALESCE(p.category,'未知')
)
SELECT g.category,
       g.order_cnt,
       COALESCE(rf.refund_order_cnt,0)                       AS refund_order_cnt,
       ROUND(g.gmv,2)                                        AS gmv,
       ROUND(COALESCE(rf.refund_amt,0),2)                     AS refund_amt,
       COALESCE(ROUND(COALESCE(rf.refund_amt,0) * 1.0
                      / NULLIF(g.gmv,0), 4), 0)               AS refund_rate,
       CASE WHEN g.order_cnt < 30 THEN '低样本-谨慎解读' ELSE '正常' END AS reliability_flag
FROM gmv_by_cat g
LEFT JOIN refund_by_cat rf ON rf.category = g.category
ORDER BY refund_rate DESC, g.category;
⚠️ 注意此版本的口径混合：分母是「11 月下单的 GMV」，分子是「11 月发生的退款」，两者不是同一批订单。这正是财务月报的常规做法（当期退款额/当期 GMV），不过必须在看板注明，否则会被误读为「11 月订单的退货比例」。若要严格 cohort 口径，见版本 C。

版本 B：refunds 只有 order_id（整单归属主品类）
WITH valid_order AS (
    SELECT o.id, o.actual_amount
    FROM orders o
    WHERE o.status IN ('completed','refunded','partially_refunded')
      AND o.order_time >= '2026-11-01'
      AND o.order_time <  '2026-12-01'
),
order_main_cat AS (                      -- 每单归给"明细金额最大"的品类，保证订单唯一归属
    SELECT order_id, category
    FROM (
        SELECT oi.order_id,
               COALESCE(p.category,'未知') AS category,
               ROW_NUMBER() OVER (
                   PARTITION BY oi.order_id
                   ORDER BY SUM(oi.quantity*oi.unit_price) DESC,
                            COALESCE(p.category,'未知')
               ) AS rn
        FROM order_item oi
        LEFT JOIN product p ON p.product_id = oi.product_id
        GROUP BY oi.order_id, COALESCE(p.category,'未知')
    ) t
    WHERE rn = 1
),
refund_agg AS (                          -- 退款先聚到订单级，避免一对多放大
    SELECT r.order_id,
           SUM(r.refund_amount) AS refund_amt
    FROM refunds r
    WHERE r.status = 'success'
      AND r.refund_time >= '2026-11-01'
      AND r.refund_time <  '2026-12-01'
    GROUP BY r.order_id
)
SELECT mc.category,
       COUNT(*)                                          AS order_cnt,
       COUNT(ra.order_id)                                AS refund_order_cnt,
       ROUND(SUM(vo.actual_amount),2)                     AS gmv,
       ROUND(SUM(COALESCE(ra.refund_amt,0)),2)            AS refund_amt,
       COALESCE(ROUND(COUNT(ra.order_id) * 1.0
                      / NULLIF(COUNT(*),0), 4), 0)        AS refund_order_rate,
       COALESCE(ROUND(SUM(COALESCE(ra.refund_amt,0)) * 1.0
                      / NULLIF(SUM(vo.actual_amount),0), 4), 0) AS refund_amt_rate,
       CASE WHEN COUNT(*) < 30 THEN '低样本-谨慎解读' ELSE '正常' END AS reliability_flag
FROM valid_order vo
JOIN order_main_cat mc ON mc.order_id = vo.id
LEFT JOIN refund_agg ra ON ra.order_id = vo.id
GROUP BY mc.category
ORDER BY refund_order_rate DESC, mc.category;
关键改进：ROW_NUMBER 保证每单只归一个品类 → 各品类 order_cnt 之和 = 全站订单数，可加总、可对账。代价是跨品类订单的非主品类信息丢失，需在报表注明。

版本 C：严格 cohort 口径（商品质量分析用，解决右删失）
在版本 B 基础上改两处：

-- ① 只纳入已过完整 30 天观察期的订单（保证每单窗口等长）
valid_order AS (
    SELECT o.id, o.actual_amount
    FROM orders o
    WHERE o.status IN ('completed','refunded','partially_refunded')
      AND o.order_time >= '2026-11-01'
      AND o.order_time <  '2026-12-01'
      AND o.order_time <  DATE_SUB(CURRENT_DATE, INTERVAL 30 DAY)  -- ★ 数据成熟度
),
-- ② 退款限定在该单下单后 30 天内（固定观察期，而非自然月）
refund_agg AS (
    SELECT r.order_id, SUM(r.refund_amount) AS refund_amt
    FROM refunds r
    JOIN orders o2 ON o2.id = r.order_id
    WHERE r.status = 'success'
      AND r.refund_time >= o2.order_time
      AND r.refund_time <  DATE_ADD(o2.order_time, INTERVAL 30 DAY)  -- ★ T+30
    GROUP BY r.order_id
)
此版本回答「11 月卖出的货，30 天内退货率多少」，品类间可比、结果可复现。若当前日期不足以满足 11 月全月成熟，需在看板标注「11/xx 之后订单未成熟，已排除」。

上线前必跑对账
-- ① 分母守恒：各品类 order_cnt 之和 = 全站有效订单数（版本B/C 必须相等）
SELECT COUNT(*) FROM orders
WHERE status IN ('completed','refunded','partially_refunded')
  AND order_time >= '2026-11-01' AND order_time < '2026-12-01';

-- ② 分子合理性：退款订单必须是有效订单的子集，refund_order_cnt <= order_cnt
-- ③ 值域校验：所有 refund_rate 必须在 [0,1]；金额退款率若 >1 说明跨期错配
原 SQL 跑 ① 一定不通过（跨品类重复），这是最快的自查手段。

四、结论
这条 SQL 唯一写对的地方是 LEFT JOIN refunds（保住分母）、COUNT(DISTINCT)（挡住扇出）、* 1.0（防整数除法）和左闭右开的时间边界。

但核心缺陷有三处，按优先级：

🔴 缺 status 过滤 —— 未支付/已取消订单进分母，退款率系统性低估。修的时候注意不能只留 completed，否则已经退款订单会被剔除。
🔴 退款侧零时间约束 + 口径未定义 —— 既非规范的 cohort 口径，也非退款发生月口径，且存在右删失导致结果不可复现、品类间不可比。
🔴 品类归因错误 —— 订单级退款硬套商品级维度，退 A 品类却把 B 品类也判为退款。DISTINCT 掩盖了这问题，让它更难发现。
外加 🟠 退款状态未区分（申请≠成功、部分退款按整单计）、🟡 无小样本标注与除零保护。

交付前必须先向业务方确认三件事：

退款率是订单数口径还是金额口径？
按下单月还是退款发生月归属？
refunds 能否下钻到商品行？（决定能否做准确的品类归因）
通用防御习惯：凡「分子来自 A 表、分组维度来自 B 表明细」的比率型 SQL，先问一句「分子的粒度能不能支撑这个分组维度」；再检查分子分母的时间窗口和状态集合是不是同一批对象。

**我的验证记录**：
- [ ] AI是否指出分母因 JOIN order_item 膨胀
- [ ] AI是否区分 order_time 与 refund_time 口径
- [ ] AI是否检查退款表状态过滤
- [ ] AI是否提醒小样本
- [ ] 我是否给出最终修正版本

**修正后的SQL**：
版本 B：refunds 只有 order_id（整单归属主品类）
WITH valid_order AS (
    SELECT o.id, o.actual_amount
    FROM orders o
    WHERE o.status IN ('completed','refunded','partially_refunded')
      AND o.order_time >= '2026-11-01'
      AND o.order_time <  '2026-12-01'
),
order_main_cat AS (                      -- 每单归给"明细金额最大"的品类，保证订单唯一归属
    SELECT order_id, category
    FROM (
        SELECT oi.order_id,
               COALESCE(p.category,'未知') AS category,
               ROW_NUMBER() OVER (
                   PARTITION BY oi.order_id
                   ORDER BY SUM(oi.quantity*oi.unit_price) DESC,
                            COALESCE(p.category,'未知')
               ) AS rn
        FROM order_item oi
        LEFT JOIN product p ON p.product_id = oi.product_id
        GROUP BY oi.order_id, COALESCE(p.category,'未知')
    ) t
    WHERE rn = 1
),
refund_agg AS (                          -- 退款先聚到订单级，避免一对多放大
    SELECT r.order_id,
           SUM(r.refund_amount) AS refund_amt
    FROM refunds r
    WHERE r.status = 'success'
      AND r.refund_time >= '2026-11-01'
      AND r.refund_time <  '2026-12-01'
    GROUP BY r.order_id
)
SELECT mc.category,
       COUNT(*)                                          AS order_cnt,
       COUNT(ra.order_id)                                AS refund_order_cnt,
       ROUND(SUM(vo.actual_amount),2)                     AS gmv,
       ROUND(SUM(COALESCE(ra.refund_amt,0)),2)            AS refund_amt,
       COALESCE(ROUND(COUNT(ra.order_id) * 1.0
                      / NULLIF(COUNT(*),0), 4), 0)        AS refund_order_rate,
       COALESCE(ROUND(SUM(COALESCE(ra.refund_amt,0)) * 1.0
                      / NULLIF(SUM(vo.actual_amount),0), 4), 0) AS refund_amt_rate,
       CASE WHEN COUNT(*) < 30 THEN '低样本-谨慎解读' ELSE '正常' END AS reliability_flag
FROM valid_order vo
JOIN order_main_cat mc ON mc.order_id = vo.id
LEFT JOIN refund_agg ra ON ra.order_id = vo.id
GROUP BY mc.category
ORDER BY refund_order_rate DESC, mc.category;
关键改进：ROW_NUMBER 保证每单只归一个品类 → 各品类 order_cnt 之和 = 全站订单数，可加总、可对账。代价是跨品类订单的非主品类信息丢失，需在报表注明。

版本 C：严格 cohort 口径（商品质量分析用，解决右删失）
在版本 B 基础上改两处：

-- ① 只纳入已过完整 30 天观察期的订单（保证每单窗口等长）
valid_order AS (
    SELECT o.id, o.actual_amount
    FROM orders o
    WHERE o.status IN ('completed','refunded','partially_refunded')
      AND o.order_time >= '2026-11-01'
      AND o.order_time <  '2026-12-01'
      AND o.order_time <  DATE_SUB(CURRENT_DATE, INTERVAL 30 DAY)  -- ★ 数据成熟度
),
-- ② 退款限定在该单下单后 30 天内（固定观察期，而非自然月）
refund_agg AS (
    SELECT r.order_id, SUM(r.refund_amount) AS refund_amt
    FROM refunds r
    JOIN orders o2 ON o2.id = r.order_id
    WHERE r.status = 'success'
      AND r.refund_time >= o2.order_time
      AND r.refund_time <  DATE_ADD(o2.order_time, INTERVAL 30 DAY)  -- ★ T+30
    GROUP BY r.order_id
)
此版本回答「11 月卖出的货，30 天内退货率多少」，品类间可比、结果可复现。若当前日期不足以满足 11 月全月成熟，需在看板标注「11/xx 之后订单未成熟，已排除」。

上线前必跑对账
-- ① 分母守恒：各品类 order_cnt 之和 = 全站有效订单数（版本B/C 必须相等）
SELECT COUNT(*) FROM orders
WHERE status IN ('completed','refunded','partially_refunded')
  AND order_time >= '2026-11-01' AND order_time < '2026-12-01';

-- ② 分子合理性：退款订单必须是有效订单的子集，refund_order_cnt <= order_cnt
-- ③ 值域校验：所有 refund_rate 必须在 [0,1]；金额退款率若 >1 说明跨期错配
原 SQL 跑 ① 一定不通过（跨品类重复），这是最快的自查手段。
