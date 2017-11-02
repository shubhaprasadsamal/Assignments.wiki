Welcome to the Assignments wiki!

### Assignment 13:

* Description

Use NYSE data
Perform import into HDFS, run given query, perform sqoop export back to nyse_export
Problem Statement

Import nyse.stocks_eod (preferably hive import into your own database)

Run this CTAS query which will store data back to new hive table

create table stocks_revenue_monthly as
select stockticker, substr(tradedate, 1, 7) trademonth,
sum(volume) monthly_volume
from stocks_eod
group by stockticker, substr(tradedate, 1, 7);

Create table in mysql - nyse_export with some unique name
Sqoop export to copy data back to mysql table created in last step (source - hive table stocks_revenue_monthly)

#### Solution:

sqoop import -Dorg.apache.sqoop.splitter.allow_text_splitter=true --connect jdbc:mysql://nn01.itversity.com/nyse --username nyse_ro --password itversity --table stocks_eod --hive-import --hive-table shubhaprasadsamal.stocks_eod --fields-terminated-by '|' --lines-terminated-by '\n'

hadoop fs -ls /apps/hive/warehouse/shubhaprasadsamal.db/stocks_eod/part

Hive

use shubhaprasadsamal;

create table stocks_revenue_monthly as
select stockticker, substr(tradedate, 1, 7) trademonth,
sum(volume) monthly_volume
from stocks_eod
group by stockticker, substr(tradedate, 1, 7);
Query ID = shubhaprasadsamal_20171102125759_e6beb780-fcb9-4afe-b2f2-a16b

