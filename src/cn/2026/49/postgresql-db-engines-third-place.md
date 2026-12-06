# PostgreSQL 距 DB-Engines 第三名只差 0.42 分，Databricks 有望成为 2026 年度数据库

刚看了眼 DB-Engines 的 12 月榜单。第三名还是 SQL Server，第四名还是 PostgreSQL。再看分数，SQL Server 是 689.65，PostgreSQL 是 689.23，只差 **0.42 分**。

照今年的趋势，PostgreSQL 有望在 2027 年第一季度首次超过 SQL Server，最快就在 1 月。年度数据库看的是全年加了多少分。从今年 1 月算到 12 月，Databricks 加了 42.2 分，目前领先。

## SQL Server 曾经领先多少？

我把 Oracle 和 MySQL 也加进来，画了张从 2013 年到现在的趋势图。2013 年初 PostgreSQL 只有 167 分，那年年底还落后 SQL Server 975 分。后来另外三家陆续从高点回落，PostgreSQL 的线则从图的左下角慢慢往上走，到今年 12 月几乎碰到了 SQL Server。[DB-Engines 历史趋势](https://db-engines.com/en/ranking_trend)

![2013 年至 2026 年四家数据库的 DB-Engines 分数。PostgreSQL 从 167 分升到接近 690 分，逐渐追上 SQL Server。](./images/dbengines-trend-top4.png)

下表摘了几个年份的 12 月榜单。最后一列用两家的原始分数相减，所以和前面取整后的数字偶尔会差一分。

| 年份（12 月） | Oracle | MySQL | SQL Server | PostgreSQL | SQL Server 领先 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 2013 | 1468 | 1309 | 1206 | 231 | 975 |
| 2016 | 1404 | 1374 | 1227 | 330 | 897 |
| 2018 | 1283 | 1161 | 1040 | 461 | 579 |
| 2020 | 1326 | 1255 | 1038 | 548 | 490 |
| 2023 | 1257 | 1127 | 904 | 651 | 253 |
| 2024 | 1264 | 1004 | 806 | 666 | 139 |
| 2025 | 1234 | 868 | 723 | 659 | 63 |
| 2026 | 1068.8 | 812.9 | 689.65 | 689.23 | **0.42** |

2024 到 2025 年这两行很有意思。PostgreSQL 自己从 666 分跌到 659 分，和第三名的距离却缩短了一半多。SQL Server 那一年从 806 分掉到了 723 分。

DB-Engines 把搜索、技术问答、招聘和社交平台等渠道的数据合成一个分数。两条线靠近，说明这两家受到的关注已经很接近了。[DB-Engines 的计分方法](https://db-engines.com/en/ranking_definition)

## 2027 年 1 月是否能超越？

把图放大到最近两年。2025 年 1 月，SQL Server 还领先 135 分。到了 2026 年 1 月，差距只剩 40 分。今年 10 月还有 5.7 分，11 月剩 3.9 分，12 月两行数字已经得比到小数点后面了。

![上图是 2025 至 2026 年两家的月度分数。下图是 2026 年每月分差的变化，蓝柱表示 PostgreSQL 追近，红柱表示 SQL Server 拉开距离。](./images/dbengines-pg-sqlserver-gap.png)

按榜单公布的两位小数算，PostgreSQL 再追回 0.42 分，两家刚好打平。要单独排到第三，至少得追回 0.43 分。今年 12 个月里，有 10 个月追回的分数都够。就拿刚过去的 12 月来说，PostgreSQL 跌了 0.45 分，SQL Server 跌了 3.89 分。两家都跌，PostgreSQL 照样追近了 3.44 分。图中 11 月的分数也是用这两个环比数倒推的。

我也特意翻了翻过去五个 1 月。SQL Server 五次都在跌，PostgreSQL 也跌过四次。如果明年 1 月又是两家一起跌，只要 PostgreSQL 比 SQL Server 少跌 0.43 分，名次就会换过来。当然，今年 7 月和 9 月的分差都曾拉大，换位也可能还要多等一两个月。

## Databricks 离年度数据库还有多远？

年度数据库(DBMS of the Year)，拿每家数据库 2027 年 1 月的分数，减去它自己 2026 年 1 月的分数，全年加分最多的那家获奖。

按这个算法，过去五年有四年都是 Snowflake 第一。2021、2022 年它连拿两次，2023 年轮到 PostgreSQL，2024 年又回到了 Snowflake 手里。[历年获奖记录](https://en.wikipedia.org/wiki/DB-Engines_ranking#History)

2025 年 Databricks 一年加了 53.70 分，Snowflake 加了 53.89 分。Databricks 追了一年，最后就差 **0.19 分** 惜败给 Snowflake。[2026 年 1 月榜单数据，第 4 页](https://rreport.einfomax.co.kr/report/eqqlzkzikzgilzegcgxczex.pdf#page=4)

![2026 年 1 月至 12 月的分数增量。Databricks 增加 42.2 分，Redis 增加 23.9 分，PostgreSQL 增加 23.0 分。](./images/dbengines-2026-score-change.png)

2026 年的奖要等明年 1 月出榜才能算完。先算到 12 月，Databricks 加了 42.2 分，Redis 加了 23.9 分，PostgreSQL 加了 23.0 分。Snowflake 的总分仍然比 Databricks 高，但从 1 月算起只加了 8.7 分。

Redis 年底涨得挺快，从 10 月的 156.1 涨到 12 月的 168.1，两个月涨了 12 分。可同一段时间，Databricks 也从 171.2 涨到了 183.8。到了最后一个月，Redis 得比 Databricks **多涨约 18.3 分**，才能抹平二者涨幅的差距。去年 Databricks 以 0.19 分之差落后于 Snowflake，今年带着领先优势进入了最后一个月。

## 榜单之外的 Postgres 生态

分数之外，我还想简单聊聊这两年 Postgres 的生态。

PG 18 里的异步 I/O。顺序扫描、bitmap heap scan 和 VACUUM 都可以同时发起多个读请求，受益最大的是原来要等磁盘的操作。另一个容易被忽略的变化是 `pg_upgrade` 可以带走优化器统计信息，刚升级完的集群也能用原有的统计信息做执行计划。[PostgreSQL 18 发布说明](https://www.postgresql.org/docs/18/release-18.html)

PG 19 现在 core 里有了 `REPACK (CONCURRENTLY)`，应用可以在重写期间继续读写。

core 之外，OrioleDB 把更新和删除留下的旧版本放进 undo，想解决频繁更新下表膨胀的问题。Multigres 从连接池和故障转移做起，把分片留到后面。这两个项目今年的测试版都还没有时间点恢复（PITR）。ParadeDB 走的是另一条路，把向量和全文检索放进同一个索引。

有意思的是，去年争年度奖只差 0.19 分的那两家分析型数据库，在做事务数据库时都选了 Postgres。Databricks 在 2025 年收购 Neon，后来推出 Lakebase。差不多同一时期，Snowflake 收购了 Crunchy Data，后来推出 Snowflake Postgres。

Databricks 以前做 Delta Lake，用 Unity Catalog 管湖里的表。今年 6 月公布的 LTAP 把这套东西接到了 Neon 的存储层。应用照常往 Postgres 写数据，后台的 pageserver 把行数据转成 Parquet，分析引擎就能从湖里读这份数据，转换也不用占主库的 CPU。到 12 月，各个云上能用的功能还有差别。[LTAP 架构说明](https://docs.databricks.com/aws/en/oltp/projects/ltap-overview)


## 参考

- [DB-Engines Ranking，2026 年 12 月](https://db-engines.com/en/ranking)
- [趋势图](https://db-engines.com/en/ranking_trend)
- [分数怎么计算](https://db-engines.com/en/ranking_definition)
- [PostgreSQL 18 发布说明](https://www.postgresql.org/docs/18/release-18.html)
- [PostgreSQL 19 发布说明](https://www.postgresql.org/docs/19/release-19.html)
- [PostgreSQL 19 发布公告](https://www.postgresql.org/about/news/postgresql-19-released-3449/)
- [GA 改到 11 月 19 日，pgsql-hackers，2026-10-10](https://www.postgresql.org/message-id/f161fbb7-e193-42eb-bec7-4cfc1af74a50%40postgresql.org)
- [Databricks 宣布收购 Neon](https://www.databricks.com/company/newsroom/press-releases/databricks-agrees-acquire-neon-help-developers-deliver-ai-systems)
- [Databricks 宣布 LTAP](https://www.databricks.com/company/newsroom/press-releases/databricks-launches-ltap-first-lake-transactionalanalytical)
- [LTAP 架构说明，文档更新于 2026-12-01](https://docs.databricks.com/aws/en/oltp/projects/ltap-overview)
- [Unity Catalog 开源](https://www.databricks.com/blog/open-sourcing-unity-catalog)
- [Snowflake Postgres 一般可用](https://www.snowflake.com/en/blog/streamline-data-movement-snowflake-postgres/)
- [DBMS of the Year 2023，算法和历年获奖者](https://db-engines.com/en/blog_post/106)
- [DBMS of the Year 2024](https://db-engines.com/en/blog_post/109)
