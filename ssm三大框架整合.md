# 1 准备工作

## 1.1 创建项目

![1531929147257](assets/1531929147257.png)

![1531929167533](assets/1531929167533.png)



## 1.2 复制缺少的webapp目录到 src/main目录下

![1531929250395](assets/1531929250395.png)

## 1.3 pom.xml中加入tomcat插件

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <parent>
        <artifactId>itcast_parent</artifactId>
        <groupId>cn.itcast</groupId>
        <version>1.0-SNAPSHOT</version>
        <relativePath>../itcast_parent/pom.xml</relativePath>
    </parent>
    <modelVersion>4.0.0</modelVersion>

    <artifactId>springmvc_day03_02</artifactId>
    <!--表示当前工程是web工程-->
    <packaging>war</packaging>
    <build>
        <plugins>
            <!-- 配置Tomcat插件 -->
            <plugin>
                <groupId>org.apache.tomcat.maven</groupId>
                <artifactId>tomcat7-maven-plugin</artifactId>
                <version>2.2</version>
                <configuration>
                    <!--配置项目路径-->
                    <path>/</path>
                    <!--配置端口号-->
                    <port>80</port>
                </configuration>
            </plugin>
        </plugins>
    </build>

</project>
```

测试:

![1531929482918](assets/1531929482918.png)

## 1.4 pom.xml 配置依赖包

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <parent>
        <artifactId>itcast_parent</artifactId>
        <groupId>cn.itcast</groupId>
        <version>1.0-SNAPSHOT</version>
        <relativePath>../itcast_parent/pom.xml</relativePath>
    </parent>
    <modelVersion>4.0.0</modelVersion>

    <artifactId>springmvc_day03_02</artifactId>
    <!--表示当前工程是web工程-->
    <packaging>war</packaging>

    <dependencies>
        <!-- 单元测试 -->
        <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
        </dependency>
        <!-- Spring -->
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-webmvc</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-jdbc</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-aspects</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-test</artifactId>
        </dependency>
        <!-- Mybatis -->
        <dependency>
            <groupId>org.mybatis</groupId>
            <artifactId>mybatis</artifactId>
        </dependency>
        <dependency>
            <groupId>org.mybatis</groupId>
            <artifactId>mybatis-spring</artifactId>
        </dependency>
        <!-- MySql -->
        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
        </dependency>

        <dependency>
            <groupId>org.slf4j</groupId>
            <artifactId>slf4j-log4j12</artifactId>
        </dependency>
        <!-- Jackson Json处理工具包 -->
        <dependency>
            <groupId>com.fasterxml.jackson.core</groupId>
            <artifactId>jackson-databind</artifactId>
        </dependency>
        <!-- 连接池 -->
        <dependency>
            <groupId>com.alibaba</groupId>
            <artifactId>druid</artifactId>
        </dependency>
        <!-- JSP相关 -->
        <dependency>
            <groupId>jstl</groupId>
            <artifactId>jstl</artifactId>
        </dependency>
        <dependency>
            <groupId>javax.servlet</groupId>
            <artifactId>servlet-api</artifactId>
            <scope>provided</scope>
        </dependency>
        <dependency>
            <groupId>javax.servlet</groupId>
            <artifactId>jsp-api</artifactId>
            <scope>provided</scope>
        </dependency>
        <!-- Apache工具组件 -->
        <dependency>
            <groupId>org.apache.commons</groupId>
            <artifactId>commons-lang3</artifactId>
        </dependency>
        <dependency>
            <groupId>org.apache.commons</groupId>
            <artifactId>commons-io</artifactId>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <!-- 配置Tomcat插件 -->
            <plugin>
                <groupId>org.apache.tomcat.maven</groupId>
                <artifactId>tomcat7-maven-plugin</artifactId>
                <version>2.2</version>
                <configuration>
                    <!--配置项目路径-->
                    <path>/</path>
                    <!--配置端口号-->
                    <port>80</port>
                </configuration>
            </plugin>
        </plugins>
    </build>

</project>
```

## 1.6 复制jdbc.properties 和 log4j.properties

![1531929770731](assets/1531929770731.png)

## 1.7 创建包结构

![1531930004248](assets/1531930004248.png)

## 1.6 sql: 创建表和增加数据

```sql
create table account(
	name varchar(50),
	money double 
);

insert into account(name, money) values('aaa', 1000);
insert into account(name, money) values('bbb', 1000);
```

# 2 spring整合mybatis

## 2.1 分析

```
1. mybatis框架操作数据库 需要 sqlSessionFactory
2. sqlSessionFactory 需要 连接池 datasource
3. sqlSessionFactory的可以交给spring管理
4. mapper接口的实现也可以交给spring去管理
5. 可以在spring配置中关联mybatis的配置文件
```

## 2.2 创建Mapper接口 

![1531961497812](assets/1531961497812.png)

```java
package cn.itcast.mapper;

import org.apache.ibatis.annotations.Param;

public interface AccountMapper {
    // 出账
    public void outAccount(@Param("name") String outAccount, @Param("money") double money);

    // 入账
    public void inAccount(@Param("name") String inAccount, @Param("money") double money);
}
```

## 2.3 创建spring的配置文件

![1531961530102](assets/1531961530102.png)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd">
    <!--1 关联jdbc.properties文件-->
    <context:property-placeholder location="classpath:jdbc.properties"/>

    <!--2 连接池-->
    <bean id="dataSource01" class="com.alibaba.druid.pool.DruidDataSource">
        <property name="driverClassName" value="${jdbc.driverClassName}"/>
        <property name="url" value="${jdbc.url}"/>
        <property name="username" value="${jdbc.username}"/>
        <property name="password" value="${jdbc.password}"/>
    </bean>

    <!--3 配置SqlsessionFactory-->
    <bean id="sqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">
        <!--3.1 关联连接池-->
        <property name="dataSource" ref="dataSource01"/>
        <!--3.2 关联mybatis的配置文件-->
        <property name="configLocation" value="classpath:mybatis/mybatis-config.xml"/>
        <!--3.3 别名-->
        <property name="typeAliasesPackage" value="cn.itcast.domain"/>
        <!--3.4 扫描指定目录下的mapper文件-->
        <property name="mapperLocations" value="classpath:mybatis/mapper/**/*Mapper.xml"/>
    </bean>

    <!--4 配置mapper接口的实现类-->
    <bean class="org.mybatis.spring.mapper.MapperScannerConfigurer">
        <property name="basePackage" value="cn.itcast.mapper"/>
    </bean>
</beans>
```

## 2.4 创建mybatis配置文件

![1531961543881](assets/1531961543881.png)



```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration
        PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
    <settings>
        <!--开启驼峰标识-->
        <setting name="mapUnderscoreToCamelCase" value="true"/>
    </settings>
</configuration>
```



## 2.5 创建mapper文件

![1531961560231](assets/1531961560231.png)

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="cn.itcast.mapper.AccountMapper">
    <!--出账-->
    <update id="outAccount">
        update account
        set money=money - #{money}
        where name = #{name}
    </update>

    <!--入账-->
    <update id="inAccount">
        update account
        set money=money + #{money}
        where name = #{name}
    </update>
</mapper>
```

## 2.6 测试

![1531961577683](assets/1531961577683.png)

```java
package cn.itcast.mapper;

import org.junit.Test;
import org.junit.runner.RunWith;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.test.context.ContextConfiguration;
import org.springframework.test.context.junit4.SpringJUnit4ClassRunner;

@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration(locations = "classpath:spring/applicationContext.xml")
public class AccountMapperTest {

    @Value("#{accountMapper}")
    private AccountMapper accountMapper;

    @Test
    public void outAccount() throws Exception {
        accountMapper.outAccount("aaa", 300);
    }

    @Test
    public void inAccount() throws Exception {
        accountMapper.inAccount("aaa", 300);
    }

}
```

# 3 业务层添加事务

## 3.1 分析问题

转账是一个整体操作,  要成功,都成功; 要失败,都失败, 所以转账需要增加事务!

### 3.1.1  创建业务类

```java
package cn.itcast.service;

import cn.itcast.mapper.AccountMapper;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;

@Service
public class AccountService {

    @Value("#{accountMapper}")
    private AccountMapper accountMapper;

    // 转账
    public void transfer(String outAccount, String inAccount, double money) {
        // 出账
        accountMapper.outAccount(outAccount, money);

        // 进账
        accountMapper.inAccount(inAccount, money);
    }
}
```

### 3.1.2  将业务层交给spring管理

![1531962086331](assets/1531962086331.png)

```xml
<!--5 开启组件扫描-->
<context:component-scan base-package="cn.itcast"/>
```

### 3.1.3 测试

![1531962137750](assets/1531962137750.png)

```java
package cn.itcast.service;

import org.junit.Test;
import org.junit.runner.RunWith;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.test.context.ContextConfiguration;
import org.springframework.test.context.junit4.SpringJUnit4ClassRunner;

@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration(locations = "classpath:spring/applicationContext.xml")
public class AccountServiceTest {

    @Value("#{accountService}")
    private AccountService accountService;

    @Test
    public void transfer() throws Exception {
        accountService.transfer("aaa", "bbb", 500);
    }

}
```

### 3.1.4 制造异常, 引出事务

![1531962204755](assets/1531962204755.png)

​	**转账是一个整体操作,  要成功,都成功; 要失败,都失败, 所以转账需要增加事务!**

## 3.2 使用spring控制事务

### 3.2.1 事务配置文件

![1531964830053](assets/1531964830053.png)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:tx="http://www.springframework.org/schema/tx"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd http://www.springframework.org/schema/tx http://www.springframework.org/schema/tx/spring-tx.xsd">
    <!--实例化 事务管理器-->
    <bean id="transactionManager" class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
        <property name="dataSource" ref="dataSource01"/>
    </bean>

    <!--开启事务注解-->
    <tx:annotation-driven transaction-manager="transactionManager"/>
</beans>
```

### 3.2.2 业务类方法增加注解

![1531964947720](assets/1531964947720.png)

### 3.2.2 测试

![1531964975263](assets/1531964975263.png)

![1531965112774](assets/1531965112774.png)

经过测试, 配置生效!

# 4 启动web项目就实例化spring容器

## 4.1 在web.xml中配置

![1531966370843](assets/1531966370843.png)

```xml
<!DOCTYPE web-app PUBLIC
 "-//Sun Microsystems, Inc.//DTD Web Application 2.3//EN"
 "http://java.sun.com/dtd/web-app_2_3.dtd" >

<web-app>
  <display-name>Archetype Created Web Application</display-name>
  <!--1.1 指定spring配置文件的位置-->
  <context-param>
    <param-name>contextConfigLocation</param-name>
    <param-value>classpath:spring/applicationContext*.xml</param-value>
  </context-param>

  <!--1 tomcat启动后实例化spring容器的监听器-->
  <listener>
    <listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
  </listener>
</web-app>
```

## 4.2 如何证明配置生效?

### 4.2.1 分析

​	如果spring容器创建成功, 容器中的对象肯定被实例化!

​	因此,只要在业务类中增加无参数的构造方法, 只要启动服务器 无参数的构造方法被调用, 就间接证明spring容器被实例化.

### 4.2.2 how? 说干咱就干

![1531966731164](assets/1531966731164.png)

启动tomcat, 观察控制台:

![1531966793084](assets/1531966793084.png)

# 5 整合springMVC

## 5.1 配置DispatcherServlet

![1531969384945](assets/1531969384945.png)

```xml
<!DOCTYPE web-app PUBLIC
        "-//Sun Microsystems, Inc.//DTD Web Application 2.3//EN"
        "http://java.sun.com/dtd/web-app_2_3.dtd" >

<web-app>
    <display-name>Archetype Created Web Application</display-name>
    <!--1.1 指定spring配置文件的位置-->
    <context-param>
        <param-name>contextConfigLocation</param-name>
        <param-value>classpath:spring/applicationContext*.xml</param-value>
    </context-param>

    <!--1 tomcat启动后实例化spring容器的监听器-->
    <listener>
        <listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
    </listener>

    <!--2 整合springmvc-->
    <servlet>
        <servlet-name>usermanager</servlet-name>
        <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
        <!--2.1 加载springmvc的配置文件-->
        <init-param>
            <param-name>contextConfigLocation</param-name>
            <param-value>classpath:spring/applicationContext_usermanager.xml</param-value>
        </init-param>
    </servlet>
    <servlet-mapping>
        <servlet-name>usermanager</servlet-name>
        <!--拦截jsp以外的内容-->
        <url-pattern>/</url-pattern>
    </servlet-mapping>

</web-app>
```

## 5.2 配置 applicationContext_usermanager.xml

![1531969447803](assets/1531969447803.png)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:mvc="http://www.springframework.org/schema/mvc"
       xmlns:context="http://www.springframework.org/schema/context"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd http://www.springframework.org/schema/mvc http://www.springframework.org/schema/mvc/spring-mvc.xsd http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd">
    <!--1 配置 HandlerMapping 和 HandlerAdapter-->
    <mvc:annotation-driven/>

    <!--<context:component-scan base-package="cn.itcast"/>-->

    <!--2 配置视图解析器-->
    <bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
        <!--2.1 配置前缀-->
        <property name="prefix" value="/WEB-INF/views/"/>
        <!--2.2 配置后缀-->
        <property name="suffix" value=".jsp"/>
    </bean>
</beans>
```

## 5.3 创建控制器 

![1531969535405](assets/1531969535405.png)

```java
package cn.itcast.controller;

import cn.itcast.service.AccountService;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.servlet.ModelAndView;

@Controller
@RequestMapping("account")
public class AccountController {

    @Value("#{accountService}")
    private AccountService accountService;

    // 转账
    @RequestMapping("transfer")
    public ModelAndView transfer() {
        ModelAndView mv = new ModelAndView("success");

        // 调用业务层执行转账
        accountService.transfer("aaa", "bbb", 600);

        mv.addObject("msg", "转账成功!");
        return mv;
    }
}
```

## 5.4 创建对应的jsp

![1531969599770](assets/1531969599770.png)

```xml
<%@ page contentType="text/html;charset=UTF-8" language="java" isELIgnored="false" %>
<html>
<head>
    <title>Title</title>
</head>
<body>
    <h1>${msg}</h1>
</body>
</html>
```

## 5.5 测试

![1531969628594](assets/1531969628594.png)









