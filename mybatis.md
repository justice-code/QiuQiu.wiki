## Mybatis配置

分库分表依赖Mybatis plugin来实现Sql重写，需要增加Mybatis plugin配置

``` xml
<configuration>

    <plugins>
        <plugin interceptor="org.eddy.sql.interceptor.SplitTableInterceptor">
        </plugin>
    </plugins>

</configuration>
```