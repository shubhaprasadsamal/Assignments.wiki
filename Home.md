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

#### Solution - 1 :

* Sqoop Import:

sqoop import -Dorg.apache.sqoop.splitter.allow_text_splitter=true --connect jdbc:mysql://nn01.itversity.com/nyse --username nyse_ro --password itversity --table stocks_eod --hive-import --hive-table shubhaprasadsamal.stocks_eod --fields-terminated-by '|' --lines-terminated-by '\n'

hadoop fs -tail /apps/hive/warehouse/shubhaprasadsamal.db/stocks_eod/part-m-00000

* connect to Hive 

Hive

use shubhaprasadsamal;

create table stocks_revenue_monthly as
select stockticker, substr(tradedate, 1, 7) trademonth,
sum(volume) monthly_volume
from stocks_eod
group by stockticker, substr(tradedate, 1, 7);


* Connect to MySQL and create a table to where we want to export:

mysql -u nyse_ro -h nn01.itversity.com -p

mysql> use nyse_export;

mysql> create table stocks_revenue_monthly_shitu as select * from stocks_revenue_monthly_mahesh where 1=2;

mysql> describe stocks_revenue_monthly_shitu;


* Sqoop Export:


sqoop export --connect jdbc:mysql://nn01.itversity.com/nyse_export --username nyse_ro --password itversity --table stocks_revenue_monthly_shitu --export-dir /apps/hive/warehouse/shubhaprasadsamal.db/stocks_revenue_monthly --input-fields-terminated-by '\001'


#### Solution - 2 :

* Sqoop Import:

sqoop import -Dorg.apache.sqoop.splitter.allow_text_splitter=true --connect jdbc:mysql://nn01.itversity.com/nyse --username nyse_ro --password itversity --table stocks_eod --hive-import --hive-table shubhaprasadsamal.stocks_eod --mysql-delimiters

hadoop fs -tail /apps/hive/warehouse/shubhaprasadsamal.db/stocks_eod/part-m-00000

* connect to Hive

Hive

use shubhaprasadsamal;

create table stocks_revenue_monthly 
row format delimited
fields terminated by ','
lines terminated by '\n'
as 
select stockticker, substr(tradedate, 1, 7) trademonth,
sum(volume) monthly_volume
from stocks_eod
group by stockticker, substr(tradedate, 1, 7);

* Connect to MySQL and create a table to where we want to export:

create table stocks_revenue_monthly_Shitansu
(
stockticker varchar(10),
trademonth varchar (15),
monthly_volume bigint(25)
);

* Sqoop Export:

sqoop export --connect jdbc:mysql://nn01.itversity.com/nyse_export --username nyse_ro --password itversity --table stocks_revenue_monthly_Shitansu --export-dir /apps/hive/warehouse/shubhaprasadsamal.db/stocks_revenue_monthly --mysql-delimiters


mysql> select * from stocks_revenue_monthly_Shitansu limit 10;