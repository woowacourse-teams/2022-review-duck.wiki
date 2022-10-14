### MySQL DB 설정 과정

1. develop ec2에 mySQL 설치
    - Shema.sql 작성 이슈
        
        H2의 경우에는 기본적으로 자동 ddl 옵션을 `create-drop`이므로 ddl 옵션을 설정하지 않아도 돌아갔지만, MySQL로 변경하면 ddl 옵션이 `none`이므로 추가적으로 작성해야 한다.
        
        - jpa에서 만들어주는 자동 ddl 옵션은 실제 배포 시에는 사용하는 것이 적절하지 않은 것 같다.
        - 그렇다면 `schema.sql`을 작성해야 하는데, 이를 github에 올리는 것은 위험하다. 어디에 올려야 할까?
            - 우리가 짠 DB의 경우 api를 통해서가 아니라면 접근할 수 없기 때문에 DB의 정보가 열려있더라도 공격이 되지 않는다. 그러므로 ddl을 올리더라도 문제가 없다.
    - ddl 실행 이슈
        1. 로컬테스트
            - shema.sql 필요 → 깃허브에 올라가면 안됨.
                - 올라가게 되면 schma.sql이 실행되므로 mysql의 db가 날아갈 수 있음
        2. develop ec2 / prod database ec2
            - 우리가 직접 ec2 접근 후 ddl 실행
            - 이후에 수정 사항이 생긴다면 db를 갈아엎는 것이 아니라, alter table을 실행하여야 함.
2. application-properties
    - 환경변수 이슈
        
        환경변수는 기본적으로 런타임 시점에 주입된다.
        
        우리의 경우, 전역 환경변수가 아니라 셸 스크립트 내에서 정의하는 방식으로 실행
        
        - 이유 : dev 서버, prod 서버 각각 따로 쓰기 위해서
3. Timezone 이슈
    - 이유 & 해결
        
        이유 : `export databaseUrl='jdbc:mysql://localhost:3306/review_duck?serverTimezone=UTC’` 였기 때문에
        
        ⇒ 해결 : serverTimezone을 `Asia/Seoul`로 변경한다.