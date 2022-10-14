# DB 서버 관련

## DB 백업

- 24시간 간격으로 논리적 백업을 진행
- [[MySQL DB 백업기 By 라라](https://www.notion.so/MySQL-feat-crontab-mysqldump-f1b65eb0cacb404384f30e13c79beda7)](https://www.notion.so/MySQL-feat-crontab-mysqldump-f1b65eb0cacb404384f30e13c79beda7)
- [[우리 서버 적용된 백업 설정](https://velog.io/@sojukang/%EC%84%B8%EC%83%81%EC%97%90%EC%84%9C-%EC%A0%9C%EC%9D%BC-%EC%89%AC%EC%9A%B4-MySQL-%EB%B0%B1%EC%97%85)](https://velog.io/@sojukang/%EC%84%B8%EC%83%81%EC%97%90%EC%84%9C-%EC%A0%9C%EC%9D%BC-%EC%89%AC%EC%9A%B4-MySQL-%EB%B0%B1%EC%97%85)

## DB Replication 적용

- [[MySQL Replication](https://server-talk.tistory.com/240)](https://server-talk.tistory.com/240)
- **[[[MySQL] 복제 지연 원인 및 해결 (reason for mysql replication lag/delay)](https://m.blog.naver.com/PostView.naver?isHttpsRedirect=true&blogId=sory1008&logNo=221600878238)](https://m.blog.naver.com/PostView.naver?isHttpsRedirect=true&blogId=sory1008&logNo=221600878238)**
- **[[Different Types of MySQL Replication Solutions](https://www.percona.com/blog/2017/02/07/overview-of-different-mysql-replication-solutions/)](https://www.percona.com/blog/2017/02/07/overview-of-different-mysql-replication-solutions/)**
- **[[Semisynchronous Replication(MySQL docs)](https://dev.mysql.com/doc/refman/8.0/en/replication-semisync.html)](https://dev.mysql.com/doc/refman/8.0/en/replication-semisync.html)**
- *****[[Semi-Synchronous Replication on MySQL](http://minsql.com/mysql/semi-synchronous-replication-on-mysql/)](http://minsql.com/mysql/semi-synchronous-replication-on-mysql/)*****
- **[[Face to Face with Semi-Synchronous Replication](https://www.percona.com/blog/face-to-face-with-semi-synchronous-replication/)](https://www.percona.com/blog/face-to-face-with-semi-synchronous-replication/)**
- **[[Comparing Replication Technologies for MySQL Clustering: Part 1](https://www.continuent.com/resources/blog/comparing-replication-technologies-mysql-clustering-part-1)](https://www.continuent.com/resources/blog/comparing-replication-technologies-mysql-clustering-part-1)**
- ****[[MySQL Replication](https://ssup2.github.io/theory_analysis/MySQL_Replication/)](https://ssup2.github.io/theory_analysis/MySQL_Replication/)****
- [[테코블 Replication](https://tecoble.techcourse.co.kr/post/2021-09-18-replication_clustering/)](https://tecoble.techcourse.co.kr/post/2021-09-18-replication_clustering/)

- spring boot에서의 구현
    - 참고자료
        - [https://wave1994.tistory.com/177](https://wave1994.tistory.com/177)
        - [https://velog.io/@max9106/DB-Spring-Replication](https://velog.io/@max9106/DB-Spring-Replication)
        - [[https://taehee-kim-dev.github.io/mysql-replication-with-spring-data-jpa/#spring-boot-datasource-설정](https://taehee-kim-dev.github.io/mysql-replication-with-spring-data-jpa/#spring-boot-datasource-%EC%84%A4%EC%A0%95)](https://taehee-kim-dev.github.io/mysql-replication-with-spring-data-jpa/#spring-boot-datasource-%EC%84%A4%EC%A0%95)
    
    readOnly 태그를 확인해서 true인 경우는 Master와 slave를 번갈아서, false인 경우에는 master DB로만 연결되도록 설정한다.
    
    - 이유 : slave가 여러개라면 slave로 부하를 분산할 수 있으나 우리는 lsave가 하나인 상태이기 때문에 보다 효과적으로 read의 부하를 분산하기 위해서 read를 slave와 master로 나누어 요청하는 방식으로 구현한다.
    
    - slave, master의 datasource 설정
        
        [[참고](https://wave1994.tistory.com/177)](https://wave1994.tistory.com/177) [[참고2(향로님)](https://jojoldu.tistory.com/296)](https://jojoldu.tistory.com/296)
        
        기존에는 스프링 부트의 AutoConfiguration에서 자동으로 해줬으나 이제는 2개 이상이기 때문에 직접 Datasource를 설정해야 한다.
        
        따라서, DataSource에서 설정해야하는 각각의 설정 관련 정보를 application.properties에서 가져와 Hikari DataSource로 생성한다.
        
    
    - slave와 master를 번갈아 사용
        1. circular List / Queue 사용
            
            DB를 주입하여 하나씩 번갈아 사용할 수 있다. 
            
            ```java
            public class CircularList<T> {
                private final List<T> list;
                private Integer counter = 0;
            
                public CircularList(List<T> list) {
                    this.list = list;
                }
            
                public T getOne() {
                    if (counter + 1 >= list.size()) {
                        counter = -1;
                    }
                    return list.get(++counter);
                }
            }
            ```
            
        2. hash함수 사용
        
    
    - Routing 설정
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
            - routingDatasource 메서드에서 위에서 정의한 AbstractRoutingDataSource에 datasource를 넣어둔다.
            - LazyConnectionDataSourceProxy를 사용한다.
                - Spring은 기본적으로 쿼리 실행 전에 DataSource를 정하기 때문에 기본적인 흐름이 TransactionManager 식별 → DataSource에서 Connection 가져옴 → Transaction 동기화이다.
                - 하지만 현재 상황에서는 readOnly 상황에 따라 다른 Datasource를 가져와야하기 때문에 getConnection에서는 proxy 객체를 반환하고, 실제 사용할 때만 connection을 가져오는 형식으로 사용한다.
        - JPA에서 사용할 EntityManagerFactory, TransactionManager 설정 추가
            
            ```java
            /**
                 * JPA에서 사용할 EntityManagerFactory 설정
                 * hibernate 설정 직접 주입
                 */
                @Bean
                public LocalContainerEntityManagerFactoryBean entityManagerFactory() {
                    EntityManagerFactoryBuilder entityManagerFactoryBuilder = createEntityManagerFactoryBuilder(jpaProperties);
                    return entityManagerFactoryBuilder.dataSource(dataSource())
                            .packages("com.wootech.dropthecode")
                            .build();
                }
            
                private EntityManagerFactoryBuilder createEntityManagerFactoryBuilder(JpaProperties jpaProperties) {
                    AbstractJpaVendorAdapter vendorAdapter = new HibernateJpaVendorAdapter();
                    return new EntityManagerFactoryBuilder(vendorAdapter, jpaProperties.getProperties(), null);
                }
            
                /**
                 * JPA에서 사용할 TransactionManager 설정
                 */
                @Bean
                public PlatformTransactionManager transactionManager(EntityManagerFactory entityManagerFactory) {
                    JpaTransactionManager tm = new JpaTransactionManager();
                    tm.setEntityManagerFactory(entityManagerFactory);
                    return tm;
                }
            ```
            
    
    - JPA 설정 관련 한번 확인해볼 내용들 (글마다 구현한 방식이 조금씩 달라서 우리한테 해당하는지 확실하지 않음…)
        - jpa.properties.hibernate.physical_naming_strategy: org.springframework.boot.orm.jpa.hibernate.SpringPhysicalNamingStrategy
            - 해당 설정이 없으면 테이블/칼럼명이 자바에서 사용하는 camel case 그대로 사용된다고 한다 (자동 등록을 하지 않으면서 빠진 기본 설정 중 하나)
        - jpa.proprerties.hibernate.jdbc.lob: non_contextual_creation: true
            - createClob() 메서드를 구현하지 않았다는 Hibernate의 에러 로그를 보여주지 않는 설정

- Row-based vs Statement-based
    
    ### Row-based
    
    **default choice** since MySQL 5.7.7, and it has many advantages. The row changes are logged in the binary log, and it does not require context information. This removes the impact of non-deterministic queries.
    
    binary log에 실제 변경된 row에 관한 정보가 기록된다. 쿼리가 slave에서 실행될 필요가 없다.
    
    - 장점
        - Performance improvements with high concurrency queries containing few row changes → 쿼리의 결과로 변경된 row 수가 적을 경우 slave에서의 연산이 줄어듦으로 연산 속도 향상
        - Significant data-consistency improvement → 이미 실행한 쿼리의 결과를 기록하므로 데이터의 정합성을 지키기 쉽다
    - 단점
        - Network traffic can be significantly larger if you have queries that modify a large number of rows → 쿼리를 전송하는 게 아니라 변경된 row를 전송하므로 많은 네트워크 트래픽 발생
        - It’s more difficult to audit the changes on the database
        - Row-based replication can be slower than statement-based replication in some cases → 특정 조건에서는 statement based보다 느릴 수 있다. 예를 들어 변경되는 row가 많거나 slow query인 경우
    
    ### Statement-based
    
    the SQL query itself is written to the binary log. For example, the exact same INSERT/UPDATE/DELETE statements are executed by the slave.
    
    즉, binary log에 쿼리 자체가 기록되고 이 쿼리가 slave에서 실행된다. 
    
    - 장점
        - Auditing the database is much easier as the actual statements are logged in the binary log → 쿼리가 slave에서 직접 수행되므로 audit 기록이 상세하게 기록된다. 변경된 row를 전송할 경우는 실제로 어떤 수정 과정에 의해 일어난 결과인지 slave에서는 기록할 수 없다.
        - Less data is transferred over the wire → 결과가 아니라 쿼리를 기록하므로 data 전송 양이 작다.
    - 단점
        - Non-deterministic queries can create actual havoc in the slave environment → slave 측에서 쿼리 결과가 비결정적이다.
        - There might be a performance disadvantage, with some queries using statement-based replication (INSERT based on SELECT) → 특정 조건의 경우 master, slave에서 중복으로 실행되면 비효율적인 쿼리가 존재한다.
        - Statement-based replication is slower due to SQL optimizing and execution → 쿼리를 직접 실행하므로 SQL 최적화와 실행 과정을 수반하기 때문에 속도가 느리다.
- Synchronous vs Asynchronous