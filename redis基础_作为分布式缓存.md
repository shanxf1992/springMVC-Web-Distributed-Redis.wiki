## 1. redis

### 1.1 redis的基本的概述

redis是一个内存数据库, redis会将数据全部保存到内存当中, redis提供了丰富的数据类型(String, hash, list, set,sortedSet), redis是一个key-value 的形式进行存储

### 1.2redis的基本特点

* redis由于是将数据保存到内存当中, 所以读取数据是非常快的, 读的速度大约是每秒11万次,写的速度是8万每秒
* redis提供了五种的数据类型, string  hash list  set sortedSet
  * redis的数据类型指定的是 redis中value的类型
* redis支持在任意一台服务器上进行数据存储和转移
* redis操作是原子性的, 来保证数据的完整性

### 1.3 redis中数据类型:

* String: 字符串和字符(json)
  * 应用场景: 做缓存使用
* hash(map): 类似于java中hashMap
  * 应用场景: 缓存(String所替代)
* list: linkedList(双端队列)
  * 应用场景: 用来队列的
* set: java set
  * 特点: 无序, 去重
  * 应用场景: 用来做去重操作
* sortedSet:
  * 特点: 有序, 不重复
  * 应用场景: 排行榜

### 1.4. redis的安装:

参考课件安装步骤

### 1.5 redis中java客户端 jedis

* 导包

```
<dependency>
    <groupId>redis.clients</groupId>
    <artifactId>jedis</artifactId>
    <version>2.9.0</version>
</dependency>
```

* 入门案例

```java
  public static void main(String[] args) {
        //1. 创建jedis的客户端
        Jedis jedis = new Jedis("192.168.72.144",6379);
        //2. 检测是否连通
        String pong = jedis.ping();
        System.out.println(pong);//linux的防火墙导致的

    }
```

#### 1.5.1 使用jedis操作redis: String

```java
    //1. 使用jedis操作redis: String
    //String的特点: 当key一致的时候, 会将value进行覆盖
    @Test
    public void jedisToString() throws InterruptedException {
        Jedis jedis = new Jedis("192.168.72.144",6379);

        //1. 向redis中添加数据: key  name    value  夯哥
        jedis.set("name","夯哥");

        //2. 获取值
        String name = jedis.get("name");
        System.out.println(name);

        //3. 删除的操作: 删除 name
        //del()  可以根据指定key删除数据

        //Long len = jedis.del("name");
        //System.out.println(len);


        //4. 自增和自减 +1  -1
        jedis.set("age","50");
        Long age = jedis.incr("age");
        System.out.println(age);

        age = jedis.decr("age");
        System.out.println(age);
        //5. 拼接 : name + 小川
        jedis.append("name","小川");
        name = jedis.get("name");
        System.out.println(name);

        //6. 设置有效时长: 给name设置一个有效时长: 5秒
        jedis.expire("name",5);//默认单位是秒
        while(jedis.exists("name")){

            name = jedis.get("name");
            System.out.println(name);
            Long time = jedis.ttl("name");//ttl  用来检测指定的key还剩下多少的有效时间
            //ttl 如果返回的是 -1 说明永久有效
            System.out.println("还剩下"+time+"时间");
            Thread.sleep(1000);

        }

    }
```

#### 1.5.2 使用jedis操作redis: hash(map)

```java
    //2. 使用jedis操作redis: hash
    @Test
    public void jedisToHash(){
        Jedis jedis = new Jedis("192.168.72.144",6379);
        //1.添加数据
        jedis.hset("persion","name","龙哥");
        jedis.hset("persion","age","30");
        jedis.hset("persion","birthday","1989年7月15号");

        //2.取值
        String name = jedis.hget("persion", "name");
        System.out.println(name);
        System.out.println("-----------");
        List<String> list = jedis.hmget("persion", "age", "birthday");
        for (String s : list) {
            System.out.println(s);
        }
        System.out.println("-----------");
        Map<String, String> map = jedis.hgetAll("persion");
        for (Map.Entry<String, String> entry : map.entrySet()) {
            System.out.println(entry.getKey()+" "+ entry.getValue());
        }
        System.out.println("-----------");

        jedis.hdel("persion", "name", "age");
    }
```

#### 1.5.3 使用jedis操作redis: list

```java
    //3. 使用jedis操作redis: list
    @Test
    public void jedisToList(){
        Jedis jedis = new Jedis("192.168.72.144",6379);
        jedis.del("list1");
        //1. 添加数据
        jedis.lpush("list1","a","b","c");//从左侧追加

        jedis.rpush("list1","a","b","c","1","2"); //从右侧追加

        //2. 查看数据
        List<String> list = jedis.lrange("list1", 0, -1);//查看所有的队列内容
        for (String s : list) {
            System.out.print(s+" ");
        }
        System.out.println("===========");

        //21CBAABC  c b a a b c 1 2
        //3. 弹出数据
        String elementLast = jedis.lpop("list1");//弹出一个
        System.out.println(elementLast);
        System.out.println("===========");
        String elementfirst = jedis.rpop("list1");
        System.out.println(elementfirst);
        System.out.println("===========");
        //0: 表示阻塞 (一直等待)
        //带阻塞的方法的返回值: list  长度为2
        // list中的一个元素时查询的key   list中第二个元素时弹出的袁术
        List<String> list1 = jedis.brpop(0, "list1");
        System.out.println(list1.get(0)+"  "+list.get(1));
        System.out.println("===========");
        //4. 查看数量
        Long len = jedis.llen("list1");
        System.out.println(len);

    }
```

#### 1.5.4 使用jedis操作redis: set

```java
    //4. 使用jedis操作redis: set
    //set 特点: 无序 去重
    @Test
    public  void jedisToSet(){
        Jedis jedis = new Jedis("192.168.72.144",6379);
        jedis.del("set1");
        jedis.del("set2");
        //1. 添加数据
        jedis.sadd("set1","a","b","c","d","d");
        jedis.sadd("set2","a","b","1","2","d");
        //2. 删除数据
       // jedis.srem("set1","a","b");

        //3. 查看数据
        Set<String> set = jedis.smembers("set1");
      /*  for (String s : set) {
            System.out.print(s+" ");
        }*/

        //4. 执行运算(交  并 差)
        Set<String> set1 = jedis.sinter("set1", "set2");//求交集
        System.out.println("----------");
       /* for (String s : set1) {
            System.out.print(s+" ");
        }*/

        //5. 将 set1 和set2 的交集的结果存储到 set3中
        jedis.sinterstore("set3","set1","set2");


        set = jedis.smembers("set3");
        for (String s : set) {
            System.out.print(s+" ");
        }
    }
```

#### 1.5.5 使用jedis操作redis: sortedSet

```java
    //5. 使用jedis操作redis: sortedSet
    //一般只用来做排行榜
    @Test
    public void jedisToSortdSet(){
        Jedis jedis = new Jedis("192.168.72.144",6379);
        //1. 添加数据
        jedis.zadd("sortedSet1",18,"夯哥");
        jedis.zadd("sortedSet1",15,"川哥");
        jedis.zadd("sortedSet1",19,"龙哥");

        //2. 获取数据(获取的指定的元素,按照从大到小  或者 从小到大)
        Double score1 = jedis.zscore("sortedSet1", "夯哥");
        Double score2 = jedis.zscore("sortedSet1", "川哥");
        System.out.println(score1+" "+score2);
        //从小到大
        Long zrank = jedis.zrank("sortedSet1", "夯哥");
        Long zrank2 = jedis.zrank("sortedSet1", "川哥");
        Long zrank3 = jedis.zrank("sortedSet1", "龙哥");
        System.out.println(zrank+" "+zrank2+" "+zrank3);
        //从大到小
        Long zrevrank = jedis.zrevrank("sortedSet1", "龙哥");
        System.out.println(zrevrank);
        System.out.println("--------------");

        //进行获取从小到大的排序列表
        Set<String> sortedSet1 = jedis.zrangeByScore("sortedSet1", 0, 18);

        for (String s : sortedSet1) {
            System.out.print(s+" ");
        }

        //3. 删除数据
        jedis.zrem("sortedSet1","夯哥","川哥");

    }
```

### 1.6 jedis的连接池

```java
/**
 * @author zjl
 * @create 2018-07-30 12:14
 **/
public class JedisUtils {
    private static  JedisPool jedisPool;
    static{
        //jedis的配置类: 
        JedisPoolConfig config = new JedisPoolConfig();
        config.setMaxIdle(5);//最大空闲的数量
        config.setMaxTotal(20);//最大存储的连接
        jedisPool = new JedisPool(config,"192.168.72.144",6379);
    }
    public static Jedis getJedis(){

        Jedis jedis = jedisPool.getResource();

        return jedis;
    }
}
```

### 1.7 redis的持久化

在redis中提供了两种持久化的方案: RDB  AOF

* RDB:类似于vmware中对linux的快照机制,将快照文件存储到本地磁盘中,RDB默认打开的
  * 优点: 快照文件非常小, 易于灾难恢复
  * 缺点: 存在数据丢失的风险
* RDB的保存机制

```
save 900 1    :  在900秒之内,如果有一个数据进行修改,就会执行一下保存
save 300 10   : 在300秒之内, 如果有10个以上的数据被修改, 就会执行一下保存
save 60 10000 : 在60秒之内, 如果有10000个以上的数据被修改. 就会执行一下保存
```

* RDB的这个风险对于大公司来讲,不复存在,大公司的内存很牛

------

* AOF:类似于日志文件的方式, 会将用户输入的修改数据库中的命令全部的记录下来,存储在一个文件当中
  * 优点: 数据丢失的风险很低(只会丢掉极少的一部分)
  * 缺点: 文件的大小很大,不适合灾难恢复
* AOF设置:

```
appendonly yes    //默认此项是no,没有启动AOF机制
```

```
appendfsync everysec  //always everysec no
```

* always: 用户输入的每一条记录都会立即保存的本地磁盘 (会极大的影响redis的效率)
* everysec: 一秒执行一次保存操作
* no: 不执行任何操作,依赖系统进行保存(30分钟会执行一次清理内存的)

## 2.Spring Session使用

​	Spring Session提供了一套创建和管理Servlet HttpSession的方案。Spring Session提供了集群Session（Clustered Sessions）功能，默认采用外置的Redis来存储Session数据，以此来解决Session共享的问题。 

### **一、特性** 

Spring Session提供以下特性：

1. API和用于管理用户会话的实现；
2. HttpSession - 允许以应用程序容器（即Tomcat）中性的方式替换HttpSession； 
3. Clustered Sessions - Spring Session让支持集群会话变得不那么繁琐，并且不和应用程序容器金习性绑定到。
4. Multiple Browser Sessions - Spring会话支持在单个浏览器实例中管理多个用户的会话。
5. RESTful APIs - Spring Session允许在headers 中提供会话ID以使用RESTful API。

### 二、基于XML配置方式的Spring Session案例实现



（1）基本环境需求

进行使用Spring Session的话，首先的是已经安装好的有一个 Redis服务器！

（2）添加项目依赖（最基本的依赖使用）

```xml
		<dependency>
            <groupId>org.springframework.session</groupId>
            <artifactId>spring-session-data-redis</artifactId>
            <version>1.3.0.RELEASE</version>
            <type>pom</type>
        </dependency>
        <dependency>
            <groupId>biz.paluch.redis</groupId>
            <artifactId>lettuce</artifactId>
            <version>3.5.0.Final</version>
        </dependency>

```



（3）添加Spring配置文件

添加了必要的依赖之后，我们需要创建相应的Spring配置。Spring配置是要创建一个Servlet过滤器，它用Spring Session支持的HttpSession实现来替换容器本身HttpSession实现。这一步也是Spring Session的核心。

```xml
<context:annotation-config/>

<bean class="org.springframework.session.data.redis.config.annotation.web.http.RedisHttpSessionConfiguration"/>

<bean class="org.springframework.data.redis.connection.lettuce.LettuceConnectionFactory"/>
```

SpringSessionRespositoryFilter替换容器默认的HTTP Session, 支持为 SpringSession, 并将session的示例存放到Redis中

注意： 

LettuceConnectionFactory实例是配置Redis的ConnectionFactory。 

查看源代码可以看到，默认的Redis链接配置为： 

![](C:\资料\JavaData\day33_redis\笔记\assets\redis1.png)

因此，如果有自己的Redis配置，请修改，例如下边的配置： 

```

```

（5）关于Error creating bean with name ‘enableRedisKeyspaceNotificationsInitializer’错误的处理：

添加如下配置让Spring Session不再执行config命令

```
<util:constant static-field="org.springframework.session.data.redis.config.ConfigureRedisAction.NO_OP"/>
```

如果不添加的话，会报如下错误： 

```

```

（6）在web.xml中添加DelegatingFilterProxy 

```

```

DelegatingFilterProxy将通过springSessionRepositoryFilter的名称查找Bean并将其转换为过滤器。对于调用DelegatingFilterProxy的每个请求，也将调用springSessionRepositoryFilter。 

具体的测试参考当前项目!

## 总结

对于分布式环境Session跨域共享的问题，不管是使用开源的框架还是使用自己开发的框架，都需要明白的一个问题是：在Tomcat容器中创建Session是一个很耗费内存的事情。因此，我们在自己写类似框架的时候，我们一定要注意的是，并不是Tomcat为我们创建好了Session之后，我们首先获取Session然后再上传到Redis等进行存储，而是直接有我们自己创建Session，这一点是至关重要的！







API和用于管理用户会话的实现；

HttpSession - 允许以应用程序容器（即Tomcat）中性的方式替换HttpSession； 

​	Clustered Sessions - Spring Session让支持集群会话变得不那么繁琐，并且不和应用程序容器金习性绑定到。

​	Multiple Browser Sessions - Spring会话支持在单个浏览器实例中管理多个用户的会话。

​	RESTful APIs - Spring Session允许在headers 中提供会话ID以使用RESTful API。