com.github.quartzweb.manager.bean.QuartzBeanManagerFacade作用

# 1.介绍

* 系统管理所有类管理器的门面(Facade)类,为了统一Spring环境和非Spring环境的兼容性所设计
* 该类在全局都为单例类,请使用时调用`getInstance`方法,Spring环境中请用`factory-method="getInstance"`初始化Bean

# 2.字段方法介绍

## 2.1字段介绍

* `useDefaultQuartzBeanManager`:是否使用默认的Bean实例管理器,默认为`true`
* `defaultQuartzBeanManager`:默认Bean管理器,默认为`com.github.quartzweb.manager.bean.ConstructorQuartzBeanManager`
* `quartzBeanManagers`:bean管理器集合,按优先级降序排列使用

## 2.2 方法介绍

* `getInstance()`:获取管理器门面(单例)
* `getBean(String name)`:根据名称获取实例化Bean
* `getBean(String name, Object[] args)`:根据名称和实例化参数获取Bean实例
* `set/getQuartzBeanManagers()`:获取所有的Bean管理,不包括系统默认Bean管理器
* `getQuartzBeanManagerAll()`:获取所有的Bean管理器,包括系统默认Bean管理器
* `set/getDefaultQuartzBeanManager()`:获取系统默认Bean管理器
* `set/isUseDefaultQuartzBeanManager()`:是否使用系统默认Bean管理器

## 使用实例
- https://github.com/quartzweb/quartz-web/wiki/配置_Spring项目使用

