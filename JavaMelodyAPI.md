GITLABAPM / JavaProbe

Search in this project
 User activity
Activity
Files
Commits
Network
Graphs
Issues 1
Merge Requests 0
Wiki
Home
Pages
 Git Access
 New Page
home Page History  Edit
Java Probe API 使用说明文档
开放接口使用说明
1.功能名称：获取相应指标rrd文件中最后一次存储值
Description

获取相应指标RRD文件中最后一次存入的值，支持多指标同时取值，用'，'分割

URI定义

http://localhost:8080/appName/monitoring?part=lastValue&graph=metric1,metric2

HTTPMethod

GET

Reponse Type

String

Metirc
usedMemory, cpu, httpSessions, activeThreads, activeConnections, usedConnections, gc, threadCount, loadedClassesCount, usedNonHeapMemory, usedPhysicalMemorySize, usedSwapSpaceSize, httpSessionsMeanAge，httpHitsRate, httpMeanTimes, httpSystemErrors (sql,spring，jsp)，systemLoad,，tomcatBusyThreads, tomcatBytesReceived,tomcatBytesSent,fileDescriptors,Free_disk_space, DeadLockThreads, RunningThreads，Http_Cpu_Time_Sum，Http_Durations_Sum，Http_Error_Hits，Http_Gobal_Hits，HTTP_SYSTEM_ERROR，Http2xxNum，Http4xxNum，Http5xxNum
Example

String  URI  = http://localhost:8080/appName/monitoring?part=lastValue&graph=cpu,gc
String result = null;
        HttpGet request = null;
        HttpClient client = null;
        try {
            if ("https".equals(url.substring(0, 5))) {
                client = new MySSLSocketFactory();
            } else {
                client = new DefaultHttpClient();
            }

            client.getParams().setParameter(
                    CoreConnectionPNames.CONNECTION_TIMEOUT, 30000);// 连接时间
            client.getParams().setParameter(CoreConnectionPNames.SO_TIMEOUT,
                    30000);// 数据传输时间
            request = new HttpGet(new URI(URI));
            request.setHeader("Connection", "close");
            HttpResponse response = null;
            response = client.execute(request);
            response.setHeader("Connection", "close");
            int statusCode = response.getStatusLine().getStatusCode();
            if (statusCode >= 400) {
                return null;
            }
            HttpEntity entity = response.getEntity();
            result = EntityUtils.toString(entity);
        } catch (ClientProtocolException e) {
            log.error("ClientProtocolException [" + url + "]", e);
        } catch (IOException e) {
            log.error("IOException [" + url + "]", e);
        } catch (ParseException e) {
            log.error("ParseException [" + url + "]", e);
        } catch (Exception e) {
            log.error(e.getMessage());
        } finally {
            if (request != null) {
                // 释放连接
                request.abort();
            }
        }
Request Example

GET http://10.4.55.160:8080/apm/monitoring?part=lastValue&graph=cpu,HttpSessions
Response Example

0.0,0.0
2.功能名称：获取JMX相应指标
Description

可获取java管理Bean中的指标数据

URI定义

http://localhost:8080/appName/monitoring?jmxValue=Catalina:type=GlobalRequestProcessor,name=http-8080.bytesSent|java.lang:type=OperatingSystem.ProcessCpuTime

HTTPMethod

GET

Reponse Type

String

Request Example

GET http://10.4.55.160:8080/apm/monitoring?jmxValue=Catalina:type=GlobalRequestProcessor,name=http-8080.bytesSent|java.lang:type=OperatingSystem.ProcessCpuTime
Response Example

469946201|2036000000000
3.功能名称：获取web.xml发布情况
Description

获取当前应用的web.xml发布情况

URI定义

http://localhost:8080/appName/monitoring?part=web.xml

HTTPMethod

GET

Reponse Type

html

Request Example

http://localhost:8080/appName/monitoring?part=web.xml
Response Example

null
4.功能名称：关闭所有sessions
Description

关闭当前所有访问该应用的sessions

URI定义

http://localhost:8080/appName/monitoring?action=invalidate_sessions

HTTPMethod

GET

Reponse Type

NULL

Request Example

GET 10.4.55.160:8080/apm/monitoring?action=invalidate_sessions
Response Example

null
5.功能名称：杀死相应id的线程
Description

通过制定threadId，杀死其对应线程

URI定义

http://localhost:8080/appName/monitoring?action=kill_thread&threadId={threadid}

HTTPMethod

GET

Reponse Type

null

Request Example

GET http://10.4.55.160:8080/apm/monitoring?action=kill_thread&threadId=12679_10.4.55.160_26
Response Example

null
6.功能名称：执行垃圾回收
Description

手动执行垃圾回收

URI定义

http://localhost:8080/appName/monitoring?action=gc

HTTPMethod

GET

Reponse Type

null

Request Example

GET http://10.4.55.160:8080/apm/monitoring?action=gc
Response Example

null
7.功能名称：关闭指定ID的Session
Description

关闭指定ID的Session

URI定义

http://localhost:8080/appName/monitoring？part=sessions&action=invalidate_session&sessionId={sessionID}

HTTPMethod

GET

Reponse Type

NULL

Request Example

GET http://10.4.55.160:8080/apm/monitoring?part=sessions&action=invalidate_session&sessionId=986101D6E660365D0F7BA7556A9ADCC4
Response Example

null
8.功能名称：生成临时堆栈空间
Description

生成临时堆栈空间

URI定义

http://localhost:8080/appName/monitoring?action=heap_dump

HTTPMethod

GET

Reponse Type

null

Request Example

GET http://10.4.55.160:8080/apm/monitoring?action=heap_dump
Response Example

null
9.功能名称：清理指定ID的缓存
Description

清理指定ID的缓存

URI定义

http://localhost:8080/appName/monitoring?action=clear_cache&cacheId={cacheid}

HTTPMethod

GET

Reponse Type

NULL

Request Example

GET http://10.4.44.97:9999/psdmis/monitoring?action=clear_cache&cacheId=circumstanceAuthority
Response Example

null
10.功能名称：清理所有缓存
Description

清理所有缓存

URI定义

http://localhost:8080/appName/monitoring?action=clear_caches

HTTPMethod

GET

Reponse Type

NULL

Request Example

GET http://10.4.44.97:9999/psdmis/monitoring?action=clear_caches
Response Example

null
11.功能名称：获取堆内存对象信息
Description

获取堆内存对象信息

URI定义

http://localhost:8080/appName/monitoring?part=heaphisto&format=json

HTTPMethod

GET

Reponse Type

NULL

Request Example

GET http://10.4.55.160:8080/apm/monitoring?part=heaphisto&format=json
Response Example

{"heapHisto": {
  "classes": [
    {
      "instances": 1051498,
      "bytes": 70610056,
      "jvmName": "[C",
      "name": "char[]",
      "permGen": false
    },
    {
      "instances": 177525,
      "bytes": 21026736,
      "jvmName": "[B",
      "name": "byte[]",
      "permGen": false
    },
    {
      "instances": 53861,
      "bytes": 15811456,
      "jvmName": "[I",
      "name": "int[]",
      "permGen": false
    }]..
}
12.功能名称：暂停指定jobid的任务调度
Description

暂停指定jobid的任务调度

URI定义

http://localhost:8080/appName/monitoring?action=pause_job&jobId={jobid}

HTTPMethod

GET

Reponse Type

NULL

Request Example

GET http://10.4.44.97:9999/psdmis/monitoring?action=pause_job&jobId=8148_10.4.44.97_-183960879
Response Example

null
13.功能名称：重启指定jobid的任务调度
Description

重启指定jobid的任务调度

URI定义

http://localhost:8080/appName/monitoring?action=resume_job&jobId={jobid}

HTTPMethod

GET

Reponse Type

NULL

Request Example

GET http://10.4.44.97:9999/psdmis/monitoring?action=resume_job&jobId=8148_10.4.44.97_-183960879
Response Example

null
14.功能名称：清除历史counter统计数据
Description

清除历史counter统计数据，counter可为http/error/log/jsp/struts/sql/job/spring

URI定义

http://localhost:8080/appName/monitoring?action=clear_counter&counter=counterName

HTTPMethod

GET

Reponse Type

null

Request Example

GET http://10.4.44.97:9999/psdmis/monitoring?action=clear_counter&counter=http
Response Example

null
15.功能名称：获取当前sessions信息
Description

获取当前应用sessions信息，包括sessionId，用户名，浏览器版本信息，操作系统版本信息等

URI定义

http://localhost:8080/appName/monitoring?part=sessions&format=json

HTTPMethod

GET

Reponse Type

JSON

Request Example

GET  http://10.4.55.160:8080/apm/monitoring?part=sessions&format=json
Response Example

{"list": [
  {
    "id": "0AE75F358B1B5BA0D7440695E361B8CD",
    "lastAccess": "1970-01-01 00:00:07.751 UTC",
    "age": "1970-01-01 00:00:08.246 UTC",
    "expirationDate": "2016-09-07 06:50:41.992 UTC",
    "attributeCount": 5,
    "serializable": true,
    "country": "cn",
    "remoteAddr": "10.4.45.67",
    "userAgent": "Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/49.0.2523.75 Safari/537.36",
    "serializedSize": 1613
  },
  {
    "id": "4E25AB1660FFA48ACEBCD29FCDED3336",
    "lastAccess": "1970-01-01 00:01:05.775 UTC",
    "age": "1970-01-01 00:01:18.993 UTC",
    "expirationDate": "2016-09-07 06:49:43.968 UTC",
    "attributeCount": 7,
    "serializable": true,
    "country": "cn",
    "remoteAddr": "10.4.45.67",
    "remoteUser": "apm",
    "userAgent": "Mozilla/5.0 (Windows NT 6.1; WOW64; rv:47.0) Gecko/20100101 Firefox/47.0",
    "serializedSize": 3287
  }
]}
16.功能名称：获取当前Mbean信息
Description

获取当前Mbean信息，数据量过大，谨慎使用

URI定义

http://localhost:8080/appName/monitoring?part=mbeans&format=json

HTTPMethod

GET

Reponse Type

JSON

Request Example

GET http://10.4.55.160:8080/apm/monitoring?part=mbeans&format=json
Response Example

{ 
      {
        "name": "JMImplementation",
        "children": [
          {
            "name": "MBeanServerDelegate",
            "children": [
              {
                "name": "JMImplementation:type=MBeanServerDelegate",
                "description": "Represents the MBean server from the management point of view.",
                "attributes": [
                  {
                    "name": "ImplementationName",
                    "description": "The JMX implementation name (the name of this product)",
                    "formattedValue": "JMX"
                  },
                   ...
                  {
                    "name": "SpecificationVersion",
                    "description": "The version of the JMX specification implemented by this product.",
                    "formattedValue": "1.4"
                  }
                ]
              }
            ]
          }
        ]
      },
      {
        "name": "Users",
        "children": [
          {
            "name": "UserDatabase",
            "children": [
              {
                "name": "Users:type=UserDatabase,database=UserDatabase",
                "description": "In-memory user and group database",
                "attributes": [
                  {
                    "name": "groups",
                    "description": "MBean Names of all defined groups",
                    "formattedValue": "[]"
                  },
                 ...
                  {
                    "name": "writeable",
                    "description": "Check if user database is writeable",
                    "formattedValue": "true"
                  }
                ]
              }
            ]
          }
        ]
      },

        ...
          {
            "name": "OperatingSystem",
            "children": [
              {
                "name": "java.lang:type=OperatingSystem",
                "attributes": [
                  {
                    "name": "Arch",
                    "formattedValue": "amd64"
                  },
                  {
                    "name": "AvailableProcessors",
                    "formattedValue": "4"
                  },
                  {
                    "name": "CommittedVirtualMemorySize",
                    "formattedValue": "3703672732"
                  },
                  {
                    "name": "FreePhysicalMemorySize",
                    "formattedValue": "2173816832"
                  },
                  {
                    "name": "FreeSwapSpaceSize",
                    "formattedValue": "0"
                  },
                  {
                    "name": "MaxFileDescriptorCount",
                    "formattedValue": "4096"
                  },
                  {
                    "name": "Name",
                    "formattedValue": "Linux"
                  },
                  {
                    "name": "ObjectName",
                    "formattedValue": "java.lang:type=OperatingSystem"
                  },
                  {
                    "name": "OpenFileDescriptorCount",
                    "formattedValue": "157"
                  },
                  {
                    "name": "ProcessCpuLoad",
                    "formattedValue": "0.0024655118643948746"
                  },
                  {
                    "name": "ProcessCpuTime",
                    "formattedValue": "2052910000000"
                  },
                  {
                    "name": "SystemCpuLoad",
                    "formattedValue": "0.11748071979434448"
                  },
                  {
                    "name": "SystemLoadAverage",
                    "formattedValue": "0.18"
                  },
                  {
                    "name": "TotalPhysicalMemorySize",
                    "formattedValue": "8241158527"
                  },
                  {
                    "name": "TotalSwapSpaceSize",
                    "formattedValue": "0"
                  },
                  {
                    "name": "Version",
                    "formattedValue": "2.6.32-358.el6.x86_64"
                  }
                ]
              }
            ]
          }
       }..
  }
]}
17.功能名称：获取应用所在主机进程信息
Description

获取应用所在主机进程信息

URI定义

http://localhost:8080/appName/monitoring?part=processes&format=json

HTTPMethod

GET

Reponse Type

JSON

Request Example

GET http://10.4.55.160:8080/apm/monitoring?part=processes&format=json
Response Example

{"list": [
  {
    "user": "root",
    "pid": 2,
    "cpuPercentage": 0.0,
    "memPercentage": 0.0,
    "vsz": 0,
    "rss": 0,
    "tty": "?",
    "stat": "S",
    "start": "May05",
    "cpuTime": "0:00",
    "command": " [kthreadd]"
  },
  ...
  {
    "user": "root",
    "pid": 12683,
    "cpuPercentage": 1.9,
    "memPercentage": 8.1,
    "vsz": 2813952,
    "rss": 657956,
    "tty": "?",
    "stat": "Sl",
    "start": "Sep02",
    "cpuTime": "120:33",
    "command": " /usr/lib/jvm/java-1.7.0-openjdk-1.7.0.71.x86_64/bin/java -Xms512m -Xmx512m -XX:PermSize=32m -XX:MaxPermSize=56m -XX:NewSize=192m -XX:MaxNewSize=384m -classpath /SACA-Aclome/software/backend/agent/conf:/SACA-Aclome/software/backend/agent/lib/* -Dapp.name=startup -Dapp.pid=12683 -Dapp.repo=/SACA-Aclome/software/backend/agent/lib -Dapp.home=/SACA-Aclome/software/backend/agent -Dbasedir=/SACA-Aclome/software/backend/agent com.neusoft.aclome.agent.AgentMain"
  }
]}
18. 功能名称： 获取当前JDBC连接池信息
Description

获取当前JDBC连接池信息

URI定义

http://localhost:8080/appName/monitoring?part=connections&format=json

HTTPMethod

GET

Reponse Type

JSON

Request Example

http://10.4.55.160:8080/apm/monitoring?part=connections&format=json
Response Example

{"list": []}
19.功能名称：获取数据库监控信息
Description

获取数据库监控信息，根据不同的数据库会返回不同的数据

URI定义

http://localhost:8080/appName/monitoring?part=database&format=json

HTTPMethod

GET

Reponse Type

JSON

Request Example

GET http://10.4.44.97:9999/psdmis/monitoring?part=database&format=json
Response Example

{"databaseInformations": {
  "database": "ORACLE",
  "requestNames": [
    "oracle.sessions",
    "oracle.locks",
    "oracle.sqlTimes",
    "oracle.foreignKeysWithoutIndexes",
    "oracle.invalidObjects",
    "oracle.disabledConstraints",
    "oracle.instance",
    "oracle.database",
    "oracle.nlsParameters",
    "oracle.tablespaceFreespace",
    "oracle.datafileIo",
    "oracle.tablespaceExtents",
    "oracle.ratios",
    "oracle.parameters",
    "oracle.rollbackSegmentStatistics",
    "oracle.statistics",
    "oracle.events"
  ],
  "selectedRequestIndex": 0,
  "result": [
    [
      "SID\nNUMBER(22)",
      "USERNAME\nVARCHAR2(29)",
      "OSUSER\nVARCHAR2(29)",
      "MACHINE\nVARCHAR2(64)",
      "MODULE\nVARCHAR2(48)",
      "STATUS\nVARCHAR2(8)",
      "OPTIMIZER_MODE\nVARCHAR2(10)",
      "SQL_TEXT\nVARCHAR2(1000)"
    ],
    ...
    [
      "178",
      "TMS_20129109",
      "Administrator",
      "EVP",
      "JDBC Thin Client",
      "INACTIVE",
      null,
      null
    ]
  ]
}}

20.功能名称：返回一定时间段内的某数据的变化图表
Description

返回一定时间段内的某数据的变化图表

URI定义

http://localhost:8080/appName/monitoring?part=graph&graph=usedMemory&period={Time}

Time

时间段period支持"semaine", "mois", "annee" , ""tout"

HTTPMethod

GET

Reponse Type

html

Request Example

http://10.4.55.160:8080/apm/monitoring?part=graph&graph=usedMemory&period=jour
Response Example

null
21.功能名称： 返回当前线程信息TOP10信息
Description

返回当前线程信息TOP10信息

URI定义

http://localhost:8080/appName/monitoring?part=threads&format=json

HTTPMethod

GET

Reponse Type

JSON

Request Example

GET http://10.4.44.97:9999/psdmis/monitoring?part=threads&format=json
Response Example

{"list": [
  {
    "name": "http-9999-15",
    "id": 112,
    "priority": 5,
    "daemon": true,
    "state": "WAITING",
    "cpuTimeMillis": 576828,
    "userTimeMillis": 503555,
    "deadlocked": false,
    "globalThreadId": "8148_10.4.44.97_112"
  },
  ...
  {
    "name": "http-9999-11",
    "id": 108,
    "priority": 5,
    "daemon": true,
    "state": "RUNNABLE",
    "cpuTimeMillis": 219265,
    "userTimeMillis": 195578,
    "deadlocked": false,
    "globalThreadId": "8148_10.4.44.97_108"
  }
]}
22.功能名称：返回当前正在执行的请求信息
Description

返回当前正在执行请求信息

URI定义

http://localhost:8080/appName/monitoring?part=currentRequests

HTTPMethod

GET

Reponse Type

html

Request Example

GET http://10.4.44.97:9999/psdmis/monitoring?part=currentRequests
Response Example

null
23.功能名称：返回当前运行时（javaInfomationList）信息
Description

返回当前运行时（javaInfomationList）信息，包括服务器信息、主机信息、线程信息、进程信息等

URI定义

http://localhost:8080/appName/monitoring?part=currentRequests&format=json

HTTPMethod

GET

Reponse Type

JSON

Request Example

GET http://10.4.44.97:9999/psdmis/monitoring?part=currentRequests&format=json
Response Example

{"map": [
  [
    {
      "memoryInformations": {
        "usedMemory": 100169824,
        "maxMemory": 1037959168,
        "usedPermGen": -1,
        "maxPermGen": -1,
        "usedNonHeapMemory": 96869856,
        "loadedClassesCount": 15653,
        "garbageCollectionTimeMillis": 140038,
        "usedPhysicalMemorySize": 0,
        "usedSwapSpaceSize": 0,
        "memoryDetails": "Non heap memory = 92 Mo (Perm Gen-Code Cache),\nLoaded classes = 15653,\nGarbage collection time = 140038 ms,\nProcess cpu time = 9097603 ms,\nCommitted virtual memory = 1617 Mo,\nFree physical memory = 4095 Mo,\nTotal physical memory = 4095 Mo,\nFree swap space = 4095 Mo,\nTotal swap space = 4095 Mo"
      },
      "tomcatInformationsList": [
        {
          "name": "jk-8009",
          "maxThreads": 200,
          "currentThreadCount": 4,
          "currentThreadsBusy": 1,
          "bytesReceived": 0,
          "bytesSent": 0,
          "requestCount": 0,
          "errorCount": 0,
          "processingTime": 0,
          "maxTime": 0
        },
        {
          "name": "http-9999",
          "maxThreads": 40,
          "currentThreadCount": 39,
          "currentThreadsBusy": 6,
          "bytesReceived": 7730890,
          "bytesSent": 1246402592,
          "requestCount": 167834,
          "errorCount": 16339,
          "processingTime": 562739952,
          "maxTime": 196894
        }
      ],
      "sessionInformationsList": [
        [
          {
            "id": "8EF331EA94DF2944861A4FFB6F6A8429",
            "lastAccess": "1970-01-01 00:00:12.130 UTC",
            "age": "1970-01-01 00:09:29.748 UTC",
            "expirationDate": "2016-09-06 09:18:41.826 UTC",
            "attributeCount": 9,
            "serializable": true,
            "country": "cn",
            "remoteAddr": "10.4.46.5",
            "remoteUser": "maf",
            "serializedSize": 4945
          },
        ...
          {
            "id": "DFA57783D3F5420D134E2C55E04002D5",
            "lastAccess": "1970-01-01 01:31:56.71 UTC",
            "age": "1970-01-01 01:31:56.71 UTC",
            "expirationDate": "2016-09-06 07:46:57.889 UTC",
            "attributeCount": 4,
            "serializable": true,
            "country": "cn",
            "remoteAddr": "10.4.55.211",
            "serializedSize": 633
          },
          {
            "id": "521A7F9AFD15C4FAF74D09B44F685CA2",
            "lastAccess": "1970-01-01 01:32:18.589 UTC",
            "age": "1970-01-01 06:01:08.63 UTC",
            "expirationDate": "2016-09-06 07:46:35.368 UTC",
            "attributeCount": 12,
            "serializable": true,
            "country": "cn",
            "remoteAddr": "10.4.45.142",
            "remoteUser": "zhang.wq",
            "serializedSize": 5192
          }

        ]
      ],
      "sessionCount": 168,
      "sessionAgeSum": 2093384816,
      "activeThreadCount": 2,
      "usedConnectionCount": 0,
      "maxConnectionCount": 150,
      "activeConnectionCount": 0,
      "transactionCount": 278022,
      "processCpuTimeMillis": 9097603,
      "systemLoadAverage": -1.0,
      "unixOpenFileDescriptorCount": -1,
      "unixMaxFileDescriptorCount": -1,
      "host": "PC008@10.4.44.97",
      "os": "Windows Server 2008 R2, Service Pack 1, x86/32",
      "availableProcessors": 16,
      "javaVersion": "Java(TM) SE Runtime Environment-1.6.0_27-b07",
      "jvmVersion": "Java HotSpot(TM) Client VM/ 20.2-b06/mixed mode",
      "pid": "8148",
      "serverInfo": "Apache Tomcat/6.0.14",
      "contextPath": "/psdmis",
      "startDate": "2016-09-02 05:19:16.544 UTC",
      "jvmArguments": "-agentlib:jdwp=transport=dt_socket,suspend=y,address=localhost:58900\n-Dcatalina.base=D:\\PSDMIS\\psdmisSVN97Code\\workspace14_10_08\\.metadata\\.plugins\\org.eclipse.wst.server.core\\tmp0\n-Dcatalina.home=D:\\apache-tomcat-6.0.14-windows-x64\n-Dwtp.deploy=D:\\PSDMIS\\psdmisSVN97Code\\workspace14_10_08\n-Djava.endorsed.dirs=D:\\apache-tomcat-6.0.14-windows-x64\\endorsed\n-XX:PermSize=512m\n-XX:MaxPermSize=512m\n-Xms1024m\n-Xmx1024m\n-Xms512m\n-Xmx512m\n-Dcom.sun.management.jmxremote.port=8999\n-Dcom.sun.management.jmxremote.ssl=false\n-Dcom.sun.management.jmxremote.authenticate=false\n-Xmx1024m\n-Xms1024m\n-Dfile.encoding=UTF-8",
      "freeDiskSpaceInTemp": 5846290432,
      "totalDiskSpaceInTemp": 73888952320,
      "threadCount": 130,
      "peakThreadCount": 132,
      "totalStartedThreadCount": 14717,
      "dataBaseVersion": "dataSource:\njdbc:oracle:thin:@localhost:1521:orcl\nOracle, Oracle Database 11g Release 11.1.0.0.0 - Production\nDriver JDBC:\nOracle JDBC driver, 10.2.0.4.0\n\nREPORT:\njdbc:oracle:thin:@localhost:1521:orcl\nOracle, Oracle Database 11g Release 11.1.0.0.0 - Production\nDriver JDBC:\nOracle JDBC driver, 10.2.0.4.0\n\npsdmis-report:\njdbc:oracle:thin:@localhost:1521:orcl\nOracle, Oracle Database 11g Release 11.1.0.0.0 - Production\nDriver JDBC:\nOracle JDBC driver, 10.2.0.4.0",
      "dataSourceDetails": "dataSource:\nmaxActive = 50\npoolPreparedStatements = false\ndefaultCatalog = null\ndefaultAutoCommit = true\ndefaultReadOnly = false\ndefaultTransactionIsolation = -1\ndriverClassName = com.neusoft.unieap.monitor.jdbc.monitor4jdbc.DriverSpy\ninitialSize = 10\nmaxIdle = 5\nmaxOpenPreparedStatements = -1\nmaxWait = 10\nminEvictableIdleTimeMillis = 8000\nminIdle = 0\nnumTestsPerEvictionRun = 3\ntestOnBorrow = false\ntestOnReturn = false\ntestWhileIdle = false\ntimeBetweenEvictionRunsMillis = 5000\nvalidationQuery = null\n\nREPORT:\nmaxActive = 50\npoolPreparedStatements = false\ndefaultCatalog = null\ndefaultAutoCommit = true\ndefaultReadOnly = false\ndefaultTransactionIsolation = -1\ndriverClassName = com.neusoft.unieap.monitor.jdbc.monitor4jdbc.DriverSpy\ninitialSize = 10\nmaxIdle = 5\nmaxOpenPreparedStatements = -1\nmaxWait = 10\nminEvictableIdleTimeMillis = 8000\nminIdle = 0\nnumTestsPerEvictionRun = 3\ntestOnBorrow = true\ntestOnReturn = false\ntestWhileIdle = true\ntimeBetweenEvictionRunsMillis = 5000\nvalidationQuery = null\n\npsdmis-report:\nmaxActive = 50\npoolPreparedStatements = false\ndefaultCatalog = null\ndefaultAutoCommit = true\ndefaultReadOnly = false\ndefaultTransactionIsolation = -1\ndriverClassName = com.neusoft.unieap.monitor.jdbc.monitor4jdbc.DriverSpy\ninitialSize = 10\nmaxIdle = 5\nmaxOpenPreparedStatements = -1\nmaxWait = 10\nminEvictableIdleTimeMillis = 8000\nminIdle = 0\nnumTestsPerEvictionRun = 3\ntestOnBorrow = true\ntestOnReturn = false\ntestWhileIdle = true\ntimeBetweenEvictionRunsMillis = 5000\nvalidationQuery = null\n",
     }..
  ]
]}

24.功能名称：返回当前mbean信息
Description

返回当前mbean信息

URI定义

http://localhost:8080/appName/monitoring?part=mbeans&format=json

HTTPMethod

GET

Reponse Type

JSON

Request Example

GET http://10.4.44.97:9999/psdmis/monitoring?part=mbeans&format=json
Response Example

{"list": [
  {
    "name": "",
    "children": [
      {
            ...

          {
            "name": "Threading",
            "children": [
              {
                "name": "java.lang:type=Threading",
                "attributes": [
                  {
                    "name": "AllThreadIds",
                    "formattedValue": "[J@1126430"
                  },
                  {
                    "name": "TotalStartedThreadCount",
                    "formattedValue": "14729"
                  }
                ]
              }
            ]
          }
        ]
      }
     ...
  }
]}
25.功能名称：返回当前web事务top10信息
Description

根据不同指标返回当前web事务top10

URI定义

http://localhost:8080/appName/monitoring?counter=http&part=counterSummaryPerClass&format=json&period=jour

HTTPMethod

GET

Reponse Type

JSON

Request Example

http://10.4.44.97:9999/psdmis/monitoring?counter=http&part=counterSummaryPerClass&format=json&period=jour
Response Example

{"list": [
  {
    "name": "/psdmis_portal/home/pushlet.srv GET",
    "id": "http17811e70368db50b82e57366115d43f7275df14d",
    "hits": 3853,
    "durationsSum": 73648413,
    "durationsSquareSum": 1468711770207,
    "maximum": 20289,
    "cpuTimeSum": 1635,
    "systemErrors": 1,
    "responseSizesSum": 1044729,
    "childHits": 0,
    "childDurationsSum": 0
  }，
  {
    "name": "/Report-EntryAction.do GET",
    "id": "http8d95b50a3a53357f16e3c259283b60418f5a13fc",
    "hits": 38,
    "durationsSum": 6199,
    "durationsSquareSum": 1807977,
    "maximum": 495,
    "cpuTimeSum": 2480,
    "systemErrors": 0,
    "responseSizesSum": 1555842,
    "childHits": 67,
    "childDurationsSum": 1669,
    "childRequestsExecutionsByRequestId": [
      [
        "jsp2345607b0a419a60121b58b21e9747f83ac604c0",
        28
      ],
      [
        "sqlbd1408a5c3497ab84070147c4c4afc517fae241a",
        28
      ],
      [
        "sqle40b9a6b7dc0c6b561b4deafa912803493f2097f",
        8
      ],
      [
        "sqld5ee4c12f6ed063e667bba5467da138907e1eecf",
        8
      ],
      [
        "sqlb71153ade52faa6382d9c7f109437c638b7905c8",
        15
      ],
      [
        "sql900a0cd6939681f3b1fe12b8b03b0afee8afea2e",
        8
      ]
    ]
    }
]}

26.功能名称：返回当前counter信息
Description

返回当前counter信息，counterName:{http/error/log/jsp/struts/sql/job/spring}

URI定义

http://localhost:8080/appName/monitoring?counter=http&part=counterSummaryPerClass

HTTPMethod

GET

Reponse Type

html

Request Example

http://10.4.44.97:9999/psdmis/monitoring?counter=http&part=counterSummaryPerClass
Response Example

null
27.功能名称：获取相应conter数据
Description

获取当天或某一时间段内的counter数据

URI定义

http://localhost:8080/appName/monitoring?counter={counterName}&part=counterSummary&format=json&period={time}

Metric

counterName:{http/error/log/jsp/struts/sql/job/spring} time:{jour/semaine/mois/annee/tout/custom } 针对counterName其中： http问web事务， error为http错误， log为系统错误日志， struts为strts监控数据， sql为sql语句监控数据， job为定时任务调度监控数据 spring问方法监控数据 针对time其中： jour为最近24小时统计数据， semaine为最近一周统计数据， mois为最近最近一月统计数据， annee为最近一年统计数据， tout为最近两年统计数据， custom为自定时间段，用法16-9-1|16-9-4

HTTPMethod

GET

Reponse Type

JSON

Request Example

GET http://10.4.45.67:8080/spring/monitoring?counter=http&part=counterSummary&format=json&period=jour
Response Example

{"list": [
  {
    "name": "/max GET",
    "id": "http51915650aade5b4df762f64cceb28df8bd3e6f9b",
    "hits": 1,
    "durationsSum": 60241,
    "durationsSquareSum": 3628978081,
    "maximum": 60241,
    "cpuTimeSum": 31,
    "systemErrors": 0,
    "responseSizesSum": 0,
    "childHits": 2,
    "childDurationsSum": 5,
    "childRequestsExecutionsByRequestId": [
      [
        "springed2f6f553868a1859f8f94598cb49083b75489e2",
        2
      ]
    ]
  },
  {
    "name": "/search GET",
    "id": "http4a27249e851d835ca21b5a0caad99e3d4d2dd987",
    "hits": 16,
    "durationsSum": 1082,
    "durationsSquareSum": 102498,
    "maximum": 73,
    "cpuTimeSum": 183,
    "systemErrors": 0,
    "responseSizesSum": 451120,
    "childHits": 32,
    "childDurationsSum": 192,
    "childRequestsExecutionsByRequestId": [
      [
        "springaf004cef0385bf105ac47ea792c7545347e374df",
        16
      ],
      [
        "spring9237fc6864dd4fcefa40edaf54cd64ea46d50c2b",
        16
      ]
    ]
  }
]}

28.功能名称：获取当前线程池所有线程信息
Description

获取当前线程池所有线程信息，主要返回指标包括线程名称、线程id、优先级、是否为守护线程、状态、所占用系统态cpu时间、所占用用户态cpu时间、是否为死锁线程、全局id以及线程池（方法栈）

URI定义

http://localhost:8080/appName/monitoring?part=showthreads&format=json

HTTPMethod

GET

Reponse Type

JSON

Request Example

GET http://10.4.45.67:8080/spring/monitoring?part=showthreads&format=json
Response Example

{"list": [
  {
    "name": "GC Daemon",
    "id": 13,
    "priority": 2,
    "daemon": true,
    "state": "TIMED_WAITING",
    "cpuTimeMillis": 0,
    "userTimeMillis": 0,
    "deadlocked": false,
    "globalThreadId": "47896_10.4.45.67_13",
    "stackTrace": [
      "java.lang.Object.wait(Native Method)",
      "sun.misc.GC$Daemon.run(GC.java:117)"
    ]
  },
  {
    "name": "http-8080-5",
    "id": 42,
    "priority": 5,
    "daemon": true,
    "state": "RUNNABLE",
    "cpuTimeMillis": 234,
    "userTimeMillis": 78,
    "deadlocked": false,
    "globalThreadId": "47896_10.4.45.67_42",
    "stackTrace": [
      "java.lang.Thread.dumpThreads(Native Method)",
      "java.lang.Thread.getAllStackTraces(Thread.java:1640)",
      "com.saca.apm.JavaInformations.buildThreadInformationsList(JavaInformations.java:320)",
      "com.saca.apm.JavaInformations.<init>(JavaInformations.java:190)",
      "com.saca.apm.MonitoringController.doActionIfNeededAndReport(MonitoringController.java:158)",
      "com.saca.apm.MonitoringFilter.doMonitoring(MonitoringFilter.java:353)",
      "com.saca.apm.MonitoringFilter.doFilter(MonitoringFilter.java:169)",
      "org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:235)",
      "org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:206)",
      "org.apache.catalina.core.StandardWrapperValve.invoke(StandardWrapperValve.java:233)",
      "org.apache.catalina.core.StandardContextValve.invoke(StandardContextValve.java:191)",
      "org.apache.catalina.core.StandardHostValve.invoke(StandardHostValve.java:127)",
      "org.apache.catalina.valves.ErrorReportValve.invoke(ErrorReportValve.java:103)",
      "org.apache.catalina.core.StandardEngineValve.invoke(StandardEngineValve.java:109)",
      "org.apache.catalina.connector.CoyoteAdapter.service(CoyoteAdapter.java:293)",
      "org.apache.coyote.http11.Http11Processor.process(Http11Processor.java:861)",
      "org.apache.coyote.http11.Http11Protocol$Http11ConnectionHandler.process(Http11Protocol.java:606)",
      "org.apache.tomcat.util.net.JIoEndpoint$Worker.run(JIoEndpoint.java:489)",
      "java.lang.Thread.run(Thread.java:745)"
    ]
  }
]}

29. 功能名称：获取动态web事务的相应统计值
Description

获取指定时间段内动态web事务相应统计值,可获取动态web事务的点击数、最大响应时间、错误请求数、标准偏差、cpuSum使用时间、url名称以及平均响应时间

URI定义

http://localhost:8080/appName/monitoring?part=wtInfo&period={time}&format=json

Metric

time:{jour/semaine/mois/annee/tout/custom }, jour为最近24小时统计数据， semaine为最近一周统计数据， mois为最近最近一月统计数据， annee为最近一年统计数据， tout为最近两年统计数据， custom为自定时间段，用法16-9-1|16-9-4

HTTPMethod

GET

Reponse Type

JSON

Request Example

GET http://10.4.45.67:8080/spring/monitoring?part=wtInfo&period=jour&format=json
Response Example

{"string": "{http4a27249e851d835ca21b5a0caad99e3d4d2dd987={hits=16, max=73, error=0.0, standard=44, cpu=183, path='/search GET', mean=67}, http51915650aade5b4df762f64cceb28df8bd3e6f9b={hits=1, max=60241, error=0.0, standard=0, cpu=31, path='/max GET', mean=60241}}"}
30. 功能名称：获取动态web事务路径及id
Description

获取动态web事务路径及id

URI定义

http://localhost:8080/appName/monitoring?counter=http&part=wts&period=tout&format=json

Metric

time:{jour/semaine/mois/annee/tout/custom } 初始化运行过程中不建议改变时间段，默认使用tout，否则可能会漏掉部分动态web事务 jour为最近24小时统计数据， semaine为最近一周统计数据， mois为最近最近一月统计数据， annee为最近一年统计数据， tout为最近两年统计数据， custom为自定时间段，用法16-9-1|16-9-4

HTTPMethod

GET

Reponse Type

JSON

Request Example

GET http://10.4.45.67:8080/spring/monitoring?counter=http&part=wts&period=tout&format=json
Response Example

{"string": "{'/mvc/hello GET'=http9d5eadfd36b7c42b414c5a3b916701f08ed64576, '/mvc/login GET'=httpf8e3f204c66d7607d71859b580d17df1b78fb671, '/dologin GET'=httpe5e5b982a896cb136a041c514b0ff2853e090906, '/search GET'=http4a27249e851d835ca21b5a0caad99e3d4d2dd987, '/mvc/div GET'=httpd3e8ab18e94a031a2febb906d12866b9d57c0a95, '/ajax GET'=http09d66d7880da0377c08fa72edd5819f28980ffe6, '/login GET'=http2cde42ecb66ae58544af5c46ad4c835e9ea52ac6, '/mvc/person GET'=httpeb1e4e7ba0444c6dd4b7df746e8909fcff6f787f, '/test.jsp GET'=httpc5ca40852048c70e16ba4717938d59e38906638d, '/max GET'=http51915650aade5b4df762f64cceb28df8bd3e6f9b, '/hello1 GET'=httpb317021f256c16897f5fa1242c034cf035cb6e28, '/dologin POST'=http117bb7ecaa827fc92b37cdaf7dad827312f4bbe8}"}
31. 功能名称：获取相应web事务此时刻的统计信息
Description

获取相应web事务此时刻的统计信息

URI定义

http://localhost:8080/appName/monitoring?part=getWtValue&Id={httpid}&format=json&period={time}

Metric

time:{jour/semaine/mois/annee/tout/custom } 初始化运行过程中不建议改变时间段，默认使用jour(当天统计值)，httpid为web事务对应id jour为最近24小时统计数据， semaine为最近一周统计数据， mois为最近最近一月统计数据， annee为最近一年统计数据， tout为最近两年统计数据， custom为自定时间段，用法16-9-1|16-9-4

HTTPMethod

GET

Reponse Type

JSON

Request Example

GET http://10.4.45.67:8080/spring/monitoring?part=getWtValue&Id=http4a27249e851d835ca21b5a0caad99e3d4d2dd987&format=json&period=jour
Response Example

{"string": "{Standard =44, Hits=16, ErrorsRequest=0.0, SqlMean=12, responseSizeMean=28195, CPUTimeSum=183, Max=73, CPUTimeMean=11, responseTimeSum=1082, SystemErrorsPercentage=0.0, Mean=67, MeanInMin=42.0, SqlHits=2}"}
32. 功能名称：返回最后100个系统错误日志或者http请求错误日志
Description

返回某一时间端内最后100个系统错误日志或者http请求错误日志，包括错误的发生时间、用户名或ip、请求、信息以及堆栈信息

Metirc

time:{jour/semaine/mois/annee/tout/custom } counterName:{log/error} 其中log为系统错误日志，error为http请求错误日志 jour为最近24小时统计数据， semaine为最近一周统计数据， mois为最近最近一月统计数据， annee为最近一年统计数据， tout为最近两年统计数据， custom为自定时间段，用法16-9-1|16-9-4

URI定义

http://localhost:8080/appName/monitoring?period={time}&counter={counterName}&part=lastError&format=json

HTTPMethod

GET

Reponse Type

JSON

Request Example

GET http://10.4.45.67:8080/spring/monitoring?period=tout&counter=log&part=lastError&format=json
Response Example

{"list": [
  {
    "time": 1467191524341,
    "httpRequest": "/mvc/styles/bootstrap.min.css GET",
    "message": "Error404"
  },
  {
    "time": 1467251703079,
    "httpRequest": "/dologin POST",
    "message": "org.springframework.web.util.NestedServletException: Request processing failed; nested exception is org.springframework.jdbc.BadSqlGrammarException: StatementCallback; bad SQL grammar [select userPWD from user where userName =admin]; nested exception is com.mysql.jdbc.exceptions.jdbc4.MySQLSyntaxErrorException: Unknown column 'admin' in 'where clause'",
    "stackTrace": "org.springframework.web.util.NestedServletException: Request processing failed; nested exception is org.springframework.jdbc.BadSqlGrammarException: ..."
  }
]}
