## 문제 발생
`~ToMany`관계에서 fetch join 시 limit 등을 통한 쿼리가 아닌 인메모리에 모두 가져와 application단에서 처리하여 **OOM(Out of Memory)이 발생할 확률이 매우 높아진다.**

## 해결방법
- `~ToOne` 방향에서 조회하도록 수정한다.
- BatchSize를 설정한다.
    - 이 옵션은 정확히는 N+1 문제를 안 일어나게 하는 방법은 아니다.
    - 다만, N+1 문제가 발생하더라도 select * from user where team_id = ? 이 아닌 select * from user where team_id in (?, ?, ? ) 방식으로 쿼리를 실행한다.
    - 이렇게 하면 N+1번 발생했을 쿼리가 1번만 더 조회하는 방식으로 성능을 최적화할 수 있다.