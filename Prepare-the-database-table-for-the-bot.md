1. It is assumed to be known how to create a database and grant permissions.

---
2. Create table and populate with private message handling info
```sql
  CREATE TABLE `nodebot` (
 `SERVERID` varchar(18) NOT NULL,
 `SERVERNAME` varchar(64) NOT NULL,
 `PREFIX` varchar(2) NOT NULL DEFAULT '.',
 `COVCHID` varchar(18) DEFAULT NULL,
 `COVNEWID` varchar(18) DEFAULT NULL,
 `COVJUDID` varchar(18) DEFAULT NULL,
 `COVJUD` varchar(2) DEFAULT NULL,
 `COVVACID` varchar(18) DEFAULT NULL,
 `JOINTIME` varchar(64) NOT NULL,
 PRIMARY KEY (`SERVERID`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

INSERT INTO `nodebot`(`SERVERID`, `SERVERNAME`, `JOINTIME`) VALUES (0,"Direct Message",0);
  ```

---
3. Servers are automatically added to the table when bot joins.