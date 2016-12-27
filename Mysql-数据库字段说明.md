数据库表：heaphistory_table
该表用于存储jvm的内存数据
该表字段：
time:时间（2016-12-26 11:17:10.537 UTC）
totalheapbytes:堆内存大小（419232192）
totalpermgenbytes：永久代大小（50612592）
sourcedisplayed：是否是原始数据（1表示是）
deltadisplayed：是否是增量数据

数据库表：heapclassinfo_table
该表用于存储一条jvm内存数据中获取的各个类的内存信息
该表字段：
heaphistoryid：外键与heaphistory_table的id（与heaphistory_table是多对一的关系）
bytes：该类型全部实例所占内存大小
jvm_name:
name:类的名字
instances:实例个数
pergen:是否在永久代（0表示否）

数据库表：systeminfo_table
time:时间（2016-12-26 11:14:28）
cpu：cpu使用率
http_times:http相应时间单位ms
session_count:当前回话个数
thread_count:线程个数
used_memory：使用的内存

