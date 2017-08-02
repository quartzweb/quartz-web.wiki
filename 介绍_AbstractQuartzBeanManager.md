com.github.quartzweb.manager.bean.AbstractQuartzBeanManager作用
 
 
# 1.作用
实现com.github.quartzweb.manager.bean.QuartzBeanManager接口  
为接口提供了设置管理器优先级的方式,并设置了默认的优先级

# 2.系统实现类

## 2.1 `com.github.quartzweb.manager.bean.ConstructorQuartzBeanManager`
- https://github.com/quartzweb/quartz-web/wiki/介绍_ConstructorQuartzBeanManager

## 2.2 `com.github.quartzweb.manager.bean.SpringQuartzBeanManager`
- https://github.com/quartzweb/quartz-web/wiki/介绍_SpringQuartzBeanManager

# 3.用户自定义Bean管理器类方式

## 3.1 用户继承该抽象类
实现`getBean(String name)`方法和`getBean(String name, Object[] args)`方法

## 3.2 设置到`QuartzBeanManagerFacade`中
系统是根据Bean管理器门面()进行Bean实例获取  
如何想要系统识别请设置到`com.github.quartzweb.manager.bean.QuartzBeanManagerFacade`中  
具体设置请参考以下网址:
- https://github.com/quartzweb/quartz-web/wiki/介绍_QuartzBeanManagerFacade





