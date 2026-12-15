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

- **测试模板**：模板02/03/04（写你实际检查的那一个）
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
