# slow query logの導入

```sh
# dbにログイン
$ docker exec -it isucon7-qualifier-docker_db_1 bash
# mysqlを起動
$ mysql
# スローログクエリをONに設定し、ファイルに出力する
mysql> set global slow_query_log=1;
Query OK, 0 rows affected (0.00 sec)

mysql> set global long_query_time=1;
Query OK, 0 rows affected (0.00 sec)

mysql> set global log_queries_not_using_indexes=1;
Query OK, 0 rows affected (0.00 sec)

mysql> set global slow_query_log_file ='/var/log/mysql/slow_query.log';
Query OK, 0 rows affected (0.00 sec)

mysql> exit
Bye
```

# コンテナからホストマシンにログをコピー
```sh
$ docker cp isucon7-qualifier-docker_db_1:/var/log/mysql/slow_query.log slow_query.log
```

# 解析

https://ptune.jp/tech/how-to-check-mysql-slow-query/

imageのクエリに時間がかかっている
```
# Time: 2021-05-03T05:53:02.409300Z
# User@Host: isucon[isucon] @  [192.168.192.3]  Id:   459
# Query_time: 1.802691  Lock_time: 0.000024 Rows_sent: 13  Rows_examined: 1055
SET timestamp=1620021182;
SELECT name, data FROM image WHERE name = '8e4c19ddf58b761c97bbfcf7e6279f0c793c4156.png';
```
