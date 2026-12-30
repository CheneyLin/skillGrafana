
# 主要功能

## 数据结构

### 活动相关表

| Schema | Table | Description |
|--------|-------|-------------|
| mgeact | active_duipeng_activity | 啪嗒碰活动表 |
| mgeact | active_duipeng_goods | 啪嗒碰活动奖品池商品表 |
| mgeact | active_duipeng_order | 啪嗒碰活动购买记录表 |
| mgeact | active_duipeng_record | 啪嗒碰活动对局奖品明细表 |
| mgeact | active_locker | 抽赠玩法寄存柜 |
| mgeact | active_post | 抽赠玩法寄存柜邮寄记录主表 |
| mgeact | active_post_item | 抽赠玩法寄存柜邮寄记录明细表 |	


### 商城相关表

该表是专门用于记录抽赠类（type=12）营销活动商品的独立表，从架构设计层面，属于抽赠玩法的活动关联表

mgecom	active_goods_type12	抽赠玩法专用商品（奖品）表	

### 其他

#### 商品类型ID：127

#### 虚拟商品订单： 

 1. goods_order.order_type = 127
 2. transfrom = pair_matching
 3. goods_order.order_active_type = 0

#### 实物商品订单：

 1. goods_order.order_type = 0
 2. goods_order.transfrom = pair_matching_post
 3. goods_order.order_active_type = 16 // 营销工具类型：抽赠商品


## 同步规则

### T+1 同步以下表

 * mgeact.active_duipeng_activity
 * mgecom.active_goods_type12

### 实时同步以下表

 * mgeact.active_duipeng_goods
 * mgeact.active_duipeng_order
 * mgeact.active_duipeng_record
 * mgeact.active_locker
 * mgeact.active_post
 * mgeact.active_post_item


## SQL

### mgeact

```SQL
CREATE TABLE `active_duipeng_activity` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT COMMENT '活动ID',
  `title` varchar(256) NOT NULL DEFAULT '' COMMENT '活动标题',
  `start_time` datetime NOT NULL DEFAULT '1970-01-01 00:00:00' COMMENT '活动开始时间',
  `end_time` datetime NOT NULL DEFAULT '1970-01-01 00:00:00' COMMENT '活动结束时间',
  `relate_active_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '关联营销活动ID（抽赠商品营销工具配置ID）',
  `relate_goods_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '关联虚拟商品ID（购买对局机会的唯一商品，保存后不可变）',
  `department_id` varchar(100) NOT NULL DEFAULT '' COMMENT '所属部门，逗号数字隔开',
  `total_inventory` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '总对局机会/奖品总数',
  `sales_amount` int(11) NOT NULL DEFAULT '0' COMMENT '已售对局数',
  `post_end_in` int(10) NOT NULL DEFAULT '0' COMMENT '邮寄截止于，获得后N天内',
  `limit_count` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '单人限购数量,0-不限制',
  `end_mode` tinyint(4) NOT NULL DEFAULT '0' COMMENT '结束模式:0-库存售罄结束,1-固定时间结束',
  `rules` text DEFAULT NULL COMMENT '活动规则',
  `introduction` text DEFAULT NULL COMMENT '活动详情/玩法说明',
  `other_info` json DEFAULT NULL COMMENT '扩展信息',
  `sort` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '排序值,数字越小越靠前',
  `xa_audit_status` int(11) NOT NULL DEFAULT '0' COMMENT '信安审核状态:0-待提交,1-待审核,2-通过,3-不通过',
  `xa_audit_reason` varchar(255) NOT NULL DEFAULT '' COMMENT '信安审核原因',
  `audit_status` int(11) NOT NULL DEFAULT '0' COMMENT '活动审核状态:0-待提交,1-待一审,2-待二审,3-通过,4-不通过',
  `audit_reason` varchar(255) NOT NULL DEFAULT '' COMMENT '活动审核原因',
  `state` tinyint(4) NOT NULL DEFAULT '0' COMMENT '状态:0-下线,1-上线',
  `reward_status` tinyint(4) NOT NULL DEFAULT '0' COMMENT '奖励发放状态：0-未发放、1-已发放',
  `reward_uuid` varchar(32) NOT NULL DEFAULT '' COMMENT '中奖用户UUID',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`) /*T![clustered_index] CLUSTERED */,
  KEY `idx_state` (`state`),
  KEY `idx_departmentid` (`department_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin AUTO_INCREMENT=90002 COMMENT='对对碰活动表';
CREATE TABLE `active_duipeng_goods` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT COMMENT 'id',
  `act_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '活动ID',
  `reward_type` tinyint(4) NOT NULL DEFAULT '0' COMMENT '奖品类型:0-普通奖品,1-额外赏(数量固定1)',
  `goods_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '商品ID',
  `goods_name` varchar(255) NOT NULL DEFAULT '' COMMENT '商品名称',
  `sku_ids` varchar(2000) NOT NULL DEFAULT '' COMMENT '参与活动的sku范围,英文逗号分隔',
  `cost_price` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '成本价(分)',
  `total_inventory` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '奖品数量(SPU级,所有选中SKU共用库存池)',
  `sales_amount` int(11) NOT NULL DEFAULT '0' COMMENT '已发出数量',
  `win_count` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '几碰获得(档位,0碰~n碰),不可重复不可断档',
  `state` tinyint(4) NOT NULL DEFAULT '0' COMMENT '状态:0-下架,1-上架',
  `is_delete` tinyint(4) NOT NULL DEFAULT '0' COMMENT '是否删除:0-否,1-是',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`) /*T![clustered_index] CLUSTERED */,
  UNIQUE KEY `uniq_actid_rewardtype_goodsid` (`act_id`,`reward_type`,`goods_id`),
  KEY `idx_actid_isdelete_rewardtype_wincount` (`act_id`,`is_delete`,`reward_type`,`win_count`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin AUTO_INCREMENT=90002 COMMENT='对对碰活动奖品池商品表';
CREATE TABLE `active_duipeng_order` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT COMMENT 'id',
  `uuid` varchar(32) NOT NULL DEFAULT '' COMMENT '用户UUID',
  `act_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '活动ID',
  `forder_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '父订单id(虚拟商品父订单)',
  `order_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '子订单id(虚拟商品对局订单)',
  `goods_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '虚拟商品ID',
  `sku_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '虚拟商品skuID',
  `buy_count` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '购买数量',
  `draw_count` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '抽奖数量',
  `refund_count` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '退款数量',
  `left_count` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '剩余数量',
  `ostatus` tinyint(4) NOT NULL DEFAULT '0' COMMENT '订单状态:0-待支付,1-已支付,-1-已取消',
  `expire_at` datetime NOT NULL DEFAULT '1970-01-01 00:00:00' COMMENT '过期时间',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`) /*T![clustered_index] CLUSTERED */,
  UNIQUE KEY `uniq_orderid` (`order_id`),
  KEY `idx_uuid_actid_ostatus_expireat_leftcount` (`uuid`,`act_id`,`ostatus`,`expire_at`,`left_count`),
  KEY `idx_expireat_leftcount` (`ostatus`,`expire_at`,`left_count`),
  KEY `idx_actid_ostatus_leftcount_expireat` (`act_id`,`ostatus`,`left_count`,`expire_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin AUTO_INCREMENT=90002 COMMENT='对对碰购买记录表';
CREATE TABLE `active_duipeng_record` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT COMMENT 'id',
  `uuid` varchar(32) NOT NULL DEFAULT '' COMMENT '用户UUID',
  `act_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '活动ID',
  `locker_type` tinyint(4) unsigned NOT NULL DEFAULT '0' COMMENT '寄存类型:0-普通奖品,1-额外赏',
  `goods_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '商品ID',
  `forder_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '父订单id(虚拟商品父订单)',
  `order_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '子订单id(虚拟商品子订单)',
  `wish_face` tinyint(4) NOT NULL DEFAULT '0' COMMENT '许愿卡面(1~9,0-未许愿)',
  `win_count` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '本局碰数',
  `ticket_count` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '本局获得抽奖券数(基础1,暴击+1)',
  `is_trial` tinyint(4) NOT NULL DEFAULT '0' COMMENT '是否试玩:0-正式,1-试玩(试玩不累计抽奖券/不入寄存柜)',
  `is_popup` tinyint(4) NOT NULL DEFAULT '0' COMMENT '是否弹窗展示：0否1是',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`) /*T![clustered_index] CLUSTERED */,
  KEY `idx_actid_istrial` (`act_id`,`is_trial`),
  KEY `idx_uuid_actid_istrial_ispopup` (`uuid`,`act_id`,`is_trial`,`is_popup`),
  KEY `idx_istrial_goodsid_id` (`is_trial`,`goods_id`,`id`),
  KEY `idx_actid_istrial_uuid_ticket` (`act_id`,`is_trial`,`uuid`,`ticket_count`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin AUTO_INCREMENT=90002 COMMENT='对对碰对局奖品明细表';
CREATE TABLE `active_locker` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT COMMENT 'id',
  `uuid` varchar(32) NOT NULL DEFAULT '' COMMENT '用户UUID',
  `act_from` varchar(50) NOT NULL DEFAULT '' COMMENT '来源活动(对对碰duipeng)',
  `act_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '来源活动ID',
  `forder_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '父订单id(虚拟商品父订单)',
  `order_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '子订单id(虚拟商品子订单)',
  `goods_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '商品ID',
  `locker_type` tinyint(4) unsigned NOT NULL DEFAULT '0' COMMENT '寄存类型:0-普通奖品,1-额外赏',
  `post_state` tinyint(4) NOT NULL DEFAULT '0' COMMENT '邮寄状态:0-未邮寄,1-已邮寄,2-不可邮寄',
  `post_end_time` datetime NOT NULL DEFAULT '1970-01-01 00:00:00' COMMENT '邮寄截止时间',
  `post_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '邮寄记录id',
  `post_order_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '邮寄订单id',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`) /*T![clustered_index] CLUSTERED */,
  KEY `idx_uuid_actfrom_poststate_postend` (`uuid`,`act_from`,`post_state`,`post_end_time`),
  KEY `idx_postid` (`post_id`),
  KEY `idx_postorderid_poststate` (`post_order_id`,`post_state`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin AUTO_INCREMENT=90002 COMMENT='寄存柜明细表';
CREATE TABLE `active_post` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT COMMENT 'id',
  `parent_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '父级ID,应对商城系统拆单',
  `uuid` varchar(32) NOT NULL DEFAULT '' COMMENT '用户UUID',
  `forder_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '商城父订单id',
  `order_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '商城子订单id(邮寄实物订单)',
  `ostatus` tinyint(2) NOT NULL DEFAULT '0' COMMENT '订单状态:-1-已取消,0-待支付,1-待发货',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`) /*T![clustered_index] CLUSTERED */,
  UNIQUE KEY `uniq_orderid` (`order_id`),
  KEY `idx_forder_id` (`forder_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin AUTO_INCREMENT=90002 COMMENT='寄存柜邮寄记录主表';
CREATE TABLE `active_post_item` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT COMMENT 'id',
  `uuid` varchar(32) NOT NULL DEFAULT '' COMMENT '用户UUID',
  `act_from` varchar(50) NOT NULL DEFAULT '' COMMENT '来源活动(对对碰duipeng)',
  `act_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '来源活动ID',
  `post_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '邮寄记录主表id',
  `goods_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '商品ID',
  `sku_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT 'skuID',
  `order_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '商城子订单id',
  `post_amount` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '邮寄数量',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`) /*T![clustered_index] CLUSTERED */,
  KEY `idx_postid_skuid` (`post_id`,`sku_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin AUTO_INCREMENT=90002 COMMENT='寄存柜邮寄记录明细表';
active_user_agreement


```
### mgecom

```SQL

CREATE TABLE `active_goods_type12` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT COMMENT '唯一主键',
  `active_id` int(11) NOT NULL DEFAULT '0' COMMENT '活动id',
  `sku_id` int(11) NOT NULL DEFAULT '0' COMMENT 'sku_id',
  `goods_id` int(11) NOT NULL DEFAULT '0' COMMENT '参加活动的商品id',
  `min_price` int(11) NOT NULL DEFAULT '0' COMMENT '全网最低价',
  `cut_price` int(11) NOT NULL DEFAULT '0' COMMENT '抢购价 | 必填',
  `cost_price` int(11) NOT NULL DEFAULT '0' COMMENT '成本价，分为单位，为0表示没有设置成本价',
  `limit_price` int(11) NOT NULL DEFAULT '0' COMMENT '品牌限价',
  `goods_info_id` int(11) NOT NULL DEFAULT '0' COMMENT 'active_goods_info表主键id',
  `store_type` int(11) NOT NULL DEFAULT '0' COMMENT '库存类型｜ 0: 无库存限制 ｜ 1：限制活动中库存总量 ｜ 2: 限制每天库存总数',
  `store_count` int(11) NOT NULL DEFAULT '0' COMMENT '具体的库存数值，对应 store_type',
  `buy_limit_type` int(11) NOT NULL DEFAULT '0' COMMENT '限购类型 ｜ 0: 不限购 ｜ 1: 每人限购多少件',
  `buy_limit_count` int(11) NOT NULL DEFAULT '0' COMMENT '具体限购的数值，对应。buy_limit_type',
  `left_store` int(11) NOT NULL DEFAULT '0' COMMENT '剩余库存数',
  `sort` int(11) NOT NULL DEFAULT '0' COMMENT '排序字段，从大到小排序',
  `show_name` varchar(128) NOT NULL DEFAULT '' COMMENT '商品别名',
  `rc_str` varchar(255) NOT NULL DEFAULT '' COMMENT '导购语',
  `audit_status` tinyint(1) NOT NULL DEFAULT '1' COMMENT '审核状态，0 待审核， -1 审核不通过， 1审核通过 -2取消',
  `create_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `update_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  `limit_level` int(11) NOT NULL DEFAULT '0' COMMENT '0：sku限购，1：spu限购',
  `discount_percent` int(4) unsigned NOT NULL DEFAULT '100' COMMENT '平台营销费承担比例%,默认100',
  `other_info` text DEFAULT NULL COMMENT '其他配置信息，json',
  `is_gifts` tinyint(4) NOT NULL DEFAULT '0' COMMENT '是否是活动赠品 0: 主品 1: 赠品',
  `gifts_prob` tinyint(4) NOT NULL DEFAULT '0' COMMENT '活动赠品概率等级，L1 ~ L5',
  `deposit_price` int(11) NOT NULL DEFAULT '0' COMMENT '定金金额（分）',
  `deduct_amount` int(11) NOT NULL DEFAULT '0' COMMENT '定金抵扣金额(分)',
  `rule_info` varchar(500) NOT NULL DEFAULT '' COMMENT '营销活动规则',
  PRIMARY KEY (`id`) /*T![clustered_index] CLUSTERED */,
  KEY `idx_goods_id` (`goods_id`),
  KEY `idx_activeid` (`active_id`),
  KEY `idx_info_id` (`goods_info_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin AUTO_INCREMENT=1960000 COMMENT='活动商品表';
```