# Quartz Configuration Reference
The best way to configure Quartz is to edit a quartz.properties file, and place it in your application’s classpath.  


[Quartz配置官方说明文档](http://www.quartz-scheduler.org/documentation/quartz-2.2.x/configuration/)。 比较常用的是以下两类：
 - [Configure Main Scheduler Settings](http://www.quartz-scheduler.org/documentation/quartz-2.2.x/configuration/ConfigMain.html)  
 - [Quartz Configuration Reference](http://www.quartz-scheduler.org/documentation/quartz-2.2.x/configuration/ConfigThreadPool.html)


# Lesson 1: Using Quartz
注意以下几个核心对象： 
+ scheduler：调度程序，将任务和trigger关联起来。
+ job：需要定时执行的任务
+ trigger：触发器，觉得任务以什么频率进行操作。  

使用说明：
+ 在使用scheduler之前，得先实例化它，通常是用SchedulerFactory来获取一个scheduler实例。当一个scheduler实例化后，就可以进行“启动”，“设置为备用模式”，“关闭”等操作。需要注意的是，一个scheduler被关闭以后，不能再重启，只能重新实例化。scheduler进行“start”操作以后，Triggers 才会触发。