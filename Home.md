## 本文档以多数据配置使用指导，单数据源同
+ 配置数据源(此处采用Druid,详细参数省略，此处仅为示例配置)，可以有多个。
```xml
 <bean id="dataSource1" class="com.alibaba.druid.pool.DruidDataSource"/>
 <bean id="dataSource2" class="com.alibaba.druid.pool.DruidDataSource"/>
```
+ 接着定义两个DataSourceX对象（此对象包含需要注入的DataSource以及数据源的类型:DbType）
> DbType类型为 enum，目前包括 Mysql、Sqlite、H2、Oracle，具体参考 ```me.wuwenbin.dao.factory.business.DbType```
```xml

```