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
		<property name="dataSource">
			<dataSourceRef>localDB</dataSourceRef>
			<!-- slave,暂无 -->
			<!-- dataSourceRef>ds_shard_slave$0-3</dataSourceRef -->
		</property>
		<property name="poolSize">5</property>
		<property name="coreSize">5</property>
		<property name="heartbeatSQL">select user()</property>
	</dataNode>

       <!-- 这里也可以加属性 needEncrypt="true" 这种 ,password和server.xml一样-->
	<dataSource name="localDB" type="mysql" >
		<property name="location">
			<location>127.0.0.1:3306/test</location>
		</property>
		<property name="user">root</property>
		<property name="password"></property>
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