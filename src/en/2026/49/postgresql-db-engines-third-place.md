# PostgreSQL Is 0.42 Points from Third in DB-Engines, and Databricks Could Be the 2026 DBMS of the Year

I had a look at the December DB-Engines ranking. SQL Server was still third and PostgreSQL still fourth. Then I looked at the scores: 689.65 for SQL Server, 689.23 for PostgreSQL. Just **0.42 points** separate them.

If this year's trend continues, PostgreSQL could overtake SQL Server for the first time in the first quarter of 2027, perhaps as early as January. For DBMS of the Year, what counts is how many points each system gains over the year. From January to December, Databricks gained 42.2 points and is currently in the lead.

## How big was SQL Server's lead?

I added Oracle and MySQL to the chart and plotted all four systems back to 2013. PostgreSQL had just 167 points at the start of that year. By December it was still 975 points behind SQL Server. The other three eventually came down from their respective peaks. PostgreSQL's line made its way up from the bottom left of the chart, until this December it all but met SQL Server's. [DB-Engines historical trends](https://db-engines.com/en/ranking_trend) · [Monthly chart data through October 2026](https://pg.center/ecosystem/db-engines/)

![Monthly DB-Engines scores from 2013 to 2026. PostgreSQL climbed from 167 points to nearly 690, closing in on SQL Server.](./images/dbengines-trend-top4.svg)

Here are a few December snapshots. The final column uses the original scores, so it can differ by a point from what you get by subtracting the rounded figures in the table.

| Year (December) | Oracle | MySQL | SQL Server | PostgreSQL | SQL Server's lead |
| --- | ---: | ---: | ---: | ---: | ---: |
| 2013 | 1468 | 1309 | 1206 | 231 | 975 |
| 2016 | 1404 | 1374 | 1227 | 330 | 897 |
| 2018 | 1283 | 1161 | 1040 | 461 | 579 |
| 2020 | 1326 | 1255 | 1038 | 548 | 490 |
| 2023 | 1257 | 1127 | 904 | 651 | 253 |
| 2024 | 1264 | 1004 | 806 | 666 | 139 |
| 2025 | 1234 | 868 | 723 | 659 | 63 |
| 2026 | 1068.8 | 812.9 | 689.65 | 689.23 | **0.42** |

The 2024 and 2025 rows caught my eye. PostgreSQL dropped from 666 to 659 points, yet it closed more than half the gap to third place. SQL Server fell from 806 to 723 in the same year.

DB-Engines combines signals from searches, technical Q&A, job postings and social platforms into one score. The two lines coming together tells us that the two systems now attract similar levels of attention by those measures. [How DB-Engines calculates its scores](https://db-engines.com/en/ranking_definition)

## Could PostgreSQL move ahead in January 2027?

Zoom in on the last two years. In January 2025, SQL Server led by 135 points. By January 2026, that was down to 40. The gap was 5.7 points in October and 3.9 in November. In December you have to look past the decimal point to tell the scores apart.

![Monthly scores for SQL Server and PostgreSQL from 2025 to 2026, with the change in their gap each month of 2026. Blue bars show PostgreSQL closing the gap. Red bars show SQL Server pulling away.](./images/dbengines-pg-sqlserver-gap.svg)

At the two decimal places DB-Engines publishes, another 0.42 points of ground gained would leave them tied. PostgreSQL needs to make up at least 0.43 to take third outright. It made up that much in ten of the twelve months this year. Take December: PostgreSQL fell 0.45 points and SQL Server fell 3.89. Both lost points, yet PostgreSQL closed the gap by 3.44. I also used those month-on-month changes to work back to the November scores in the charts.

I checked the last five January rankings as well. SQL Server fell in all five, and PostgreSQL fell in four. If both fall again this January, a PostgreSQL decline just 0.43 points smaller than SQL Server's would be enough to put it ahead. The gap widened in both July and September this year, though. The change in rank could still be another month or two away.

## How close is Databricks to DBMS of the Year?

For the 2026 DBMS of the Year award, subtract each system's January 2026 score from its January 2027 score. The system with the largest gain in points wins.

By that measure, Snowflake came first in four of the past five years. It won in 2021 and 2022, PostgreSQL took the title in 2023, and Snowflake reclaimed it in 2024. [Past winners](https://en.wikipedia.org/wiki/DB-Engines_ranking#History)

In 2025, Databricks gained 53.70 points and Snowflake gained 53.89. After a full year, Databricks missed out by just **0.19 points**. [January 2026 ranking, page 4](https://rreport.einfomax.co.kr/report/eqqlzkzikzgilzegcgxczex.pdf#page=4)

![DB-Engines score gains from January to December 2026. Databricks gained 42.2 points, Redis 23.9 and PostgreSQL 23.0.](./images/dbengines-2026-score-change.svg)

The January ranking will give us the final numbers for 2026. Through December, Databricks has gained 42.2 points, Redis 23.9 and PostgreSQL 23.0. Snowflake still has a higher total score than Databricks, but has gained only 8.7 points since January.

Redis picked up speed late in the year, climbing from 156.1 in October to 168.1 in December, a gain of 12 points in two months. Over the same period, Databricks went from 171.2 to 183.8. In the final month, Redis would have to gain **about 18.3 points more than Databricks** just to draw level on points gained over the year. Last year Databricks finished 0.19 points behind Snowflake. This time it goes into the final month with a lead.

## The Postgres ecosystem beyond the rankings

Looking beyond the scores, a few things stand out from the past two years in Postgres.

PostgreSQL 18 introduced asynchronous I/O. Sequential scans, bitmap heap scans and VACUUM can issue several reads at once. Operations that spend much of their time waiting on disk stand to gain the most. Another change that's easy to overlook is that `pg_upgrade` can carry over optimizer statistics, so a newly upgraded cluster can use its existing statistics to plan queries. [PostgreSQL 18 release notes](https://www.postgresql.org/docs/18/release-18.html)

PostgreSQL 19 now has `REPACK (CONCURRENTLY)` in core. Applications can keep reading and writing while a table is being rewritten.

Outside core, OrioleDB puts the old row versions left by updates and deletes in undo storage to address table bloat under frequent updates. Multigres started with connection pooling and failover, leaving sharding for later. This year's test releases of both projects still lack point-in-time recovery (PITR). ParadeDB took another direction, bringing vectors and full-text search together in a single index.

The two analytical platforms that finished just 0.19 points apart for last year's award both chose Postgres for their transactional databases. Databricks acquired Neon in 2025 and later launched Lakebase. Around the same time, Snowflake acquired Crunchy Data and went on to launch Snowflake Postgres.

Databricks already had Delta Lake and used Unity Catalog to manage tables in the lake. The LTAP architecture it announced in June connects that work to Neon's storage layer. Applications write to Postgres as usual. In the background, the pageserver converts row data to Parquet, so analytical engines can read that copy from the lake. The conversion uses no CPU on the primary database. As of December, the features available still vary by cloud. [LTAP architecture](https://docs.databricks.com/aws/en/oltp/projects/ltap-overview)

## References

- [DB-Engines ranking, December 2026](https://db-engines.com/en/ranking)
- [Historical trends](https://db-engines.com/en/ranking_trend)
- [How the ranking is calculated](https://db-engines.com/en/ranking_definition)
- [PostgreSQL 18 release notes](https://www.postgresql.org/docs/18/release-18.html)
- [PostgreSQL 19 release notes](https://www.postgresql.org/docs/19/release-19.html)
- [PostgreSQL 19 release announcement](https://www.postgresql.org/about/news/postgresql-19-released-3449/)
- [Moving the general release to November 19, pgsql-hackers, October 10, 2026](https://www.postgresql.org/message-id/f161fbb7-e193-42eb-bec7-4cfc1af74a50%40postgresql.org)
- [Databricks announces its acquisition of Neon](https://www.databricks.com/company/newsroom/press-releases/databricks-agrees-acquire-neon-help-developers-deliver-ai-systems)
- [Databricks announces LTAP](https://www.databricks.com/company/newsroom/press-releases/databricks-launches-ltap-first-lake-transactionalanalytical)
- [LTAP architecture, documentation updated December 1, 2026](https://docs.databricks.com/aws/en/oltp/projects/ltap-overview)
- [Open-sourcing Unity Catalog](https://www.databricks.com/blog/open-sourcing-unity-catalog)
- [Snowflake Postgres reaches general availability](https://www.snowflake.com/en/blog/streamline-data-movement-snowflake-postgres/)
- [DBMS of the Year 2023, methodology and prior winners](https://db-engines.com/en/blog_post/106)
- [DBMS of the Year 2024](https://db-engines.com/en/blog_post/109)
