
## Spring boot 에서의 구현

readOnly 태그를 확인해서 true인 경우는 Master와 slave를 번갈아서, false인 경우에는 master DB로만 연결되도록 설정한다.

- 이유 : slave가 여러개라면 slave로 부하를 분산할 수 있으나 우리는 slave가 하나인 상태이기 때문에 보다 효과적으로 read의 부하를 분산하기 위해서 read를 slave와 master로 나누어 요청하는 방식으로 구현한다.

### slave, master의 datasource 설정
[참고1](https://wave1994.tistory.com/177) [참고2(향로님)](https://jojoldu.tistory.com/296)

기존에는 스프링 부트의 AutoConfiguration에서 자동으로 해줬으나 이제는 2개 이상이기 때문에 직접 Datasource를 설정해야 한다.

따라서, DataSource에서 설정해야하는 각각의 설정 관련 정보를 application.properties에서 가져와 Hikari DataSource로 생성한다.

```java
@Bean
    @FlywayDataSource // flyway 관련 설정
    @Qualifier(SOURCE)
    @ConfigurationProperties(prefix = "spring.datasource.source.hikari")
    public DataSource sourceDataSource() {
        return DataSourceBuilder.create()
            .type(HikariDataSource.class)
            .build();
    }

    @Bean
    @Qualifier(REPLICA)
    @ConfigurationProperties(prefix = "spring.datasource.replica.hikari")
    public DataSource replicaDataSource() {
        return DataSourceBuilder.create(

            .type(HikariDataSource.class)
            .build();
    }
```

### slave와 master 번갈아 사용할 수 있는 자료구조 생성
1. **circular List / Queue 사용 ⇒ 선택!**
    
    DB를 주입하여 하나씩 번갈아 사용할 수 있다.
    
    동시성 이슈를 해결하기 위해서 AtomicInteger를 사용한다.
    
    ```java
    public class DataSourceSelector {
    
        private final List<String> dataSources;
        private final AtomicInteger counter = new AtomicInteger();
    
        public DataSourceSelector(String... dataSources) {
            this.dataSources = Arrays.stream(dataSources)
                .collect(Collectors.toUnmodifiableList());
        }
    
        public String getOne() {
            if (counter.get() >= dataSources.size()) {
                counter.set(0);
            }
            return dataSources.get(counter.getAndIncrement());
        }
    }
    ```
    
2. hash함수 사용

### Routing 설정
- Spring에서 Datasource를 동적으로 가져오기 위해서는 다음과 같은 흐름으로 진행된다.
    1. LookUpKey를 가져와 본다
    2. LookUpKey에 해당하는 dataSource가 있다면, 해당 Datasource를 선택하여 가져온다
    3. 만일 존재하지 않는다면, defaultDataSource를 사용한다
    4. default조차도 없다면 예외가 발생한다

- AbstractRoutingDataSource를 상속받아 원하는 datasouce의 key값을 반환하도록 한다.
    - determineCurrentLookupKey() 메서드를 오버라이드한다.
        
        ```java
        @Override
            protected Object determineCurrentLookupKey() {
                boolean isReadOnly = TransactionSynchronizationManager.isCurrentTransactionReadOnly();
                if (isReadOnly) {
        						// CircularList에서 slave나 master중 하나를 가져옴
                } else {
                    // master return 
                }
            }
        ```
        

- 해당 lookupkey에 따른 Datasouce를 주기 위한 Config 파일을 작성한다.
    
    ```java
    @Configuration(proxyBeanMethods = false)
    public class CustomDatasourceConfig {
    
        @Bean
        public DataSource routingDataSource(
            @Qualifier(SOURCE) final DataSource sourceDataSource,
            @Qualifier(REPLICA) final DataSource replicaDataSource
        ) {
            ReplicationRoutingDataSource routingDataSource = new ReplicationRoutingDataSource();
    
            HashMap<Object, Object> dataSourceMap = new HashMap<>();
            dataSourceMap.put(SOURCE, sourceDataSource);
            dataSourceMap.put(REPLICA, replicaDataSource);
    
            routingDataSource.setTargetDataSources(dataSourceMap);
            routingDataSource.setDefaultTargetDataSource(sourceDataSource);
    
            return routingDataSource;
        }
    
        @Primary
        @Bean(name = "dataSource")
        public DataSource dataSource(@Qualifier("routingDataSource") DataSource routingDataSource) {
            return new LazyConnectionDataSourceProxy(routingDataSource);
        }
    }
    ```
    
    - Configuration(proxyBeanMethods = false)
        - `@Configuration`에서는 다음과 같은 메소드 호출로 내부에서 정의한 Bean을 바로 사용할 수 있다.
            
            ```java
            @Configuration
            public class Config {
            
              @Bean
              SomeBean someBean() {
                return new SomeBean();
              }
            
              @Bean
              NothingBean nothingBean() {
                return new NothingBean(someBean());
              }
            }
            ```
            
        - 기본 설정은 `proxyBeanMethods = true` 인데, CGLIB을 통해 런타임에 동적으로 Configuration 객체의 프록시를 생성해준다.
            - 기본 설정을 사용하면 Configuration의 Proxy가 생성되고, Proxy는 그 내부의 Bean이 한 번만 생성되도록 관리한다.
        - 대부분의 AutoConfiguration 설정의 경우 `proxyBeanMethods = false`로 설정되어 있다.
            - 이 경우에는 NothingBean을 생성하는 시점에서 또 다른 SomeBean이 생성되어 총 두 번 생성이 된다. 하지만, 이런 방식은 모든 Configuration에서는 필수적이지 않으며, Proxy를 생성하는 부분에서 성능적인 이슈가 있다고 한다.
            - 자세한 부분은 다음 [[SpringBoot 이슈](https://github.com/spring-projects/spring-boot/issues/9068)](https://github.com/spring-projects/spring-boot/issues/9068) 를 참고.
    - routingDatasource 메서드에서 위에서 정의한 AbstractRoutingDataSource에 datasource를 넣어둔다.
    - LazyConnectionDataSourceProxy를 사용한다.
        - Spring은 기본적으로 쿼리 실행 전에 DataSource를 정하기 때문에 기본적인 흐름이 TransactionManager 식별 → DataSource에서 Connection 가져옴 → Transaction 동기화이다.
        - 하지만 현재 상황에서는 readOnly 상황에 따라 다른 Datasource를 가져와야하기 때문에 getConnection에서는 proxy 객체를 반환하고, 실제 사용할 때만 connection을 가져오는 형식으로 사용한다.