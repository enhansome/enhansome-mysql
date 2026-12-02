# awesome-mysql with stars

A curated list of awesome MySQL free and opensource software, libraries and resources. [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome) ⭐ 546,097 | 🐛 102 | 📅 2026-09-02

This list accepts and encourages pull requests. See [CONTRIBUTING](https://github.com/shlomi-noach/awesome-mysql/blob/master/CONTRIBUTING.md)

### Contents

* [Awesome MySQL](#awesome-mysql)
  * [Analysis](#analysis)
  * [Backup](#backup)
  * [Benchmarking](#benchmarking)
  * [Binlog Replication](#binlog-replication)
  * [ChatOps](#chatops)
  * [Configuration](#configuration)
  * [Connectors](#connectors)
  * [Deployment](#deployment)
  * [Development](#development)
  * [GUI](#gui)
  * [HA](#ha)
  * [MCP](#mcp)
  * [Proxy](#proxy)
  * [Replication](#replication)
  * [Schema](#schema)
  * [Security](#security)
  * [Server](#server)
  * [Sharding](#sharding)
  * [Toolkits](#toolkits)

* [Resources](#resources)
  * [E-Books](#e-books)

* [Incubating](#incubating)

## Analysis

*Performance, structure & data analysis tools*

* [Prometheus](https://github.com/prometheus/prometheus) ⭐ 68,089 | 🐛 1,178 | 🌐 Go | 📅 2026-12-01/[mysqld\_exporter](https://github.com/prometheus/mysqld_exporter) ⭐ 2,474 | 🐛 123 | 🌐 Go | 📅 2026-12-01 - Time series database for real-time monitoring and alerting.
* [MySQLTuner-perl](https://github.com/major/MySQLTuner-perl) ⭐ 9,477 | 🐛 31 | 🌐 Perl | 📅 2026-11-24 - A script that allows you to review a MySQL installation quickly and make adjustments to increase performance and stability.
* [innodb-ruby](https://github.com/jeremycole/innodb_ruby) ⭐ 1,795 | 🐛 21 | 🌐 Ruby | 📅 2026-04-28 - A parser for InnoDB file formats, in Ruby.
* [sql-tap](https://github.com/mickamy/sql-tap) ⭐ 1,596 | 🐛 2 | 🌐 Go | 📅 2026-11-24 - Real-time SQL traffic viewer.
* [Anemometer](https://github.com/box/Anemometer) ⭐ 1,389 | 🐛 60 | 🌐 JavaScript | 📅 2021-12-08 - Box SQL slow query monitor.
* [Dolphie](https://github.com/charles-001/dolphie) ⭐ 1,211 | 🐛 1 | 🌐 Python | 📅 2026-09-15 - a modern terminal tool for real-time analytics into MySQL/MariaDB & ProxySQL
* [innotop](https://github.com/innotop/innotop) ⭐ 801 | 🐛 27 | 🌐 Perl | 📅 2026-05-22 - a 'top' clone for MySQL with many features and flexibility.
* [pstop](https://github.com/sjmudd/ps-top) ⭐ 211 | 🐛 0 | 🌐 Go | 📅 2026-11-29 - a top-like program for MySQL, collecting, aggregating and displaying information from performance\_schema.
* [mysql-statsd](https://github.com/db-art/mysql-statsd) ⭐ 101 | 🐛 6 | 🌐 Python | 📅 2021-04-20 - A Python daemon to collect information from MySQL and send it via StatsD to Graphite.
* [MySQL Explain Analyzer](https://github.com/Preetam/explain-analyzer) ⭐ 98 | 🐛 4 | 🌐 TypeScript | 📅 2026-11-02 - A web-based analyzer of `EXPLAIN FORMAT=JSON` output, providing comments, scalability analysis and permalinks for saved samples.
* [ReliaDB EXPLAIN Analyzer](https://github.com/Mughees52/mysql-explain-analyzer) ⭐ 6 | 🐛 1 | 🌐 TypeScript | 📅 2026-04-14 - a browser-based MySQL and MariaDB EXPLAIN visualizer with issue detection, index recommendations, and query rewrites. 100% client-side.
* [Wireshark](https://gitlab.com/wireshark/wireshark/) - a protocol analyzer that can decode the MySQL protocol.

## Backup

*Backup/restore/recovery tools*

* [Dumpling](https://github.com/pingcap/tidb/tree/master/dumpling) ⭐ 40,798 | 🐛 7,842 | 🌐 Go | 📅 2026-12-02 - Logical, parallel backup/dumper tool for MySQL/TiDB written in GoLang - support csv format output and integrated as library
* [Databasus](https://github.com/databasus/databasus) ⭐ 9,370 | 🐛 6 | 🌐 TypeScript | 📅 2026-11-30 - tool for scheduled MySQL backups via web UI with external storages (local, S3, FTP, Google Drive, etc.), notifications (webhook, Discord, Slack, etc.) and team management.
* [MyDumper](https://github.com/mydumper/mydumper) ⭐ 3,260 | 🐛 53 | 🌐 C | 📅 2026-11-30 - Logical, parallel backup/dumper tool for MySQL
* [Portabase](https://github.com/Portabase/portabase) ⭐ 1,951 | 🐛 49 | 🌐 TypeScript | 📅 2026-11-30 - Agent-based platform for MySQL backups and restores with decentralized execution and centralized orchestration.
* [Percona Xtrabackup](https://github.com/percona/percona-xtrabackup) ⭐ 1,566 | 🐛 31 | 🌐 C++ | 📅 2026-11-30 - an open-source hot backup utility for MySQL - based servers that doesn’t lock your database during the backup.

## Benchmarking

*Tools to stress your servers*

* [Sysbench](https://github.com/akopytov/sysbench) ⭐ 6,818 | 🐛 218 | 🌐 C | 📅 2025-03-09 - a modular, cross-platform and multi-threaded benchmark tool.
* [HammerDB](https://github.com/TPC-Council/HammerDB) ⭐ 800 | 🐛 15 | 🌐 Tcl | 📅 2026-12-01 - An open-source database benchmark for MySQL/MariaDB and other open source and commercial databases.
* [TPCC-MySQL](https://github.com/Percona-Lab/tpcc-mysql) ⚠️ Archived (archived) - A port of the popular [TPCC](http://www.tpc.org/tpcc/) benchmark for MySQL.
* [go-tpc](https://github.com/pingcap/go-tpc) ⭐ 215 | 🐛 27 | 🌐 Go | 📅 2026-11-21 - A golang port of [TPCC](http://www.tpc.org/tpcc/) and [TPCH](http://www.tpc.org/tpch/) benchmark for MySQL.
* [iibench-mysql](https://github.com/tmcallaghan/iibench-mysql) ⭐ 47 | 🐛 3 | 🌐 Java | 📅 2017-12-04 - Java based version of the Index Insertion Benchmark for MySQL/Percona/MariaDB.

## Binlog-Replication

* [OLake](https://github.com/datazip-inc/olake-go) ⭐ 2,540 | 🐛 270 | 🌐 Go | 📅 2026-12-02 - Binlog-based CDC and full-load replication from MySQL to Apache Iceberg or Parquet, without Kafka or Spark
* [Kingbus](https://github.com/flike/kingbus) ⭐ 891 | 🐛 12 | 🌐 Go | 📅 2021-03-11 - A distributed MySQL binlog storage system built on Raft
* [DM](https://github.com/pingcap/tiflow) ⭐ 465 | 🐛 999 | 🌐 Go | 📅 2026-12-02 - A High-Availability data migration platform which supports migrating data from MySQL/MariaDB to TiDB and merging shard tables
* [mysql-ripple](https://github.com/google/mysql-ripple) ⚠️ Archived (archived) - Ripple, a server that can serve as a middleman in MySQL replication
* [dbtrail](https://github.com/dbtrail/dbtrail) ⭐ 77 | 🐛 24 | 🌐 Go | 📅 2026-12-02 - Analytical replica of MySQL: keeps tables as Parquet files fed from the binlog, queried with DuckDB

## ChatOps

*Scripts integrated into chat rooms*

* [Hubot MySQL ChatOps](https://github.com/samlambert/hubot-mysql-chatops) ⭐ 89 | 🐛 0 | 🌐 CoffeeScript | 📅 2014-03-09

## Configuration

*MySQL sample configuration and advisors*

* [mysql-compatibility-config](https://github.com/morgo/mysql-compatibility-config) ⭐ 94 | 🐛 1 | 🌐 Shell | 📅 2017-03-02 - make MySQL configuration behave more like newer (or older) releases of MySQL.

## Connectors

*MySQL connectors for various programming languages*

* [node-mysql](https://github.com/mysqljs/mysql) ⭐ 18,612 | 🐛 178 | 🌐 JavaScript | 📅 2024-06-25 - A pure Nodejs Javascript client implementing the MySQL protocol.
* [go-sql-driver](https://github.com/go-sql-driver/mysql) ⭐ 15,297 | 🐛 57 | 🌐 Go | 📅 2026-11-27 - a lightweight and fast MySQL-Driver for Go's (golang) database/sql package.
* [PyMySQL](https://github.com/PyMySQL/PyMySQL) ⭐ 7,856 | 🐛 25 | 🌐 Python | 📅 2026-11-09 - MySQL database connector for Python.
* [mysqlclient-python](https://github.com/PyMySQL/mysqlclient) ⭐ 2,544 | 🐛 4 | 🌐 Python | 📅 2026-11-18 - MySQL database connector for Python.
* [Ruby Mysql2 gem](https://github.com/brianmario/mysql2) ⭐ 2,273 | 🐛 76 | 🌐 Ruby | 📅 2026-10-21 - MySQL driver for Ruby and Rails projects.
* [MySQL Connector/J](https://github.com/mysql/mysql-connector-j) ⭐ 1,018 | 🐛 7 | 🌐 Java | 📅 2026-10-21 - a standardized database driver for the Java platforms and development.
* [MySQL Connector/Python](https://github.com/mysql/mysql-connector-python) ⭐ 948 | 🐛 9 | 🌐 Python | 📅 2026-11-14 - a standardized database driver for Python platforms and development.
* [MySQL Connector/C++](https://github.com/mysql/mysql-connector-cpp) ⭐ 710 | 🐛 0 | 🌐 C++ | 📅 2026-10-21 - Official C/C++ driver for MySQL.
* [wtx](https://github.com/c410-f3r/wtx) ⭐ 407 | 🐛 5 | 🌐 Rust | 📅 2026-11-26 - Client for MySQL/MariaDB/Percona written in Rust
* [MariaDB Connector/J](https://github.com/mariadb-corporation/mariadb-connector-j) ⭐ 366 | 🐛 8 | 🌐 Java | 📅 2026-12-01 - LGPL-licensed MariaDB Client Library for Java Applications.
* [MySQL Connector/NET](https://github.com/mysql/mysql-connector-net) ⭐ 335 | 🐛 5 | 🌐 C# | 📅 2026-10-22 - a standardized database driver for .Net platforms and development.
* [MySQL Connector/Node.js](https://github.com/mysql/mysql-connector-nodejs) ⭐ 160 | 🐛 0 | 🌐 JavaScript | 📅 2024-10-22 - Official Node.js driver for MySQL.
* [ballerinax/mysql](https://github.com/ballerina-platform/module-ballerinax-mysql) ⭐ 116 | 🐛 5 | 🌐 Ballerina | 📅 2026-11-13 - Official Ballerina connector for MySQL.
* [MyZql](https://github.com/speed2exe/myzql) ⭐ 83 | 🐛 2 | 🌐 Zig | 📅 2026-11-21 - MySQL and MariaDB driver in native Zig.
* [DBD::mysql](https://github.com/perl5-dbi/DBD-mysql) ⭐ 68 | 🐛 76 | 🌐 Perl | 📅 2026-10-20 - MySQL driver for the Perl5 Database Interface.
* [DBD::MariaDB](https://github.com/perl5-dbi/DBD-MariaDB) ⭐ 41 | 🐛 14 | 🌐 Perl | 📅 2026-12-01 - MariaDB and MySQL driver for the Perl5 Database Interface.
* [libAttachSQL](https://github.com/libattachsql/libattachsql) ⭐ 29 | 🐛 24 | 🌐 C++ | 📅 2020-08-28 - libAttachSQL is a lightweight, non-blocking C API for MySQL servers.
* [mex-mariadb](https://github.com/markuman/mex-mariadb) ⭐ 2 | 🐛 1 | 🌐 C | 📅 2022-11-04 - MIT licensed MariaDB/MySQL Client Library for GNU Octave and Matlab.
* [MySQL C API](https://dev.mysql.com/downloads/c-api/) - Official C driver for MySQL.
* [PHP mysqlnd](https://www.php.net/manual/en/book.mysqlnd.php) - MySQL native driver for PHP.

## Deployment

*MySQL deployment tools*

* [MariaDB4j](https://github.com/MariaDB4j/MariaDB4j) ⭐ 900 | 🐛 5 | 🌐 Java | 📅 2026-11-01 - A Java launcher to run MariaDB without installation or external dependencies.
* [dbdeployer](https://github.com/ProxySQL/dbdeployer) ⭐ 51 | 🐛 12 | 🌐 Go | 📅 2026-11-27 - A tool that installs one or more MySQL servers within seconds, easily, securely, and with full control.

## Development

*Tools to support MySQL-related development*

* [Flywaydb](https://github.com/flyway/flyway) ⭐ 10,228 | 🐛 267 | 🌐 Java | 📅 2026-11-19 - Database migrations; Evolve your database schema easily and reliably across all your instances
* [Liquibase](https://github.com/liquibase/liquibase) ⭐ 5,652 | 🐛 343 | 🌐 Java | 📅 2026-12-01 - Source control for your database
* [Test database](https://github.com/datacharmer/test_db) ⭐ 4,458 | 🐛 2 | 🌐 PLpgSQL | 📅 2026-11-27 - A sample MySQL database with an integrated test suite, used to test applications and servers
* [SQLE](https://github.com/actiontech/sqle/blob/main/README_en.md) ⭐ 1,502 | 🐛 202 | 🌐 Go | 📅 2026-11-30 - SQLE is a SQL audit platform for DBA or developer
* [Skeema](https://github.com/skeema/skeema) ⭐ 1,382 | 🐛 15 | 🌐 Go | 📅 2026-11-30 - Declarative pure-SQL schema management system for MySQL and MariaDB, with support for sharding and external online schema change tools
* [Shift](https://github.com/square/shift) ⭐ 738 | 🐛 29 | 🌐 Ruby | 📅 2026-09-08 - An application that helps you run schema migrations on MySQL databases
* [dbsafe](https://github.com/nethalo/dbsafe) ⭐ 15 | 🐛 5 | 🌐 Go | 📅 2026-11-29 - Pre-execution safety analysis for MySQL DDL/DML operations
* [cover\_me](https://github.com/verizonconnect/cover_me) ⭐ 0 | 🐛 1 | 🌐 Python | 📅 2026-09-30 - code coverage tool for mysql stored procedures and functions

## GUI

*GUI frontends & applications*

* [DBeaver](https://github.com/dbeaver/dbeaver/) ⭐ 52,597 | 🐛 3,333 | 🌐 Java | 📅 2026-12-02 - A cross-platform SQL and NoSQL database client.
* [ILLA Cloud](https://github.com/illacloud/illa-builder) ⭐ 12,370 | 🐛 43 | 🌐 TypeScript | 📅 2026-12-01 - Low-code internal tool builder integrated with Mysql, can be used as GUI for Mysql.
* [mycli](https://github.com/dbcli/mycli) ⭐ 12,007 | 🐛 1 | 🌐 Python | 📅 2026-12-01 - A Terminal Client for MySQL with AutoCompletion and Syntax Highlighting.
* [phpMyAdmin](https://github.com/phpmyadmin/phpmyadmin) ⭐ 7,983 | 🐛 990 | 🌐 PHP | 📅 2026-12-01 - a free software tool written in PHP, intended to handle the administration of MySQL over the Web.
* [Adminer](https://github.com/vrana/adminer/) ⭐ 7,976 | 🐛 1 | 🌐 PHP | 📅 2026-11-30 - Database management in a single PHP file.
* [Sequel Ace](https://github.com/Sequel-Ace/Sequel-Ace) ⭐ 7,567 | 🐛 193 | 🌐 Objective-C | 📅 2026-12-02 - a Mac database management application for working with MySQL databases.
* [TablePro](https://github.com/TableProApp/TablePro) ⭐ 6,576 | 🐛 59 | 🌐 Swift | 📅 2026-12-02 - Native macOS client for MySQL and many other databases with inline editing, SSH tunneling, and AI assistant. Free and open-source.
* [HeidiSQL](https://github.com/HeidiSQL/HeidiSQL) ⭐ 6,346 | 🐛 253 | 🌐 Pascal | 📅 2026-12-01 - MySQL GUI frontend for Windows.
* [OmniDB: Web tool for database management](https://github.com/OmniDB/OmniDB) ⭐ 3,277 | 🐛 330 | 🌐 JavaScript | 📅 2023-02-01
* [pspg](https://github.com/okbob/pspg) ⭐ 2,744 | 🐛 0 | 🌐 C | 📅 2026-11-29 - provides a pager with enhanced visualization and navigation for tabular data. Originally implemented for PostgreSQL, but also supports MySQL.
* [SQLyog Community edition](https://github.com/webyog/sqlyog-community) ⭐ 2,345 | 🐛 698 | 🌐 C++ | 📅 2026-08-25 - SQLyog Community edition. For Windows, works fine under wine in Mac and Linux
* [LibreDB Studio](https://github.com/libredb/libredb-studio) ⭐ 1,381 | 🐛 74 | 🌐 TypeScript | 📅 2026-12-02 - Browser-based SQL IDE for MySQL and nine other engines, deployed as a container or Helm chart next to the database.
* [Percona Monitoring and Management](https://github.com/percona/pmm) ⭐ 1,146 | 🐛 230 | 🌐 Go | 📅 2026-12-02 - An open-source platform for managing and monitoring MySQL performance.
* [MySQL Workbench](https://github.com/mysql/mysql-workbench) ⭐ 1,004 | 🐛 3 | 🌐 C++ | 📅 2026-04-23 - provides DBAs and developers an integrated tools environment for database design & modeling; SQL devleopment; database administration.
* [StackRender](https://github.com/stackrender/stackrender) ⭐ 560 | 🐛 0 | 🌐 TypeScript | 📅 2026-10-04 - Free and open-source database schema design and SQL migration generator for MySQL.
* [WebDB](https://github.com/WebDB-App/app) ⭐ 330 | 🐛 25 | 🌐 TypeScript | 📅 2025-06-10 – Open Source and Efficient Database IDE. Featuring Easy server connection, Modern ERD, Intelligent data generator, AI assistant, NoSQL structure manager, Time machine and Powerful query editor
* [squix](https://github.com/eduardofuncao/squix) ⭐ 276 | 🐛 12 | 🌐 Go | 📅 2026-11-04 - SQL command-line client with query management and interactive results.
* [MySQL Shell](https://github.com/mysql/mysql-shell/) ⭐ 228 | 🐛 3 | 🌐 C++ | 📅 2026-11-24 - Advanced client and code editor for MySQL that supports development and administration for the MySQL Server and MySQL InnoDB cluster (AdminAPI) with an interactive JavaScript, Python, or SQL interface.
* [Ocelot GUI](https://github.com/ocelot-inc/ocelotgui) ⭐ 64 | 🐛 2 | 🌐 C++ | 📅 2025-11-06 - GUI client for MySQL or MariaDB, including debugger.

## HA

*High availability solutions*

* [replication-manager](https://github.com/signal18/replication-manager) ⭐ 748 | 🐛 244 | 🌐 Go | 📅 2026-12-02 - a high availability solution to manage MariaDB 10.x and MySQL & Percona Server 5.7 GTID replication topologies.
* [Galera Cluster](https://github.com/codership/galera) ⭐ 498 | 🐛 255 | 🌐 C++ | 📅 2026-11-16 - a true Multimaster Cluster based on synchronous replication.
* [mha4mysql-node](https://github.com/yoshinorim/mha4mysql-node) ⭐ 408 | 🐛 15 | 🌐 Perl | 📅 2020-03-12 and [mha4mysql-manager](https://github.com/yoshinorim/mha4mysql-manager) ⭐ 1,509 | 🐛 73 | 🌐 Perl | 📅 2026-11-23 (both unmaintained) - Master High Availability Manager and tools for MySQL.
* [Orchestrator](https://github.com/ProxySQL/orchestrator) ⭐ 62 | 🐛 6 | 🌐 Go | 📅 2026-11-20 - MySQL replication topology management and High Availability solution.
* [Percona Replication Manager](https://github.com/percona/replication-manager) ⭐ 7 | 🐛 3 | 🌐 Shell | 📅 2026-01-07 - Asynchronous MySQL replication manager agent for Pacemaker. Supports file and GTID based replication, geo-distributed clusters using booth.

## MCP

* [MCP MariaDB Server](https://github.com/MariaDB/mcp) ⭐ 217 | 🐛 34 | 🌐 Python | 📅 2026-11-04 - the official MariaDB MCP server.
* [MySQL MCP Server](https://github.com/askdba/mysql-mcp-server) ⭐ 46 | 🐛 7 | 🌐 Go | 📅 2026-12-01 - Advanced MCP server exposing MySQL via the Model Context Protocol
* [TiDB MCP Server](https://pingcap.github.io/ai/integrations/tidb-mcp-server/) - MCP Server for TiDB.

## Proxy

*Proxies to MySQL*

* [ProxySQL](https://github.com/sysown/proxysql) ⭐ 6,969 | 🐛 1,220 | 🌐 C++ | 📅 2026-12-02 - High performance proxy for MySQL.
* [MySQL Router](https://dev.mysql.com/doc/mysql-router/en/) - MySQL Router is part of InnoDB cluster, and is a lightweight middleware that provides transparent routing between your application and back-end MySQL Servers.

## Replication

*Replication related software*

* [data-diff](https://github.com/datafold/data-diff) ⚠️ Archived (archived) - Command-line tool and Python library to efficiently diff rows across two different databases.

## Schema

*Add-on schemas*

* [sys](https://github.com/mysql/mysql-sys) ⚠️ Archived (archived) - A collection of views, functions and procedures to help MySQL administrators get insight in to MySQL Database usage. See [sys schema docs](https://dev.mysql.com/doc/refman/8.4/en/sys-schema.html)
* [common\_schema](https://github.com/shlomi-noach/common_schema) ⭐ 126 | 🐛 17 | 🌐 PLpgSQL | 📅 2020-03-21 - DBA's framework for MySQL, providing a function library, views library and QueryScript interpreter.

## Security

*Tools that prevents leaking of sensitive data from database (encryption, masking and tokenization, honey-pots, etc)*

* [Acra](https://github.com/cossacklabs/acra) ⭐ 1,502 | 🐛 30 | 🌐 Go | 📅 2026-04-23 - SQL database protection suite: strong selective encryption, SQL injections prevention, intrusion detection system.
* [myanon](https://github.com/ppomes/myanon) ⭐ 137 | 🐛 0 | 🌐 C | 📅 2026-11-30 - Streaming anonymizer for MySQL dump files, reading mysqldump output from stdin and writing anonymized data to stdout. Supports deterministic hashing, fixed values, JSON field anonymization, and Python extensions.
* [myldapsync](https://github.com/6eh01der/myldapsync) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2026-10-20 - Synchronize MySQL or MariaDB users with users in an LDAP directory.

## Server

*MySQL server flavors*

* [TiDB](https://github.com/pingcap/tidb) ⭐ 40,798 | 🐛 7,842 | 🌐 Go | 📅 2026-12-02 - A distributed HTAP database compatible with the MySQL protocol.
* [MySQL Server & MySQL Cluster](https://github.com/mysql/mysql-server) ⭐ 12,540 | 🐛 156 | 🌐 C++ | 📅 2026-12-01 - Official Oracle's MySQL server & MySQL Cluster distribution.
* [MariaDB](https://github.com/MariaDB/server) ⭐ 8,688 | 🐛 680 | 🌐 C++ | 📅 2026-12-02 - Community developed fork of MySQL server.
* [Percona Server](https://github.com/percona/percona-server) ⭐ 1,284 | 🐛 92 | 🌐 C++ | 📅 2026-12-01 - An enhanced, drop-in MySQL replacement.
* [MyVector](https://github.com/askdba/myvector) ⭐ 31 | 🐛 18 | 🌐 C++ | 📅 2026-12-01 - Native vector search plugin for MySQL, shipped as a server plugin.

## Sharding

*Sharding solutions/frameworks*

* [Vitess](https://github.com/vitessio/vitess) ⭐ 21,441 | 🐛 1,186 | 🌐 Go | 📅 2026-12-02 - vitess provides servers and tools which facilitate scaling of MySQL databases for large scale web services.
* [Jetpants](https://github.com/tumblr/jetpants) ⭐ 1,126 | 🐛 3 | 🌐 Ruby | 📅 2017-06-15 - An automation suite for managing large range sharding clusters, by Tumblr.

## Toolkits

*Toolkits, general purpose scripts*

* [sqlaxe](https://github.com/djberube/sqlaxe) ⭐ 9 | 🐛 1 | 🌐 Python | 📅 2026-08-17 - CLI tool for searching, filtering, formatting, and splitting SQL files.

- [gh-ost](https://github.com/github/gh-ost/) ⭐ 13,664 | 🐛 353 | 🌐 Go | 📅 2026-11-13 - GitHub's online schema migration for MySQL.
- [go-mysql](https://github.com/go-mysql-org/go-mysql) ⭐ 4,979 | 🐛 160 | 🌐 Go | 📅 2026-12-01 - A pure go library to handle MySQL network protocol and replication.
- [Percona Toolkit](https://github.com/percona/percona-toolkit) ⭐ 1,568 | 🐛 45 | 🌐 Perl | 📅 2026-11-30 - a collection of advanced command-line tools to perform a variety of MySQL server and system tasks that are too difficult or complex to perform manually.
- [UnDROP](https://github.com/twindb/undrop-for-innodb) ⚠️ Archived (archived) - a tool to recover data from dropped or corrupted InnoDB tables.
- [MySQL Utilities](https://github.com/mysql/mysql-utilities) ⚠️ Archived (deprecated) - a collection of command-line utilities, written in Python, that are used for maintaining and administering MySQL servers, either individually, or within Replication hierarchies.
- [Swoof](https://github.com/StirlingMarketingGroup/swoof) ⭐ 29 | 🐛 4 | 🌐 Go | 📅 2026-12-01 - Ultra fast MySQL table importer that stages swaps through temporary tables and supports file/clipboard targets.
- [sql-splitter](https://github.com/HelgeSverre/sql-splitter) ⭐ 18 | 🐛 5 | 🌐 Rust | 📅 2026-11-23 - High-performance CLI for splitting, merging, converting, validating, and sampling mysqldump files.

# Resources

*At this stage "resources" will not include websites, blogs, slides, presentation videos, etc. in fear of list size*

## e-books

*e-books as well as relevant materials on and around MySQL*

* [SQL-exercise](https://github.com/XD-DENG/SQL-exercise) ⭐ 1,544 | 🐛 8 | 📅 2023-11-11 - contains several SQL exercises, including the schema description figure, SQL code to build schema, questions and solutions in SQL. Based on wikibook [SQL Exercises](https://en.wikibooks.org/wiki/SQL_Exercises).
* [Database Systems Lecture Notes](http://spots.augusta.edu/caubert/db/ln/) - lecture notes on Database Systems (available in pdf, html, odt and markdown) including a Chapter on SQL that covers basic set-up, exercises and problems.

## Incubating

Projects that are known to be non-production and yet have either traction or substance that warrants exposure.

* [VillageSQL](https://github.com/villagesql/villagesql-server) ⭐ 197 | 🐛 407 | 🌐 C++ | 📅 2026-12-02 - A drop-in replacement for MySQL with extensions for the agentic AI era.
* [masume](https://github.com/masumedb/masume) ⭐ 109 | 🐛 0 | 🌐 Go | 📅 2026-11-10 - Keyboard-first terminal database client with AI chat and an MCP server.
* [InnoDump](https://github.com/PrzemekMalkowski/innodump) ⭐ 27 | 🐛 0 | 🌐 Go | 📅 2026-10-26 - Offline dump utility for InnoDB, MyISAM and MyRocks.

***

> _Enhansomed by [enhansome](https://github.com/enhansome) on 2026-12-02._
