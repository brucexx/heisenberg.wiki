# 开发指南
网上好多说没有相关的文档，其实也是本人太懒，只写了相关的ppt，最近完善了下一些比较高级的特性

## 配置文件
由于hsb是由cobar衍生而来，所以配置基本上和cobar类似，主要核心分为三个文件rule.xml，schema.xml，server.xml
像另外的
hsb.properties 里是用于定义公钥路径的，这个和druid一样的，是用来解密密码的
里面配置属性, 例如：
publicKey=MFwwDQYJKoZIhvcNAQEBBQADSwAwSAJBAKHGwq7q2RmwuRgKxBypQHw0mYu4BQZ3eMsTrdK8E6igRcxsobUC7uT0SoxIjl1WveWniCASejoQtn/BY6hVKWsCAwEAAQ==
log4j.xml这个就不用说了
结构如下
.
├── assembly.xml
├── bin
│   ├── restart.sh
│   ├── shutdown.sh
│   ├── startup.bat
│   └── startup.sh
└── conf
    ├── hsb.properties
    ├── log4j.xml
    ├── rule.xml
    ├── schema.xml
    └── server.xml

在本地可以用src/resources下配置，也是这几个文件

* server.xml
这个主要是服务端的配置，没什么好说的，其中集群方案不要使用，同学们可以使用前端负载之类的代理访问整个集群，后面我在想要不要搞一个基于zk的mysql driver,这样就可以使用driver的方式HA访问集群

<heisenberg:server xmlns:heisenberg="https://github.com/brucexx/heisenberg">

	<!-- 系统参数定义，服务端口、管理端口，处理器个数、线程池等。 -->
	<system>
		<property name="serverPort">8045</property>  **应用端口**
		<property name="managerPort">4321</property> **管理端口**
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

* schema.xml相关配置
<heisenberg:schema xmlns:heisenberg="https://github.com/brucexx/heisenberg">
	<schema name="test" dataNode="local_node">
		<table name="test" dataNode="local_node" shardName="t" rule="rule2"/>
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


	<dataSource name="localDB" type="mysql">
		<property name="location">
			<location>127.0.0.1:3306/test</location>
		</property>
		<property name="user">root</property>
		<property name="password"></property>
	</dataSource>
</heisenberg:schema>
