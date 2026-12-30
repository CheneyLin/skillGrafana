
# 主要功能

## 数据结构

### 活动相关表

| Schema | Table | Description |
|--------|-------|-------------|
| mgeact | popup_store_activity | 快闪店活动信息表 |
| mgeact | popup_store_order | 快闪店订单表 |
| mgeact | popup_store_order_goods | 快闪店订单商品明细表 |

## 同步规则

未同步数据仓库


## SQL

### mgeact

```SQL

CREATE TABLE `popup_store_activity` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT COMMENT 'id',
  `activity_name` varchar(100) NOT NULL DEFAULT '' COMMENT '活动名称',
  `start_at` datetime NOT NULL DEFAULT '1970-01-01 00:00:01' COMMENT '活动开始时间',
  `end_at` datetime NOT NULL DEFAULT '1970-01-01 00:00:01' COMMENT '活动结束时间',
  `goods_pool_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '商品池ID',
  `state` tinyint(3) NOT NULL DEFAULT '0' COMMENT '活动状态：0-停用、1-启用',
  `fx_channel_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '分销渠道ID',
  `creator_id` bigint(20) NOT NULL DEFAULT '0' COMMENT '创建者id',
  `participants` varchar(150) NOT NULL DEFAULT '' COMMENT '协作者id',
  `extra` text DEFAULT NULL COMMENT '扩展信息',
  `seq` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '排序值',
  `created_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `updated_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`) /*T![clustered_index] CLUSTERED */,
  KEY `idx_endat` (`end_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin AUTO_INCREMENT=60002 COMMENT='活动信息表';

CREATE TABLE `popup_store_order` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT COMMENT 'id',
  `aid` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '活动ID',
  `popup_order_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '快闪订单id',
  `uuid` varchar(32) NOT NULL DEFAULT '' COMMENT '用户UUID',
  `consignee` varchar(255) NOT NULL DEFAULT '' COMMENT '收货人姓名',
  `province` varchar(16) NOT NULL DEFAULT '' COMMENT '省份',
  `city` varchar(16) NOT NULL DEFAULT '' COMMENT '城市',
  `district` varchar(16) NOT NULL DEFAULT '' COMMENT '区县',
  `street` varchar(20) NOT NULL DEFAULT '' COMMENT '街道',
  `address` varchar(255) NOT NULL DEFAULT '' COMMENT '详细地址',
  `mobile` varchar(255) NOT NULL DEFAULT '' COMMENT '手机号码',
  `receipt_number` varchar(64) NOT NULL DEFAULT '' COMMENT '付款小票编号',
  `receipt_images` varchar(1000) NOT NULL DEFAULT '' COMMENT '付款小票图片',
  `goods_fee` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '商品总额',
  `shipping_fee` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '运费',
  `pay_fee` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '实付金额',
  `add_type` tinyint(3) NOT NULL DEFAULT '0' COMMENT '添加类型：0-前端用户提交、1-后台批量导入',
  `remark` varchar(255) NOT NULL DEFAULT '' COMMENT '备注',
  `audit_status` tinyint(2) NOT NULL DEFAULT '0' COMMENT '审核状态：-2待处理、-1待补全、0-待审核，1-已通过，2-已驳回',
  `auditor_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '当前审核用户id',
  `fx_sync_status` tinyint(2) NOT NULL DEFAULT '0' COMMENT '分销同步状态：0-未同步、1-同步中、2-同步成功、3-同步失败',
  `fx_sync_remark` varchar(255) NOT NULL DEFAULT '' COMMENT '分销同步备注',
  `fx_order_id` varchar(255) NOT NULL DEFAULT '' COMMENT '分销订单号',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`) /*T![clustered_index] CLUSTERED */,
  UNIQUE KEY `uniq_popuporderid` (`popup_order_id`),
  KEY `idx_aid_auditstatus` (`aid`,`audit_status`),
  KEY `idx_uuid_auditstatus` (`uuid`,`audit_status`),
  KEY `idx_uuid_receiptnumber` (`uuid`,`receipt_number`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin AUTO_INCREMENT=90002 COMMENT='快闪店订单表';

CREATE TABLE `popup_store_order_goods` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT COMMENT 'id',
  `aid` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '活动ID',
  `popup_order_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '快闪订单id',
  `uuid` varchar(32) NOT NULL DEFAULT '' COMMENT '用户UUID',
  `goods_code` varchar(32) NOT NULL DEFAULT '' COMMENT '财务商品编码',
  `goods_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '商品id',
  `sku_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT 'skuid',
  `goods_name` varchar(120) NOT NULL DEFAULT '' COMMENT '商品名称',
  `original_img` varchar(255) NOT NULL DEFAULT '' COMMENT '商品原始图',
  `spec1` varchar(64) NOT NULL DEFAULT '' COMMENT '一级商品规格名称 (颜色:白色)',
  `spec2` varchar(64) NOT NULL DEFAULT '' COMMENT '二级商品规格名称 (尺码:XL)',
  `goods_num` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '商品数量',
  `goods_price` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '商品售价',
  `pay_fee` int(11) NOT NULL DEFAULT '0' COMMENT '商品实际支付的金额｜总金额',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`) /*T![clustered_index] CLUSTERED */,
  KEY `idx_aid` (`aid`),
  KEY `idx_popuporderid` (`popup_order_id`),
  KEY `idx_uuid` (`uuid`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin AUTO_INCREMENT=90002 COMMENT='快闪店订单商品表';
~~~
