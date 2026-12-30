# 【业务B组】汇报数据

统计当年/指定时间产品项目绩效。

## URL

1. 访问地址：http://grafana.ecom.imgo.tv/d/doSTSEiOk/
2. 更新地址：http://grafana.ecom.imgo.tv/d/doSTSEiOk/?orgId=1&editview=dashboard_json

## 统计指标

1. 商品销售项目根据指定商品标签/特定筛选条件统计订单、销售额、利润等指标。
2. 营销玩法项目根据指定订单产品标识统计订单、销售额、利润等指标。
3. 创新产品项目根据指定产品页面标识统计用户访问、转化、留存等指标。


# 参数

1. 产品分端
2. 汇总参数（包括隐藏的换算时间戳参数group_stamp）
3. 是否汇总


# 分组

## A1 🎯 重点项目汇报KPI

> 线上实付口径：`sum(ref_order_goods.pay_price + ref_order_goods.card_deduct_amount)/100/10000`，且均含 `AND goods_order.order_source <> 2`。

1. JYP项目线上实付（万元）

 ```
 -- 商品关联标签
 AND sys_goods_label.label_type = 100
 AND sys_goods_label.label_desc like '202_IP项目'
 AND sys_goods_label.label_name like '%JYP%'
 ```

2. Cluebie项目线上实付（万元）

 ```
 -- 商品关联标签ID
 AND goods_label.label_id = 5979
 ```

3. 电子吧唧玩法实付（万元）

 ```
 -- 商品类型
 AND get_json_string(goods_info.other_info,'$.goods_type') = '124'
 ```

4. 福袋玩法实付（万元）

 ```
 -- 商品类型
 AND get_json_string(goods_info.other_info,'$.goods_type') = '125'
 ```

5. 啪嗒碰玩法实付（万元）

 ```
 -- 商品类型
 AND get_json_string(goods_info.other_info,'$.goods_type') = '127'
 ```

6. 天意定制项目实付（万元）

 ```
 -- 商品类型
 AND get_json_string(goods_info.other_info,'$.goods_type') = '126'
 ```

## A2 🎯 支撑部门汇报KPI

> 实付口径：`sum(ref_order_goods.pay_price + ref_order_goods.card_deduct_amount)/100/10000`。

1. 高昕工作室实付（万元）

 ```
 -- 商品关联标签ID
 AND goods_label.label_id = 5943
 ```

2. 影视剧工作室实付（万元）

 ```
 -- 商品关联标签ID
 AND goods_label.label_id = 5945
 ```

3. 潮玩IP开发部实付（万元）

 ```
 -- 商品关联标签ID
 AND goods_label.label_id = 5991
 ```

4. IP孵化部实付（万元）

 ```
 -- 商品关联标签ID
 AND goods_label.label_id = 5898
 ```


## P1 📦 JYP项目

> 项目筛选条件（JYP 项目面板共用，仅实收）：

 ```
 -- 商品关联标签
 AND sys_goods_label.label_type = 100
 AND sys_goods_label.label_desc like '202_IP项目'
 AND sys_goods_label.label_name like '%JYP%'
 ```

1. 销售趋势曲线（仅实收，单位万元，分线上和分销/快闪店）

 ```
 -- 线上
 AND goods_order.order_source <> 2
 -- 分销/快闪店
 AND goods_order.order_source = 2
 ```

2. IP分组实付统计（仅实收，按label_name分组，统计汇总字段参考top10商品并增加商品数）

 ```
 -- 商品关联标签
 AND sys_goods_label.label_type = 100
 AND sys_goods_label.label_desc like '202_IP项目'
 AND sys_goods_label.label_name like '%JYP%'
 -- 订单来源
 AND goods_order.order_source <> 2
 ```

3. 线上top10商品统计

 ```
 -- 订单来源
 AND goods_order.order_source <> 2
 ```

4. 分销/快闪店top10商品统计

 ```
 -- 订单来源
 AND goods_order.order_source = 2
 ```


## P2 📦 Cluebie项目

> 项目筛选条件（全组面板共用，仅实收）：

 ```
 -- 商品关联标签ID
 AND goods_label.label_id = 5979
 ```

1. 销售趋势曲线（仅实收，单位万元，分线上和分销/快闪店）

 ```
 -- 线上
 AND goods_order.order_source <> 2
 -- 分销/快闪店
 AND goods_order.order_source = 2
 ```

2. 线上top10商品统计

 ```
 -- 订单来源
 AND goods_order.order_source <> 2
 ```

3. 分销/快闪店top10商品统计

 ```
 -- 订单来源
 AND goods_order.order_source = 2
 ```



## Q1 🎟️ 福袋玩法

1. 福袋玩法销售实付趋势曲线（单位万元）

 ```
 -- 商品类型
 AND get_json_string(goods_info.other_info,'$.goods_type') = '125'
 ```

2. 福袋玩法销售/邮寄趋势曲线（商品件数）

 ```
 -- 销售
 AND ref_order_goods.trans_from = 'luckbag'
 -- 邮寄
 AND ref_order_goods.trans_from = 'luckbag_post'
 ```

3. 福袋玩法销售top10

 ```
 -- 商品类型
 AND get_json_string(goods_info.other_info,'$.goods_type') = '125'
 ```


## Q2 🎟️ 啪嗒碰玩法

1. 啪嗒碰玩法销售实付趋势曲线（单位万元）

 ```
 -- 商品类型
 AND get_json_string(goods_info.other_info,'$.goods_type') = '127'
 ```

2. 啪嗒碰玩法销售/邮寄趋势曲线（商品件数）

 ```
 -- 销售
 AND ref_order_goods.trans_from = 'pair_matching'
 -- 邮寄
 AND ref_order_goods.trans_from = 'pair_matching_post'
 ```

3. 啪嗒碰玩法销售top10

 ```
 -- 商品类型
 AND get_json_string(goods_info.other_info,'$.goods_type') = '127'
 ```


## Q3 🎟️ 天意定制项目

1. 天意定制项目销售实付趋势曲线（单位万元）

 ```
 -- 商品类型
 AND get_json_string(goods_info.other_info,'$.goods_type') = '126'
 ```

2. 天意定制项目销售top10

 ```
 -- 商品类型
 AND get_json_string(goods_info.other_info,'$.goods_type') = '126'
 ```


## D1 🏢 影视剧工作室

> 项目筛选条件（影视剧工作室 部门面板共用，仅实收）：

1. 销售趋势曲线（仅实收，单位万元，分线上和分销/快闪店）

 ```
 -- 商品范围：影视剧工作室商品
 AND goods_label.label_id = 5945
 -- 线上
 AND goods_order.order_source <> 2
 -- 分销/快闪店
 AND goods_order.order_source = 2
 ```

2. IP分组实付统计（仅实收，仅在 影视剧工作室 项目商品范围内按 label_name 拆分，统计汇总字段参考top10商品并增加商品数）

 ```
 -- 商品范围：影视剧工作室商品
 AND goods_label.label_id = 5945
 -- IP 分组：上述商品关联的全部 IP 标签（按 label_name 分组，去重）
 AND sys_goods_label.label_type = 100
 AND sys_goods_label.label_desc like '202_IP项目'
 -- 订单来源
 AND goods_order.order_source <> 2
 ```


## D2 🏢 IP孵化部

> 项目筛选条件（IP孵化部 部门面板共用，仅实收）：

1. 销售趋势曲线（仅实收，单位万元，分线上和分销/快闪店）

 ```
 -- 商品范围：IP孵化部商品
 AND goods_label.label_id = 5898
 -- 线上
 AND goods_order.order_source <> 2
 -- 分销/快闪店
 AND goods_order.order_source = 2
 ```

2. IP分组实付统计（仅实收，仅在 IP孵化部 项目商品范围内按 label_name 拆分，统计汇总字段参考top10商品并增加商品数）

 ```
 -- 商品范围：IP孵化部商品
 AND goods_label.label_id = 5898
 -- IP 分组：上述商品关联的全部 IP 标签（按 label_name 分组，去重）
 AND sys_goods_label.label_type = 100
 AND sys_goods_label.label_desc like '202_IP项目'
 -- 订单来源
 AND goods_order.order_source <> 2
 ```
