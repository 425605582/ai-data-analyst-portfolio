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

**AI 初版输出**：（把百炼网页里通义千问返回的SQL粘贴到这里）

**我的验证记录**：
- [ ] JOIN 链路是否正确：orders → order_item → product
- [ ] 是否因 order_item 多行导致 actual_amount 被重复累加？如何处理？
- [ ] status 过滤是否只保留 completed
- [ ] 时间窗口是否包含/排除当天符合业务定义
- [ ] 聚合口径：SUM(actual_amount) 是否应先去重订单？
- [ ] 是否在样本数据上跑通

**修正后的SQL**：（如果AI输出有问题，写你改后的版本；没问题就写“无需修正”）
