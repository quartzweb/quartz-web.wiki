com.github.quartzweb.manager.bean.SpringQuartzBeanManager作用

# 1.作用

* 从Spring的ApplicationContext中根据名称获取Bean实例
* 从Spring的ApplicationContext中根据名称和实例化参数获取Bean实例

# 2.使用说明

- 在Spring项目中请尽量使用该Bean管理,或者将该类优先级调高,否则将会获取不到实体类
- 在非Spring环境中使用会报错