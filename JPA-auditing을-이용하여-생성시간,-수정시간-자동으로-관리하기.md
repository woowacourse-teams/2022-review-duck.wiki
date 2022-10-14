### 도입 배경
사용자가 만든 회고, 회고 질문지, 템플릿 등에 생성시간, 수정시간을 관리하고싶다. 
하지만 매번 수정시간을 변경하는 코드를 작성하기 귀찮다..! JPA의 auditing을 이용해보자!

### 적용 방법
- 방법 1 ) 어플리케이션 최상단에 `@EnableJpaAuditing` 을 추가한다.
    - JpaAuditing을 활성화하는 역할을 한다.
    - 사용하는 곳에서 해도 되지만 여러곳에서 쓰일 수 있으므로 주로 최상단에 한다.
    - 그러나, 이 방법을 사용하면 모든 테스트에서 JPA 관련 빈들을 필요로하기 때문에 슬라이싱 테스트가 불가능하다.
- 방법 2 ) 생성시간, 수정시간을 관리할 클래스를 선언하여 entity에서 이를 상속한다.
    
    ```
    @EntityListeners(AuditingEntityListener.class)
    @MappedSuperclass
    @Getter
    public abstract class BaseDate {
    
        @CreatedDate
        @Column(updatable = false)
        private LocalDateTime createdAt;
    
    	@LastModifiedDate 
        private LocalDateTime updatedAt;
    
    }
    ```
    
    - @EntityListeners
        - 엔티티에 변경이 생기는 경우 커스텀 콜백을 요청할 수 있는 어노테이션
        - 인자로 커스텀 콜백을 요청할 클래스를 지정할 수 있다.
    - @AuditingEntityListener.class
        - 해당 엔티티에 선언된 CreateDate, LastModifiedDate, CreatedBy, LastModifiedBy 어노테이션을 탐색하여 해당 값을 자동으로 업데이트한다.
    - @MappedSuperclass
        - 해당 클래스가 상속될 속성을 포함하고 있는 SupperClass라는 것을 명시하는 어노테이션
    - 추상클래스로 선언하는 이유
        - 해당 클래스는 인스턴스화 될 일 없이 상속만으로써 사용되므로 추상클래스로 선언하는 것이 좋다.