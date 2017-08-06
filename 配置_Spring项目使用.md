Spring项目使用方式  
相关链接:
- https://github.com/quartzweb/quartz-web/wiki/介绍_QuartzBeanManagerFacade
- https://github.com/quartzweb/quartz-web/wiki/介绍_SpringQuartzBeanManager
- https://github.com/quartzweb/quartz-web/wiki/介绍_ConstructorQuartzBeanManager
- https://github.com/quartzweb/quartz-web/wiki/介绍_QuartzManager


# 1.简单使用

        <!--设置bean管理器,通过spring的applicationContext获取-->
        <!--声明spring 获取Bean的管理器-->
        <bean id="springQuartzBeanManager" class="com.github.quartzweb.manager.bean.SpringQuartzBeanManager">
            <!--设置优先级-->
            <property name="priority" value="10" />
        </bean>
        
        <!--声明bean管理器门面,必须使用getInstance()初始化实例-->
        <bean id="quartzBeanManagerFacade" class="com.github.quartzweb.manager.bean.QuartzBeanManagerFacade"
              factory-method="getInstance">
            <!--设置管理器,根据优先级排序-->
            <property name="quartzBeanManagers">
                <list>
                    <ref bean="springQuartzBeanManager"/>
                </list>
            </property>
            <!--是否启用默认bean管理器,默认true-->
            <property name="useDefaultQuartzBeanManager" value="false"/>
        </bean>
- 配置成功后每次系统启动,默认不会运行所有的调度,如需默认启动则设置如下代码:

        QuartzManager quartzManager = QuartzManager.getInstance();
        List<Scheduler> schedulers = quartzManager.getSchedulers();
        for (Scheduler scheduler : schedulers) {
            quartzManager.schedulerStart(scheduler.getSchedulerName());
        }

# 2.spring与普通项目同时使用
        <!--声明bean获取管理器,通过构造函数方式获取-->
        <bean id="constructorQuartzBeanManager" class="com.github.quartzweb.manager.bean.ConstructorQuartzBeanManager">
            <property name="priority" value="5" />
        </bean>
        <!--设置bean管理器,通过spring的applicationContext获取-->
        <bean id="springQuartzBeanManager" class="com.github.quartzweb.manager.bean.SpringQuartzBeanManager">
            <property name="priority" value="10" />
        </bean>
        
        <!--声明bean管理器门面,必须使用getInstance()初始化实例-->
        <bean id="quartzBeanManagerFacade" class="com.github.quartzweb.manager.bean.QuartzBeanManagerFacade"
              factory-method="getInstance">
            <!--设置管理器,根据优先级排序-->
            <property name="quartzBeanManagers">
                <list>
                    <ref bean="springQuartzBeanManager"/>
                    <ref bean="constructorQuartzBeanManager"/>
                </list>
            </property>
            <!--是否启用默认bean管理器-->
            <property name="useDefaultQuartzBeanManager" value="false"/>
        </bean>
        
- 配置成功后每次系统启动,默认不会运行所有的调度,如需默认启动则设置如下代码:

        QuartzManager quartzManager = QuartzManager.getInstance();
        List<Scheduler> schedulers = quartzManager.getSchedulers();
        for (Scheduler scheduler : schedulers) {
            quartzManager.schedulerStart(scheduler.getSchedulerName());
        }
        
# 3.与spring-quartz环境相结合-注册调度器仓库
        <bean name="quartzScheduler"
              class="org.springframework.scheduling.quartz.SchedulerFactoryBean">
            <property name="dataSource">
                <ref bean="dataSource" />
            </property>
             <!--注册到调度器仓库中-->
            <property name="exposeSchedulerInRepository" value="true" />
            <property name="applicationContextSchedulerContextKey" value="applicationContextKey" />
            <property name="configLocation" value="classpath:/quartz.properties" />
        </bean>
        
        <!--声明bean获取管理器,通过构造函数方式获取-->
        <bean id="constructorQuartzBeanManager" class="com.github.quartzweb.manager.bean.ConstructorQuartzBeanManager">
            <property name="priority" value="5" />
        </bean>
        <!--设置bean管理器,通过spring的applicationContext获取-->
        <bean id="springQuartzBeanManager" class="com.github.quartzweb.manager.bean.SpringQuartzBeanManager">
            <property name="priority" value="10" />
        </bean>
        
        <!--声明bean管理器门面,必须使用getInstance()初始化实例-->
        <bean id="quartzBeanManagerFacade" class="com.github.quartzweb.manager.bean.QuartzBeanManagerFacade"
              factory-method="getInstance">
            <!--设置管理器,根据优先级排序-->
            <property name="quartzBeanManagers">
                <list>
                    <ref bean="springQuartzBeanManager"/>
                    <ref bean="constructorQuartzBeanManager"/>
                </list>
            </property>
            <!--是否启用默认bean管理器-->
            <property name="useDefaultQuartzBeanManager" value="false"/>
        </bean>
        
# 4.与spring-quartz环境相结合-未注册调度器仓库

        <bean name="quartzScheduler"
              class="org.springframework.scheduling.quartz.SchedulerFactoryBean">
            <property name="dataSource">
                <ref bean="dataSource" />
            </property>
            <property name="applicationContextSchedulerContextKey" value="applicationContextKey" />
            <property name="configLocation" value="classpath:/quartz.properties" />
        </bean>
        
        <!--设置系统管理器,必须使用getInstance()初始化实例,系统整体设计管理器全部为单例-->
        <bean class="com.github.quartzweb.manager.quartz.QuartzManager" factory-method="getInstance">
            <!--设置scheduler集合-->
            <property name="schedulers">
                <list>
                    <ref bean="quartzScheduler" />
                </list>
            </property>
            <!--设置是否查找scheduler仓库,false-->
            <property name="lookupSchedulerRepository" value="false"/>
            <!--是否使用默认scheduler-->
            <property name="useDefaultScheduler" value="false"/>
        </bean>
        
        <!--声明bean获取管理器,通过构造函数方式获取-->
        <bean id="constructorQuartzBeanManager" class="com.github.quartzweb.manager.bean.ConstructorQuartzBeanManager">
            <property name="priority" value="5" />
        </bean>
        <!--设置bean管理器,通过spring的applicationContext获取-->
        <bean id="springQuartzBeanManager" class="com.github.quartzweb.manager.bean.SpringQuartzBeanManager">
            <property name="priority" value="10" />
        </bean>
        
        <!--声明bean管理器门面,必须使用getInstance()初始化实例-->
        <bean id="quartzBeanManagerFacade" class="com.github.quartzweb.manager.bean.QuartzBeanManagerFacade"
              factory-method="getInstance">
            <!--设置管理器,根据优先级排序-->
            <property name="quartzBeanManagers">
                <list>
                    <ref bean="springQuartzBeanManager"/>
                    <ref bean="constructorQuartzBeanManager"/>
                </list>
            </property>
            <!--是否启用默认bean管理器-->
            <property name="useDefaultQuartzBeanManager" value="false"/>
        </bean>
        
# 4.与spring-quartz环境相结合-多个调度器
        <bean name="quartzScheduler"
              class="org.springframework.scheduling.quartz.SchedulerFactoryBean">
            <property name="dataSource">
                <ref bean="dataSource" />
            </property>
            <property name="applicationContextSchedulerContextKey" value="applicationContextKey" />
            <property name="configLocation" value="classpath:/quartz.properties" />
        </bean>
        
        <!--声明scheduler-->
        <bean name="quartzScheduler2"
              class="org.springframework.scheduling.quartz.SchedulerFactoryBean">
            <property name="applicationContextSchedulerContextKey" value="applicationContextKey" />
        </bean>
        
        <!--设置系统管理器,必须使用getInstance()初始化实例,系统整体设计管理器全部为单例-->
        <bean class="com.github.quartzweb.manager.quartz.QuartzManager" factory-method="getInstance">
            <!--设置scheduler集合-->
            <property name="schedulers">
                <list>
                    <ref bean="quartzScheduler" />
                    <ref bean="quartzScheduler2" />
                </list>
            </property>
            <!--设置是否查找scheduler仓库-->
            <property name="lookupSchedulerRepository" value="false"/>
            <!--是否启用默认scheduler-->
            <property name="useDefaultScheduler" value="false"/>
        </bean>
        
        <!--声明bean获取管理器,通过构造函数方式获取-->
        <bean id="constructorQuartzBeanManager" class="com.github.quartzweb.manager.bean.ConstructorQuartzBeanManager">
            <property name="priority" value="5" />
        </bean>
        <!--设置bean管理器,通过spring的applicationContext获取-->
        <bean id="springQuartzBeanManager" class="com.github.quartzweb.manager.bean.SpringQuartzBeanManager">
            <property name="priority" value="10" />
        </bean>
        
        <!--声明bean管理器门面,必须使用getInstance()初始化实例-->
        <bean id="quartzBeanManagerFacade" class="com.github.quartzweb.manager.bean.QuartzBeanManagerFacade"
              factory-method="getInstance">
            <!--设置管理器,根据优先级排序-->
            <property name="quartzBeanManagers">
                <list>
                    <ref bean="springQuartzBeanManager"/>
                    <ref bean="constructorQuartzBeanManager"/>
                </list>
            </property>
            <!--是否启用默认bean管理器-->
            <property name="useDefaultQuartzBeanManager" value="false"/>
        </bean>