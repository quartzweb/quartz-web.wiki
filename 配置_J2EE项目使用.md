J2EE的使用方式  


# 1.添加项目依赖

        <!-- quartz-web的依赖 -->
        <dependency>
            <groupId>com.github.quartzweb</groupId>
            <artifactId>quartz-web</artifactId>
            <version>${quartz-web.version}</version>
        </dependency>
        <!-- 日志依赖 -->
        <dependency>
            <groupId>org.slf4j</groupId>
            <artifactId>slf4j-log4j12</artifactId>
            <version>1.7.9</version>
        </dependency>
        <!--quartz依赖-->
        <dependency>
            <groupId>org.quartz-scheduler</groupId>
            <artifactId>quartz</artifactId>
            <version>2.2.1</version>
        </dependency>
        

# 2.web.xml配置内置图形管理页面(API接口地址)

QuartzWebServlet是标准的javax.servlet.http.HttpServlet，需要配置在你web应用中的WEB-INF/web.xml中。

        <servlet>
            <servlet-name>quartzweb</servlet-name>
            <servlet-class>com.github.quartzweb.http.QuartzWebServlet</servlet-class>
        </servlet>
        <!--配置url-->
        <servlet-mapping>
            <servlet-name>quartzweb</servlet-name>
            <url-pattern>/quartzweb/*</url-pattern>
        </servlet-mapping>
        
根据配置中的url-pattern来访问内图形管理页面，如果是上面的配置,则页面地址如下 
内置页面的首页:/quartzweb/index.html  
内置API接口页面:/quartzweb/api.html
内置API接口地址:/quartzweb/api/

- 访问

http://localhost:port/webAppName/quartzweb 进入控制台页面

## 2.1.配置用户名密码
需要配置Servlet初始化参数`quartWebUser`

        <servlet>
            <servlet-name>quartzweb</servlet-name>
            <servlet-class>com.github.quartzweb.http.QuartzWebServlet</servlet-class>
            <!--用户名密码-->
            <init-param>
                <param-name>quartWebUser</param-name>
                <param-value>username:password;username2:password2</param-value>
            </init-param>
        </servlet>
   
### 配置规则
- 用户名:密码,用户名和密码中间用英文冒号(`:`)分割,中间不允许有空格
- 多个用户之间用英文分号(`;`)分割,多个用户之间不允许有空格
        
   

## 2.2.配置自定义页面
需要配置Servlet初始化参数`resourcePath`

        <servlet>
            <servlet-name>quartzweb</servlet-name>
            <servlet-class>com.github.quartzweb.http.QuartzWebServlet</servlet-class>
            <!--配置HTML页面地址,不配置默认为/html-->
            <init-param>
                <param-name>resourcePath</param-name>
                <param-value>/html</param-value>
            </init-param>
        </servlet>

系统会读取根据对应URL跳转到对应/${resourcePath}/URL.html路径下,并使用用户自定义也前台页面,具体后端接口请看默认的API页面中的接口说明


# 3.按需要配置Spring项目和Web的关联
- https://github.com/quartzweb/quartz-web/wiki/配置_Spring项目使用

# 4.配置成功后每次系统启动,默认不会运行所有的调度,如需默认启动则设置如下代码
        QuartzManager quartzManager = QuartzManager.getInstance();
        List<Scheduler> schedulers = quartzManager.getSchedulers();
        for (Scheduler scheduler : schedulers) {
            quartzManager.schedulerStart(scheduler.getSchedulerName());
        }


