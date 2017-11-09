-- 查看8080端口所在应用
lsof -i:8080

ps -ef|grep java

tail -f catalina.2017-10-20.out 实时查看请求日志信息
grep "notify" catalina.2017-10-20.out  查看异步通知回调请求是否ok