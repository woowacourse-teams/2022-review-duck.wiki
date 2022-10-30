보안상 문제 발생 여지가 있어서 팀 private repository로 관리하도록 하겠습니다!
[연관 이슈](https://github.com/woowacourse-teams/2022-review-duck/issues/304)

# APITestScript

## 사용 방법
#### 1. http-client.private.env.json 파일을 연다. 
#### 2. refreshToken 항목에 값을 넣어준다. 
```json
{
  "dev": {
    "refreshToken": "refreshToken=..."
  }
}
```
#### 3. .http 파일에서 Run with 'dev' or 'main' environment를 실행한다.
![image](https://user-images.githubusercontent.com/83529599/194258540-824c7d43-9acd-4b6f-a47b-aa7cd60668e6.png)

#### 4. 결과 예시 
![image](https://user-images.githubusercontent.com/83529599/194258653-08b60e5d-4d0b-4ee2-ad2f-fa9d6c408019.png)

#### 5. 각 응답 파일 조회 
![image](https://user-images.githubusercontent.com/83529599/194258733-9f5c19f0-82e5-4f0a-af1a-cb2b0ada5bbc.png)
<br>
파일 링크 클릭
<br>
![image](https://user-images.githubusercontent.com/83529599/194259217-73dac87c-37ff-464a-b404-68a5046069d9.png)

## 기타
응답 파일은 `.idea/httpRequests/`내에 기록됩니다.<br><br>
![image](https://user-images.githubusercontent.com/83529599/194303809-73dccfd5-8569-43e9-8564-cff79a8bdd16.png)


# 적용 과정 
## Postman 귀찮다
![](https://velog.velcdn.com/images/sojukang/post/889bede3-f985-4737-8e60-c8fabc572f16/image.png)

분명히 인수테스트도 전부 통과했고... 통합테스트도 다 돌아갔는데 막상 배포하니 기대한 결과가 나오지 않습니다. 부랴부랴 Postman 켜서 보내서 확인하려니 인증도 해야하고... 인가도 해야하고 너무 귀찮습니다. 소스 코드로 쉽게 작성하고 공유하고 실행하는 방법 없을까요?

## HTTP Client  
대안으로 Jetbrains에서 제공하는 HTTP Client를 사용하기로 했습니다. .http 파일을 만들고, 문법에 맞게 작성하여 실행하기만 하면 됩니다. HTTP Client의 장점은 다음과 같습니다. 

1. 쉽고 빠르게 IDE에서 작성, 수정하고 요청할 수 있습니다. 
2. 변수, javascript 실행 등 스크립팅으로 유연하게 활용할 수 있습니다. 
3. 파일로 관리하므로 팀원끼리 공유, 버전 관리가 용이합니다. 
4. 응답값을 테스트할 수 있다. 

그럼 이제 실제로 만들어봅시다. 

### .http 파일 작성 
![](https://velog.velcdn.com/images/sojukang/post/41495f0c-c971-4ae0-a02b-7f485ae69f5c/image.png)
jetbrains의 IDE에서 HTTP Request파일을 만들면 됩니다. 확장자는 .http입니다. 

### Request 실행
![](https://velog.velcdn.com/images/sojukang/post/e703828d-8c70-4337-9cfd-b7ac09d3f815/image.png)
예시로 작성된 스크립트입니다. Http 스펙을 안다면 설명하지 않아도 명확하게 알 수 있을 정도로 쉽습니다. 

![](https://velog.velcdn.com/images/sojukang/post/74dae54b-9dff-4b29-adea-fc2fa831c0f2/image.png)
각 API 별로 요청할 수 있습니다. 

![](https://velog.velcdn.com/images/sojukang/post/a5f316d1-a569-4f17-9f5a-c52bcdce3b52/image.png)
파일 전체의 API 요청을 순차적으로 실행할 수 있습니다. 

![](https://velog.velcdn.com/images/sojukang/post/55c108e2-aec9-4bcc-a881-62292bb2acad/image.png)
요청 결과는 즉시 확인할 수 있습니다. 

![](https://velog.velcdn.com/images/sojukang/post/8dffe6d7-3ee9-4961-acfd-4b58f0b4da00/image.png)
Response 결과도 파일로 저장되어 확인할 수 있습니다. 

이제 사용 방법을 자세히 알아봅시다. 

### 환경 변수 활용
![](https://velog.velcdn.com/images/sojukang/post/ee021056-6427-42dd-9c06-8eb5ce9ef181/image.png)
저기 `{{}}`에 둘러쌓인 무언가를 볼 수 있습니다. 이는 요청시 파일 전역으로 쓰이는 변수나, 환경 변수에서 불러온 변수가 대입됩니다. 먼저 환경 변수를 설정해봅시다. 

![](https://velog.velcdn.com/images/sojukang/post/6d2b403d-91a3-4f6a-bab8-85c36bdfdf29/image.png)
IDE에서 Add environment file로 생성하거나, 

![](https://velog.velcdn.com/images/sojukang/post/c874fc45-75fc-4479-99fd-33f17a9f1814/image.png)
이런 형식으로 파일을 생성해주면 됩니다. 

![](https://velog.velcdn.com/images/sojukang/post/23b10e34-7f8f-452f-97c5-9d4ea4b8ef92/image.png)
Json 형식으로 작성할 수 있는데, 최상단은 

![](https://velog.velcdn.com/images/sojukang/post/f0dd5ac4-219f-4f7c-9705-fef29175defe/image.png)
이처럼 실행할 때 고를 수 있는 환경의 이름이 되고, 이 하위에 있는 변수들을 파일 내에서 
`{{}}`형식으로 불러올 수 있습니다. 예시에는 refreshToken과 dev_base_url을 활용하였습니다. 

### 전역 변수 활용
![](https://velog.velcdn.com/images/sojukang/post/df971251-31cf-4bf9-bf12-726dd00b2381/image.png)
http response의 헤더나 바디의 값을 저장하여 인가 등 다른 request에 적용할 필요가 있는 경우, 전역 변수로 지정할 수 있습니다. 
```javascript
> {%
  // 이 안에서 HTTP Client 스크립트를 작성할 수 있습니다. 
%}
```

```javascript
client.global.set(변수 이름, response.body.json 필드 이름)
```

불러올 때는 환경 변수와 같이 `{{변수 이름}}`형식으로 불러올 수 있습니다. 

### Request Header 지정하기 
![](https://velog.velcdn.com/images/sojukang/post/7fa39174-b5b8-40af-9bf7-62dac9417076/image.png)
Request Header 지정이 필요한 경우 위 예시와 같이 header name: value 형식으로 지정할 수 있습니다. 이 예시에서는 위에서 전역 변수로 지정한 {{accessToken}}을 활용하여 Authorization에 넣어 인가 처리를 해주었습니다. 

### Request Body에 넣기 
![](https://velog.velcdn.com/images/sojukang/post/d0107e22-deb3-4808-bed3-6e210be293c0/image.png)
Content-Type을 적절히 지정해주면 Body에 원하는 형식으로 데이터를 넣어 요청할 수 있습니다.

## 쉽다!
이정도면 알면 누구나 쉽게 API 요청을 보낼 수 있습니다. 참 쉽죠?
![](https://velog.velcdn.com/images/sojukang/post/bec26eb4-7486-43ac-9bd6-da61de592410/image.png)

## 테스트까지?
![](https://velog.velcdn.com/images/sojukang/post/92add793-be20-48d0-8e75-fbc2f17d70f7/image.png)
HTTP Client로 위와 같이 테스트를 작성할 수 있습니다. 하지만 프로젝트 내에서 적절한 인수테스트를 작성하는 게 더 효율적이라고 생각하기 때문에 큰 효용을 느끼지는 못하겠네요. 

# 참고
[HTTP Client](https://www.jetbrains.com/help/idea/http-client-in-product-code-editor.html)

[Exploring the HTTP request syntax](https://www.jetbrains.com/help/idea/exploring-http-syntax.html)

[IntelliJ의 .http를 사용해 Postman 대체하기](https://jojoldu.tistory.com/266)

[IntelliJ의 Http Client 사용하기](http://blog.eomdev.com/intellij/2019/01/21/Intellij_http_client.html)
