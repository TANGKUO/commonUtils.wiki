Microsoft Windows [版本 6.1.7601]
版权所有 (c) 2009 Microsoft Corporation。保留所有权利。

C:\Windows\system32>cd C:\Program Files\RabbitMQServer\rabbitmq_server-3.7.2\sbi
n

C:\Program Files\RabbitMQServer\rabbitmq_server-3.7.2\sbin>rabbitmq-plugins enab
le rabbitmq_management
^C终止批处理操作吗(Y/N)? n

C:\Program Files\RabbitMQServer\rabbitmq_server-3.7.2\sbin>rabbitmq-plugins enab
le rabbitmq_management
Enabling plugins on node rabbit@yangaiyong:
rabbitmq_management
The following plugins have been configured:
  rabbitmq_management
  rabbitmq_management_agent
  rabbitmq_web_dispatch
Applying plugin configuration to rabbit@yangaiyong...
Plugin configuration unchanged.

C:\Program Files\RabbitMQServer\rabbitmq_server-3.7.2\sbin>rabbitmq-plugins.bat
enable rabbitmq_management
Enabling plugins on node rabbit@yangaiyong:
rabbitmq_management
The following plugins have been configured:
  rabbitmq_management
  rabbitmq_management_agent
  rabbitmq_web_dispatch
Applying plugin configuration to rabbit@yangaiyong...
Plugin configuration unchanged.

C:\Program Files\RabbitMQServer\rabbitmq_server-3.7.2\sbin>rabbitmq-service.bat
stop
RabbitMQ 服务正在停止.......
RabbitMQ 服务已成功停止。


C:\Program Files\RabbitMQServer\rabbitmq_server-3.7.2\sbin>rabbitmq-service.bat
install
RabbitMQ service is already present - only updating service parameters

C:\Program Files\RabbitMQServer\rabbitmq_server-3.7.2\sbin>rabbitmq-service.bat
start
RabbitMQ 服务正在启动 .
RabbitMQ 服务已经启动成功。


C:\Program Files\RabbitMQServer\rabbitmq_server-3.7.2\sbin>


http://blog.csdn.net/mooreliu/article/details/44673845;
http://blog.csdn.net/hzw19920329/article/details/53156015;
http://www.rabbitmq.com/;

---按照步骤执行后，界面管理控制台启动成功
http://127.0.0.1:15672/#/

-- maven项目依赖操作jar
<dependency>
			<groupId>com.rabbitmq</groupId>
			<artifactId>amqp-client</artifactId>
			<version>3.6.0</version>
		</dependency>

-- windows10 


C:\Windows\system32>cd C:\Program Files\RabbitMQServer\rabbitmq_server-3.7.3\sbin

C:\Program Files\RabbitMQServer\rabbitmq_server-3.7.3\sbin>rabbitmq-plugins enable rabbitmq_management
Enabling plugins on node rabbit@LAPTOP-L4UQ5GIM:
rabbitmq_management
The following plugins have been configured:
  rabbitmq_management
  rabbitmq_management_agent
  rabbitmq_web_dispatch
Applying plugin configuration to rabbit@LAPTOP-L4UQ5GIM...
The following plugins have been enabled:
  rabbitmq_management
  rabbitmq_management_agent
  rabbitmq_web_dispatch

enabled 3 plugins.
Offline change; changes will take effect at broker restart.

C:\Program Files\RabbitMQServer\rabbitmq_server-3.7.3\sbin>

