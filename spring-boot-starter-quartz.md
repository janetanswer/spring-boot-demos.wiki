# 1. 单线程的定时任务
spring boot内置了定时任务，但是是一个单线程的定时任务。

[@Schedule配置官方说明](http://www.baeldung.com/spring-scheduled-tasks)
`该文档只是单线程的定时任务配置`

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

以固定的间隔执行任务，`需要注意的是：如果上一个任务没有完成，则线程会等待，等上一个任务完成后立即执行下一个任务`   
Note that the beginning of the task execution doesn’t wait for the completion of the previous  


  3. Schedule a Task with Initial Delay
> @Scheduled(fixedDelay = 1000, initialDelay = 1000)  

Note how we’re using both fixedDelay as well as initialDelay in this example. The task will be executed a first time after the initialDelay value – and it will continue to be executed according to the fixedDelay.
This option comes handy when the task has a set-up that needs to be completed.



# 2. 

     @Component
     @EnableScheduling
     public class ScheduledTest
     {
        @Scheduled(cron="0/5 * * * * ?") 
        public void executeFileDownLoadTask() {
            Thread current = Thread.currentThread(); 
            System.out.println("定时任务1:"+current.getId());
        }
      }

备注：  
@EnableScheduling :用于发现注解@Scheduled的任务并后台执行;  
@Scheduled(cron="0 0/2 * * * ?") :用于标注这个方法是一个定时任务的方法，有多种配置可选。cron支持cron表达式，指定任务在特定时间执行；fixedRate以特定频率执行任务；fixedRateString以string的形式配置执行频率。  



# 3. 并行任务和异步任务的配置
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
