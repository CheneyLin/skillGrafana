

# 主要功能

## 数据结构

### 相关表

| Schema | Table | Description |
|--------|-------|-------------|
| blueEyes | attr_dict_value | 字典表 | 

### 关联查询示例


```
select 
concat('',dict_key,' ',CAST(dict_value as CHAR)) as 商品类型
from
  mg_ecom.goods_info_rt goods_info
  left join blueEyes.attr_dict_value
on dict_id = 131 and dict_key=get_json_string(goods_info.other_info,'$.goods_type')
where goods_info.goods_id in ($goods_id)
```

## 字典

| dict_id | link_field | Description |
|--------|-------|-------------|
| 131 | goods_info.other_info->$.goods_type | 商品类型 | 
| 146 | sys_goods_label.label_type | 标签类型 | 
| 36 | goods_order.order_source | 订单来源类型 |


## SQL

### blueEyes

``` SQL
CREATE TABLE `attr_dict_value` (
  `id` int(11) NOT NULL COMMENT "自增id",
  `dict_id` int(11) NOT NULL DEFAULT "0" COMMENT "字典id",
  `dict_key` varchar(300) NOT NULL COMMENT "上报值",
  `dict_value` varchar(300) NOT NULL COMMENT "映射值",
  `create_at` datetime NULL COMMENT "创建时间",
  `update_at` datetime NULL COMMENT "修改时间",
  `origin_ts` datetime NULL COMMENT "数据接入时间",
  `sync_delay_time` bigint(20) NULL COMMENT "延迟时间"
) ENGINE = OLAP PRIMARY KEY (`id`) COMMENT "OLAP" DISTRIBUTED BY HASH (`id`) PROPERTIES (
  "compression" = "ZSTD",
  "datacache.enable" = "true",
  "enable_async_write_back" = "false",
  "enable_persistent_index" = "true",
  "persistent_index_type" = "LOCAL",
  "replication_num" = "1",
  "storage_volume" = "builtin_storage_volume"
);
```