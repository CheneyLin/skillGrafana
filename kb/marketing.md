

# 主要功能

## 数据结构

### 营销工具活动相关表

| Schema | Table | Description |
|--------|-------|-------------|
| mgecom | active_info | 普通营销工具活动主表 |
| mgecom | active_goods | 普通营销工具活动商品明细表 |
| mgecom | active_goods_type12 | 普通营销工具活动买赠玩法专用商品明细表 |
| mgecom | goods_order_market | 商城订单关联营销工具活动表 |
| mgecom | full_cut_active | 满立减/满赠商品营销工具活动主表 |
| mgecom | full_cut_ref_goods | 满立减/满赠商品营销工具活动关联商品表 |

## 同步规则

同步数据仓库


## SQL

### mgecom

```SQL
CREATE TABLE `active_info` (
  `id` int(11) NOT NULL COMMENT "唯一主键",
  `aname` varchar(600) NOT NULL COMMENT "活动名称",
  `ad_desc` varchar(600) NOT NULL COMMENT "广告语",
  `begin_time` datetime NULL COMMENT "开始时间",
  `end_time` datetime NULL COMMENT "结束时间",
  `price_name` varchar(150) NOT NULL COMMENT "价格别称｜ 比如抢购价",
  `pay_timeout` int(11) NOT NULL DEFAULT "7200" COMMENT "订单超时时间，单位秒 ｜ 默认 120 分钟",
  `src_list` varchar(600) NOT NULL COMMENT "参与渠道列表｜逗号分隔｜ 空：允许所有渠道 ｜ 1: android ｜ 2: ios ｜ 3：h5（暂无）",
  `pre_type` tinyint(4) NOT NULL DEFAULT "0" COMMENT "预告类型｜ 0:不进行预告 ｜ 1:创建即进行预告 ｜2: 提前预告。",
  `pre_time` int(11) NOT NULL DEFAULT "0" COMMENT "提前预告的时间，单位秒。与 pre_type 字段对应",
  `is_online` tinyint(4) NOT NULL DEFAULT "0" COMMENT "0: 下线 ｜ 1: 上线",
  `audit_state` tinyint(4) NOT NULL DEFAULT "0" COMMENT "审核状态：0：待提交；1：审核通过 2：等待一审；3：等待二审；-1:已驳回；",
  `active_type` tinyint(4) NOT NULL DEFAULT "0" COMMENT "活动类型|0: 限时抢购 | 1:年货节活动 | 10：员工内部活动",
  `can_use_coupon` tinyint(4) NOT NULL DEFAULT "0" COMMENT "是否允许使用优惠券|0：不允许使用优惠券 |1：允许使用优惠券",
  `must_coupon_id` varchar(600) NOT NULL COMMENT "购买此商品必须使用的优惠券id,仅当 can_use_coupon = 1 时必须",
  `label_id` int(11) NOT NULL DEFAULT "0" COMMENT "标签ID，关联sys_goods_label表",
  `act_id` bigint(20) NOT NULL DEFAULT "0" COMMENT "营销活动管理id",
  `dont_show_banner` tinyint(4) NOT NULL DEFAULT "0" COMMENT "0：展示在首页banner|1：不展示在首页banner",
  `create_time` datetime NULL COMMENT "创建时间",
  `update_time` datetime NULL COMMENT "更新时间",
  `department_id` varchar(300) NOT NULL COMMENT "所属部门，逗号数字隔开",
  `card_id` int(11) NOT NULL DEFAULT "0" COMMENT "资格卡ID",
  `mutex_active` varchar(300) NOT NULL COMMENT "排除的活动类型, 逗号分割 0: 秒杀 1: 促销直降 2: 满减 3: 支付有礼",
  `act_user` int(11) NOT NULL DEFAULT "0" COMMENT "店铺ID | 0:平台",
  `editor` varchar(765) NOT NULL COMMENT "多个用逗号隔开",
  `act_tag` int(11) NOT NULL DEFAULT "0" COMMENT "活动标签",
  `lock_stock` tinyint(4) NOT NULL DEFAULT "0" COMMENT "锁定商品活动库存，0 未锁定 1 锁定",
  `show_mgtv` tinyint(4) NOT NULL DEFAULT "0" COMMENT "小芒团团tv展示开关",
  `show_image` varchar(765) NOT NULL COMMENT "小芒团团缩略图",
  `send_prize` tinyint(4) NOT NULL DEFAULT "0" COMMENT "小芒团团活动结束发奖标记",
  `active_desc` varchar(1048576) NULL COMMENT "活动描述",
  `other_info` varchar(196605) NULL COMMENT "其他配置信息，json",
  `balance_is_active` tinyint(4) NOT NULL DEFAULT "1" COMMENT "是否开启尾款支付 0-否 1-是",
  `pay_begin_time` datetime NULL COMMENT "支付尾款开始时间",
  `pay_end_time` datetime NULL COMMENT "支付尾款结束时间",
  `activity_status` int(11) NOT NULL DEFAULT "0" COMMENT "营销活动状态 1:活动结算结束",
  `origin_ts` datetime NULL COMMENT "数据接入时间",
  `sync_delay_time` bigint(20) NULL COMMENT "延迟时间"
) ENGINE=OLAP
  PRIMARY KEY(`id`)
  COMMENT "OLAP"
  DISTRIBUTED BY HASH(`id`) BUCKETS 10
  PROPERTIES (
    "compression" = "ZSTD",
    "datacache.enable" = "true",
    "enable_async_write_back" = "false",
    "enable_persistent_index" = "true",
    "persistent_index_type" = "LOCAL",
    "replication_num" = "3",
    "storage_volume" = "builtin_storage_volume"
  );


CREATE TABLE `active_goods` (
  `id` bigint(20) NOT NULL COMMENT "唯一主键",
  `active_id` int(11) NOT NULL DEFAULT "0" COMMENT "活动id",
  `sku_id` int(11) NOT NULL DEFAULT "0" COMMENT "sku_id",
  `goods_id` int(11) NOT NULL DEFAULT "0" COMMENT "参加活动的商品id",
  `min_price` int(11) NOT NULL DEFAULT "0" COMMENT "全网最低价",
  `cut_price` int(11) NOT NULL DEFAULT "0" COMMENT "抢购价 | 必填",
  `cost_price` int(11) NOT NULL DEFAULT "0" COMMENT "成本价，分为单位，为0表示没有设置成本价",
  `limit_price` int(11) NOT NULL DEFAULT "0" COMMENT "品牌限价",
  `goods_info_id` int(11) NOT NULL DEFAULT "0" COMMENT "active_goods_info表主键id",
  `store_type` int(11) NOT NULL DEFAULT "0" COMMENT "库存类型｜ 0: 无库存限制 ｜ 1：限制活动中库存总量 ｜ 2: 限制每天库存总数",
  `store_count` int(11) NOT NULL DEFAULT "0" COMMENT "具体的库存数值，对应 store_type",
  `buy_limit_type` int(11) NOT NULL DEFAULT "0" COMMENT "限购类型 ｜ 0: 不限购 ｜ 1: 每人限购多少件",
  `buy_limit_count` int(11) NOT NULL DEFAULT "0" COMMENT "具体限购的数值，对应。buy_limit_type",
  `left_store` int(11) NOT NULL DEFAULT "0" COMMENT "剩余库存数",
  `sort` int(11) NOT NULL DEFAULT "0" COMMENT "排序字段，从大到小排序",
  `show_name` varchar(384) NOT NULL COMMENT "商品别名",
  `rc_str` varchar(765) NOT NULL COMMENT "导购语",
  `audit_status` tinyint(4) NOT NULL DEFAULT "1" COMMENT "审核状态，0 待审核， -1 审核不通过， 1审核通过 -2取消",
  `create_time` datetime NULL COMMENT "创建时间",
  `update_time` datetime NULL COMMENT "更新时间",
  `limit_level` int(11) NOT NULL DEFAULT "0" COMMENT "0：sku限购，1：spu限购",
  `discount_percent` bigint(20) NOT NULL DEFAULT "100" COMMENT "平台营销费承担比例%,默认100",
  `other_info` varchar(196605) NULL COMMENT "其他配置信息，json",
  `is_gifts` tinyint(4) NOT NULL DEFAULT "0" COMMENT "是否是活动赠品 0: 主品 1: 赠品",
  `gifts_prob` tinyint(4) NOT NULL DEFAULT "0" COMMENT "活动赠品概率等级，L1 ~ L5",
  `deposit_price` int(11) NOT NULL DEFAULT "0" COMMENT "定金金额（分）",
  `deduct_amount` int(11) NOT NULL DEFAULT "0" COMMENT "定金抵扣金额(分)",
  `rule_info` varchar(1500) NOT NULL COMMENT "营销活动规则",
  `origin_ts` datetime NULL COMMENT "数据接入时间",
  `sync_delay_time` bigint(20) NULL COMMENT "延迟时间"
) ENGINE=OLAP
  PRIMARY KEY(`id`)
  COMMENT "OLAP"
  DISTRIBUTED BY HASH(`id`)
  PROPERTIES (
    "compression" = "ZSTD",
    "datacache.enable" = "true",
    "enable_async_write_back" = "false",
    "enable_persistent_index" = "true",
    "persistent_index_type" = "LOCAL",
    "replication_num" = "1",
    "storage_volume" = "builtin_storage_volume"
  );


CREATE TABLE `active_goods_type12` (
  `id` bigint(20) NOT NULL COMMENT "唯一主键",
  `active_id` int(11) NOT NULL DEFAULT "0" COMMENT "活动id",
  `sku_id` int(11) NOT NULL DEFAULT "0" COMMENT "sku_id",
  `goods_id` int(11) NOT NULL DEFAULT "0" COMMENT "参加活动的商品id",
  `min_price` int(11) NOT NULL DEFAULT "0" COMMENT "全网最低价",
  `cut_price` int(11) NOT NULL DEFAULT "0" COMMENT "抢购价 | 必填",
  `cost_price` int(11) NOT NULL DEFAULT "0" COMMENT "成本价，分为单位，为0表示没有设置成本价",
  `limit_price` int(11) NOT NULL DEFAULT "0" COMMENT "品牌限价",
  `goods_info_id` int(11) NOT NULL DEFAULT "0" COMMENT "active_goods_info表主键id",
  `store_type` int(11) NOT NULL DEFAULT "0" COMMENT "库存类型｜ 0: 无库存限制 ｜ 1：限制活动中库存总量 ｜ 2: 限制每天库存总数",
  `store_count` int(11) NOT NULL DEFAULT "0" COMMENT "具体的库存数值，对应 store_type",
  `buy_limit_type` int(11) NOT NULL DEFAULT "0" COMMENT "限购类型 ｜ 0: 不限购 ｜ 1: 每人限购多少件",
  `buy_limit_count` int(11) NOT NULL DEFAULT "0" COMMENT "具体限购的数值，对应。buy_limit_type",
  `left_store` int(11) NOT NULL DEFAULT "0" COMMENT "剩余库存数",
  `sort` int(11) NOT NULL DEFAULT "0" COMMENT "排序字段，从大到小排序",
  `show_name` varchar(384) NOT NULL COMMENT "商品别名",
  `rc_str` varchar(765) NOT NULL COMMENT "导购语",
  `audit_status` tinyint(4) NOT NULL DEFAULT "1" COMMENT "审核状态，0 待审核， -1 审核不通过， 1审核通过 -2取消",
  `create_time` datetime NULL COMMENT "创建时间",
  `update_time` datetime NULL COMMENT "更新时间",
  `limit_level` int(11) NOT NULL DEFAULT "0" COMMENT "0：sku限购，1：spu限购",
  `discount_percent` bigint(20) NOT NULL DEFAULT "100" COMMENT "平台营销费承担比例%,默认100",
  `other_info` varchar(196605) NULL COMMENT "其他配置信息，json",
  `is_gifts` tinyint(4) NOT NULL DEFAULT "0" COMMENT "是否是活动赠品 0: 主品 1: 赠品",
  `gifts_prob` tinyint(4) NOT NULL DEFAULT "0" COMMENT "活动赠品概率等级，L1 ~ L5",
  `deposit_price` int(11) NOT NULL DEFAULT "0" COMMENT "定金金额（分）",
  `deduct_amount` int(11) NOT NULL DEFAULT "0" COMMENT "定金抵扣金额(分)",
  `rule_info` varchar(1500) NOT NULL COMMENT "营销活动规则",
  `origin_ts` datetime NULL COMMENT "数据接入时间",
  `sync_delay_time` bigint(20) NULL COMMENT "延迟时间"
) ENGINE=OLAP
  PRIMARY KEY(`id`)
  COMMENT "OLAP"
  DISTRIBUTED BY HASH(`id`) BUCKETS 10
  PROPERTIES (
    "compression" = "ZSTD",
    "datacache.enable" = "true",
    "enable_async_write_back" = "false",
    "enable_persistent_index" = "true",
    "persistent_index_type" = "LOCAL",
    "replication_num" = "3",
    "storage_volume" = "builtin_storage_volume"
  );


CREATE TABLE `goods_order_market` (
  `log_id` varchar(128) NOT NULL COMMENT "自增id",
  `order_id` varchar(128) NOT NULL DEFAULT "0" COMMENT "订单号id",
  `forder_id` varchar(128) NOT NULL DEFAULT "0" COMMENT "父订单id",
  `store_id` bigint(20) NOT NULL DEFAULT "0" COMMENT "店铺id",
  `market_type` int(11) NOT NULL DEFAULT "0" COMMENT "营销工具类别 1-优惠券 2-满立减 3-限时抢购 4-促销直降 5-营销活动",
  `sku_id` bigint(20) NOT NULL DEFAULT "0" COMMENT "商品sku_id",
  `tools_id` varchar(128) NOT NULL DEFAULT "0" COMMENT "营销工具的id,对应营销工具类别 如:优惠券id、满立减活动id、限时打折id、营销活动id",
  `tools_name` varchar(96) NOT NULL COMMENT "营销工具名称,对应营销工具id 如:优惠券名称、满立减活动名称、限时打折名称、营销活动名称",
  `use_amount` int(11) NOT NULL DEFAULT "0" COMMENT "营销工具抵扣的实际金额",
  `platform` tinyint(4) NOT NULL DEFAULT "0" COMMENT "0: 平台承担 1: 商家承担",
  `act_id` bigint(20) NOT NULL DEFAULT "0" COMMENT "营销活动管理id",
  `use_time` datetime NULL COMMENT "使用时间",
  `update_time` datetime NULL COMMENT "更新时间",
  `origin_ts` datetime NULL COMMENT "数据接入时间",
  `sync_delay_time` bigint(20) NULL COMMENT "延迟时间"
) ENGINE=OLAP
  PRIMARY KEY(`log_id`)
  COMMENT "OLAP"
  DISTRIBUTED BY HASH(`log_id`)
  PROPERTIES (
    "compression" = "ZSTD",
    "datacache.enable" = "true",
    "enable_async_write_back" = "false",
    "enable_persistent_index" = "true",
    "persistent_index_type" = "LOCAL",
    "replication_num" = "1",
    "storage_volume" = "builtin_storage_volume"
  );


CREATE TABLE `full_cut_active` (
  `id` bigint(20) NOT NULL COMMENT "满立减活动ID",
  `active_name` varchar(765) NOT NULL COMMENT "活动名称",
  `active_desc` varchar(765) NOT NULL COMMENT "广告语 描述",
  `begin_time` datetime NULL COMMENT "活动开始时间",
  `end_time` datetime NULL COMMENT "活动结束时间",
  `is_online` tinyint(4) NOT NULL DEFAULT "0" COMMENT "是否上线 0: 否 1: 是",
  `active_type` tinyint(4) NOT NULL DEFAULT "0" COMMENT "活动子类型 0: 满减 1: 满赠 2: 满减赠 3: ：满赠实物 4: 满赠实物-单品&套装",
  `active_tag` tinyint(4) NOT NULL DEFAULT "0" COMMENT "满减tag类型 0: 满减 1: 跨店满减",
  `rule_type` tinyint(4) NOT NULL DEFAULT "0" COMMENT "满减优惠方式(0: 金额满减满X减X 1: 件数满减满N件减X 2: 件数打折满N件X折 3: N件X元 4:金额满赠 5:件数满赠)",
  `max_cut` int(11) NOT NULL DEFAULT "0" COMMENT "最大优惠金额(0: 未配置)",
  `is_linear` tinyint(4) NOT NULL DEFAULT "0" COMMENT "是否线性递增(0: 关闭 1: 开启)",
  `rule_detail` varchar(196605) NULL COMMENT "规则详情[{"full": 门槛 金额/件数, "cut": 减免金额/折扣值/指定金额, "min_pay": 最小支付金额(0: 未配置)}]}",
  `full_gift_detail` varchar(196605) NULL COMMENT "满赠配置信息",
  `act_id` int(11) NOT NULL DEFAULT "0" COMMENT "营销活动管理id",
  `department_id` varchar(300) NOT NULL COMMENT "所属部门，逗号数字隔开",
  `audit_state` tinyint(4) NOT NULL DEFAULT "0" COMMENT "审核状态：0：未审核；1：审核通过 2：审核中；-1:已驳回；",
  `audit_reason` varchar(765) NOT NULL COMMENT "审核原因",
  `create_time` datetime NULL COMMENT "创建时间",
  `update_time` datetime NULL COMMENT "更新时间",
  `editor` varchar(765) NOT NULL COMMENT "多个用逗号隔开",
  `other_info` varchar(196605) NULL COMMENT "其他配置信息，json",
  `origin_ts` datetime NULL COMMENT "数据接入时间",
  `sync_delay_time` bigint(20) NULL COMMENT "延迟时间"
) ENGINE=OLAP
  PRIMARY KEY(`id`)
  COMMENT "OLAP"
  DISTRIBUTED BY HASH(`id`) BUCKETS 10
  PROPERTIES (
    "compression" = "ZSTD",
    "datacache.enable" = "true",
    "enable_async_write_back" = "false",
    "enable_persistent_index" = "true",
    "persistent_index_type" = "LOCAL",
    "replication_num" = "3",
    "storage_volume" = "builtin_storage_volume"
  );


CREATE TABLE `full_cut_ref_goods` (
  `id` bigint(20) NOT NULL COMMENT "自增id",
  `goods_id` bigint(20) NOT NULL DEFAULT "0" COMMENT "商品id",
  `active_id` bigint(20) NOT NULL DEFAULT "0" COMMENT "满立减活动id",
  `flag` tinyint(4) NOT NULL DEFAULT "0" COMMENT "0: 正常 1: 删除",
  `create_time` datetime NULL COMMENT "创建时间",
  `update_time` datetime NULL COMMENT "修改时间",
  `buy_limit_type` int(11) NOT NULL DEFAULT "0" COMMENT "限购类型 ｜ 0: 不限购 ｜ 1: 每人限购多少件｜2:每单限购多少件",
  `buy_limit_count` int(11) NOT NULL DEFAULT "0" COMMENT "具体限购的数值，对应buy_limit_type",
  `discount_percent` bigint(20) NOT NULL DEFAULT "100" COMMENT "平台营销费承担比例%,默认100",
  `weight` int(11) NOT NULL DEFAULT "0" COMMENT "权重，0表示没有权重",
  `origin_ts` datetime NULL COMMENT "数据接入时间",
  `sync_delay_time` bigint(20) NULL COMMENT "延迟时间"
) ENGINE=OLAP
  PRIMARY KEY(`id`)
  COMMENT "OLAP"
  DISTRIBUTED BY HASH(`id`)
  PROPERTIES (
    "compression" = "ZSTD",
    "datacache.enable" = "true",
    "enable_async_write_back" = "false",
    "enable_persistent_index" = "true",
    "persistent_index_type" = "LOCAL",
    "replication_num" = "1",
    "storage_volume" = "builtin_storage_volume"
  );

```
