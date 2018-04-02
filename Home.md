# 工作交接

## analystic工程

### 已经不在运行的代码

1. 新增设备首日访问情况 duokan_analytics/bin/cron.d/dumpNewDeviceFirstDayVisit
2. 新增设备次日访问情况 duokan_analytics/bin/cron.d/dumpNewDeviceSecondDayVisit



### 可以停掉的job

1. noop 相关的任务



### 需要维护的代码

#### book_stat表

用途：

数据用于在cms上展示给运营关于每本书的曝光和打点以及销售情况，便于运营可以针对单本书进行运营

stats上工厂开了一个handler，cms工程调用该url获取数据

```
(r"/stats/dash/book/get_stats", mr.BookStatHandler)
```

展示界面：

http://cms.duokan.com/cms2/www/product/v4_recommend_full.html

http://cms.duokan.com/cms2/www/product/v4_report_form_full.html

目录：duokan_analytics/bin/cron.d/bookStats



数据生成关键步骤：

1. 在stats上使用item_trans_daily对于book_stat的销售相关数据进行填充
2. 在analystic上使用key_hs_ctr_track聚合出每本书的点击曝光数据，然后更新book_stat相关字段

stats上脚本：duokan_stats/src/scripts/update_book_and_topic_stat.py  使用item_trans_daily数据对其销售数据进行更新

analystic脚本目录：duokan_analytics/bin/cron.d/bookStats



## stats工程

### 用户集数据

#### 实现逻辑

1. 使用hive作业，用户集合写入HDFS上

2. hive作业结束进行有一个http回调，比如http://cms.duokan.com/stats/data/callback/user_task_wall_show?date=${date}

3. 在stats上的handler被调用，从hdfs上cat出数据，写入redis，提供给前端或者客户端使用


> note: 每个用户集都需要配置一个唯一的key



#### 关键Hive作业&脚本

免费广告小说入口用户集 首页 在banner展示

duokan_stats/src/dp_callback/user_ad_fiction_show.py

http://dp.pt.xiaomi.com/job/job_details/40590



二级页面广告小说展示用户集合，在免费模块下的一个位置

duokan_stats/src/dp_callback/user_active_free.py

http://dp.pt.xiaomi.com/job/job_details/36295



任务墙广告用户集合，在`我的->福利任务->小米贷款`

duokan_stats/src/dp_callback/user_task_wall_show.py

http://dp.pt.xiaomi.com/job/job_details/47748



### 当前有问题的数据

#### 用户统计

**界面**

http://cms.duokan.com/stats/www/frame/dash/common_portal/user_stat_page.html

**数据来源**

1. 通过 dp_import.py 定时脚本，每天将 hive 定时作业中的数据导入 mysql 中

**已经在 VE 后台中提供的数据**

1. 新增设备阅读
2. 新增设备书城访问



**已经失效的数据**

1. 30天内活跃设备数





#### 月销售数据

**界面**

http://cms.duokan.com/stats/www/frame/dash/common_portal/monthly_stats.html

**存在问题**

到2016年5月，没有之后的数据



#### 渠道监控

**界面**  

http://cms.duokan.com/stats/www/frame/dash/common_portal/channel_quality_stats.html

页面已经失效，直接看MIUI app或者VE后台即可



### 销售数据

#### 充值每日数据：BCChargeSumDaily

通过两个hive作业分别填充不同的字段，使用 `ON DUPLICATE KEY UPDATE ` 更新表字段

1. 完成 http://dp.pt.xiaomi.com/job/job_details/6758
2. 创建 http://dp.pt.xiaomi.com/job/job_details/6759




#### 不同类型读物分天数据：ItemSumDaily，FictionSumDaily，BookSumDaily，ComicSumDaily

cron job：daily_update_wr_stats.py

流程：使用hive写入部门字段，然后使用cron job 补全所有字段。不同类别读物有不同的脚本

关键步骤：

1. hive 作业写入部分数据
2. 匿名账户到登录用户的账号迁移
3. 使用cron job更新相应不同类别XxxSumDaily字段（Xxx为Item、Fiction、Book、Comic）




#### 分时数据：ItemSumHourly，FictionSumDaily，BookSumDaily，UserChargeAggHourly

每小时通过Hive作业更新表，使用 `ON DUPLICATE KEY UPDATE ` 更新表字段

hive作业：

1. http://dp.pt.xiaomi.com/job/job_details/7049
2. http://dp.pt.xiaomi.com/job/job_details/6952
3. http://dp.pt.xiaomi.com/job/job_details/7062
4. http://dp.pt.xiaomi.com/job/job_details/21491

这部分可以迁移到talos中，没有相对复制的逻辑关联



#### 图书统计，原创统计，漫画统计的单本或者多本统计

核心数据：ItemTransactionsDaily

使用Hive作业更新 http://dp.pt.xiaomi.com/job/job_details/11599

说明：ItemTransactionsDaily需要依赖 sale_trans_adjust，sale_trans_adjust数据每天依赖MapReduce作业完成

MapReduce脚本目录：duokan_stats/src/scripts/drop

> note：在数据表中有一个type字段，1 表示所有的数据包含抵扣的数据 2 不包含抵扣的逻辑 主要是展示给cp看的数据



#### ItemTransactionsDaily和ItemTransDaily的区别

1. ItemTransactionsDaily有抵扣逻辑，为type=2的为展示给cp方看的数据
2. ItemTransDaily 完全依赖sale_trans_data，只用hive作业就能完成



**定时邮件**

**1. 全局搜索导流情况**

duokan_stats/src/scripts/global_search_gainsharing.py

数据来源：


**2. android新增设备行为和质量报告**

duokan_stats/src/scripts/device_stats.py

**可以删除**

****

**3. Android 阅读人数变化排行**

duokan_stats/src/cron/android_item_read_delta.py

基本没有改过

****

**4. 各平台任务数据**

duokan_stats/src/scripts/daily_user_task.py

这个数据比较重要，主要提供给运营看的数据

****

**5. 匿名账户分设备消费和充值统计**

duokan_stats/src/scripts/daily_anonymous_channel_sale.py

基本没有动过

****

**6. 全抵扣订单免除**

duokan_stats/src/scripts/daily_drop_status.py

**pp负责的数据**

****

**7. 签到用户后续7日签到详情**

duokan_stats/src/scripts/weekly_sign_status.py

基本没有动过

****

**8. 统计：每日书币、章节券、畅读发放及使用情况**

duokan_stats/src/scripts/daily_dump_bc_award_info.py

**没有动过**

****

**9. 各平台搜索数据分析**

duokan_stats/src/scripts/weekly_search_report.py

有时月初桶爷会来问一下数据

****

**10. 新手福利任务统计**

duokan_stats/src/scripts/new_device_task_stat.py

李维嘉跟的东西，和新手福利相关