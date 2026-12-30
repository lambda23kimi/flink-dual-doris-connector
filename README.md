# Flink Connector for Dual Doris Clusters

This project is a custom implementation of a Flink Connector, which has been forked from https://github.com/apache/doris-flink-connector tag 113_2.12-1.0.3. The main goal of this project is to extend the capabilities of the original implementation by enabling data to be simultaneously written to two Doris clusters, thereby achieving synchronization between a primary and a secondary cluster.

## Features

* Supports writing data to two Doris clusters simultaneously

## Usage Example

This is an example of how to use the Flink Connector for Multiple Doris Clusters in your Flink application:

```sql
%flink.ssql()
drop table if exists database.table;
create table database.table (
    field tyeps,
    ...
) with (
    'connector' = 'doris-dual-cluster',
    'master.fenodes' = 'xx.x.xx.xx:8030',
    'slave.fenodes' = 'xx.x.xx.xx:8030',
    'table.identifier' = 'your_doris.table',
    'username' = 'xxx',
    'password' = 'xxx'
);
```

If both `master.fenodes` and `slave.fenodes` are configured at the same time, data will be written to both clusters simultaneously. If only one of them is configured, data will only be written to one cluster.
