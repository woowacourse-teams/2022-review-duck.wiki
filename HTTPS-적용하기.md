## 적용 기술
- Let’s Encrypt & certbot

## 적용 과정
1. nignx 설치 : `sudo apt-get install nginx`
2. Certbot 설치
    
    ```bash
    $ sudo add-apt-repository ppa:certbot/certbot // 저장소 추가
    $ sudo apt-get update
    $ sudo apt-get install python3-certbot-nginx 
    ```
    
3. Let’s Encrypt 인증서 발급
    1. 소유권 확인
        
        : 클라이언트에서는 상대방 서버가 진짜 통신하려는 사용자 서버인지를 검증하기 위함 (좀 더 자세한 사항은 **StartSSL 사건** 검색**)**
        
        예를 들어 소유하지 않은 도메인에 대한 인증서를 신뢰성이 있는 발급기관으로부터 발급받았다 한다면 해당 도메인을 이용하여 가짜 서버로 연결되게 할 수 있다. 해당 부분을 방지하기 위해서 아래 두가지 방식을 사용
        
        1. **Standalone 방식**
            
            이 방법은 Certbot이 간이 웹 서버를 돌려 도메인 인증 요청을 처리한다. 하지만 인증용 간이 서버가 80, 443번 포트를 사용하기 때문에 운영 중인 서버가 해당 포트를 쓰게 된다면, 발급 또는 갱신 시 마다 **잠시 서버를 내려야 하는 문제**가 있다.물론 해당 포트를 사용하지 않는다면 이 방법을 사용해도 무방하다.
            
        2. **Webroot 방식** 
            
            이 방법은 도메인 인증을 위해 외부에서 접근 가능한 경로를 제공하고, Let’s Encrypt 측에서 해당 경로로 접속해 인증을 하는 방식이다.이 방식을 사용할 경우 1번 방식의 **서비스 종료**는 하지 않아도 된다!
4. Let’s Encrypt 인증서는 3개월 뒤 만료되므로 cerbot을 이용하여 자동갱신한다.
    
    $ sudo certbot renew --dry-run
5. nginx 파일 설정
    
    ```bash
    # certbot 할때 접근하는 링크에 대해서 권한 열어줌.
    location ~ /\.well-known/acme-challenge/ {
                    allow all;
                    root /var/www/letsencrypt;
       }
    
    server {
      listen 443 ssl;
    
      # ssl 문서 위치 
      ssl_certificate /etc/letsencrypt/live/{서버주소}/fullchain.pem;
      ssl_certificate_key /etc/letsencrypt/live/{서버주소}/privkey.pem;
    
      #서버명
      server_name {서버주소};
    
      # 로그
      access_log /var/log/nginx/{로그남길곳};
      error_log /var/log/nginx/{로그남길곳};
    
     
      # 클라이언트로 받은 요청을 이쪽으로 옮겨줌. -> 리버스 프록시
      location / {
        proxy_pass http://127.0.0.1:8080;
      }
    }
    
    # ip 또는 http로 들어갔을 때 https로 연결
    server{
        if ($host = api.develop.ducks.kr) {
            return 301 https://$host$request_uri;
        } # managed by Certbot
    
        if ($host = 13.125.4.211) {
            return 301 https://{서버주소}$request_uri;
        }
    
    }
    ```