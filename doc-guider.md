## 本文档以多数据配置使用指导，单数据源同
+ 配置数据源(此处采用Druid,详细参数省略，此处仅为示例配置)，可以有多个。
```xml
 <bean id="ds1" class="com.alibaba.druid.pool.DruidDataSource"/>
 <bean id="ds2" class="com.alibaba.druid.pool.DruidDataSource"/>
```
+ 接着定义两个DataSourceX对象（此对象包含需要注入的DataSource以及数据源的类型:DbType）
> DbType类型为 enum，目前包括 Mysql、Sqlite、H2、Oracle，具体参考 ```me.wuwenbin.dao.factory.business.DbType```
```xml
<bean id="dsx1" class="me.wuwenbin.dao.factory.business.DataSourceX">
  <property name="dataSource" ref="ds1"/>
  <property name="initDbType" value="Mysql"/><!-- 此处的Mysql为DbType.Mysql -->
</bean>
<bean id="dsx2" class="me.wuwenbin.dao.factory.business.DataSourceX">
  <property name="dataSource" ref="ds2"/>
  <property name="initDbType" value="Mysql"/><!-- 此处的Mysql为DbType.Mysql -->
</bean>
```
+ 因为多数据源的切换需要用到的AOP，所以别忘记开启aop
```xml
<aop:aspectj-autoproxy proxy-target-class="true"/>
```
+ 其次重要的就是配置数据源的工厂
```xml
<bean id="daoFactory" class="me.wuwenbin.dao.factory.DaoFactory">
  <property name="dataSourceMap">
    <map key-type="java.lang.String">
      <!-- ket可以自己定义，后面的参照为上面配置的DataSourceX Bean的id值 -->
      <entry key="dsOne" value-ref="dsx1"/>
      <entry key="dsTwo" value-ref="dsx2"/>
    </map>
  </property>
  <property name="defaultDao" ref="localhost"/>
</bean>
```
+ 在项目中使用，建议是在Service中使用 
> 我们可以先定义一个 全局参数```daoFactory```,使用注解的方式
```java
@Autowired
private DaoFactory daoFactory;
```
> 而后再在我们写的Service方法中执行我们所需要的dao方法即可
```java
public List<Map<String,Object>> findListById(String sql,int id){
  //此处用daoFactory.dynamicDao也可以，dynamicDao和defaultDao在单数据源时候是没有区别的，
  //或者说在多数据源的时候未切换数据源之前是一样的效果
  return daoFactory.defaultDao.findListMapByArray(sql,id);
}
```
> 切换数据源,只需在某个方法上加上@DynamicDatSource即可
>每次方法执行完，数据源都会切换为设置的默认数据源
```java
@DynamicDataSource("dsTwo")//括号中的参数为xml文件配置的key值
public List<Map<String,Object>> findListById(String sql,int id){
  //此处不可用defaultDao，这样数据源切换就没有效果
  return daoFactory.dynamicDao.findListMapByArray(sql,id);
}
```