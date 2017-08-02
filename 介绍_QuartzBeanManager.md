com.github.quartzweb.manager.bean.QuartzBeanManager介绍:

# 1.接口作用

* 该接口声明了根据名称获取Bean的实例方式
* 该接口声明了根据名称和实例化参数获取Bean的实例方式
* 该接口声明了获取管理器的优先级

# 2.方法介绍

## 2.1 `public Object getBean(String name) throws Exception;`

根据用户传入的类名称获取实体类  
例如:  
- org.github.quartzweb.Test
- test

## 2.2 `public Object getBean(String name, Object[] args) throws Exception;`

根据用户传入的类名称和实例化参数获取实体类  
例如:  
- org.github.quartzweb.Test,{"abcd",123456}
- test,{"abcd",123456}

## 2.3 `public int getPriority();`
获取管理器优先级,系统优先级降序排列

# 3.系统实现类

## 3.1 `com.github.quartzweb.manager.bean.ConstructorQuartzBeanManager`
- https://github.com/quartzweb/quartz-web/wiki/介绍_ConstructorQuartzBeanManager

## 3.2 `com.github.quartzweb.manager.bean.SpringQuartzBeanManager`
- https://github.com/quartzweb/quartz-web/wiki/介绍_SpringQuartzBeanManager

# 4.用户自定义Bean管理器类方式
- https://github.com/quartzweb/quartz-web/wiki/介绍_AbstractQuartzBeanManager

