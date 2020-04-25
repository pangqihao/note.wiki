# 基于docker搭建elk日志采集服务的记录
## 镜像下载
```
docker run -p 5601:5601 -p 9200:9200 -p 5044:5044 -it --name elk sebp/elk
```

## 说明
+ es端口：9200
+ logstash端口：5044
+ kibana端口：5601

注意：
elasticsaerch运行需要的内存比较大，需要手动修改系统参数
```
//本次生效
sysctl -w vm.max_map_count=262144

//永久生效
vim /etc/sysctl.conf
添加一行
vm.max_map_count=262144
保存退出然后：sysctl -p

```

镜像下载完成之后启动，然后进入镜像里面，配置logstash接受日志的方式，这里配置为TCP

```
//进入docker里面
docker exec -it elk /bin/bash

//进入logstash的配置文件夹，类似nginx的配置文件夹，这里面的配置文件，lodstash启动的时候都会被执行
cd etc/logstash/conf.d/

//修改配置
vim 02-beats-input.conf

修改为：

input {    
    tcp {         
        port => 5044         
        codec => json_lines     
        
    } 
    
} 
output{  
    elasticsearch { 
    hosts => ["localhost:9200"] 
    
    } 
    
}

```
保存退出，然后重启容器

```
docker restart elk

```

下面就是logstash客户端在springboot项目中的使用
添加依赖
```

//losstash的依赖，如果spring-boot版本比较高，logstash的版本也要高一点，不然会报错
        <dependency>
            <groupId>net.logstash.logback</groupId>
            <artifactId>logstash-logback-encoder</artifactId>
            <version>5.3</version>
        </dependency>

```

写配置：
在resourse目录添加logback-spring.xml文件
+ 关于logback.xml和logback-spring.xml的区别：logback.xml会在spring-boot的application.yml配置之前加载，logback-spring.xml会在application.yml加载之后加载，如果日志的配置文件中使用了application.yml中的变量，比如application.name，就需要使用logback-soring.xml，官方推荐springboot项目使用logback-spring.xml这种方式。


文件内容为：

```
<?xml version="1.0" encoding="UTF-8"?>
<!--该日志将日志级别不同的log信息保存到不同的文件中 -->
<configuration>
    <include resource="org/springframework/boot/logging/logback/defaults.xml" />

    <springProperty scope="context" name="springAppName"
                    source="spring.application.name" />

    <!-- 日志在工程中的输出位置 -->
    <property name="LOG_FILE" value="${BUILD_FOLDER:-build}/${springAppName}" />

    <!-- 控制台的日志输出样式 -->
    <property name="CONSOLE_LOG_PATTERN"
              value="%clr(%d{yyyy-MM-dd HH:mm:ss.SSS}){faint} %clr(${LOG_LEVEL_PATTERN:-%5p}) %clr(${PID:- }){magenta} %clr(---){faint} %clr([%15.15t]){faint} %m%n${LOG_EXCEPTION_CONVERSION_WORD:-%wEx}}" />

    <!-- 控制台输出 -->
    <appender name="console" class="ch.qos.logback.core.ConsoleAppender">
        <filter class="ch.qos.logback.classic.filter.ThresholdFilter">
            <level>INFO</level>
        </filter>
        <!-- 日志输出编码 -->
        <encoder>
            <pattern>${CONSOLE_LOG_PATTERN}</pattern>
            <charset>utf8</charset>
        </encoder>
    </appender>

    <!-- 为logstash输出的JSON格式的Appender -->
    <appender name="logstash"
              class="net.logstash.logback.appender.LogstashTcpSocketAppender">
        <destination>127.0.0.1:5044</destination>
        <!-- 日志输出编码 -->
        <encoder
                class="net.logstash.logback.encoder.LoggingEventCompositeJsonEncoder">
            <providers>
                <timestamp>
                    <timeZone>UTC</timeZone>
                </timestamp>
                <pattern>
                    <pattern>
                        {
                        "severity": "%level",
                        "service": "${springAppName:-}",
                        "trace": "%X{X-B3-TraceId:-}",
                        "span": "%X{X-B3-SpanId:-}",
                        "exportable": "%X{X-Span-Export:-}",
                        "pid": "${PID:-}",
                        "thread": "%thread",
                        "class": "%logger{40}",
                        "rest": "%message"
                        }
                    </pattern>
                </pattern>
            </providers>
        </encoder>
    </appender>

    <!-- 日志输出级别 -->
    <root level="INFO">
        <appender-ref ref="console" />
        <appender-ref ref="logstash" />
    </root>
</configuration>

```

启动应用，输出一点日志，访问127.0.0.1:5601就可以看到日志内容，关于kibana的使用，下次学习。
加油！~