## DB 형상관리
 - 테이블 생성, 수정, 삭제 및 기본 데이터 입력 등의 DB를 구성하는 SQL이력을 관리해주는 툴
 - DB에 대한 CI를 위해 필요
 - Flyway, Liquibase 등의 다양한 형상관리 툴 존재

## Flyway vs Liquibase

 ### Flyway
 - 무료버전에서는 롤백 기능 지원하지 않음
 - 비교적 안정성이 높다
 - SQL만 지원
 - 선형적 버전 관리만 지원 -> 종종 충돌 유발
 - 계층이 비교적 적고 단순

 ### Liquibase
 - 무료버전에서 비교적 다양한 기능 제공
 - 상대적으로 러닝 커브 높음
 - SQL, XML, YAML, JSON 등 다양한 포맷 지원


## Flyway 설정 및 사용

 - `build.gradle`에 의존성 선언
 - ddl 파일 이름으로 버전 관리
 - `V{number}__add_review_form` 과 같은 식으로 파일 이름을 작성해야 한다
 - {number} 자리에는 0,1,2,3과 같은 형식이나 작성날짜를 입력하는 등의 방식이 있다
 - 
