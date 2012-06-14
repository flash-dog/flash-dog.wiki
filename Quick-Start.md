h1. log4jMongo
这个项目是从1个开源的项目修改而来，"Log4mongo":http://log4mongo.org/display/PUB/Log4mongo+for+Java
这是为了：
# 集中化管理日志，查看日志的时候不需要每台服务器去申请vpn和ssh
# 通过监控工具监控服务器状态，如和hyperic-hq集成
# 发挥mongo-db强大的"mapreduce":http://www.mongodb.org/display/DOCS/MapReduce 功能，去分析业务和用户行为

h1. QuickStart
# 下载"mongodb-driver":http://github.com/mongodb/mongo-java-driver/downloads
# 下载"log4j-mongo jar包":http://172.16.3.46:8081/nexus/service/local/artifact/maven/redirect?r=releases&g=org.log4mongo&a=log4mongo-java&v=0.7.1&e=jar
# 修改log4j.properties文件，增加：
log4j.appender.MongoDB=org.log4mongo.AsynMongoDbAppender
log4j.appender.MongoDB.threadCount=2
log4j.appender.MongoDB.databaseName=pay-api
log4j.appender.MongoDB.collectionName=log
log4j.appender.MongoDB.userName=mongolog
log4j.appender.MongoDB.password=mongolog
log4j.appender.MongoDB.hostname=172.16.3.47
log4j.appender.MongoDB.port=27017

log4j.rootLogger=info,stdout,MongoDB

这样日志就会输出到mongodb中

h1. AsynMongoDbAppender
原项目提供了一个MongoDbAppender，在mongodb出现故障或者性能问题时，会影响业务系统，因此增加了一个异步的日志输出器,可以通过threadCount设置后台工作线程，默认为2个


h1. mongodb
# 性能，插入速度非常快，在毫秒级
# 数据库大小，在一个具体项目，插入了174784条日志，文件大小为：460m，索引大小约：10m，mongodb默认会建一个objectId的索引，为timesstamp字段增加了一个索引后，索引大小为：16m
# 表类型，默认为普通的"collection":http://www.mongodb.org/display/DOCS/Collections  ，但log4j-mongo项目官方推荐为"capped collection":http://www.mongodb.org/display/DOCS/Capped+Collections ,这种类型，是固定表的大小，如10G，当达到上限时，插入的新数据将替换老数据 ，但这种表类型不支持分片
示例：对smspaylog表
db.smspaylog.drop() ;db.createCollection("smspaylog", {capped:true, size:10000000000});db.smspaylog.ensureIndex({timestamp:1})
#写在同一行，保证一次执行，执行时间比较长（近3分钟）

h1. maven仓库http://172.16.3.46
<dependency>
  <groupId>org.log4mongo</groupId>
  <artifactId>log4mongo-java</artifactId>
  <version>0.7.1</version>
</dependency>

h1. "SVN地址":https://svn2.sky-mobi.com:9991/svn/sanpcharge/SRC/commonserver/trunk/log4mongo-java
源代码包在mvn仓库中也有 "source":http://172.16.3.46:8081/nexus/service/local/artifact/maven/redirect?r=releases&g=org.log4mongo&a=log4mongo-java&v=0.7.1&e=jar&c=sources