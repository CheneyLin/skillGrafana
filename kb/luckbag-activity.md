
# 主要功能

## 数据结构

### 活动相关表

| Schema | Table | Description |
|--------|-------|-------------|
| mgeact | lucky_bag_activity | 活动表 |
| mgeact | lucky_bag_activity_goods | 活动配置奖品商品明细表 |
| mgeact | lucky_bag_activity_reward | 活动配置终赏商品明细表 |
| mgeact | lucky_bag_order | 活动订单表 |
| mgeact | lucky_bag_order_item | 活动订单奖品明细表 |
| mgeact | lucky_bag_post_locker | 寄存柜明细表 1.0专用 已弃用 |
| mgeact | lucky_bag_post_order | 邮寄订单表 |
| mgeact | lucky_bag_post_order_item | 邮寄订单表明细表 |
| mgeact | lucky_bag_activity_round | 活动轮次表 |
| mgeact | lucky_bag_activity_round_bag | 活动轮次福袋配置明细表 |
| mgeact | lucky_bag_activity_round_sales | 活动轮次福袋销售明细表 |
| mgeact | lucky_bag_user_agreement | 活动规则文本表 |


### 营销相关表

| Schema | Table | Description |
|--------|-------|-------------|
| mg_ecom | active_info | 营销活动信息表,旧有 | 
| mg_ecom | active_goods_type12 | 抽赠商品营销活动配置商品明细表,新增，与active_goods隔离，实现奖品商品营销活动隔离 |

## 同步规则

### T+1 同步以下表

 * mgeact.lucky_bag_activity
 * mgeact.lucky_bag_activity_goods
 * mgeact.lucky_bag_activity_reward
 * mg_ecom.active_goods_type12

### 实时同步以下表

 * mgeact.lucky_bag_order
 * mgeact.lucky_bag_order_item
 * mgeact.lucky_bag_post_order
 * mgeact.lucky_bag_post_order_item


## SQL

### mgeact

```SQL
CREATE TABLE `lucky_bag_activity` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT COMMENT 'id',
  `title` varchar(256) NOT NULL DEFAULT '' COMMENT '活动标题',
  `start_time` datetime NOT NULL DEFAULT '1970-01-01 00:00:00' COMMENT '活动开始时间',
  `end_time` datetime NOT NULL DEFAULT '1970-01-01 00:00:00' COMMENT '活动结束时间',
  `relate_active_id` varchar(1000) NOT NULL DEFAULT '' COMMENT '关联营销活动ID',
  `relate_goods_id` varchar(1000) NOT NULL DEFAULT '' COMMENT '关联商品ID',
  `reward_goods_id` varchar(1000) NOT NULL DEFAULT '' COMMENT '终抽赠礼商品ID',
  `department_id` varchar(100) NOT NULL DEFAULT '' COMMENT '所属部门，逗号数字隔开',
  `round_number` int(10) unsigned NOT NULL DEFAULT '1' COMMENT '当前期号',
  `round_total` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '总期数',
  `round_start_type` tinyint(4) NOT NULL DEFAULT '0' COMMENT '下一期开始方式：0-售罄自动开起、1-固定时间开启，默认0',
  `post_end_in` int(10) NOT NULL DEFAULT '0' COMMENT '邮寄截止于，默认获得后N天内',
  `other_info` json DEFAULT NULL COMMENT '扩展信息',
  `rules` text DEFAULT NULL COMMENT '活动规则',
  `introduction` text DEFAULT NULL COMMENT '活动详情',
  `sort` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '排序值',
  `xa_audit_status` int(11) NOT NULL DEFAULT '0' COMMENT '信安审核状态',
  `xa_audit_reason` varchar(255) NOT NULL DEFAULT '' COMMENT '信安审核原因',
  `audit_status` int(11) NOT NULL DEFAULT '0' COMMENT '活动审核状态',
  `audit_reason` varchar(255) NOT NULL DEFAULT '' COMMENT '活动审核原因',
  `is_list_hidden` tinyint(4) NOT NULL DEFAULT '0' COMMENT '列表页是否隐藏，0：否，1：是，默认0',
  `state` tinyint(4) NOT NULL DEFAULT '0' COMMENT '状态，0：下线，1：上线',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`) /*T![clustered_index] CLUSTERED */,
  KEY `idx_state_islisthidden` (`state`,`is_list_hidden`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin AUTO_INCREMENT=90002 COMMENT='福袋活动表';
CREATE TABLE `lucky_bag_activity_goods` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT COMMENT 'id',
  `act_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '活动ID',
  `goods_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '商品ID',
  `goods_name` varchar(255) NOT NULL DEFAULT '' COMMENT '商品名称',
  `sku_ids` varchar(2000) NOT NULL DEFAULT '' COMMENT 'sku范围，使用英文逗号分隔',
  `cost_price` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '成本价',
  `round_inventory` int(11) NOT NULL DEFAULT '0' COMMENT '每期库存',
  `total_inventory` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '总库存',
  `state` tinyint(4) NOT NULL DEFAULT '0' COMMENT '状态，0：下线，1：上线',
  `is_delete` tinyint(4) NOT NULL DEFAULT '0' COMMENT '是否删除：0否、1是',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`) /*T![clustered_index] CLUSTERED */,
  UNIQUE KEY `uniq_actid_goodsid` (`act_id`,`goods_id`),
  KEY `idx_actid_state_isdelete` (`act_id`,`state`,`is_delete`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin AUTO_INCREMENT=90002 COMMENT='福袋活动商品表';
CREATE TABLE `lucky_bag_activity_reward` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT COMMENT 'id',
  `act_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '活动ID',
  `goods_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '商品ID',
  `goods_name` varchar(255) NOT NULL DEFAULT '' COMMENT '商品名称',
  `sku_ids` varchar(2000) NOT NULL DEFAULT '' COMMENT 'sku范围，使用英文逗号分隔',
  `state` tinyint(4) NOT NULL DEFAULT '0' COMMENT '状态，0：下线，1：上线',
  `is_delete` tinyint(4) NOT NULL DEFAULT '0' COMMENT '是否删除：0否、1是',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`) /*T![clustered_index] CLUSTERED */,
  UNIQUE KEY `uniq_actid_goodsid` (`act_id`,`goods_id`),
  KEY `idx_actid_state_isdelete` (`act_id`,`state`,`is_delete`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin AUTO_INCREMENT=90002 COMMENT='福袋奖励商品表';
CREATE TABLE `lucky_bag_activity_round` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT COMMENT 'id',
  `act_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '活动ID',
  `round_number` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '期次号',
  `start_time` datetime NOT NULL DEFAULT '1970-01-01 00:00:00' COMMENT '活动开始时间',
  `end_time` datetime NOT NULL DEFAULT '1970-01-01 00:00:00' COMMENT '活动结束时间',
  `total_inventory` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '总库存',
  `sales_amount` int(11) NOT NULL DEFAULT '0' COMMENT '已售数量',
  `reward_status` tinyint(4) NOT NULL DEFAULT '0' COMMENT '奖励发放状态：0-未发放、1-已发放',
  `reward_order_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '奖励订单id',
  `state` tinyint(4) NOT NULL DEFAULT '0' COMMENT '状态，0：未开始，1：进行中，2：已结束',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`) /*T![clustered_index] CLUSTERED */,
  UNIQUE KEY `uniq_actid_roundnumber` (`act_id`,`round_number`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin AUTO_INCREMENT=90002 COMMENT='福袋活动期次表';
CREATE TABLE `lucky_bag_activity_round_bag` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT COMMENT 'id',
  `act_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '活动ID',
  `round_number` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '期次号',
  `goods_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '商品ID',
  `goods_sort` int(11) NOT NULL DEFAULT '0' COMMENT '商品排序',
  `sale_status` tinyint(4) NOT NULL DEFAULT '0' COMMENT '状态，0：未售出，1：已售出',
  `uuid` varchar(32) NOT NULL DEFAULT '' COMMENT '用户UUID',
  `forder_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '父订单id',
  `order_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '子订单id',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`) /*T![clustered_index] CLUSTERED */,
  KEY `idx_actid_roundnumber_salestatus` (`act_id`,`round_number`,`sale_status`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin AUTO_INCREMENT=90003 COMMENT='福袋活动期次福袋表';
CREATE TABLE `lucky_bag_activity_round_sales` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT COMMENT 'id',
  `act_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '活动ID',
  `round_number` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '期次号',
  `goods_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '商品ID',
  `total_inventory` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '总库存',
  `sales_amount` int(11) NOT NULL DEFAULT '0' COMMENT '已售数量',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`) /*T![clustered_index] CLUSTERED */,
  UNIQUE KEY `uniq_actid_roundnumber_goodsid` (`act_id`,`round_number`,`goods_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin AUTO_INCREMENT=90002 COMMENT='福袋活动期次销量表';
CREATE TABLE `lucky_bag_order` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT COMMENT 'id',
  `uuid` varchar(32) NOT NULL DEFAULT '0' COMMENT '用户UUID',
  `act_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '活动ID',
  `round_number` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '期次号',
  `forder_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '父订单id',
  `order_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '子订单id',
  `goods_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '商品ID',
  `sku_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT 'skuID',
  `order_time` datetime NOT NULL DEFAULT '2020-01-01 00:00:00' COMMENT '下单时间',
  `buy_count` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '购买数量',
  `pay_price` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '支付金额',
  `refund_count` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '退款数量',
  `ostatus` tinyint(2) NOT NULL DEFAULT '0' COMMENT '订单状态：0-待支付，1-已支付，-1-已取消',
  `draw_state` tinyint(4) NOT NULL DEFAULT '0' COMMENT '抽取状态：0-未开始、1-部分失败（需要用户选择处理方式）、2-已完成、-1-已取消',
  `draw_count` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '已抽取数量',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`) /*T![clustered_index] CLUSTERED */,
  UNIQUE KEY `uniq_orderid` (`order_id`),
  KEY `idx_actid_roundnumber` (`act_id`,`round_number`),
  KEY `idx_uuid_ostatus_orderid` (`uuid`,`ostatus`,`order_id`),
  KEY `idx_ostatus_drawstate_ordertime` (`ostatus`,`draw_state`,`order_time`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin AUTO_INCREMENT=90002 COMMENT='福袋订单表';
CREATE TABLE `lucky_bag_order_item` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT COMMENT 'id',
  `uuid` varchar(32) NOT NULL DEFAULT '0' COMMENT '用户UUID',
  `act_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '活动ID',
  `round_number` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '期次号',
  `bag_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '福袋ID',
  `final_bag_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '最终福袋ID',
  `draw_state` tinyint(4) NOT NULL DEFAULT '0' COMMENT '抽取状态：0-未抽取，1-成功，2-失败',
  `forder_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '父订单id',
  `order_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '子订单id',
  `goods_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '商品ID',
  `locker_type` tinyint(4) unsigned NOT NULL DEFAULT '0' COMMENT '寄存类型：0-普通订单、1-终抽赠礼',
  `post_state` tinyint(4) NOT NULL DEFAULT '0' COMMENT '邮寄状态：0-未邮寄，1-已邮寄，2-不可邮寄',
  `post_end_time` datetime NOT NULL DEFAULT '1970-01-01 00:00:00' COMMENT '邮寄截止时间',
  `post_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '邮寄记录id',
  `post_order_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '邮寄订单id',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`) /*T![clustered_index] CLUSTERED */,
  KEY `idx_orderid` (`order_id`),
  KEY `idx_actid_roundnumber_drawstate` (`act_id`,`round_number`,`draw_state`),
  KEY `idx_uuid_drawstate_poststate_postendtime` (`uuid`,`draw_state`,`post_state`,`post_end_time`),
  KEY `idx_postid_actid_goodsid_poststate` (`post_id`,`act_id`,`goods_id`,`post_state`),
  KEY `idx_postorderid_poststate` (`post_order_id`,`post_state`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin AUTO_INCREMENT=90002 COMMENT='福袋订单商品表';
CREATE TABLE `lucky_bag_post_order` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT COMMENT 'id',
  `parent_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '父级ID，应对商城系统拆单',
  `uuid` varchar(32) NOT NULL DEFAULT '0' COMMENT '用户UUID',
  `forder_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '父订单id',
  `order_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '子订单id',
  `ostatus` tinyint(2) NOT NULL DEFAULT '0' COMMENT '订单状态：-1：已取消、0-待支付，1-待发货',
  `relate_status` tinyint(2) NOT NULL DEFAULT '0' COMMENT '订单关联状态：0-否，1-是',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`) /*T![clustered_index] CLUSTERED */,
  UNIQUE KEY `uniq_orderid` (`order_id`),
  KEY `idx_uuid_ostatus` (`uuid`,`ostatus`),
  KEY `idx_parentid` (`parent_id`),
  KEY `idx_forder_id` (`forder_id`),
  KEY `idx_ostatus_relatestatus` (`ostatus`,`relate_status`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin AUTO_INCREMENT=90002 COMMENT='福袋邮寄记录表';
CREATE TABLE `lucky_bag_post_order_item` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT COMMENT 'id',
  `uuid` varchar(32) NOT NULL DEFAULT '0' COMMENT '用户UUID',
  `post_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '邮寄记录id',
  `act_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '活动ID',
  `goods_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '商品ID',
  `sku_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT 'skuID',
  `order_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '子订单id',
  `post_amount` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '邮寄数量',
  `locker_type` tinyint(4) unsigned NOT NULL DEFAULT '0' COMMENT '寄存类型：0-普通订单、1-终抽赠礼',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`) /*T![clustered_index] CLUSTERED */,
  KEY `idx_uuid` (`uuid`),
  KEY `idx_postid_actid_goodsid_skuid` (`post_id`,`act_id`,`goods_id`,`sku_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin AUTO_INCREMENT=90002 COMMENT='福袋邮寄记录明细表';
```