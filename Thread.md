# 스레드

## 정해야 하는 값

- threads max
    - Connector가 생성할 수 있는 최대 Thread 수. (default = 200)
    - Active User (실제 동시 접속자 수) 정도로 정하는 것이 좋다.
    - 일반적으로 100 정도가 적절, Transaction의 부하에 따라서 50~500개 정도 범위에서 조절. (성능 테스트 기반으로 조절)
    - NIO
        - 왜 Thread Max는 NIO와 상관이 없는가?
            - NIO는 요청 하나당 Thread 하나만 사용하지 않으므로
        - Min spare Threads(Idle)를 항상 확보하도록 현재 스레드를 늘린다. 그 최대치가 Thread max까지 증가한다.
        - BIO에서는 Thread Max가 Accept Count와 관련이 크지만 NIO에서는 크게 관련되지는 않는다.
            - BIO에서는 Accept Count를 넘어서는 요청이 들어와 큐가 가득 차게되면 그때 스레드 개수를 추가하기 때문에 Accept Count를 너무 크게 잡으면 스레드 개수가 증가하지 않음으로써 Thread Max가 의미 없어진다.
    - 300으로 설정함

- max connections
    - 동시에 유지 가능한 최대 Connection 수. (default = 10000 / NIO의 경우)
    - 실제 연결되어 있는 Connection 수가 아니고, 현재 사용중인 socket file descriptor의 전체 숫자.
    - TCP Connection은 Connection이 끝난다고 바로 close 되는 것이 아니고, TIME_WAIT가 존재. 또, Keep Alive의 경우 요청을 처리하지 않는 Connection도 계속 유지해서 maxConnection이 부족할 수 있다.
    - 넉넉하게 주자. (서비스에 따라 다르지만 10000 정도면 충분)
    - Connection을 많이 늘리면 어떤 부하가 있을까?
        - 운영체제마다 프로세스당 만들 수 있는 FD의 크기가 있는데 WAS에서 설정해봐야 의미가 없다.
        - 우리 EC2의 FD 최대 크기는 1024이다.
    - 주의할 점
        - 프로세스 당 만들 수 있는 file descriptor 수 보다 max-connections수를 크게 설정해봤자 물리적으로 처리할 수 없으므로 소용이 없다. 반드시 ulimit -f 로 최대 물리 Connection 수를 설정해야한다. ( 현재 설정 값은 ulimit -a 로 확인 가능 )
        - 현재 locust에서는 warn이 발생한다.
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/0bb65770-ca48-4620-ab0f-36494804f360/Untitled.png)
            
        - connection은 하나의 file descriptor와 연결되어 입출력을 수행하기 때문!
        - 회고덕 서버
            - soft : open files는 1024, max user processes 수는 3522
            - hard : 10만개 이상
    - 

- accept count
    - Thread Pool에 Idle Thread가 없으면 요청은 Queue에서 대기.
    - Queue에 저장 가능한 최대 요청 수.
    - Max-Threads 를 충분하게 설정했다면, Queue에 쌓일 정도면 이미 장애가 발생했을 가능성이 높다.
    - Queue에서 장시간 담아두기 보다 빠른 오류 응답을 주고 싶다면 Queue를 작게 설정. (default = 100) → 대기 시간이 길어지면, 장애 상황에서도 응답 대기를 하다가 다른 장애로 전파되는 경우가 존재.
    - 순간적인 과부하는 있을 수 있으니까 아예 0보다는 10 정도로 짧게 주자.
    - `10`

- 데이터베이스 커넥션 풀 개수 증가
    
    `spring.datasource.hikari.maximum-pool-size=20` 
    

## 서버 자원은 충분했는데 왜 뒤졌니?

- 문제상황
    - 서버 자원은 충분한데 일정 시간이 지나면 거의 수직에 가깝게 RPS가 줄어든다. 이후 살아나기는 하나 다시 죽어버리는 문제 발생.
    - 다른 로그를 확인해도 특별한 값은 없고, `/var/log/syslog`를 확인해본 결과 `nf_conntrack: nf_conntrack: table full, dropping packet` 라는 에러문이 반복적으로 나오는 것을 확인하였다.
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/949e2b22-85d7-48f5-92cb-9be1178abb67/Untitled.png)
    
- ufw는 iptables을 사용하고, iptables는 커넥션 추적을 위해서 **conntrack**을 이용한다. ( connection track )
    - **conntrack**은 커넥션을 table 형태로 기록하는데, 해당 테이블의 크기를 넘어서는 요청이 들어오면 그 이후에 수신되는 패킷은 drop 된다.
    - 최대치 값 조회하는 법
        
        *`cat /proc/sys/net/nf_conntrack_max`*
        
        - 현재 우리가 사용하고있는 ec2의 ****conntrack 최대 개수는 7680개.
    - 최대치 값 조정하는 법
        
        `echo “원하는 최대치 값” > /proc/sys/net/nf_conntrack_max`
        
- iptables가 뭔데?
    - 패킷을 기준으로 해당 패킷을 수용할지 말지를 정하는 보안정책
    - 이를 편하게 사용하기 위해 이용하는 것이 ufw이다!
- 참고자료
    
    [[https://medium.com/naver-cloud-platform/nf-conntrack-full로-인한-packet-drop-대응-2586146e6714](https://medium.com/naver-cloud-platform/nf-conntrack-full%EB%A1%9C-%EC%9D%B8%ED%95%9C-packet-drop-%EB%8C%80%EC%9D%91-2586146e6714)](https://medium.com/naver-cloud-platform/nf-conntrack-full%EB%A1%9C-%EC%9D%B8%ED%95%9C-packet-drop-%EB%8C%80%EC%9D%91-2586146e6714)
    
    [https://making.pusher.com/per-ip-rate-limiting-with-iptables/](https://making.pusher.com/per-ip-rate-limiting-with-iptables/)
    
    [https://blog.cloudflare.com/conntrack-tales-one-thousand-and-one-flows/](https://blog.cloudflare.com/conntrack-tales-one-thousand-and-one-flows/)