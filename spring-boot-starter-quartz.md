# 1. 单线程的定时任务
spring boot内置了定时任务，默认的执行方式是串行执行，也就是说无论有多少task，都是一个线程串行执行

[@Schedule配置官方说明](http://www.baeldung.com/spring-scheduled-tasks)
`该文档只涉及单线程的定时任务配置`

配置说明：
+ @EnableScheduling：这个注解是可以放到主类上的，作用于所有的子包中的类。当然也可以放到具体的定时任务的类上。
+ @Scheduled：定时任务的配置  
  1. Schedule a Task at Fixed Delay   
> @Scheduled(fixedDelay = 1000)           
当上一个任务完成以后再暂停1s后执行下一个任务。 
 
In this case, the duration between the end of last execution and the start of next execution is fixed. The task always waits until the previous one is finished.  
This option should be used when it’s mandatory that the previous execution is completed before running again.  


  2. Schedule a Task at a Fixed Rate
> @Scheduled(fixedRate = 1000)  
不论上一个任务执行多久，都是1s执行一次任务。  
但是这里需要注意的是：如果上一个任务没有完成，则线程会等待，等上一个任务完成后立即执行下一个任务

Note that the beginning of the task execution doesn’t wait for the completion of the previous。   
这一句其实有点问题，实际上不管 scheduler 是"single-threaded default scheduler "还是自己定义的taskExecutor。一个@Scheduled标记的任务都是会等上一个任务完成后才执行的。

  3. Schedule a Task with Initial Delay
> @Scheduled(fixedDelay = 1000, initialDelay = 1000)  
第一次任务延迟启动1s

Note how we’re using both fixedDelay as well as initialDelay in this example. The task will be executed a first time after the initialDelay value – and it will continue to be executed according to the fixedDelay.
This option comes handy when the task has a set-up that needs to be completed.


  4. Schedule a Task using Cron Expressions
>  @Scheduled(cron = "0 15 10 15 * ?")

这是一个时间表达式，可以通过简单的配置就能完成各种时间的配置，我们通过CRON表达式几乎可以完成任意的时间搭配，它包含了六或七个域：  
Seconds : 可出现", - * /"四个字符，有效范围为0-59的整数  
Minutes : 可出现", - * /"四个字符，有效范围为0-59的整数  
Hours : 可出现", - * /"四个字符，有效范围为0-23的整数  
DayofMonth : 可出现", - * / ? L W C"八个字符，有效范围为0-31的整数  
Month : 可出现", - * /"四个字符，有效范围为1-12的整数或JAN-DEC  
DayofWeek : 可出现", - * / ? L C #"四个字符，有效范围为1-7的整数或SUN-SAT两个范围。1表示星期天，2表示星期一， 依次类推  
Year : 可出现", - * /"四个字符，有效范围为1970-2099年  

下面简单举几个例子：  
"0 0 12 * * ?"    每天中午十二点触发  
"0 15 10 ? * *"    每天早上10：15触发  
"0 15 10 * * ?"    每天早上10：15触发  
"0 15 10 * * ? *"    每天早上10：15触发  
"0 15 10 * * ? 2005"    2005年的每天早上10：15触发  
"0 * 14 * * ?"    每天从下午2点开始到2点59分每分钟一次触发  
"0 0/5 14 * * ?"    每天从下午2点开始到2：55分结束每5分钟一次触发  
"0 0/5 14,18 * * ?"    每天的下午2点至2：55和6点至6点55分两个时间段内每5分钟一次触发  
"0 0-5 14 * * ?"    每天14:00至14:05每分钟一次触发  
"0 10,44 14 ? 3 WED"    三月的每周三的14：10和14：44触发  
"0 15 10 ? * MON-FRI"    每个周一、周二、周三、周四、周五的10：15触发  

    

# 2. 并发执行的定时任务  （多个@Schedule任务并发）
[EnableScheduling注解的官方说明](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/scheduling/annotation/EnableScheduling.html)  

      @Configuration
      @EnableScheduling
      public class AppConfig {
           @Scheduled(fixedRate=1000)
           public void work() {
               // task execution logic
           }
       }

By default, will be searching for an associated scheduler definition: either a unique TaskScheduler bean in the context, or a TaskScheduler bean named "taskScheduler" otherwise; the same lookup will also be performed for a ScheduledExecutorService bean. If neither of the two is resolvable, a local single-threaded default scheduler will be created and used within the registrar.  
默认情况下，会去在容器中找一个名字为taskScheduler的bean，或者是找一个ScheduledExecutorService 的bean。如果这两个都找不到，就会创建一个默认本地的单线程的scheduler，注册到ScheduledTaskRegistrar中。这个线程是用于执行定时任务的。

When more control is desired, a @Configuration class may implement `SchedulingConfigurer`. This allows access to the underlying ScheduledTaskRegistrar instance.   
如果需要扩展对定时任务的控制，这个@Configuration的类就要去实现`SchedulingConfigurer`接口。这个允许去访问ScheduledTaskRegistrar，注入不同的taskScheduler。

For example, the following example demonstrates how to customize the Executor used to execute scheduled tasks:    
以下这个例子就是向ScheduledTaskRegistrar注入了一个线程池。达到的效果就是如果有两个任务（两个@Schedule标记的任务），则不用再共用一个线程，不同的任务可以分到不同的线程处理。`但是需要注意的是：同一个任务还是得等上一次结束后才会启动下一次`

     @Configuration
     @EnableScheduling
     public class AppConfig implements SchedulingConfigurer {
         @Override
         public void configureTasks(ScheduledTaskRegistrar taskRegistrar) {
             taskRegistrar.setScheduler(taskExecutor());
         }

         @Bean(destroyMethod="shutdown")
         public Executor taskExecutor() {
             return Executors.newScheduledThreadPool(100);
         }
     }




# 3. 异步（任务的启动不依赖于上一次的任务的完成）
虽然官网上在说fixedRate时，有这么一句：Note that the beginning of the task execution doesn’t wait for the completion of the previous execution.但实际上同一个任务的执行还是依赖于上一次的任务的完成后才能启动的。  
查了一些资料，对于@@EnableScheduling+@EnableAsync这种方式觉得不太保险。  
spring task没有官方的方式去解决这个问题，所以换用spring quartz去解决这个问题。








# 4. 并行任务和异步任务的配置
     @Configuration
     @EnableScheduling
     public class ScheduleConfig implements SchedulingConfigurer, AsyncConfigurer
     {

          /*
          * 并行任务
          */
          public void configureTasks(ScheduledTaskRegistrar taskRegistrar)
          {
               TaskScheduler taskScheduler = taskScheduler();
               taskRegistrar.setTaskScheduler(taskScheduler);
          }

          /**
          * 并行任务使用策略：多线程处理
          * 
          * @return ThreadPoolTaskScheduler 线程池
          */
          @Bean(destroyMethod = "shutdown")
          public ThreadPoolTaskScheduler taskScheduler()
          {
               ThreadPoolTaskScheduler scheduler = new ThreadPoolTaskScheduler();
               scheduler.setPoolSize(20);
               scheduler.setThreadNamePrefix("task-");
               scheduler.setAwaitTerminationSeconds(60);
               scheduler.setWaitForTasksToCompleteOnShutdown(true);
               return scheduler;
          }

          /*
          * 异步任务
          */
          public Executor getAsyncExecutor()
          {
               Executor executor = taskScheduler();
               return executor;
          }

          /*
          * 异步任务 异常处理
          */
          public AsyncUncaughtExceptionHandler getAsyncUncaughtExceptionHandler()
          {
               return new SimpleAsyncUncaughtExceptionHandler();
          }
     }

备注：  
SchedulingConfigurer： 将线程池注入TaskScheduler，并与ScheduledTaskRegistrar 关联；  
AsyncConfigurer：用于异步处理
