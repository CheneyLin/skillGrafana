# 主要功能

## 数据结构

### 订单相关表

| Schema | Table           | Description        |
| ------ | --------------- | ------------------ |
| mgecom | goods_order     | 商城订单表         |
| mgecom | ref_order_goods | 商城订单明细商品表 |

## 同步规则

实时同步数据仓库

| Schema | Table           | StarRocks           |
| ------ | --------------- | ------------------- |
| mgecom | goods_order     | goods_order_all     |
| mgecom | ref_order_goods | ref_order_goods_all |

> 实时合并表 在原表名后 + \_all, 实时表 在原表名后 + \_rt

## SQL

### mgecom

```SQL
CREATE TABLE `goods_order` (
  `id` varchar(128) NOT NULL COMMENT "订单编号",
  `forder_id` varchar(128) NOT NULL DEFAULT "0" COMMENT "父订单id",
  `did` varchar(180) NOT NULL COMMENT "did",
  `uuid` varchar(384) NOT NULL COMMENT "用户唯一uuid",
  `ostatus` tinyint(4) NOT NULL DEFAULT "0" COMMENT "订单状态 | 0：待支付 | -1：已取消 | 1：待发货 | 2：待收货 | 3：已签收 | 4：已完成 | -2： 已关闭 ",
  `pay_status` tinyint(4) NOT NULL DEFAULT "0" COMMENT "订单支付状态： 0：待支付 | 1：已支付 |",
  `refund_status` tinyint(4) NOT NULL DEFAULT "0" COMMENT "售后状态：0无售后 1售后待审核 2退货待退货 3申请售后失败 4取消售后 5退货待收货 6退款中 7退款失败 8退款成功",
  `consignee` varchar(765) NOT NULL COMMENT "收货人姓名",
  `province` varchar(48) NOT NULL DEFAULT "0" COMMENT "省份",
  `city` varchar(48) NOT NULL DEFAULT "0" COMMENT "城市",
  `district` varchar(48) NOT NULL DEFAULT "0" COMMENT "区",
  `street` varchar(60) NOT NULL COMMENT "街道",
  `address` varchar(765) NOT NULL COMMENT "地址",
  `mobile` varchar(765) NOT NULL COMMENT "手机号码",
  `zip_code` varchar(384) NOT NULL COMMENT "物流公司id 多个用|分开",
  `waybill` varchar(765) NOT NULL COMMENT "快递单号 如多个不同物流公司:1200458628372,2100|468778814888,4700 如同一物流公司多个单号:1200458628372,468778814888",
  `zip_id` bigint(20) NOT NULL DEFAULT "0" COMMENT "物流信息id",
  `pay_code_num` varchar(96) NOT NULL COMMENT "支付渠道编码",
  `pay_code` varchar(96) NOT NULL COMMENT "支付code|alipay-阿里支付｜wechat-微信支付｜wallet-钱包｜zero_buy-零元购｜coin-代币支付| mango_card-湖南广电集采登记 |cmbpay-招行一网通",
  `pay_name` varchar(192) NOT NULL COMMENT "支付方式名称",
  `goods_price` bigint(20) NOT NULL DEFAULT "0" COMMENT "订单商品应付金额",
  `pay_price` bigint(20) NOT NULL DEFAULT "0" COMMENT "实际支付金额",
  `shipping_price` bigint(20) NOT NULL DEFAULT "0" COMMENT "邮费金额，精确到分",
  `platform_cupon_price` bigint(20) NOT NULL DEFAULT "0" COMMENT "平台优惠券金额",
  `cupon_price` bigint(20) NOT NULL DEFAULT "0" COMMENT "店铺优惠券金额",
  `discount_price` int(11) NOT NULL DEFAULT "0" COMMENT "折扣金额",
  `activity_price` int(11) NOT NULL DEFAULT "0" COMMENT "活动优惠金额",
  `business_activity_price` int(11) NOT NULL DEFAULT "0" COMMENT "商家活动优惠金额",
  `bank_discount_price` bigint(20) NOT NULL DEFAULT "0" COMMENT "银行资方优惠金额",
  `tax_price` bigint(20) NOT NULL DEFAULT "0" COMMENT "税费",
  `commission_amount` bigint(20) NOT NULL DEFAULT "0" COMMENT "佣金总金额",
  `supplier_comm_amount` bigint(20) NOT NULL DEFAULT "0" COMMENT "供应商佣金总金额",
  `platform_comm_amount` bigint(20) NOT NULL DEFAULT "0" COMMENT "平台佣金总金额",
  `points_amount` int(11) NOT NULL DEFAULT "0" COMMENT "扣点总金额",
  `coupon_id` varchar(384) NOT NULL COMMENT "优惠券id，多个用,分开",
  `activity_info` varchar(765) NOT NULL COMMENT "活动信息",
  `goods_num` bigint(20) NOT NULL DEFAULT "0" COMMENT "商品总数量",
  `add_time` datetime NULL COMMENT "下单时间",
  `pay_time` datetime NULL COMMENT "支付时间",
  `pay_disable_time` datetime NULL COMMENT "支付失效时间",
  `shipping_time` datetime NULL COMMENT "最新发货时间",
  `wlsign_time` datetime NULL COMMENT "物流签收时间",
  `collect_time` datetime NULL COMMENT "揽收时间",
  `confirm_time` datetime NULL COMMENT "收货确认时间",
  `complete_time` datetime NULL COMMENT "最后完成时间",
  `transaction_id` varchar(300) NOT NULL COMMENT "第三方平台交易流水号",
  `transaction_pay_id` varchar(300) NOT NULL COMMENT "第三方支付订单号",
  `user_note` varchar(384) NOT NULL COMMENT "用户备注",
  `admin_note` varchar(384) NOT NULL COMMENT "商家备注",
  `store_id` bigint(20) NOT NULL DEFAULT "0" COMMENT "店铺id",
  `order_type` int(11) NOT NULL DEFAULT "0" COMMENT "订单类型 0：普通订单｜1：盲盒 ｜2：虚拟订单 ｜3: 京东订单 |4: 芒果TV会员卡订单, 5: 信息/资格类订单, 6: 电子优惠券,7: 活动平台付费魔盒,8: 充值卡类型, 9: Q币充值",
  `order_source` int(11) NOT NULL DEFAULT "0" COMMENT "订单来源 0-小芒APP 1-小芒小程序 2-分销订单 3-芒果TV边看边买 4-芒果TVM站 5-芒果TV小程序 6-快乐购分销订单 7-抖音分销订单 8-快手订单 9-小红书订单",
  `pay_man_name` varchar(96) NOT NULL COMMENT "支付人姓名",
  `pay_man_idcard` varchar(60) NOT NULL COMMENT "支付人身份证",
  `clearance_sn` varchar(192) NOT NULL COMMENT "支付报关单号",
  `warehouse_id` bigint(20) NOT NULL DEFAULT "0" COMMENT "仓库id",
  `is_comment` int(11) NOT NULL DEFAULT "0" COMMENT "是否已评价。 0: 待评价 | 1: 已评价 | 2: 评论超时 | 3: 已经完成追评",
  `is_deleted` int(11) NOT NULL DEFAULT "0" COMMENT "用户删除标志。 0 ：未删除 | 1：已删除",
  `is_split` int(11) NOT NULL DEFAULT "0" COMMENT "是否拆单支付 0-未拆单 1-拆单支付",
  `order_vip_type` int(11) NOT NULL DEFAULT "0" COMMENT "订单会员类型 0-非会员订单 1-会员订单",
  `order_active_type` int(11) NOT NULL DEFAULT "0" COMMENT "订单活动类型｜0:普通订单｜1:活动商品订单 | 3: 年货节 | 10：0元购",
  `active_id` bigint(20) NOT NULL DEFAULT "0" COMMENT "活动id",
  `src` tinyint(4) NOT NULL DEFAULT "0" COMMENT "客户端类型|1:android|2:ios|其他待规划",
  `create_time` datetime NULL COMMENT "创建时间",
  `coupon_code_id` varchar(600) NOT NULL COMMENT "优惠券券码id",
  `is_border` int(11) NOT NULL DEFAULT "0" COMMENT "商品类型 0-普通商品 1-BBC保税仓商品 2-BC直邮商品 3-虚拟商品",
  `trans_from` varchar(120) NOT NULL COMMENT "订单直接转化来源 | feed: 来自于内容 ｜ live：来源于直播 | daping: 大屏",
  `trans_from_id` varchar(600) NOT NULL COMMENT "订单直接转化来源id | 动态id | 直播间 id｜仅当trans_from=daping时，1:移动、2:联通、3:电信、4:app",
  `session_id` varchar(192) NOT NULL COMMENT "成交归因追溯标记",
  `bbc_tax_amount` int(11) NOT NULL DEFAULT "0" COMMENT "实际报关的进口税额。包税也会计算这个税额",
  `modify_time` datetime NULL COMMENT "订单修改时间 订单状态修改和修改运单号时更新",
  `update_time` datetime NULL COMMENT "最后更新时间",
  `out_order_no` varchar(192) NOT NULL COMMENT "外渠订单号",
  `channel_id` int(11) NOT NULL DEFAULT "0" COMMENT "外渠编号",
  `is_risk` tinyint(4) NOT NULL DEFAULT "1" COMMENT "是否风控订单 0-不是风控订单 1-是风控订单",
  `is_all_self` int(11) NOT NULL DEFAULT "0" COMMENT "是否父订单下的所有商品都是自营商品｜1：都是自营｜0:不全是自营",
  `is_advance` tinyint(4) NOT NULL DEFAULT "0" COMMENT "是否是预售订单 0: 否 1: 是",
  `other_info` varchar(196605) NULL COMMENT "订单扩展信息",
  `credits_type` int(11) NOT NULL DEFAULT "0" COMMENT "积分类型 3-潮玩玩币 2-商城积分",
  `get_credits_num` bigint(20) NOT NULL DEFAULT "0" COMMENT "获得积分",
  `deduct_credits_num` int(11) NOT NULL DEFAULT "0" COMMENT "抵扣积分",
  `credits_deduct_amount` int(11) NOT NULL DEFAULT "0" COMMENT "积分抵扣金额",
  `card_no` varchar(128) NOT NULL DEFAULT "0" COMMENT "礼品卡号",
  `card_deduct_amount` bigint(20) NOT NULL DEFAULT "0" COMMENT "礼品卡抵扣金额(分)",
  `rch` varchar(600) NOT NULL COMMENT "引流归因标识",
  `source_channel` varchar(120) NOT NULL COMMENT "渠道归因来源",
  `source_id` varchar(600) NOT NULL COMMENT "渠道归因媒介",
  `real_ip` varchar(300) NOT NULL COMMENT "下单ip地址(字符串)",
  `ip_num` bigint(20) NOT NULL DEFAULT "0" COMMENT "下单ip地址（数字）",
  `buyer` varchar(300) NOT NULL COMMENT "付款账号",
  `qizhi` int(11) NOT NULL DEFAULT "0" COMMENT "旗帜 0灰色 1红、2黄、3绿、4蓝、5紫",
  `packet_price` int(11) NOT NULL DEFAULT "0" COMMENT "红包优惠券金额，单位分",
  `packet_id` varchar(600) NOT NULL COMMENT "红包场次id列表",
  `packet_code_id` varchar(600) NOT NULL COMMENT "红包券码id列表",
  `origin_ts` datetime NULL COMMENT "数据接入时间",
  `sync_delay_time` bigint(20) NULL COMMENT "延迟时间",
  `shipping_coupon_id` varchar(600) NOT NULL DEFAULT "" COMMENT "运费券id",
  `shipping_coupon_code_id` varchar(600) NOT NULL DEFAULT "" COMMENT "运费券codeId",
  `shipping_coupon_price` bigint(20) NOT NULL DEFAULT "0" COMMENT "运费券抵扣金额"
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



CREATE TABLE `ref_order_goods` (
  `id` varchar(128) NOT NULL COMMENT "订单商品id",
  `uuid` varchar(384) NOT NULL COMMENT "用户唯一uuid",
  `order_id` varchar(128) NOT NULL DEFAULT "0" COMMENT "关联的订单编号",
  `did` varchar(180) NOT NULL COMMENT "did",
  `goods_id` bigint(20) NOT NULL DEFAULT "0" COMMENT "商品id",
  `sku_id` bigint(20) NOT NULL DEFAULT "0" COMMENT "商品sku id",
  `goods_name` varchar(360) NOT NULL COMMENT "商品名称",
  `goods_sn` varchar(192) NOT NULL COMMENT "商品编号",
  `original_img` varchar(765) NOT NULL COMMENT "商品原始图",
  `market_price` bigint(20) NOT NULL DEFAULT "0" COMMENT "商品市场价",
  `member_price` bigint(20) NOT NULL DEFAULT "0" COMMENT "会员价 单位分",
  `goods_num` bigint(20) NOT NULL DEFAULT "0" COMMENT "商品数量",
  `pay_price` int(11) NOT NULL DEFAULT "0" COMMENT "商品实际支付的金额｜总金额",
  `goods_price` bigint(20) NOT NULL DEFAULT "0" COMMENT "商品售价",
  `cost_price` bigint(20) NOT NULL DEFAULT "0" COMMENT "成本价格",
  `platform_cupon_price` bigint(20) NOT NULL DEFAULT "0" COMMENT "平台优惠券金额",
  `cupon_price` bigint(20) NOT NULL DEFAULT "0" COMMENT "店铺优惠券金额",
  `activity_price` int(11) NOT NULL DEFAULT "0" COMMENT "平台活动优惠金额",
  `business_activity_price` int(11) NOT NULL DEFAULT "0" COMMENT "商家活动优惠金额",
  `bank_discount_price` bigint(20) NOT NULL DEFAULT "0" COMMENT "银行资方优惠金额",
  `discount_price` int(11) NOT NULL DEFAULT "0" COMMENT "会员折扣优惠金额｜会员优惠总计金额",
  `tax_rate` decimal(7, 2) NOT NULL DEFAULT "0.00" COMMENT "税率｜进项税率",
  `shipping_price` bigint(20) NOT NULL DEFAULT "0" COMMENT "运费",
  `spec1` varchar(192) NOT NULL COMMENT "一级商品规格名称 (颜色:白色)",
  `tariff_rate` decimal(5, 2) NOT NULL DEFAULT "0.00" COMMENT "关税税率",
  `is_taxrate` int(11) NOT NULL DEFAULT "1" COMMENT "是否包税 0-不包税 1-包税",
  `tax_price` bigint(20) NOT NULL DEFAULT "0" COMMENT "税费金额｜总计进口税金额|先扣除优惠券再算进口税，必须是总计金额",
  `spec2` varchar(192) NOT NULL COMMENT "二级商品规格名称 (尺码:XL)",
  `unit` varchar(18) NOT NULL COMMENT "单位",
  `bar_code` varchar(192) NOT NULL COMMENT "条形码",
  `weight` decimal(10, 3) NOT NULL DEFAULT "0.000" COMMENT "单个商品重量KG",
  `is_comment` int(11) NOT NULL DEFAULT "0" COMMENT "是否评价 0：待评价 | 1：已评价",
  `store_id` bigint(20) NOT NULL DEFAULT "0" COMMENT "商品店铺id",
  `is_apply_refund` int(11) NOT NULL DEFAULT "0" COMMENT "售后状态：0无售后 1售后待审核 2退货待退货 3申请售后失败 4取消售后 5退货待收货 6退款中 7退款失败 8退款成功 9-打款中",
  `comment_id` varchar(128) NOT NULL DEFAULT "0" COMMENT "商品评论id",
  `comment_point` int(11) NOT NULL DEFAULT "5" COMMENT "一级评论的评分",
  `user_uuid` varchar(96) NOT NULL COMMENT "带货者用户id",
  `level_name` varchar(18) NOT NULL COMMENT "带货者等级名称",
  `video_id` bigint(20) NOT NULL DEFAULT "0" COMMENT "内容id",
  `commission_rate` decimal(7, 2) NOT NULL DEFAULT "0.00" COMMENT "佣金比例",
  `commission_amount` bigint(20) NOT NULL DEFAULT "0" COMMENT "佣金总金额",
  `supplier_comm_amount` bigint(20) NOT NULL DEFAULT "0" COMMENT "供应商佣金金额",
  `platform_comm_amount` bigint(20) NOT NULL DEFAULT "0" COMMENT "平台佣金金额",
  `points_rate` decimal(7, 2) NOT NULL DEFAULT "0.00" COMMENT "扣点比例",
  `points_amount` int(11) NOT NULL DEFAULT "0" COMMENT "扣点总金额",
  `is_refund` int(11) NOT NULL DEFAULT "0" COMMENT "是否支持退换货 0-支持 1-不支持",
  `service_ids` varchar(192) NOT NULL COMMENT "服务承诺 多个用,分开",
  `is_border` int(11) NOT NULL DEFAULT "0" COMMENT "商品类型 0-普通商品 1-BBC保税仓商品 2-BC直邮商品 3-虚拟商品",
  `refund_id` varchar(128) NOT NULL DEFAULT "0" COMMENT "售后单id",
  `order_active_type` int(11) NOT NULL DEFAULT "0" COMMENT "是否是活动商品｜0:普通商品 ｜1:活动商品",
  `active_id` bigint(20) NOT NULL DEFAULT "0" COMMENT "活动id",
  `coupon_id` varchar(600) NOT NULL COMMENT "优惠券id列表，逗号分隔",
  `coupon_code_id` varchar(600) NOT NULL DEFAULT "0" COMMENT "优惠券券码id",
  `business_coupon_id` varchar(600) NOT NULL COMMENT "店铺优惠券id",
  `full_cut_id` int(11) NOT NULL DEFAULT "0" COMMENT "满立减活动id",
  `single_price` int(11) NOT NULL DEFAULT "0" COMMENT "单品结算价|会员价>活动价>商品价",
  `pay_goods_price` bigint(20) NOT NULL DEFAULT "0" COMMENT "商品实际支付金额",
  `bbc_tax_amount` int(11) NOT NULL DEFAULT "0" COMMENT "实际报关的进口税额。包税也会计算这个税额",
  `create_time` datetime NULL COMMENT "订单创建时间",
  `update_time` datetime NULL COMMENT "订单更新时间",
  `other_info` varchar(196605) NULL COMMENT "商品扩展信息",
  `credits_type` int(11) NOT NULL DEFAULT "0" COMMENT "积分类型 3-潮玩玩币 2-商城积分",
  `get_credits_num` bigint(20) NOT NULL DEFAULT "0" COMMENT "获得积分",
  `deduct_credits_num` int(11) NOT NULL DEFAULT "0" COMMENT "抵扣积分",
  `credits_deduct_amount` int(11) NOT NULL DEFAULT "0" COMMENT "积分抵扣金额",
  `card_deduct_amount` int(11) NOT NULL DEFAULT "0" COMMENT "礼品卡抵扣金额",
  `trans_from` varchar(120) NOT NULL COMMENT "订单直接转化来源 | feed: 来自于内容 ｜ live：来源于直播 | daping: 大屏",
  `trans_from_id` varchar(600) NOT NULL COMMENT "订单直接转化来源id | 动态id | 直播间 id｜仅当trans_from=daping时，1:移动、2:联通、3:电信、4:app",
  `session_id` varchar(192) NOT NULL COMMENT "成交归因追溯标记",
  `rch` varchar(600) NOT NULL COMMENT "引流归因标识",
  `source_channel` varchar(120) NOT NULL COMMENT "渠道归因来源",
  `source_id` varchar(600) NOT NULL COMMENT "渠道归因媒介",
  `out_order_no` varchar(96) NOT NULL DEFAULT "0" COMMENT "外部关联订单号",
  `coin_get_rule` int(11) NOT NULL DEFAULT "0" COMMENT "积分赠送策略id",
  `coin_use_rule` int(11) NOT NULL DEFAULT "0" COMMENT "积分抵扣策略id",
  `packet_price` int(11) NOT NULL DEFAULT "0" COMMENT "红包优惠券金额，单位分",
  `packet_id` varchar(600) NOT NULL COMMENT "红包场次id列表",
  `packet_code_id` varchar(600) NOT NULL COMMENT "红包券码id列表",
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
