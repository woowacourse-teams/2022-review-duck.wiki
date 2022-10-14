## DB 인덱스 관련

- 인덱스 장단점
    - 장점
        - 검색속도를 향상시킨다.
    - 단점
        - cud 속도가 느려진다.
        - 저장 공간이 추가적으로 필요하다.
        
- 고려해볼만한 것
    - r과 cud의 비율이 9:1 정도라면 인덱스를 적용할 만 할 것 같다. 우리가 그정도인가?

- To do
    - 회고덕에서 사용하고있는 쿼리 정리하기
        - p6spy를 이용해볼까?
        - EXPLAIN 키워드를 통해 type 컬럼 함께 확인하기
    - 사전에 적용되어있던 모니터링 툴 수치 분석

- MySQL 모니터링 결과 정리
    - Handler_read_rnd_next
        - 데이터 파일에 있는 다음 행을 읽기 위한 요청 횟수.
        - 이 값은 여러분이 많은 수의 테이블 스캔을 할 경우에 높게 된다.
        - 이것은 일반적으로 테이블이 올바르게 인덱스 되지 않았거나 또는 쿼리가 인덱스를 제대로 활용하지 못하고 있음을 의미한다
    - Handler_read_key
        - 키를 근거로 열을 읽기 위한 요청 횟수.
        - 이 값이 크다면, 여러분이 사용하는 테이블이 쿼리에 올바르게 인덱스 되어 있다는 좋은 의미다.
    - Handler_read_next
        - 키 순서에서 바로 다음에 있는 열을 읽기 위한 요청 횟수.
        - 인덱스 컬럼을 범위 제한 값으로 쿼리 하거나 또는 인덱스 스캔을 한다면, 이 값이 증가하게 된다.
    - Handler_read_first
        - 첫 번째 엔트리가 인덱스에서 읽혀진 횟수.
        - 이 값이 크다면, 서버는 많은 수의 전체 인덱스 스캔 (full index scan)을 실행하고 있음을 의미하는 것이다
        - 예를 들면, SELECT col1 FROM foo의 경우에서 col1은 인덱스 된 것으로 간주된다.
    - Handler_read_rnd
        - 고정된 위치를 근거로 열을 읽기 위한 요청 횟수.
        - 결과 값을 정렬하도록 요청하는 많은 수의 쿼리를 실행하는 중이라면, 이 값이 높게 설정된다.
        - 이것은 MySQL이 전체 테이블을 스캔할 것을 요구하는쿼리를 많이 가지고 있거나 또는 키를 정확히 사용하지 않는 조인(join)을 가지고 있는 것이다.
    - Handler_read_prev
        - 키 순서에서 바로 전에 있는 열을 읽기 위한 요청 횟수.
        - 이러한 읽기 방식은 주로 ORDER BY ... DESC를 최적화 시키기 위해 사용된다.
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a396465c-7677-4b21-8aaf-c2389e04da38/Untitled.png)
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4bb928de-b454-4e6d-8fdd-100fe1c5f690/Untitled.png)
    
    Read 비율이 Write에 비해 2배정도 많다. 
    

- MySQL 서버 분석 ⇒ read, write ratio 확인
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/483486e9-5f56-4f1f-af3a-e4c33e72a2a7/Untitled.png)
    
    Com_xxx 의 의미들 → [[자세한 블로그 글](https://myinfrabox.tistory.com/255)](https://myinfrabox.tistory.com/255) 
    
    - Com_select : 실행된 SELECT 명령의 수입니다. 쿼리 캐시를 사용하는 쿼리도 포함됩니다.
    - Com_delete : 실행된 DELETE 명령의 수입니다. 테이블에서 행이 삭제된 횟수를 계산하는 Handler_delete와 다릅니다.
    - Com_update : UPDATE 명령이 수행된 횟수입니다.
    - Com_insert : INSERT 명령이 수행된 횟수입니다.

- jpa sql들
    
    (마이페이지)내~ 라고 적힌 건 임의의 사용자를 보는 API입니다. id로 조회하기 때문입니다.
    
    - 내정보 조회
        - 토큰 파싱 ⇒ 로그인 된 사람만
            - select * from member where id = ?
            - const
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/841381c8-9135-46a1-8399-7575a26c1dcc/Untitled.png)
            
        
        - 내정보 조회
            - select * from member where social_id = ?
            - alll
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/15ad2c67-6e52-4253-be49-932959c9ba57/Untitled.png)
            
    
    - 내 템플릿 조회
        - 토큰 파싱 ⇒ 로그인 된 사람만
            - select * from member where id = ?
            - const
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ec891b73-527f-4f08-94ca-4b65038f378a/Untitled.png)
            
        
        - isMine을 위한 사용자 정보 조회
            - select * from member where social_id = ?
            - all
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/15ad2c67-6e52-4253-be49-932959c9ba57/Untitled.png)
            
        
        - 템플릿 조회
            
            : 최신순 ⇒ 페이지네이션 적용 
            
            - select * from template where member_id = ? order by updated_at desc **limit ?**
            - ref
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c09e63d4-80f3-4860-ae6f-48a1931b10c7/Untitled.png)
            
        
    
    - 내 회고 조회
        - 토큰 파싱 ⇒ 로그인 된 사람만
            - select * from member where id = ?
            - const
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e3875cb7-2d17-4aca-bb76-4e504c7e1b03/Untitled.png)
            
        
        - isMine을 위한 생성자 정보 조회
            - select * from member where social_id = ?
            - all
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/15ad2c67-6e52-4253-be49-932959c9ba57/Untitled.png)
            
        
        - 회고 조회 → 페이지네이션 적용
            - 자신이 생성한 경우
                - select * from review where member_id = ? order by updated_at desc limit 10
                - ref
                
                ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e1a8cf56-9d84-4c51-a1be-478999f26ed9/Untitled.png)
                
            
            - 자신이 생성하지 않은 경우 ( is_private 검색 추가 )
                - select * from review where member_id = ? and is_private=? order by updated_at desc limit 10
                - ref
                
                ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e10befb1-b298-453c-a4d9-cf0e4fb4bfbc/Untitled.png)
                
        
        - 질문_답변 목록 조회
            - select * from question_answer where review_id = ? order by position asc
            - ref
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b351ea93-afd3-476d-bc91-61fd147deda2/Untitled.png)
            
        - 회고 폼 질문 조회 **⇒ 질문 개수만큼 N회 쿼리**
            - select * from review_form_question where id = ?
            - const
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/97b8d846-3fd5-4bb0-8fe5-59efabf7b08a/Untitled.png)
            
        
        - 답변 조회 **⇒ 질문 개수만큼 N회 쿼리**
            - select * from answer where id = ?
            - const
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/dce13e58-044b-4457-a7b7-80896f6592ec/Untitled.png)
            
        
        - 회고 폼 조회
            - select * from review_form where id = ?
            - const
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/69f48c8d-bd75-4765-8705-3dd20cba5ebd/Untitled.png)
            
        
    
    - 내 회고 폼 조회
        - 토큰 파싱 ⇒ 로그인 된 사람만
            - select * from member where id = ?
            - const
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/841381c8-9135-46a1-8399-7575a26c1dcc/Untitled.png)
            
        
        - isMine을 위한 사용자 정보 조회
            - select * from member where social_id = ?
            - all
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/7b004606-bd9d-42b5-a873-94914f4f6643/Untitled.png)
            
        
        - 회고폼 조회 → 페이지네이션 적용
            - select * from review_form where member_id = ? and is_active = true order by updated_at limit 10
            - ref
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b736c853-f967-449f-8ab7-a470bbae2cc2/Untitled.png)
            
        
        - 회고폼 질문 조회
            - select * from review_form_question where review_form_id=? order by position asc
            - ref
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e888aba6-353c-4b74-9c5f-4048187ea18e/Untitled.png)
            
        
    
    - 코드로 리뷰 폼 조회
        - 토큰 파싱 ⇒ 로그인 된 사람만
            - select * from member where id = ?
            - const
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/841381c8-9135-46a1-8399-7575a26c1dcc/Untitled.png)
            
        
        - 회고폼 정보 조회
            - select * from review_form where code =? and is_active = true
            - all
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/49640b0c-182a-4214-9b62-5e3881d6cd9f/Untitled.png)
            
        
        - 회고폼 질문 조회
            - select * from review_form_question where review_form_id = ? order by position asc
            - ref
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2096877c-582e-4464-b13c-5be4709d9174/Untitled.png)
            
        
    
    - 회고 폼으로 회고 조회 ( overview )
        - 토큰 파싱 ⇒ 로그인 된 사람만
            - select * from member where id = ?
            - const
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/56cc1eb8-aa20-4e1f-bfda-23681cc05a84/Untitled.png)
            
        
        - < 목록형 >
            - 회고 폼 조회
                - select * from review_form where code =? and is_active = true
                - all
                
                ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/7230c8e5-090d-4c0a-b895-2e98a606afd9/Untitled.png)
                
            
            - 회고 조회
                - select * from review where review_form_id = ?
                - ref
                
                ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/40c773da-d97d-4522-80dd-cb7147b169e2/Untitled.png)
                
            
            - 질문_답변 조회
                - select * from question_answer where review_id = ? order by position asc
                - ref
                
                ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6b97a0f8-4f30-4098-b851-887166e6dc67/Untitled.png)
                
            
            - 회고 폼 질문 조회 **⇒ 질문 개수만큼 N회 쿼리**
                - select * from review_form_question where id =?
                - const
                
                ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1f7b8bc9-b13a-4292-830e-67800b4692da/Untitled.png)
                
            
            - 회고 답변 조회 **⇒ 질문 개수만큼 N회 쿼리**
                - select * from answer where id = ?
                - const
                
                ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/42f6f166-bd61-4747-b36b-6bfb6182de71/Untitled.png)
                
            
            - 사용자 조회
                - select * from member where id = ?
                - const
                
                ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b050f657-a10a-4fa1-ba6c-5e99dc249272/Untitled.png)
                
        
        - < 시트형 >
            - 회고 폼 조회
                - select * from review_form where code =? and is_active = true
                - all
                
                ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8efc3eed-eccf-4f36-8e48-d86bdd38adf3/Untitled.png)
                
            
            - 회고 조회
                - select * from review where review_form_id = ?
                - ref
                
                ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6a61a35d-5c95-4691-ba70-a6019c0a57bc/Untitled.png)
                
            
            - 질문_답변 조회
                - select * from question_answer where review_id = ? order by position asc
                - ref
                
                ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c85245bd-c92e-4f5a-81cf-56c8cc46abcb/Untitled.png)
                
            
            - 회고폼 질문 조회
                - select * from review_form_question where id =?
                - const
                
                ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/78fd09fe-8067-4654-81fe-d287f347a791/Untitled.png)
                
            
            - 답변 조회 **⇒ 질문 개수만큼 N회 쿼리**
                - select * from answer where id =?
                - const
                
                ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c29775e5-2d97-4ed9-a13b-7b9285a8198d/Untitled.png)
                
            
        
        - isMine을 위한 사용자 조회
            - select * from member where id = ?
            - const
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/5da3f04f-d7e7-42c8-b28d-ee7543e9ba08/Untitled.png)
            
    
    - 회고 단일 조회 ( 최신 회고폼과 동기화 )
        - 토큰 파싱 필수
            - select * from member where id = ?
            - const
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/56cc1eb8-aa20-4e1f-bfda-23681cc05a84/Untitled.png)
            
        
        - 회고 조회
            - select * from review where id = ?
            - const
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/493738c2-50fc-4151-8af9-c2128d8ab49a/Untitled.png)
            
        
        - 질문_답변 조회
            - select * from question_answer where review_id = ? order by position asc
            - ref
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c842f369-0d4c-404a-9a66-c81228e9e380/Untitled.png)
            
        
        - 회고폼 조회
            - select * from review_form  where id = ?
            - const
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4631ef35-7c2b-4318-8ae0-1b2a909ef347/Untitled.png)
            
        
        - 회고폼 질문 조회
            - select * from review_form_question where review_form_id = ? order by position asc
            - ref
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/28278082-4f9d-4752-a01c-6ea704a2b22d/Untitled.png)
            
        
        - 답변 조회 **⇒ 질문 개수만큼 N회 쿼리**
            - select * from answer where id = ?
            - const
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4e97aa5e-470d-40d6-b397-d14c85ab773f/Untitled.png)
            
    
    - 템플릿 전체 조회
        
        ### 토큰 파싱 없음!!!
        
        - 템플릿 전체 조회
            - 인기순
                - select * from template **order by used_count** desc limit 10
                - all ( 순서대로 찾는 select는 full table scan을 하는게 효율적 )
                - filesort로 인기순 정렬 → 10개 가져옴
                
                ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f2565dce-7cfa-4b52-b78b-9ee6e42382a0/Untitled.png)
                
            
            - 최신순
                - select * from template **order by updated_at** desc limit 10
                - all ( 순서대로 찾는 select는 full table scan을 하는게 효율적 )
                
                ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/3b0fab0d-5c3a-4fc9-8650-45223c9139f4/Untitled.png)
                
            
        - 해당 템플릿을 생성한 사용자 조회
            - select * from member where id = ?
            - const
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/56cc1eb8-aa20-4e1f-bfda-23681cc05a84/Untitled.png)
            
    
    - 템플릿 단일 조회
        - 토큰 파싱
            - select * from member where id = ?
            - const
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/56cc1eb8-aa20-4e1f-bfda-23681cc05a84/Untitled.png)
            
        
        - 템플릿 단일 조회
            - select * from template where id = ?
            - const
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/509dd8a8-3e34-4747-afb3-e78982a3d0a6/Untitled.png)
            
        
        - 템플릿 질문 조회
            - select * from template_question where template_id = ? orderby position asc
            - ref
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4d5a1750-9955-4956-a607-5cf5257a4262/Untitled.png)
            
        
    
    - 타임라인 조회
        - 토큰 파싱
            - select * from member where id = ?
            - const
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/56cc1eb8-aa20-4e1f-bfda-23681cc05a84/Untitled.png)
            
        - 리뷰 전체 조회
            - select * from review where is_private = false order by updated_at desc
            - ALL
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6dfc7ce1-202d-49c7-9d6a-ba1de0394c46/Untitled.png)
            
        
        - 질문_답변 목록 조회
            - select * from question_answer where review_id = ? order by position asc
            - ref
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f00065b9-897a-478b-b3e0-96e1af01cc99/Untitled.png)
            
        
        - 회고 폼 질문 조회 **⇒ 질문 개수만큼 N회 쿼리**
            - select * from review_form_question wherer id = ?
            - const
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1dfd367c-0dcc-401e-ae73-fb97b01f8838/Untitled.png)
            
        
        - 회고 폼 답변 조회  **⇒ 질문 개수만큼 N회 쿼리**
            - select * from answer where id = ?
            - const
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/832fb4d4-e926-434c-a2fb-079c03adc283/Untitled.png)
            
        
        - isCreator을 위한 사용자 정보 조회
            - select * from member where id = ?
            - const
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6f02fb50-7dbe-4884-8bf9-4a198a78e464/Untitled.png)
            

## 인덱싱 후보 컬럼

인덱싱 도입 고려 후 성능 테스트를 통해 CRUD 성능을 테스트하여 문서화

TPS 기록하여 성능 개선 여부 확인

- social_id(member table)
- code(review-form table)


### 부하 테스트 툴 결정

- 후보군
    - k6
        - 자바스크립트로 스크립트를 작성할 수 있다.
        - go를 기반으로 작성되어있어 적은 리소스로 많은 양의 부하 테스트를 할 수 있다.
        - 자료가 거의 없다.
    - Jmeter
        - 좀 더 많은 데이터를 제공한다.
        - 사용법이 직관적이지 않고, 그래프 또한 못생겼다.
        - JVM 설치가 필요하다.
        - 자료가 제일 많다. ( 그만큼 구닥다리 )
        - GUI이기 때문에 https로 요청, 토큰 등을 보내는 경우 설정법을 찾아야 한다.
    - Locust
        - 파이썬으로 스크립트를 작성할 수 있다.
        - 실시간으로 그래프 변동을 확인할 수 있다.
        - 결과가 localhost를 통해 보여짐으로써 팀원들과 공유하려면 html 파일로 내보내야한다.
        - 파이썬 설치가 필요하다.
        - 자료가 찔끔 더 있다.
    - Artillery
        - yml 파일로 스크립트를 작성할 수 있다. ( 친숙하다는 큰 장점! )
        - node.js 설치가 필요하다.
        - 자료가 별로 없다ㅠ
- Artillery로 결정 땅땅!!
    - yml 문법 친숙함이 큰 장점으로 다가왔다.
    - 아직은 자세한 데이터가 필요 없기 때문에 자료가 없어도 큰 상관이 없었다.


### 더미데이터 넣기 ( 10,000개 )

- 인덱스 걸기 전 - n, 인덱스 건 후 - logn
- 시간복잡도의 결과값을 봤을 때 유의미한 차이를 가질 수 있는 데이터 개수여야한다.
- 저장 프로시저 사용
- member
    
    ```sql
    DELIMITER $$ // ;였던 구분기호 $$로 바꿔주기 반복문에서 ;를 쓰기 위해 임시적으로 변경
    CREATE PROCEDURE myFunction() // myFunction이라는 이름의 프로시져
    BEGIN
        DECLARE i INT DEFAULT 1; // i변수 선언, defalt값으로 1설정
        WHILE (i <= 10000) DO // for문 작성(i가 1000이 될 때까지 반복)
            INSERT INTO `member` VALUE // 테이블에 값 넣어주기
            (null,concat('nickname',i),concat('social_nicckname',i),'https://avatars.githubusercontent.com/u/18046394?v=4','2022-08-18 14:51:56','2022-08-18 14:51:56',false,i);
            SET i = i + 1; 
        END WHILE;
    END$$
    DELIMITER ; // 구분 기호를 다시 ;로 바꿔주기
    
    call myFunction() // 프로시저 실행
    ```
    
- reviewForm
    
    ```sql
    DELIMITER $$
    CREATE PROCEDURE myFunctionReviewForm()
    BEGIN
        DECLARE i INT DEFAULT 1;
        WHILE (i <= 10000) DO
            INSERT INTO `review_form` VALUE
            (null,concat('',i),concat('title',i),true,i,'2022-09-14 15:21:50','2022-09-14 15:21:50');
            SET i = i + 1;
        END WHILE;
    END$$
    DELIMITER ;
    
    call myFunctionReviewForm()
    ```
    

---

### 인덱스를 걸기 전/후 비교 실행

- median, p95, p99 의 편차가 적은 것이 응답시간이 고르게 퍼져있다는 의미이다.
- socialId
    - api/members/{socialid}
    - 실행 스크립트
        
        ```sql
        config:
          target: "https://api.develop.ducks.kr"
          phases:
            - duration: 60 # n초 동안
              arrivalRate: 50 # n명의 가상 User를 생성 (유저는 초당 1번 요청)
              name: Warm up
         
         
        scenarios:
          - name: "just get hash" # 설명
            flow:
              - get: # 해당 url에 get 요청을 합니다.
                  headers:
                    Authorization: 'Bearer  eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxIiwiaWF0IjoxNjYzMjA5NzkwLCJleHAiOjE2NjM4MTQ1OTB9.OFcgb1fIKuQics0W22_daDGmtuUiHqMiyCTHhWcDSig'
                  url: "/api/members/7777"
        ```
        
    - 초당 50번의 요청을 60초 동안 보낸 결과
        - 인덱스 X
            
            ![스크린샷 2022-09-15 오후 2.42.00.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/033db406-740c-4de7-bfc7-1543e8220ae5/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-09-15_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_2.42.00.png)
            
            - min : 12
            - median : 16.9
            - p95 ( 하위 5% ) : 30.9
            - p99 ( 하위 1% ) : 71.5
        - 인덱스 O
            
            ![스크린샷 2022-09-15 오후 2.41.50.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b36a9b1c-80c5-4e70-a120-0a8eeb3e3a67/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-09-15_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_2.41.50.png)
            
            - min : 6
            - median : 8.9
            - p95 ( 하위 5% ) : 26.8
            - p99 ( 하위 1% ) : 45.2
- reviewFormCode
    - api/review-forms/{reviewFormCode}
    - 실행 스크립트
        
        ```sql
        config:
          target: "https://api.develop.ducks.kr"
          phases:
            - duration: 60 # n초 동안
              arrivalRate: 50 # n명의 가상 User를 생성 (유저는 초당 1번 요청)
              name: Warm up
         
         
        scenarios:
          - name: "just get hash" # 설명
            flow:
              - get: # 해당 url에 get 요청을 합니다.
                  headers:
                    Authorization: 'Bearer  eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxIiwiaWF0IjoxNjYzMjA5NzkwLCJleHAiOjE2NjM4MTQ1OTB9.OFcgb1fIKuQics0W22_daDGmtuUiHqMiyCTHhWcDSig'
                  url: "/api/review-forms/9486"
        ```
        
    - 초당 50번의 요청을 60초 동안 보낸 결과
        - 인덱스 X
            
            ![스크린샷 2022-09-15 오후 2.31.18.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/48c0ab93-0008-4b01-a8d7-bbd12eb5c494/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-09-15_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_2.31.18.png)
            
            - min : 13
            - median : 19.1
            - p95 ( 하위 5% ) : 36.2
            - p99 ( 하위 1% ) : 58.6
        - 인덱스 O
            
            ![스크린샷 2022-09-15 오후 2.31.39.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/0628a19d-53be-4da2-a06f-36b62f27c409/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-09-15_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_2.31.39.png)
            
            - min : 7
            - median : 10.1
            - p95 ( 하위 5% ) : 19.9
            - p99 ( 하위 1% ) : 30.3
        - 결과적으로 응답시간이 절반 정도로 줄어들었음을 확인할 수 있었다.
    - mysql에서 정리해본 결과
        - `set profiling=1;` 쿼리를 통해 Profiling 옵션을 활성화
        - 성능을 측정할 쿼리 입력
        - `show profiles;` 쿼리를 통해 실행 기록 조회
        - `show profile query 5(query Id)` 쿼리를 통해 해당 쿼리의 세부 실행 기록 조회
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/43381fd3-8bb5-4431-96ea-6c26cd559fb1/Untitled.png)
    
- insert
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/53485e53-2ec0-4c30-be90-105b7d690882/Untitled.png)
    

---

# Locust

- socialId
    - `api/members/{socialid}`
    - 실행 스크립트
        
        ```sql
        import time
        from locust import HttpUser, task, between, TaskSet
        
        class NestedBehavior(HttpUser):
        
            @task
            def inner_task(self):
                self.client.get("/api/members/5000")
                time.sleep(1)
        ```
        
        ```bash
        #!/bin/sh
        echo "start loadtest"
        # -r: 상승 레이트, -u: 동시 요청자 수
        locust -f scrpt.py --host https://api.develop.ducks.kr -r 50 -u 50 --web-port 8080 --run-time 60 --autostart
        ```
        
    - 초당 50번의 요청을 60초 동안 보낸 결과
        - 인덱스 O
            
            
            |  | median | p(95) | p(99) |
            | --- | --- | --- | --- |
            | Response Time(ms) | 6 | 13 | 3600 |
            | 시간 개선(%) | 64.7 | 76.7 | 2.7 |
            
            [[report_1663221316.043114.html](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/97da967e-f0b3-4fdd-930a-029430c6eaa4/report_1663221316.043114.html)](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/97da967e-f0b3-4fdd-930a-029430c6eaa4/report_1663221316.043114.html)
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a5355496-6918-4f41-ae32-0da70cc40dd9/Untitled.png)
            
            ![total_requests_per_second_1663221791.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ea0491b0-5f72-48f1-90e6-192664d298f9/total_requests_per_second_1663221791.png)
            
            ![response_times_(ms)_1663221791.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4e6ffd5c-abf0-446f-8044-81ef574a508c/response_times_(ms)_1663221791.png)
            
        - 인덱스 x
            
            
            |  | median(ms) | p(95) | p(99) |
            | --- | --- | --- | --- |
            | Response Time(ms) | 17 | 56 | 3700 |
            
            [[report_1663221986.3156905.html](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/85c66260-1574-4030-881c-13004cb87749/report_1663221986.3156905.html)](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/85c66260-1574-4030-881c-13004cb87749/report_1663221986.3156905.html)
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8207bf47-fef7-44e3-9182-133f18f2ac74/Untitled.png)
            
            ![total_requests_per_second_1663221970.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ba2dd088-8088-4855-91c9-c8d9b3132ff6/total_requests_per_second_1663221970.png)
            
            ![response_times_(ms)_1663221970.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d6256084-eca9-48da-b464-49e1216d18e2/response_times_(ms)_1663221970.png)
            
- reviewFormCode
    - `api/review-forms/{reviewFormCode}`
    - 실행 스크립트
        
        ```sql
        import time
        from locust import HttpUser, task, between, TaskSet
        
        class NestedBehavior(HttpUser):
        
            @task
            def inner_task(self):
                self.client.get("/api/review-forms/5000")
                time.sleep(1)
        ```
        
    - 초당 50번의 요청을 60초 동안 보낸 결과
        - 인덱스 O
            
            
            |  | median | p(95) | p(99) |
            | --- | --- | --- | --- |
            | Response Time(ms) | 6 | 16 | 3900 |
            | 시간 개선(%) | 62.5 | 70.37 | -8.33 |
            
            [[report_1663222236.139357.html](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b22949bf-4199-48c4-9496-42f5a2980e20/report_1663222236.139357.html)](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b22949bf-4199-48c4-9496-42f5a2980e20/report_1663222236.139357.html)
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/21f249db-8f2e-4816-a6bd-b567e466d7ba/Untitled.png)
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b532242c-d820-4bb2-ae15-4b00b87fd5bf/Untitled.png)
            
        - 인덱스 X
            
            
            |  | median(ms) | p(95) | p(99) |
            | --- | --- | --- | --- |
            | Response Time(ms) | 16 | 54 | 3600 |
            
            [[report_1663222493.566119.html](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4408545d-431a-4c98-b0a5-566558186cee/report_1663222493.566119.html)](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4408545d-431a-4c98-b0a5-566558186cee/report_1663222493.566119.html)
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2cf7ea2f-d6eb-4a09-8bd1-2e30a19f40b4/Untitled.png)
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ecaf1f09-f344-4643-817e-bfbd02dd1ee4/Untitled.png)
            
    - 초당 150(동시 접속 150)번의 요청을 60초 동안 보낸 결과
        - 인덱스 0
            
            [[report_1663222998.63863.html](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/46741d69-d013-47ad-8742-d0b5e77216a0/report_1663222998.63863.html)](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/46741d69-d013-47ad-8742-d0b5e77216a0/report_1663222998.63863.html)
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b3e140b7-5b11-4514-8357-db9c03df3e0b/Untitled.png)
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/197655fd-6540-48c4-ba57-e40a23007796/Untitled.png)
            
        
        - 인덱스 X

































































































































































































































































































































































































































































































































































































































































































































































































































































































