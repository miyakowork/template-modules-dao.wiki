+ 执行存储过程，使用如下方法
```java
callProcedureXXXX
```
+ 插入数据需要返回主键的，使用如下方法
```java
insertXXXXGetGeneratedKey
```
+ 只需执行普通的insert/update/delete的话，使用如下方法
```java
executeXXXX
```
+ 批量执行insert/update/delete操作，使用如下方法
```java
executeBatchByXXXX
```
+ 执行MySQL数值型函数如count/avg/sum/max/min等聚合或者一些数学函数，使用如下方法
```java
queryNumberByXXXX
```
+ 如果不想指定返回类型或者想返回之后再做处理(返回Number类型)，使用如下方法
```java
findNumberByXXXX
```
+ 查询单条记录但是不是返回所有字段或者不指定某个特定的返回类型，使用如下方法
```java
findMapByXXXX
```
+ 查询单条记录并且映射到相对应的java类(前提是字段命名必须符合规范)，使用如下方法
```java
findBeanByXXXX
```
+ 查询N条记录但是不是返回所有字段或者不指定某个特定的返回类型，使用如下方法
```java
findListMapByXXXX
```
+ 查询N条记录并且映射到相对应的java类(前提是字段命名必须符合规范)，使用如下方法
```java
findListBeanByXXXX
```
+ 查询分页信息,可惨遭上面的findListXXXXXX部分
```java
findPageListXXXXByXXXX
```