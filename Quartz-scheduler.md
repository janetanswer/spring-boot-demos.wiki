# Quartz Configuration Reference
The best way to configure Quartz is to edit a quartz.properties file, and place it in your application’s classpath.  


[Quartz配置官方说明文档](http://www.quartz-scheduler.org/documentation/quartz-2.2.x/configuration/)。 比较常用的是以下两类：
 - [Configure Main Scheduler Settings](http://www.quartz-scheduler.org/documentation/quartz-2.2.x/configuration/ConfigMain.html)  
 - [Quartz Configuration Reference](http://www.quartz-scheduler.org/documentation/quartz-2.2.x/configuration/ConfigThreadPool.html)


# Using Quartz
注意以下几个核心接口： 
+ Scheduler：调度程序，将任务和trigger关联起来。 the main API for interacting with the scheduler.  
+ Job：需要定时执行的任务。an interface to be implemented by components that you wish to have executed by the scheduler.  
+ JobDetail： used to define instances of Jobs.  
+ JobBuilder：used to define/build JobDetail instances, which define instances of Jobs.  
+ trigger：触发器，觉得任务以什么频率进行操作。a component that defines the schedule upon which a given Job will be executed. 
+ TriggerBuilder： used to define/build Trigger instances.  


使用说明：
+ 在使用scheduler之前，得先实例化它，通常是用SchedulerFactory来获取一个scheduler实例。当一个scheduler实例化后，就可以进行“start”，“设置为备用模式”，“shutdown”等操作。也可以使用“add”、“remove”、“list Jobs and Triggers”及其他操作。  
+ 一个scheduler被关闭以后，不能再重启，只能重新实例化。  
+ scheduler进行“start”操作以后，Triggers 才会触发。
+ job的定义是通过JobBuilder的build方法。 tirgger的定义是通过TriggerBuilder的build方法。