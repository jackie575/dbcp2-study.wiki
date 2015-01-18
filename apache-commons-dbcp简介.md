背景：
1     越来越多的项目使用关系型数据库。

2     为数据库创建连接相对于数据访问来说消耗的时间太多。（用户仅仅是需要访问数据）

3     同一个时间点，活跃的用户可能很多，但是正在执行数据库访问的用户仅仅是其中很少的一部分。


DBCP版本：

v2 -> Java 7(JDBC 4.1)

V1.4-> Java 6(JDBC 4)

V1.3-> Java 4-5(JDBC 3)


DBCP API：
使用DBCP包：创建PoolingDriver和PoolingDataSource的实例。

如何获取到ObjectPool接口对应的实例：ObjectPool接口在Commons Pool里面定义。主要包含三种实现：GenericObjectPool, ProxiedObjectPool和SoftReferenceObjectPool。


DBCP常用配置参数：（除去JDBC必要参数）

initialSize：初始化创建的连接数量。

maxTotal：线程池在同一时间点能够分配的最大活动连接数量。

maxIdle：线程池存储的最大空闲连接数量，超过这个数量的连接将会被释放掉。

minIdle：线程池存储的最小空闲连接数量，低于这个数量，会有新的连接被创建。

maxWaitMillis：没有可用线程的时候，线程池等待的最长时间，超出该时间就会抛出异常。

validationQuery：用来验证连接的SQL语句。必须是一个select语句并且结果不能为空。

timeBetweenEvictionRunsMillis：The number of milliseconds to sleep between runs of the idle object evictor thread. When non-positive, no idle object evictor thread will be run.（不知道该如何翻译）

minEvictableIdleTimeMillis：对象在空闲线程池里面待的最短时间。

softMiniEvictableIdleTimeMillis: minEvictableIdleTimeMillis+minIdle。

maxConnLifetimeMillis：连接所保持的最大时间。

connectionInitSqls：一个sql statement的集合，只在初始化连接的时候执行一次。

lifo：True表示borrowObject返回最近使用的连接。false表示borrowObject使用FIFO的方式获取连接。

poolPreparedStatements：使用statement pool。

maxOpenPreparedStatements：从statement pool中获取到的最大的statement数量。

removeAbandoned：超过removeAbandonedTimeout之后，连接会被标记为abandoned，被移除。