
# 主要功能

## 数据结构

### 商品相关表

| Schema | Table | Description |
|--------|-------|-------------|
| mg_ecom | goods_info | 商品信息表 | 
| mg_ecom | goods_label | 商品标签表 |
| mg_ecom | sys_goods_label | 商品标签关联明细表 |
| mg_ecom | store_shipping_template | 运费模板表 |


## 同步数据仓库StarRocks规则

### T+1 同步以下表



### 实时同步以下表


## SQL

### mgecom

```SQL
CREATE TABLE `goods_info` (
  `goods_id` int(11) unsigned NOT NULL AUTO_INCREMENT COMMENT '商品id',
  `cat_id1` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '一级分类id',
  `cat_id2` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '二级分类id',
  `cat_id3` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '2级分类id',
  `goods_sn` varchar(64) NOT NULL DEFAULT '' COMMENT '商品编号',
  `goods_name` varchar(128) NOT NULL DEFAULT '' COMMENT '商品名称',
  `brand_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '品牌id',
  `market_price` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '市场价，单位分',
  `shop_price` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '销售价，单位分',
  `cost_price` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '商品成本价，单位分',
  `member_price` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '会员价，单位分',
  `buy_limit` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '商品购买上限',
  `keywords` varchar(255) NOT NULL DEFAULT '' COMMENT '商品搜索关键词  空格分隔',
  `goods_remark` varchar(255) NOT NULL DEFAULT '' COMMENT '商品简单描述',
  `goods_content` text CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL COMMENT '商品描述',
  `original_img` varchar(255) NOT NULL DEFAULT '' COMMENT '商品上传原始图',
  `image_size` varchar(40) NOT NULL DEFAULT '' COMMENT 'eg 100*100 原始图的像素',
  `is_online` tinyint(1) unsigned NOT NULL DEFAULT '0' COMMENT '0 ：下架  | 1 ； 上架',
  `postage` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '邮费，单位分',
  `is_free_shipping` tinyint(1) unsigned NOT NULL DEFAULT '0' COMMENT '是否包邮',
  `on_time` datetime NOT NULL DEFAULT '2020-01-01 00:00:00' COMMENT '商品上线时间',
  `sort` int(6) NOT NULL DEFAULT '0' COMMENT '商品权重',
  `is_more_spec` tinyint(1) unsigned NOT NULL DEFAULT '0' COMMENT '是否多规格 0-单规格  1-多规格',
  `is_recommend` tinyint(1) unsigned NOT NULL DEFAULT '0' COMMENT '是否推荐',
  `is_new` tinyint(1) unsigned NOT NULL DEFAULT '0' COMMENT '是否新品',
  `is_hot` tinyint(1) unsigned NOT NULL DEFAULT '0' COMMENT '是否热卖',
  `is_video` tinyint(1) unsigned NOT NULL DEFAULT '0' COMMENT '是否有视频  0-没有视频  1-有视频',
  `video_place` tinyint(1) unsigned NOT NULL DEFAULT '2' COMMENT '商品详情页视频信息放置位置 从1开始， 默认为2，即放在第二位',
  `sale_sum` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '商品销售量',
  `tax_cate_code` varchar(32) NOT NULL DEFAULT '' COMMENT '税收分类编码',
  `goods_label` varchar(255) NOT NULL DEFAULT '' COMMENT '商品标签 多个用,隔开',
  `audit_state` tinyint(1) NOT NULL DEFAULT '0' COMMENT '商品审核状态。 0：待提交  1-待审核  2： 信安审核通过  3:运营审核通过   4:财务审核通过   -1： 审核不通过',
  `audit_reason` varchar(255) NOT NULL DEFAULT '' COMMENT '审核不过原因',
  `spec1` varchar(200) NOT NULL DEFAULT '' COMMENT '一级规格，比如颜色',
  `spec2` varchar(200) NOT NULL DEFAULT '0' COMMENT '二级规格，比如尺寸',
  `unit` char(6) NOT NULL DEFAULT '' COMMENT '单位',
  `source_area` varchar(32) NOT NULL DEFAULT '' COMMENT '原产地',
  `source_country` varchar(32) NOT NULL DEFAULT '' COMMENT '原产国',
  `store_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '店铺id',
  `is_delete` tinyint(1) unsigned NOT NULL DEFAULT '0' COMMENT '是否删除 0-未删除  1-已删除',
  `commission_type` tinyint(3) unsigned NOT NULL DEFAULT '1' COMMENT '佣金计算方式   1-按销售额计算',
  `points_rate` decimal(5,2) unsigned NOT NULL DEFAULT '0.00' COMMENT '扣点比例',
  `business_id` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '商家id',
  `send_place` varchar(26) NOT NULL DEFAULT '' COMMENT '发货地',
  `tax_rate` decimal(5,2) NOT NULL DEFAULT '0.00' COMMENT '税率',
  `is_border` tinyint(1) unsigned NOT NULL DEFAULT '0' COMMENT '商品类型 0-普通商品 1-BBC保税仓商品 2-BC直邮商品 3-虚拟商品',
  `is_taxrate` tinyint(3) unsigned NOT NULL DEFAULT '1' COMMENT '是否包税 0-不包税 1-包税',
  `tariff_rate` decimal(5,2) unsigned NOT NULL DEFAULT '0.00' COMMENT '关税税率',
  `warehouse_id` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '发货仓库id',
  `bonded_warehouse` varchar(20) NOT NULL DEFAULT '' COMMENT '保税仓名称',
  `hscode` varchar(32) NOT NULL DEFAULT '' COMMENT 'HSCODE',
  `logistics_type` tinyint(1) unsigned NOT NULL DEFAULT '1' COMMENT '物流方式  1-快递发货  2-上门自提',
  `freight_id` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '运费模板id',
  `freight_type` varchar(64) NOT NULL DEFAULT '' COMMENT '运费说明类型 ',
  `is_refund` tinyint(1) unsigned NOT NULL DEFAULT '0' COMMENT '是否支持退换货  0-支持  1-不支持',
  `selling_point` varchar(128) NOT NULL DEFAULT '' COMMENT '商品卖点',
  `purchase_no` char(6) NOT NULL DEFAULT '' COMMENT '采购员编号',
  `service_ids` varchar(64) NOT NULL DEFAULT '1' COMMENT '服务承诺 多个用,分开',
  `daihuo_sale_price` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '带货售卖价',
  `end_time` datetime NOT NULL DEFAULT '2020-01-01 00:00:00' COMMENT '带货结束时间',
  `bring_goods_status` tinyint(3) unsigned NOT NULL DEFAULT '0' COMMENT '带货商品库状态  0-未入备选库  1-已入备选库  2-已入正式带货库',
  `bring_check_status` tinyint(4) NOT NULL DEFAULT '0' COMMENT '带货商品审核状态  0-未提报 1-待审核  -1 审核失败   2-运营审核通过  3-商开审核通过',
  `bring_check_remark` varchar(128) NOT NULL DEFAULT '' COMMENT '带货审核不通过原因',
  `create_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `update_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '最后更新时间',
  `other_info` json DEFAULT NULL COMMENT '商品扩展信息',
  `jd_sku_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '京东skuId',
  `is_copy` tinyint(3) unsigned NOT NULL DEFAULT '0' COMMENT '是否有外部商品链接 0-无外部商品链接 1-有外部商品链接 2-复制的外部商品链接',
  PRIMARY KEY (`goods_id`) /*T![clustered_index] CLUSTERED */,
  KEY `idx_union2` (`is_online`,`audit_state`),
  KEY `idx_union3` (`store_id`,`update_time`),
  KEY `idx_business_id` (`business_id`),
  KEY `idx_purcharno` (`purchase_no`),
  KEY `idx_sort` (`sort`),
  KEY `idx_brandid_isonline_isdelete` (`brand_id`,`is_online`,`is_delete`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin AUTO_INCREMENT=550994;

CREATE TABLE `goods_label` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键ID',
  `goods_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '商品ID',
  `sku_id` varchar(255) NOT NULL DEFAULT '' COMMENT 'sku ID',
  `label_id` int(11) NOT NULL DEFAULT '0' COMMENT '标签ID',
  `create_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  PRIMARY KEY (`id`) /*T![clustered_index] CLUSTERED */,
  UNIQUE KEY `uniq_goods_label` (`goods_id`,`label_id`) COMMENT '唯一索引',
  KEY `idx_label_id` (`label_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin AUTO_INCREMENT=933705 COMMENT='商品标签表';


CREATE TABLE `sys_goods_label` (
  `label_id` int(10) unsigned NOT NULL AUTO_INCREMENT COMMENT '标签id',
  `store_id` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '店铺id',
  `label_name` varchar(16) NOT NULL DEFAULT '' COMMENT '标签名称',
  `label_type` tinyint(1) unsigned NOT NULL DEFAULT '1' COMMENT '标签类型  1-商品标签 2-社区标签 3-销售标签 4-商品普通标签 5-商品活动标签 6-商品标题标签 7-认证标签 8-粉丝印章 100-KPI标签(经管专用) 101-商品圈层标签',
  `sort` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '排序',
  `is_show` tinyint(1) unsigned NOT NULL DEFAULT '1' COMMENT '是否显示  0-不显示   1-显示',
  `label_desc` varchar(255) NOT NULL DEFAULT '' COMMENT '标签描述',
  `label_img` varchar(255) NOT NULL DEFAULT '' COMMENT '标签角标图片',
  `label_img_ratio` varchar(255) NOT NULL DEFAULT '' COMMENT '标签角标图片比例',
  `jump_url` varchar(255) NOT NULL DEFAULT '' COMMENT '跳转地址',
  `auth_content` text DEFAULT NULL COMMENT '认证信息',
  `auth_file` text DEFAULT NULL COMMENT '证照信息',
  `is_default` tinyint(1) NOT NULL DEFAULT '0' COMMENT '是否是小芒自营默认标，0 非默认， 1 默认',
  `create_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `other_info` json DEFAULT NULL COMMENT '其他标签配置信息json，label_text:标签文案, auth_pdf:认证pdf，by_store_id:必要店铺id',
  `thumb_img` varchar(255) NOT NULL DEFAULT '' COMMENT '缩略图',
  `update_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`label_id`) /*T![clustered_index] CLUSTERED */,
  KEY `idx_union` (`store_id`,`label_type`,`label_name`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin AUTO_INCREMENT=390356 COMMENT='标签管理';
```

### 商品标签名称筛选与去重规范

`sys_goods_label` 的唯一性由 `(store_id, label_type, label_name)` 联合索引保证（`idx_union`），相同 `label_name` 会因 `label_type` / `store_id` 不同存在多条标签记录。因此：

- **禁止仅用 `label_name` 筛选后直接 `sum`**：JOIN `sys_goods_label` 时若不追加额外限定，同一商品可能被多行命中，导致实付/订单件数重复累计。
- **必须追加 `label_type` 或 `label_desc` 限定条件**实现统计去重，例如 JYP 项目口径：
  ```sql
  JOIN mg_ecom.goods_label goods_label
    ON goods_label.goods_id = ref_order_goods.goods_id
  JOIN mg_ecom.sys_goods_label sys_goods_label
    ON sys_goods_label.label_id = goods_label.label_id
   AND sys_goods_label.label_type = 100
   AND sys_goods_label.label_desc like '202_IP项目'
   AND sys_goods_label.label_name like '%JYP%'
  ```
- 同一看板内按标签名称统计的 KPI、趋势、TOP10 面板须共用同一组去重条件，避免口径不一致。


---
## mg_ecom.goods_info 扩展字段

使用JSON格式存储，方便扩展，查询示例：

get_json_string(goods_info.other_info,'$.goods_type')

### other_info

| 字段 | 含义 |
|---|---|
| `goods_type` | 商品类型，字典表 dict_id = 131 |




## 运费相关字段与表

### mg_ecom.goods_info 运费字段

| 字段 / JSON 路径 | 含义 |
|---|---|
| `is_free_shipping` | 是否包邮：0-不包邮，1-包邮 |
| `postage` | 固定邮费，单位分；展示时需 `/100` 转元 |
| `freight_id` | 运费模板 ID，关联 `mg_ecom.store_shipping_template.template_id` |
| `freight_type` | 运费说明类型（文本） |
| `other_info` → `$.freight_collect` | 运费到付标识：1-运费到付 |

### mg_ecom.store_shipping_template（运费模板表）

> 以下字段来自参考 SQL，线上完整 DDL 待补；所有金额字段单位为分，展示时 `/100` 转元。

| 字段 | 含义 |
|---|---|
| `template_id` | 模板 ID，主键；与 `goods_info.freight_id` 关联 |
| `template_name` | 模板名称 |
| `shipping_amount` | 模板首件/首重运费，单位分 |
| `calculation_type` | 计费方式：1-按重量，2-按件，3-按金额 |
| `ship_full_amount` | 满额包邮门槛，单位分；`-1` 表示不设此条件 |
| `region_no` | 不配送区域 |

### 运费查询口径

`goods_info` 与 `store_shipping_template` 为多对一关系（`goods_info.freight_id = store_shipping_template.template_id`），LEFT JOIN 不会造成行膨胀；无模板时模板相关列为空。查询示例：

```sql
SELECT
  goods_info.goods_id
  ,goods_info.goods_name
  ,goods_info.is_free_shipping
  ,goods_info.postage / 100 AS postage_yuan
  ,goods_info.freight_id
  ,goods_info.freight_type
  ,JSON_UNQUOTE(JSON_EXTRACT(goods_info.other_info, '$.freight_collect')) AS is_collect
  ,shipping_template.template_id
  ,shipping_template.template_name
  ,shipping_template.shipping_amount / 100 AS first_fee_yuan
  ,shipping_template.calculation_type
  ,shipping_template.ship_full_amount / 100 AS full_free_yuan
  ,shipping_template.region_no AS no_delivery_region
FROM mg_ecom.goods_info goods_info
LEFT JOIN mg_ecom.store_shipping_template shipping_template
  ON shipping_template.template_id = goods_info.freight_id
WHERE goods_info.goods_id IN ($goods_id)
```

