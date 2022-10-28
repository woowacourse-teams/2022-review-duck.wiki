## Like를 통한 초기 설계
- SQL문의 Like를 사용해 템플릿의 title을 검색하는 방식으로 구현
- TemplateRepository에서 `Page<Template> findByTemplateTitleContaining(PageRequest pageRequest, String query);` 메서드 사용

- 성능 측정 결과 
    - RPS : 16 
    - Median, 95% Response Time 동일 - 14000


![image](https://user-images.githubusercontent.com/54093525/198542123-48e4af11-7f6b-4939-8968-8a3a14ac3f54.png)
- 대체로 많은 부하가 DB 처리로 인해 발생됨을 확인

## fulltext index와 match ~ against 적용
- 성능 측정 결과
    - RPS : 230
    - Median : 1700
    - 95% : 1900


![image](https://user-images.githubusercontent.com/54093525/198542350-d51c638d-5030-4690-8508-f47eec903c3c.png)
