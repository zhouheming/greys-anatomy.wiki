- 本节为您介绍Profiler命令的基本使用方法.
这个命令是greys一直都有的命令，但在v1.2之后的版本才推荐大家使用。
啥都不说，先上结果。
```
Thread Info:HSFBizProcessor-thread-2052
0  - 
`---0 [86ms (3ms)] - com.taobao.logistics.core.service.impl.LogisticsOrderServiceImpl$queryLogisticsOrderById
    +---0 [4ms (2ms), 5%] - com.ibatis.sqlmap.engine.impl.SqlMapClientImpl$openSession
    |   +---1 [0ms] - com.ibatis.sqlmap.engine.impl.SqlMapClientImpl$getDelegate
    |   +---1 [1ms, 25%] - com.ibatis.sqlmap.engine.impl.SqlMapExecutorDelegate$popSession
    |   |   `---1 [1ms, 100%] - com.ibatis.common.util.ThrottledPool$pop
    |   |       `---2 [0ms] - com.ibatis.common.util.Throttle$increment
    |   +---2 [0ms] - com.ibatis.sqlmap.engine.scope.SessionScope$setSqlMapClient
    |   +---2 [0ms] - com.ibatis.sqlmap.engine.scope.SessionScope$setSqlMapExecutor
    |   +---3 [0ms] - com.ibatis.sqlmap.engine.scope.SessionScope$setSqlMapTxMgr
    |   +---3 [0ms] - com.ibatis.sqlmap.engine.impl.SqlMapSessionImpl$<init>
    |   `---3 [1ms, 25%] - com.ibatis.sqlmap.engine.impl.SqlMapSessionImpl$open
    |       `---3 [1ms, 100%] - com.ibatis.sqlmap.engine.scope.SessionScope$setSqlMapTxMgr
    +---4 [1ms, 1%] - com.ibatis.sqlmap.engine.impl.SqlMapSessionImpl$getCurrentConnection
    |   `---5 [0ms] - com.ibatis.sqlmap.engine.impl.SqlMapExecutorDelegate$getTransaction
    |       `---5 [0ms] - com.ibatis.sqlmap.engine.scope.SessionScope$getTransaction
    +---5 [1ms, 1%] - com.ibatis.sqlmap.engine.impl.SqlMapClientImpl$getDataSource
    |   `---6 [0ms] - com.ibatis.sqlmap.engine.impl.SqlMapExecutorDelegate$getDataSource
    |       `---6 [0ms] - com.ibatis.sqlmap.engine.transaction.TransactionManager$getDataSource
    |           `---6 [0ms] - com.ibatis.sqlmap.engine.transaction.external.ExternalTransactionConfig$getDataSource
    +---7 [2ms, 2%] - com.ibatis.sqlmap.engine.impl.SqlMapSessionImpl$setUserConnection
    |   `---7 [2ms, 100%] - com.ibatis.sqlmap.engine.impl.SqlMapExecutorDelegate$setUserProvidedTransaction
    |       +---7 [0ms] - com.ibatis.sqlmap.engine.scope.SessionScope$getTransactionState
    |       +---8 [0ms] - com.ibatis.sqlmap.engine.scope.SessionScope$saveTransactionState
    |       +---8 [0ms] - com.ibatis.common.logging.jakarta.JakartaCommonsLoggingImpl$isDebugEnabled
    |       +---8 [0ms] - com.ibatis.sqlmap.engine.transaction.user.UserProvidedTransaction$<init>
    |       +---9 [0ms] - com.ibatis.sqlmap.engine.scope.SessionScope$setTransaction
    |       `---9 [0ms] - com.ibatis.sqlmap.engine.scope.SessionScope$setTransactionState
    +---9 [73ms (1ms), 85%] - com.ibatis.sqlmap.engine.impl.SqlMapSessionImpl$queryForObject
    |   `---10 [72ms, 99%] - com.ibatis.sqlmap.engine.impl.SqlMapExecutorDelegate$queryForObject
    |       `---10 [72ms, 100%] - com.ibatis.sqlmap.engine.impl.SqlMapExecutorDelegate$queryForObject
    |           +---10 [0ms] - com.ibatis.sqlmap.engine.impl.SqlMapExecutorDelegate$getMappedStatement
    |           +---10 [1ms, 1%] - com.ibatis.sqlmap.engine.impl.SqlMapExecutorDelegate$getTransaction
    |           |   `---11 [0ms] - com.ibatis.sqlmap.engine.scope.SessionScope$getTransaction
    |           +---11 [0ms] - com.ibatis.sqlmap.engine.impl.SqlMapExecutorDelegate$autoStartTransaction
    |           +---11 [4ms (2ms), 6%] - com.ibatis.sqlmap.engine.impl.SqlMapExecutorDelegate$popRequest
    |           |   +---12 [0ms] - com.ibatis.common.util.ThrottledPool$pop
    |           |   |   `---12 [0ms] - com.ibatis.common.util.Throttle$increment
    |           |   +---13 [0ms] - com.ibatis.sqlmap.engine.scope.SessionScope$incrementRequestStackDepth
    |           |   +---13 [0ms] - com.ibatis.sqlmap.engine.scope.RequestScope$setSession
    |           |   `---13 [2ms (1ms), 50%] - com.ibatis.sqlmap.engine.mapping.statement.BaseStatement$initRequest
    |           |       +---14 [0ms] - com.ibatis.sqlmap.engine.scope.RequestScope$setStatement
    |           |       +---14 [0ms] - com.ibatis.sqlmap.engine.scope.RequestScope$setParameterMap
    |           |       +---14 [0ms] - com.ibatis.sqlmap.engine.scope.RequestScope$setResultMap
    |           |       `---14 [1ms, 50%] - com.ibatis.sqlmap.engine.scope.RequestScope$setSql
    |           +---15 [64ms (44ms), 89%] - com.ibatis.sqlmap.engine.mapping.statement.GeneralStatement$executeQueryForObject
    |           |   +---15 [0ms] - com.ibatis.sqlmap.engine.mapping.statement.DefaultRowHandler$<init>
    |           |   +---58 [0ms] - com.ibatis.sqlmap.engine.transaction.user.UserProvidedTransaction$getConnection
    |           |   `---59 [20ms (11ms), 31%] - com.ibatis.sqlmap.engine.mapping.statement.GeneralStatement$executeQueryWithCallback
    |           |       +---59 [0ms] - com.ibatis.sqlmap.engine.scope.RequestScope$getErrorContext
    |           |       +---59 [0ms] - com.ibatis.sqlmap.engine.scope.ErrorContext$setActivity
    |           |       +---60 [0ms] - com.ibatis.sqlmap.engine.mapping.statement.BaseStatement$getId
    |           |       +---60 [0ms] - com.ibatis.sqlmap.engine.scope.ErrorContext$setObjectId
    |           |       +---60 [0ms] - com.ibatis.sqlmap.engine.mapping.statement.BaseStatement$getResource
    |           |       +---61 [0ms] - com.ibatis.sqlmap.engine.scope.ErrorContext$setResource
    |           |       +---61 [0ms] - com.ibatis.sqlmap.engine.mapping.statement.GeneralStatement$validateParameter
    |           |       |   `---61 [0ms] - com.ibatis.sqlmap.engine.mapping.statement.BaseStatement$getParameterClass
    |           |       +---62 [0ms] - com.ibatis.sqlmap.engine.mapping.statement.BaseStatement$getSql
    |           |       +---62 [0ms] - com.ibatis.sqlmap.engine.scope.ErrorContext$setMoreInfo
    |           |       +---62 [1ms, 5%] - com.ibatis.sqlmap.engine.mapping.sql.stat.StaticSql$getParameterMap
    |           |       |   `---63 [0ms] - com.ibatis.sqlmap.engine.scope.RequestScope$getParameterMap
    |           |       +---63 [0ms] - com.ibatis.sqlmap.engine.scope.ErrorContext$setMoreInfo
    |           |       +---63 [1ms, 5%] - com.ibatis.sqlmap.engine.mapping.sql.stat.StaticSql$getResultMap
    |           |       |   `---64 [0ms] - com.ibatis.sqlmap.engine.scope.RequestScope$getResultMap
    |           |       +---64 [0ms] - com.ibatis.sqlmap.engine.scope.RequestScope$setResultMap
    |           |       +---64 [0ms] - com.ibatis.sqlmap.engine.scope.RequestScope$setParameterMap
    |           |       +---65 [0ms] - com.ibatis.sqlmap.engine.scope.ErrorContext$setMoreInfo
    |           |       +---65 [7ms, 35%] - com.ibatis.sqlmap.engine.mapping.parameter.BasicParameterMap$getParameterObjectValues
    |           |       |   `---65 [7ms (4ms), 100%] - com.ibatis.sqlmap.engine.exchange.ComplexDataExchange$getData
    |           |       |       +---66 [0ms] - com.ibatis.sqlmap.engine.exchange.BaseDataExchange$getDataExchangeFactory
    |           |       |       +---66 [0ms] - com.ibatis.sqlmap.engine.exchange.DataExchangeFactory$getTypeHandlerFactory
    |           |       |       +---67 [0ms] - com.ibatis.sqlmap.engine.type.TypeHandlerFactory$hasTypeHandler
    |           |       |       |   `---67 [0ms] - com.ibatis.sqlmap.engine.type.TypeHandlerFactory$getTypeHandler
    |           |       |       |       `---67 [0ms] - com.ibatis.sqlmap.engine.type.TypeHandlerFactory$getTypeHandler
    |           |       |       +---68 [0ms] - com.ibatis.sqlmap.engine.mapping.parameter.BasicParameterMap$getParameterMappings
    |           |       |       +---68 [0ms] - com.ibatis.sqlmap.engine.mapping.parameter.BasicParameterMap$getParameterMappings
    |           |       |       +---68 [0ms] - com.ibatis.sqlmap.engine.mapping.parameter.BasicParameterMapping$getPropertyName
    |           |       |       +---69 [1ms, 14%] - com.ibatis.common.beans.GenericProbe$getObject
    |           |       |       |   `---69 [1ms, 100%] - com.ibatis.common.beans.ComplexBeanProbe$getObject
    |           |       |       |       `---69 [1ms, 100%] - com.ibatis.common.beans.ComplexBeanProbe$getProperty
    |           |       |       |           `---70 [0ms] - com.ibatis.common.beans.ClassInfo$getInstance
    |           |       |       +---70 [0ms] - com.ibatis.sqlmap.engine.mapping.parameter.BasicParameterMapping$getPropertyName
    |           |       |       `---70 [2ms (1ms), 29%] - com.ibatis.common.beans.GenericProbe$getObject
    |           |       |           `---71 [1ms, 50%] - com.ibatis.common.beans.ComplexBeanProbe$getObject
    |           |       |               `---71 [1ms, 100%] - com.ibatis.common.beans.ComplexBeanProbe$getProperty
    |           |       |                   `---71 [0ms] - com.ibatis.common.beans.ClassInfo$getInstance
    |           |       +---72 [0ms] - com.ibatis.sqlmap.engine.scope.ErrorContext$setMoreInfo
    |           |       +---78 [0ms] - com.ibatis.sqlmap.engine.mapping.sql.stat.StaticSql$getSql
    |           |       +---78 [0ms] - com.ibatis.sqlmap.engine.scope.ErrorContext$setActivity
    |           |       +---79 [0ms] - com.ibatis.sqlmap.engine.scope.ErrorContext$setMoreInfo
    |           |       `---79 [0ms] - com.ibatis.sqlmap.engine.mapping.statement.RowHandlerCallback$<init>
    |           +---79 [3ms (1ms), 4%] - com.ibatis.sqlmap.engine.impl.SqlMapExecutorDelegate$pushRequest
    |           |   +---80 [0ms] - com.ibatis.sqlmap.engine.scope.RequestScope$getSession
    |           |   +---80 [0ms] - com.ibatis.sqlmap.engine.scope.SessionScope$decrementRequestStackDepth
    |           |   +---80 [1ms, 33%] - com.ibatis.sqlmap.engine.scope.RequestScope$reset
    |           |   |   +---81 [0ms] - com.ibatis.sqlmap.engine.scope.BaseScope$reset
    |           |   |   `---81 [0ms] - com.ibatis.sqlmap.engine.scope.ErrorContext$reset
    |           |   `---81 [1ms, 33%] - com.ibatis.common.util.ThrottledPool$push
    |           |       `---82 [0ms] - com.ibatis.common.util.Throttle$decrement
    |           `---82 [0ms] - com.ibatis.sqlmap.engine.impl.SqlMapExecutorDelegate$autoEndTransaction
    +---83 [0ms] - com.ibatis.sqlmap.engine.impl.SqlMapClientImpl$getDataSource
    |   `---83 [0ms] - com.ibatis.sqlmap.engine.impl.SqlMapExecutorDelegate$getDataSource
    |       `---83 [0ms] - com.ibatis.sqlmap.engine.transaction.TransactionManager$getDataSource
    |           `---83 [0ms] - com.ibatis.sqlmap.engine.transaction.external.ExternalTransactionConfig$getDataSource
    `---84 [2ms, 2%] - com.ibatis.sqlmap.engine.impl.SqlMapSessionImpl$close
        `---84 [2ms (1ms), 100%] - com.ibatis.sqlmap.engine.impl.SqlMapExecutorDelegate$pushSession
            +---84 [1ms, 50%] - com.ibatis.sqlmap.engine.scope.SessionScope$reset
            |   +---85 [0ms] - com.ibatis.sqlmap.engine.scope.BaseScope$reset
            |   +---85 [0ms] - com.ibatis.sqlmap.engine.scope.SessionScope$getNextId
            |   `---85 [0ms] - com.ibatis.sqlmap.engine.scope.SessionScope$closePreparedStatements
            `---86 [0ms] - com.ibatis.common.util.ThrottledPool$push
                `---86 [0ms] - com.ibatis.common.util.Throttle$decrement
```
是不是很眼熟，没错，在JProfiler等收费软件中你曾经见识过他们，这里你将可以通过命令就能打印出指定调用路径。
命令
ga?>profiler -class com\\\\.ibatis\\\\..* -method .* -probe-class .*LogisticsOrderServiceImpl -probe-method queryLogisticsOrderById -cost 10

命令详解：
-probe-class/-probe-method参数：观察入口。比如我这里有一个业务系统调用
类：com.taobao.logistics.core.service.impl.LogisticsOrderServiceImpl
方法：queryLogisticsOrderById
我的目标是观察并监控到这个方法中整个调用ibatis的链路性能。

-class/-method参数：渲染路径。从观察入口开始，所有被渲染路径指定的类都将进入调用链路渲染的环节。这里就指定了ibatis的全包路径。

***
友情提醒下，profiler在执行的过程中本身是会有一定的性能开销，在统计的报告中并未像jprofiler一样预先减去其自身的统计开销。所以这统计出来有些许的不准，渲染路径上调用的类、方法越多，性能偏差越大。但还是能让你看清一些事情的。