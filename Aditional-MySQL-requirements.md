# 1. Add the following entries to `.env`:
```env
#VALUES BELOW REQUIRED ONLY IF DATABASE_TYPE IS mysql
MYSQL_HOST=
MYSQL_USER=
MYSQL_PORT=
MYSQL_PASS=
MYSQL_DB=
```
# 2. Prepare the database:
###  a) Import the [database](https://bot.romail.ml/sql/nodebot.sql) using PHPMyAdmin (recommended) [Guide](https://docs.phpmyadmin.net/en/latest/import_export.html#import)
###  b) Import SQL dump of the [database](https://bot.romail.ml/sql/nodebot.xml)
###  c) Manually create the database table using the following structure:
```sql
CREATE TABLE `bot` (
  `SERVERID` varchar(18) NOT NULL,
  `SERVERNAME` varchar(64) NOT NULL,
  `PREFIX` varchar(2) NOT NULL DEFAULT '.',
  `COVCHID` varchar(18) DEFAULT NULL,
  `COVNEWID` varchar(18) DEFAULT NULL,
  `COVJUDID` varchar(18) DEFAULT NULL,
  `COVJUD` varchar(2) DEFAULT NULL,
  `COVVAC1ID` varchar(18) DEFAULT NULL,
  `COVVAC2ID` varchar(18) DEFAULT NULL,
  `JOINTIME` varchar(13) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

ALTER TABLE `bot` ADD PRIMARY KEY (`SERVERID`);

INSERT INTO `bot` (`SERVERID`, `SERVERNAME`, `JOINTIME`) VALUES ('DM', 'Direct Message', '0');
```