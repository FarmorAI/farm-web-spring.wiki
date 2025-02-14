# MyBatis기반 DB 연동

> MyBatis는 자바 객체와 SQL문 사이의 자동 매핑을 지원하는 데이터베이스 접근 프레임워크 입니다.  
JdbcTemplate의 공백으로 인한 SQL문 오류 발생과 불편한 동적 쿼리 작성 문제를 개선할 수 있습니다.  
SQL을 XML에 작성하고 관리함으로써 쿼리문 관리가 용이합니다. 

<br>

## 1. Bean 설정
### 1.1. XML 기반 설정
> 스프링 초기에는 XML을 통한 설정이 주로 사용되었습니다.  
XML 설정은 빈(Bean) 정의와 같은 애플리케이션 설정 정보를 포함합니다.

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">
</beans>
```

### 1.2. Java Config 기반 설정
> XML 파일 없이 순수한 자바 코드만을 이용해서 스프링 설정을 할 수 있습니다.  
@Configuration을 이용하여 설정 클래스를 정의하고, @Bean을 이용하여 빈을 생성합니다.

```java
@Configuration
public class AppConfig {
  
  @Bean
  public MyBean myBean() {
    return new MyBean();
  }
}
```

### 1.3. Annotation 기반 설정
> @Component, @Service, @Repository, @Controller 등을 이용하여 빈을 자동으로 등록하고, @Autowired를 이용하여 의존성 주입을 할 수 있습니다.

```java
@Service
public class MyService {
  private final MyBean myBean;

  @Autowired
  public MyService(MyBean myBean) {
    this.myBean = myBean;
  }
}
```

<br>

## 2. Spring과 MyBatis 연동 설정
의존성 추가 -> DB 연결 정보 -> SqlSessionFactory 설정 -> Mapper 인터페이스 작성 -> Spring & MyBatis 연동

### 2.1. SqlSessionFactory 설정
> - SqlSessionFactory는 MyBatis의 핵심 클래스로 DB와 모든 SQL 작업을 수행하는 SqlSession 인스턴스를 생성합니다. 일반적으로 애플리케이션의 생명주기 동안 한 번만 생성되고, 여러 SqlSession 인스턴스를 생성하는데 재사용 됩니다.
> - SqlSessionFactoryBean은 MyBatis-Spring 통합 라이브러리에서 제공하는 기능으로, FactoryBean<SqlSessionFactory>를 구현합니다. 즉, 이 빈은 FactroyBean에서 getObject() 메서드를 호출할 때마다 SqlSessionFactory 인스턴스를 생성하는 역할을 합니다.
> - SqlSessionFactoryBean의 가장 중요한 설정 중 하나는 DataSource 입니다. DataSource는 데이터베이스 연결을 제공하는 객체로, SqlSessionFactoryBean은 이 DataSource를 사용하여 SqlSessionFactory를 생성합니다.
> - SqlSessionFactoryBean은 MyBatis 설정 파일의 위치와 매퍼 파일의 위치도 설정할 수 있습니다. 이 설정들은 MyBatis가 SQL을 어떻게 처리할지 결정하는 중요한 정보를 제공
> - SqlSessionFactoryBean을 설정하기 위해서는 먼저 데이터 소스와 마이바티스 설정 파일의 위치를 지정해야 합니다. 데이터 소스는 DB 연결 정보를 담고 있고, 마이바티스 설정 파일은 SQL 매핑 정보를 담고 있습니다. 이 두 가지 정보를 SqlSessionFactoryBean에 제공하면, 스프링은 이 정보를 이용해 SqlSessionFactory를 생성하게 됩니다.

### 2.2. XML 기반 설정 예제
```xml
<bean id="dataSource" class="com.zaxxer.hikari.HikariDataSource">
    <property name="driverClassName" value="com.mysql.jdbc.Driver"/>
    <property name="jdbcUrl" value="jdbc:mysql://localhost:3306/mydb"/>
    <property name="username" value="username"/>
    <property name="password" value="password"/>
</bean>

<bean id="sqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">
    <property name="dataSource" ref="dataSource"/>
    <property name="configLocation" value="classpath:mybatis-config.xml"/>
    <property name="mapperLocations" value="classpath:mappers/*.xml"/>
</bean>
```

### 2.3. Java Config 기반 설정
```java
@Configuration
public class MyBatisConfig {

    @Bean
    public DataSource dataSource() {
        HikariConfig hikariConfig = new HikariConfig();
        hikariConfig.setDriverClassName("com.mysql.jdbc.Driver");
        hikariConfig.setJdbcUrl("jdbc:mysql://localhost:3306/mydb");
        hikariConfig.setUsername("username");
        hikariConfig.setPassword("password");

        HikariDataSource dataSource = new HikariDataSource(hikariConfig);

        return dataSource;
    }

    @Bean
    public SqlSessionFactoryBean sqlSessionFactory() throws Exception {
        SqlSessionFactoryBean sqlSessionFactoryBean = new SqlSessionFactoryBean();
        sqlSessionFactoryBean.setDataSource(dataSource());
        sqlSessionFactoryBean.setConfigLocation(new ClassPathResource("mybatis-config.xml"));
        sqlSessionFactoryBean.setMapperLocations(new PathMatchingResourcePatternResolver().getResources("classpath:mappers/*.xml"));

        return sqlSessionFactoryBean;
    }
}
```

<br>

## 3. Spring DAO(Data Access Object) 작성
> - DAO는 DB에 접근하는 로직을 담당하는 객체를 의미합니다. DAO는 DB의 CRUD 작업을 수행하는 메서드로 구성되어 있고, 인터페이스 기반 Spring DAO는 인터페이스와 이에 해당하는 SQL 매핑 파일을 통해 DAO를 구현합니다.  
> (인터페이스 메소드와 SQL 매핑 파일의 SQL문은 이름이 일치해야 합니다.)
> - MyBatis-Spring을 사용하면 DAO의 구현 클래스를 작성하지 않고도 MyBatis 매퍼를 스프링 DAO로 사용할 수 있습니다.

### 3.1. MyBatis-Spring을 사용하여 인터페이스 기반 DAO를 구현하는 예제
```xml
<!-- 3.1.1. SQL 매핑 정보 파일 작성 -->
<mapper namespace="com.example.dao.UserDao">
    <select id="getUser" resultType="com.example.model.User">
        SELECT * FROM Users WHERE id = #{id}
    </select>
    <!-- 여기에 나머지 CRUD 메서드와 SQL 쿼리를 매핑하는 코드를 추가 -->
</mapper>
```

```java
// 3.1.2. DAO 인터페이스 작성
public interface UserDao {
    User getUser(int id);
    // 여기에 나머지 CRUD 메서드를 추가
}
```

```xml
<!-- 3.1.3. 스프링 설정 파일에 UserDao 인터페이스를 DAO 빈으로 등록 -->
<bean id="userDao" class="org.mybatis.spring.mapper.MapperFactoryBean">
    <property name="mapperInterface" value="com.example.dao.UserDao" />
    <!-- 여기에 필요한 나머지 프로퍼티를 설정 -->
</bean>
```

<br>

## 4. Spring Transaction 관리 연동 방법
> Spring Transaction 관리를 MyBatis와 연동하려면, PlatformTransactionManager Bean을 Spring 설정에 정의해야 합니다.

### 4.1. PlatformTransactionManager Bean 설정
> DataSourceTransactionManager는 JDBC Transaction을 처리하는 구현체 입니다. DataSourceTransactionManager는 DataSource를 생성자 인자로 받아서, 이를 통해 Transaction을 관리합니다.