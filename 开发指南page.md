# 开发指南
网上好多说没有相关的文档，其实也是本人太懒，只写了相关的ppt，最近完善了下一些比较高级的特性

## 配置文件
由于hsb是由cobar衍生而来，所以配置基本上和cobar类似，主要核心分为三个文件rule.xml，schema.xml，server.xml<br>
像另外的hsb.properties 里是用于定义公钥路径的，这个和druid一样的，是用来解密密码的<br>
里面配置属性, 例如：
publicKey=MFwwDQYJKoZIhvcNAQEBBQADSwAwSAJBAKHGwq7q2RmwuRgKxBypQHw0mYu4BQZ3eMsTrdK8E6igRcxsobUC7uT0SoxIjl1WveWniCASejoQtn/BY6hVKWsCAwEAAQ==<br>
log4j.xml这个就不用说了<br>
结构如下<br>
.<br>
├── assembly.xml<br>
├── bin<br>
│   ├── restart.sh<br>
│   ├── shutdown.sh<br>
│   ├── startup.bat<br>
│   └── startup.sh<br>
└── conf<br>
    ├── hsb.properties<br>
    ├── log4j.xml<br>
    ├── rule.xml<br>
    ├── schema.xml<br>
    └── server.xml<br>

在本地可以用src/resources下配置，也是这几个文件<br>

* server.xml<br>
这个主要是服务端的配置，没什么好说的，其中集群方案不要使用，同学们可以使用前端负载之类的代理访问整个集群，后面我在想要不要搞一个基于zk的mysql driver,这样就可以使用driver的方式HA访问集群<br>

```

<heisenberg:server>
	<!-- 系统参数定义，服务端口、管理端口，处理器个数、线程池等。 -->
	<system>
		<property name="serverPort">8045</property> 
                <!-- 应用端口 -->
		<property name="managerPort">4321</property>
                <!-- 管理端口 --> 
		<property name="initExecutor">16</property> 
		<property name="timerExecutor">4</property>
		<property name="managerExecutor">4</property>
		<property name="processors">8</property>
		<property name="processorHandler">16</property>
		<property name="processorExecutor">16</property>
		<property name="clusterHeartbeatUser">_HEARTBEAT_USER_</property>
		<property name="clusterHeartbeatPass">_HEARTBEAT_PASS_</property>
		<property name="dataNodeHeartbeatPeriod">300000</property>
	</system>

	<!-- 用户访问定义，用户名、密码、schema等信息。 -->
	<user name="test">
		<property name="password">test</property>
		<property name="schemas">test</property>
	</user> 
        <!-- 如果是需要加密 可以使用com.baidu.hsb.security.KeyPairGen 进行加解密
         <user name="schema1" needEncrypt="true">
		<property name="password"><![CDATA[加密串]]></property>
		<property name="schemas">test,test1,test3</property>
	</user>
       -->
</heisenberg:server>
```
* schema.xml相关配置
```
<heisenberg:schema xmlns:heisenberg="https://github.com/brucexx/heisenberg">
       <!-- 最外层的是用于定义对应的dataNode，如无单表不可路由 -->
	<schema name="test" dataNode="local_node">  
                 <!-- name为表名，dataNode为对应逻辑库名，shardName表示在数据查询过程中有test as t的别名，
                比如：explain select * from (select * from test union select * from test where id =1) as t where t.id in ('1',2,3,4,5,6);  ， rule 为对应的切分规则 -->
		<table name="test"  dataNode="local_node" shardName="t" rule="rule2"/>
                
	</schema>
       

	<dataNode name="local_node">
               <!--rwRule定义读写模式，这里的读写只有DML的读写分离,DDL,DAL等都是由主来承担，这里配置的是主从1:2的读从离，如果要彻底分离 m:0:s:1 -->
                <!--<property name="rwRule">m:1,s:2</property>-->
		<property name="dataSource">
			<dataSourceRef>localDB$0-3</dataSourceRef>
			<!-- dataSourceRef>ds_shard_slave$0-3</dataSourceRef
                        <dataSourceRef>disaster$0-3</dataSourceRef> -->
		</property>
		<property name="poolSize">5</property>
		<property name="coreSize">5</property>
		<property name="heartbeatSQL">select user()</property>
	</dataNode>

       <!-- 这里也可以加属性 needEncrypt="true" 这种 ,password和server.xml一样-->
	<dataSource name="localDB" type="mysql" >
		<property name="location">
			<location>127.0.0.1:3306/test$00-03</location>
		</property>
		<property name="user">root</property>
		<property name="password"></property>
                 <property name="needEncrypt">false</property>
	</dataSource>
</heisenberg:schema>
```
* rule.xml相关配置
```
<rule>
        <!--  这里对应着schema里的rule名字，forceHit为true的情况下不允许全表扫描；unless表示 exclude forceHit的意思，就是说在这些关键词的情况下，可以使用全表扫描 -->
	<tableRule name="rule1" forceHit="true" unless="SELECT,INSERT,UPDATE,DELETE,CALL">
<!--  对应着列，这里可以写多个列 -->
		<columns>INQUIRY_ID</columns>
<!--  对应着rule的规则，这里可以定义多个规则，每层过滤命中为止 ，比如dbRule第一个没有命中，会找下一个，
dbRule是采用velocity语法 ，不会的自行脑补，另外，默认有
org.apache.commons.lang.time.DateUtils，对应变量：$dateUtil
org.apache.commons.lang.StringUtils  $stringUtil
org.apache.commons.lang.math.NumberUtils  $numberUtil
这三个工具类在里面，提供给里面的语法使用
dbRule的返回值必须要是datasource 里面对应的索引值，比如你的schema库名定义的是ds_shard_slave$0-3，
那么dbRule返回值必须为0-3，否则会找不到datasource

tbRuleList的规则也是支持多规则，返回的值必须为实际的表名后缀，
比如你建的表是test_00,返回的是_00，

tbPrefix是作用是把全表的数据以及映射值放到cache里面，相当于定义，
这里rule1只有一个库，所以直接放的0库，放的对应的后缀
-->
		<dbRuleList>
			<dbRule><![CDATA[
                       #set($sub_str="0")
                       #!substr
                    ]]>
			</dbRule>
		</dbRuleList>
		<tbRuleList>
			<tbRule><![CDATA[
                       #set($sub_str=$INQUIRY_ID%4+"")
                       #set($prefix="_0"+$sub_str)
                       $!prefix
                    ]]>
			</tbRule>
		</tbRuleList>
		<tbPrefix>
				<![CDATA[ 
                    def map = [:];
                    def list = [];
                    for(int j=0; j<2; j++) {
                            list.add("_0"+j);
                    }
                    map.put(0,list);
                    return map; 
                ]]>
		</tbPrefix>
	</tableRule>
	<tableRule name="rule2" forceHit="true" unless="SELECT,INSERT,UPDATE,DELETE,CALL">
		<columns>ID</columns>
		<dbRuleList>
			<dbRule><![CDATA[
                       #set($sub_str="0")
                       #!substr
                    ]]>
			</dbRule>
		</dbRuleList>
		<tbRuleList>
			<tbRule><![CDATA[
					   #set($mId=$ID+"")
                       #set($sub_str=$!numberUtil.toInt($mId)%4+"")
                       #set($prefix="_0"+$sub_str)
                       $!prefix
                    ]]>
			</tbRule>
		</tbRuleList>
		<tbPrefix>
				<![CDATA[ 
                    def map = [:];
                    def list = [];
                    for(int j=0; j<4; j++) {
                            list.add("_0"+j);
                    }
                    map.put(0,list);
                    return map; 
                ]]>
		</tbPrefix>
	</tableRule>
	
</rule>
```
## 运行代码
下载代码 mvn eclipse一把，启动HeisenbergStartup这个类

```
hsb.home-->/Users/baidu/tmp/hsb
hsb.log.home-->/Users/baidu/tmp/hsb/logs
hsb.conf-->/Users/baidu/github/heisenberg/classes/
loading properties file[/Users/baidu/github/heisenberg/classes/hsb.properties]
backend BIO mode default..
start hsb time:8286ms 


```
然后
```
mysql -utest -ptest -P8045 -h127.0.0.1 -Dtest
Warning: Using a password on the command line interface can be insecure.
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 1
Server version: 5.1.48-heisenberg Heisenberg Server author:BAIDU_xiongzhao@baidu.com (private)email:brucest0078@gmail.com

Copyright (c) 2000, 2015, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> show databases;
+----------+
| DATABASE |
+----------+
| test     |
+----------+
1 row in set (0.00 sec)

mysql> use test;
rReading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Database changed
mysql> show tables;
+----------------+
| Tables_in_test |
+----------------+
| test           |
| test_00        |
| test_01        |
| test_02        |
| test_03        |
+----------------+
5 rows in set (0.02 sec)

mysql> explain select * from test;
+------------+-------------------------+
| DATA_NODE  | SQL                     |
+------------+-------------------------+
| local_node | SELECT * FROM `test_00` |
| local_node | SELECT * FROM `test_01` |
| local_node | SELECT * FROM `test_02` |
| local_node | SELECT * FROM `test_03` |
+------------+-------------------------+
4 rows in set (0.02 sec)

mysql> explain select count(*) from test;
+------------+--------------------------------+
| DATA_NODE  | SQL                            |
+------------+--------------------------------+
| local_node | SELECT COUNT(*) FROM `test_00` |
| local_node | SELECT COUNT(*) FROM `test_01` |
| local_node | SELECT COUNT(*) FROM `test_02` |
| local_node | SELECT COUNT(*) FROM `test_03` |
+------------+--------------------------------+
4 rows in set (0.01 sec)

mysql> select count(*) from test;
+----------+
| COUNT(*) |
+----------+
|        2 |
+----------+
1 row in set (0.04 sec)

mysql> explain select t.name from (select * from test ) as t left join test on t.id=test.id where t.id in ('1',2,3,4,5,6);
+------------+----------------------------------------------------------------------------------------------------------------+
| DATA_NODE  | SQL                                                                                                            |
+------------+----------------------------------------------------------------------------------------------------------------+
| local_node | SELECT t.name FROM (SELECT * FROM `test_00`) AS T LEFT JOIN `test_00` ON t.id = test.id WHERE t.id IN (4)      |
| local_node | SELECT t.name FROM (SELECT * FROM `test_01`) AS T LEFT JOIN `test_01` ON t.id = test.id WHERE t.id IN ('1', 5) |
| local_node | SELECT t.name FROM (SELECT * FROM `test_02`) AS T LEFT JOIN `test_02` ON t.id = test.id WHERE t.id IN (2, 6)   |
| local_node | SELECT t.name FROM (SELECT * FROM `test_03`) AS T LEFT JOIN `test_03` ON t.id = test.id WHERE t.id IN (3)      |
+------------+----------------------------------------------------------------------------------------------------------------+
4 rows in set (0.30 sec)

mysql> select * from test;
+----+---------+---------------------+
| id | name    | create              |
+----+---------+---------------------+
|  1 | brucexx | 2018-08-02 10:33:15 |
|  2 | brucexx | 2018-08-02 10:33:15 |
+----+---------+---------------------+
2 rows in set (0.02 sec)

```
explain这个命令不再用于看执行过程，而是用于查看语句的路由过程
下面再来看看管理命令
```
mysql -utest -ptest -P4321 -h127.0.0.1 -Dtest
Warning: Using a password on the command line interface can be insecure.
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 4
Server version: 5.1.48-heisenberg CobarManager@Alibaba

Copyright (c) 2000, 2015, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> show @@help;
+--------------------------------------+-----------------------------------+
| STATEMENT                            | DESCRIPTION                       |
+--------------------------------------+-----------------------------------+
| clear @@slow where datanode = ?      | Clear slow sql by datanode        |
| clear @@slow where schema = ?        | Clear slow sql by schema          |
| kill @@connection id1,id2,...        | Kill the specified connections    |
| offline                              | Change Cobar status to OFF        |
| online                               | Change Cobar status to ON         |
| reload @@config                      | Reload all config from file       |
| reload @@route                       | Reload route config from file     |
| reload @@user                        | Reload user config from file      |
| rollback @@config                    | Rollback all config from memory   |
| rollback @@route                     | Rollback route config from memory |
| rollback @@user                      | Rollback user config from memory  |
| show @@backend                       | Report backend connection status  |
| show @@command                       | Report commands status            |
| show @@connection                    | Report connection status          |
| show @@connection.sql                | Report connection sql             |
| show @@database                      | Report databases                  |
| show @@datanode                      | Report dataNodes                  |
| show @@datanode where schema = ?     | Report dataNodes                  |
| show @@datasource                    | Report dataSources                |
| show @@datasource where dataNode = ? | Report dataSources                |
| show @@heartbeat                     | Report heartbeat status           |
| show @@parser                        | Report parser status              |
| show @@processor                     | Report processor status           |
| show @@router                        | Report router status              |
| show @@server                        | Report server status              |
| show @@slow where datanode = ?       | Report datanode slow sql          |
| show @@slow where schema = ?         | Report schema slow sql            |
| show @@sql where id = ?              | Report specify SQL                |
| show @@sql.detail where id = ?       | Report execute detail status      |
| show @@sql.execute                   | Report execute status             |
| show @@sql.slow                      | Report slow SQL                   |
| show @@threadpool                    | Report threadPool status          |
| show @@time.current                  | Report current timestamp          |
| show @@time.startup                  | Report startup timestamp          |
| show @@version                       | Report Cobar Server version       |
| stop @@heartbeat name:time           | Pause dataNode heartbeat          |
| switch @@datasource name:index       | Switch dataSource                 |
+--------------------------------------+-----------------------------------+
37 rows in set (0.01 sec)

mysql> reload @@config;
Query OK, 1 row affected (0.09 sec)
Reload config success

mysql>  show @@connection  
    -> ;
+------------+------+-----------+-------+------------+--------+---------+--------+---------+---------------+----------------+-------------+------------+----------+
| PROCESSOR  | ID   | HOST      | PORT  | LOCAL_PORT | SCHEMA | CHARSET | NET_IN | NET_OUT | ALIVE_TIME(S) | WRITE_ATTEMPTS | RECV_BUFFER | SEND_QUEUE | CHANNELS |
+------------+------+-----------+-------+------------+--------+---------+--------+---------+---------------+----------------+-------------+------------+----------+
| Processor1 |    4 | 127.0.0.1 | 49413 |       4321 | NULL   | utf8    |    197 |    2168 |           101 |              0 |        4096 |          0 |     NULL |
| Processor2 |    2 | 127.0.0.1 | 49395 |       8045 | NULL   | utf8    |    139 |     335 |           125 |              0 |        4096 |          0 |        0 |
+------------+------+-----------+-------+------------+--------+---------+--------+---------+---------------+----------------+-------------+------------+----------+
2 rows in set (0.02 sec)

mysql> ;
ERROR: 
No query specified

mysql>  show @@connection;
+------------+------+-----------+-------+------------+--------+---------+--------+---------+---------------+----------------+-------------+------------+----------+
| PROCESSOR  | ID   | HOST      | PORT  | LOCAL_PORT | SCHEMA | CHARSET | NET_IN | NET_OUT | ALIVE_TIME(S) | WRITE_ATTEMPTS | RECV_BUFFER | SEND_QUEUE | CHANNELS |
+------------+------+-----------+-------+------------+--------+---------+--------+---------+---------------+----------------+-------------+------------+----------+
| Processor1 |    4 | 127.0.0.1 | 49413 |       4321 | NULL   | utf8    |    219 |    2800 |           118 |              0 |        4096 |          0 |     NULL |
| Processor2 |    2 | 127.0.0.1 | 49395 |       8045 | NULL   | utf8    |    139 |     335 |           143 |              0 |        4096 |          0 |        0 |
| Processor4 |    5 | 127.0.0.1 | 49436 |       8045 | NULL   | utf8    |    139 |     335 |             4 |              0 |        4096 |          0 |        0 |
+------------+------+-----------+-------+------------+--------+---------+--------+---------+---------------+----------------+-------------+------------+----------+
3 rows in set (0.00 sec)
```
比如我杀掉一个连接
```

mysql> kill @@connection 6;
Query OK, 1 row affected (0.00 sec)

mysql>  show @@connection;
+------------+------+-----------+-------+------------+--------+---------+--------+---------+---------------+----------------+-------------+------------+----------+
| PROCESSOR  | ID   | HOST      | PORT  | LOCAL_PORT | SCHEMA | CHARSET | NET_IN | NET_OUT | ALIVE_TIME(S) | WRITE_ATTEMPTS | RECV_BUFFER | SEND_QUEUE | CHANNELS |
+------------+------+-----------+-------+------------+--------+---------+--------+---------+---------------+----------------+-------------+------------+----------+
| Processor1 |    4 | 127.0.0.1 | 49413 |       4321 | NULL   | utf8    |    373 |    5447 |           309 |              0 |        4096 |          0 |     NULL |
| Processor2 |    2 | 127.0.0.1 | 49395 |       8045 | NULL   | utf8    |    139 |     335 |           333 |              0 |        4096 |          0 |        0 |
| Processor5 |    6 | 127.0.0.1 | 49451 |       8045 | NULL   | utf8    |    139 |     335 |            73 |              0 |        4096 |          0 |        0 |
+------------+------+-----------+-------+------------+--------+---------+--------+---------+---------------+----------------+-------------+------------+----------+
3 rows in set (0.00 sec)

mysql>  show @@connection;
+------------+------+-----------+-------+------------+--------+---------+--------+---------+---------------+----------------+-------------+------------+----------+
| PROCESSOR  | ID   | HOST      | PORT  | LOCAL_PORT | SCHEMA | CHARSET | NET_IN | NET_OUT | ALIVE_TIME(S) | WRITE_ATTEMPTS | RECV_BUFFER | SEND_QUEUE | CHANNELS |
+------------+------+-----------+-------+------------+--------+---------+--------+---------+---------------+----------------+-------------+------------+----------+
| Processor1 |    4 | 127.0.0.1 | 49413 |       4321 | NULL   | utf8    |    395 |    6145 |           321 |              0 |        4096 |          0 |     NULL |
| Processor2 |    2 | 127.0.0.1 | 49395 |       8045 | NULL   | utf8    |    139 |     335 |           346 |              0 |        4096 |          0 |        0 |
| Processor6 |    7 | 127.0.0.1 | 49461 |       8045 | NULL   | utf8    |    125 |     210 |             5 |              0 |        4096 |          0 |        0 |
+------------+------+-----------+-------+------------+--------+---------+--------+---------+---------------+----------------+-------------+------------+----------+
3 rows in set (0.00 sec)

mysql> select * from test;
ERROR 2013 (HY000): Lost connection to MySQL server during query
mysql> select * from test;
ERROR 2006 (HY000): MySQL server has gone away
No connection. Trying to reconnect...
Connection id:    7
Current database: test

ERROR 1046 (HY000): No database selected
mysql> 

```
由于BIO杀掉后不会立即出现，只有发生查询才会体现出来，然后重新建立新的连接
