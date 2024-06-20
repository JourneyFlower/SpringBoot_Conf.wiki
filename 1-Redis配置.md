## 1.1单个`Redis`

### 1.1.1配置

```java
package com.my.project;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.connection.jedis.JedisConnectionFactory;
import redis.clients.jedis.JedisPool;
import redis.clients.jedis.JedisPoolConfig;

/**
 * 项目集成单个redis
 *
 * @author rick
 * @since 2024/04/18
 */
@Configuration
public class SingleRedisFactoryConfiguration {

    @Value("${spring.redis.host}")
    private String host;

    @Value("${spring.redis.port}")
    private int port;

    @Value("${spring.redis.password}")
    private String password;

    @Value("${spring.redis.jedis.pool.max-wait}")
    private long maxWait;

    @Value("${spring.redis.jedis.pool.max-idle}")
    private int maxIdle;

    @Value("${spring.redis.jedis.pool.min-idle}")
    private int minIdle;

    @Value("${spring.redis.timeout}")
    private int timeout;

    @Bean
    public JedisPool jedisPool() {
        JedisPoolConfig poolConfig = new JedisPoolConfig();
        poolConfig.setMaxIdle(maxIdle);
        poolConfig.setMinIdle(minIdle);
        return new JedisPool(poolConfig, host, port, timeout, password);
    }

    @Bean
    public RedisConnectionFactory connectionFactory() {
        JedisConnectionFactory factory = new JedisConnectionFactory();
        factory.setHostName(host); // Replace with your Redis server hostname or IP address
        factory.setPort(port); // Replace with your Redis server port (default is 6379)
        factory.setPassword(password); // Optional password
        factory.setTimeout(timeout); // Connection timeout in milliseconds
        factory.getPoolConfig().setMaxIdle(maxIdle); // Maximum idle connections in the pool
        factory.getPoolConfig().setMinIdle(minIdle); // Minimum idle connections in the pool
        return factory;
    }
}
```

### 1.1.2使用

```java
package com.my.project;

import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Component;
import redis.clients.jedis.Jedis;
import redis.clients.jedis.JedisPool;

import javax.annotation.Resource;
import java.util.Set;
import java.util.TreeSet;

/**
 * 单redis使用
 *
 * @author rick
 * @since 2024/04/18
 */
@Slf4j
@Component
public class SingleJedisTemplateCache {

    private Jedis jedis;

    @Resource
    private final JedisPool jedisPool;

    public SingleJedisTemplateCache(JedisPool jedisPool) {
        this.jedisPool = jedisPool;
        this.jedis = jedisPool.getResource();
    }

    public String get(String key) {
        return jedis.get(key);
    }

    public void setex(String key, int seconds, String value) {
        jedis.setex(key, seconds, value);
    }

    public void expire(String key, int seconds) {
        jedis.expire(key, seconds);
    }

    public TreeSet<String> keys(String pattern) {
        TreeSet<String> keys = new TreeSet<>();
        Jedis connection = jedisPool.getResource();
        try {
            keys.addAll(connection.keys(pattern));
        } catch (Exception e) {
            log.error("获取redies的key={}异常", e);
        } finally {
            connection.close();
        }
        return keys;
    }

    public Set<String> smembers(String key) {
        return jedis.smembers(key);
    }

    /**
     * 删除redis中指定key的值项
     *
     * @param key
     */
    public void del(String key) {
        jedis.del(key);
    }
}
```

## 1.2`Redis`集群

### 1.2.1配置

```java
package com.my.project;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisClusterConfiguration;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.connection.jedis.JedisConnectionFactory;
import redis.clients.jedis.HostAndPort;
import redis.clients.jedis.JedisCluster;
import redis.clients.jedis.JedisPoolConfig;

import java.util.ArrayList;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

/**
 * 项目集成redis集群
 *
 * @author rick
 * @since 2024/04/18
 */
@Configuration
public class ClusterRedisFactoryConfiguration {

    @Value("${spring.redis.cluster.nodes}")
    private String clusterNodes;

    @Value("${spring.redis.password}")
    private String password;

    @Value("${spring.redis.jedis.pool.max-wait}")
    private long maxWait;

    @Value("${spring.redis.jedis.pool.max-idle}")
    private int maxIdle;

    @Value("${spring.redis.jedis.pool.min-idle}")
    private int minIdle;

    @Value("${spring.redis.timeout}")
    private int timeout;

    @Value("${spring.redis.cluster.max-redirects}")
    private int maxRedirects;

    @Bean
    public JedisCluster jedisCluster() {
        String[] nodes = clusterNodes.split(",");
        Set<HostAndPort> nodeSet = new HashSet<>(nodes.length);
        for (String node : nodes) {
            String[] nodeAttrs = node.trim().split(":");
            HostAndPort hap = new HostAndPort(nodeAttrs[0], Integer.valueOf(nodeAttrs[1]));
            nodeSet.add(hap);
        }
        JedisPoolConfig poolConfig = new JedisPoolConfig();
        poolConfig.setMaxIdle(maxIdle);
        poolConfig.setMaxWaitMillis(maxWait);
        poolConfig.setMinIdle(minIdle);
        JedisCluster jc = new JedisCluster(nodeSet, 6000, 60, 1000, password, poolConfig);
        return jc;
    }
    
    @Bean
    public RedisConnectionFactory connectionFactory() {
        JedisConnectionFactory jedisConnectionFactory = new JedisConnectionFactory(redisClusterConfiguration());
        jedisConnectionFactory.setPassword(password);
        jedisConnectionFactory.setTimeout(timeout);
        jedisConnectionFactory.getPoolConfig().setMaxIdle(maxIdle);
        jedisConnectionFactory.getPoolConfig().setMinIdle(minIdle);
        return jedisConnectionFactory;
    }

    private RedisClusterConfiguration redisClusterConfiguration() {
        List<String> nodes = new ArrayList<>();
        String[] hostAndPorts = clusterNodes.split(",");
        for (String node : hostAndPorts) {
            nodes.add(node);
        }
        RedisClusterConfiguration redisClusterConfiguration = new RedisClusterConfiguration(nodes);
        redisClusterConfiguration.setMaxRedirects(maxRedirects);
        return redisClusterConfiguration;
    }
}
```

### 1.2.2使用

```java
package com.my.project;

import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;
import redis.clients.jedis.Jedis;
import redis.clients.jedis.JedisCluster;
import redis.clients.jedis.JedisPool;

import java.util.Map;
import java.util.Set;
import java.util.TreeSet;

/**
 * 集群redis使用
 *
 * @author rick
 * @since 2024/04/18
 */
@Slf4j
@Component
public class ClusterJedisTemplateCache {

    @Autowired
    private JedisCluster jedisCluster;

    public String get(String key) {
        return jedisCluster.get(key);
    }

    public void setex(String key, int seconds, String value) {
        jedisCluster.setex(key, seconds, value);
    }

    public void expire(String key, int seconds) {
        jedisCluster.expire(key, seconds);
    }

    public TreeSet<String> keys(String pattern) {
        TreeSet<String> keys = new TreeSet<>();
        //获取所有连接池节点
        Map<String, JedisPool> nodes = jedisCluster.getClusterNodes();
        //遍历所有连接池，逐个进行模糊查询
        for (String k : nodes.keySet()) {
            JedisPool pool = nodes.get(k);
            //获取Jedis对象，Jedis对象支持keys模糊查询
            Jedis connection = pool.getResource();
            try {
                keys.addAll(connection.keys(pattern));
            } catch (Exception e) {
                log.error("获取redies的key={}异常", k);
            } finally {
                connection.close();
            }
        }
        return keys;
    }

    public Set<String> smembers(String key) {
        return jedisCluster.smembers(key);
    }

    /**
     * 删除redis中指定key的值项
     */
    public void del(String key) {
        jedisCluster.del(key);
    }
}
```

