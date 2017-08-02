com.github.quartzweb.manager.quartz.QuartzManager介绍

# 1.介绍

* 用于管理定时任务调度器(Scheduler),系统核心类
* 该类在全局都为单例类,请使用时调用`getInstance`方法,Spring环境中请用`factory-method="getInstance"`初始化Bean

# 2.字段设置
* `lookupSchedulerRepository`:是否查找调度器仓库(SchedulerRepository),默认为`true`
* `useDefaultScheduler`:是否使用默认调度器(Scheduler),是由默认调度器工厂创建,默认为`true`
* `defualtSchedulerFactory`:默认调度器(Scheduler)工厂,默认为`org.quartz.impl.StdSchedulerFactory`
* `schedulers`:用户自定义的调度器(Scheduler)

# 3.注意

* 1. 用户在调度器仓库(SchedulerRepository)声明后请不要设置用户自定义调度器
* 2. 用户未在调度器仓库(SchedulerRepository)声明,请自己手动设置schedulers
