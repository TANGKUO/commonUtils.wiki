ELK 日志改造：
     
   请各位，按照以下5步骤 进行改造。

1》Java 文件新增：

 package com.sdj.jiajiepay.xx.init

public class InitServlet extends HttpServlet {
	private static final long serialVersionUID = 1L;
	public void init(ServletConfig config) throws ServletException {
		String sys = PropertiesUtil.getPropertiesValue("server.sys");
		String appId = PropertiesUtil.getPropertiesValue("server.appId");
		String nodeId = PropertiesUtil.getPropertiesValue("server.nodeId");
		System.setProperty("catalina.sys", sys);
		System.setProperty("catalina.appid", appId);
		System.setProperty("catalina.nodeid", nodeId);
		System.out.println("初始化servlet更改环境变量并准备初始化log4j");
	}
}

2》pom.xml 配置文件
<!-- kafka -->
		<dependency>
			<groupId>org.apache.kafka</groupId>
			<artifactId>kafka-clients</artifactId>
			<version>0.10.2.0</version>
		</dependency>
		<dependency>
			<groupId>org.apache.kafka</groupId>
			<artifactId>kafka_2.10</artifactId>
			<version>0.10.2.0</version>
		</dependency>
		<dependency>
			<groupId>org.apache.kafka</groupId>
			<artifactId>kafka-log4j-appender</artifactId>
			<version>0.10.2.0</version>
		</dependency>
		<dependency>
			<groupId>com.google.guava</groupId>
			<artifactId>guava</artifactId>
			<version>18.0</version>
		</dependency>
		<dependency>
			<groupId>jline</groupId>
			<artifactId>jline</artifactId>
			<version>0.9.94</version>
		</dependency>
		<dependency>
			<groupId>net.sf.jopt-simple</groupId>
			<artifactId>jopt-simple</artifactId>
			<version>3.2</version>
		</dependency>
		<dependency>
			<groupId>org.scala-lang</groupId>
			<artifactId>scala-library</artifactId>
			<version>2.9.2</version>
		</dependency>
		<dependency>
			<groupId>org.xerial.snappy</groupId>
			<artifactId>snappy-java</artifactId>
			<version>1.0.5</version>
		</dependency>
		<dependency>
			<groupId>com.101tec</groupId>
			<artifactId>zkclient</artifactId>
			<version>0.3</version>
		</dependency>
		<dependency>
			<groupId>org.apache.zookeeper</groupId>
			<artifactId>zookeeper</artifactId>
			<version>3.3.4</version>
		</dependency>	  

3》更改  log4j.xml 文件，请看附件 log4j.xml
<appender name="FILEOUT" class="org.apache.log4j.RollingFileAppender">
		<param name="Encoding" value="UTF-8" />
		<param name="File"
			value="${catalina.fileout}/online-cmbc-quick-P440100/online-cmbc-quick-P440100.log" />
		<param name="Append" value="true" />
		<param name="MaxFileSize" value="10000KB" />
		<param name="MaxBackupIndex" value="50" />
		<layout class="org.apache.log4j.PatternLayout">
			<param name="ConversionPattern"
				value="{&quot;tp&quot;:&quot;LOG&quot;, &quot;tm&quot;:&quot;%d&quot;, &quot;lv&quot;:&quot;%p&quot;, &quot;st&quot;:&quot;${catalina.sys}&quot;, &quot;ap&quot;:&quot;${catalina.appid}&quot;, &quot;nd&quot;:&quot;${catalina.nodeid}&quot;, &quot;td&quot;:&quot;[%t]&quot;, &quot;dt&quot;:&quot;%m&quot;, &quot;pg&quot;:&quot;%c_%F_%L&quot;} %n" />
		</layout>
		<filter class="org.apache.log4j.varia.LevelRangeFilter">
			<param name="LevelMin" value="INFO" />
			<param name="LevelMax" value="ERROR" />
		</filter>
	</appender>
	<appender name="KAFKAOUT"
		class="org.apache.kafka.log4jappender.KafkaLog4jAppender">
		<param name="topic" value="logstash" />
		<param name="brokerList" value="${catalina.kafkaout}" />
		<param name="compressionType" value="none" />
		<param name="syncSend" value="false" />
		<layout class="org.apache.log4j.PatternLayout">
			<param name="ConversionPattern"
				value="{&quot;tp&quot;:&quot;LOG&quot;, &quot;tm&quot;:&quot;%d&quot;, &quot;lv&quot;:&quot;%p&quot;, &quot;st&quot;:&quot;${catalina.sys}&quot;, &quot;ap&quot;:&quot;${catalina.appid}&quot;, &quot;nd&quot;:&quot;${catalina.nodeid}&quot;, &quot;td&quot;:&quot;[%t]&quot;, &quot;dt&quot;:&quot;%m&quot;, &quot;pg&quot;:&quot;%c_%F_%L&quot;} %n" />
		</layout>
	</appender>

<!-- root部分定义了log4j的默认输出级别和方式 -->
	<root>
		<priority value="INFO" /><!-- 接受INFO级别以上的日志 -->
		<appender-ref ref="STDOUT" />
		<appender-ref ref="DEBUG" />
		<appender-ref ref="INFO" /><!-- 输出到INFO这个appender -->
		<appender-ref ref="WARN" />
		<appender-ref ref="ERROR" />
		<appender-ref ref="FILEOUT" />
		<appender-ref ref="KAFKAOUT" />
	</root>
4》web.xml
<servlet>
	<servlet-name>initServlet</servlet-name>
	<servlet-class>com.sdj.jiajiepay.online.init.InitServlet</servlet-class>
	<load-on-startup>1</load-on-startup>
</servlet>




5》本地开发环境，tomcat


-Dcatalina.fileout=/data/app/logs -Dcatalina.kafkaout=10.4.4.13:9093,10.4.4.14:9093

6》linux  环境

bin/catalina.sh
JAVA_OPTS=' -Xms1024m -Xmx2048m -XX:PermSize=512m -XX:MaxPermSize=512m -Dcatalina.fileout=/data/app/logs -Dcatalina.kafkaout=10.4.4.13:9093,10.4.4.14:9093'

