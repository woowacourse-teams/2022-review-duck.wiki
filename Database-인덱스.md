## 인덱스란? 
가적인 쓰기 작업과 저장 공간을 활용하여 데이터베이스 테이블의 검색 속도를 향상시키기 위한 자료구조


### 인덱스의 장단점

- 장점
    - 검색속도를 향상시킨다.
- 단점
    - cud 속도가 느려진다.
    - 저장 공간이 추가적으로 필요하다.
- 따라서, read의 비율이 높지 않다면 오히려 성능을 저하시킬 수 있다.
- 회고덕의 경우 모니터링을 통해 read의 비율이 cud의 비율보다 약 10배 이상 많음을 확인했다.

### 인덱스 적용 전후 비교를 위한 10000개의 더미데이터 추가
- 프로시저 사용 
```sql
DELIMITER $$ // ;였던 구분기호 $$로 바꿔주기 반복문에서 ;를 쓰기 위해 임시적으로 변경
CREATE PROCEDURE myFunction() // myFunction이라는 이름의 프로시져
BEGIN
    DECLARE i INT DEFAULT 1; // i변수 선언, defalt값으로 1설정
    WHILE (i <= 10000) DO // for문 작성(i가 1000이 될 때까지 반복)
        INSERT INTO `테이블 명` VALUE (~~); // 테이블에 값 넣어주기
        SET i = i + 1; 
    END WHILE;
END$$
DELIMITER ; // 구분 기호를 다시 ;로 바꿔주기

call myFunction() // 프로시저 실행
```

### 결과 비교
- 사용자의 socialId에 index를 걸고 초당 50번의 요청을 60초 동안 보낸 Response Time 결과 ( ms )
   - 전
        - median : 17
        - p(95) : 56
        - p(99) : 3700
   - 후
        - median : 6
        - p(95) : 13
        - p(99) : 3600
- 회고 질문지의 code에 index를 걸고 초당 50번의 요청을 60초 동안 보낸 Response Time 결과 ( ms )
   - 전
        - median : 16
        - p(95) : 54
        - p(99) : 3600
   - 후
        - median : 6
        - p(95) : 16
        - p(99) : 3900
- 약 절만 이상 줄어들었음을 확인할 수 있다!
