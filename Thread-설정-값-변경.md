# 설정 대상

## threads max
- Connector가 생성할 수 있는 최대 Thread 수. (default = 200)
- Active User (실제 동시 접속자 수) 정도로 정하는 것이 좋다.
- 일반적으로 100 정도가 적절, Transaction의 부하에 따라서 50~500개 정도 범위에서 조절. (성능 테스트 기반으로 조절)

## max connections
- 동시에 유지 가능한 최대 Connection 수. (NIO의 경우 default = 10000)
- 실제 연결되어 있는 Connection 수가 아니고, 현재 사용중인 socket file descriptor의 전체 숫자이다.
- TCP Connection은 Connection이 끝난다고 바로 close 되는 것이 아니고, TIME_WAIT가 존재한다. 또한 Keep Alive의 경우 요청을 처리하지 않는 Connection도 계속 유지해서 maxConnection이 부족할 수 있다.
- 넉넉하게 주자. (서비스에 따라 다르지만 10000 정도면 충분)
- 주의할 점
    - connection은 하나의 file descriptor와 연결되어 입출력을 수행한다.
    - 따라서 file descriptor 수 보다 max-connections수를 크게 설정해봤자 물리적으로 처리할 수 없으므로 소용이 없다. 반드시 ulimit -f 로 최대 물리 Connection 수를 설정해야한다. ( 현재 설정 값은 ulimit -a 로 확인 가능 )
    - soft, hard를 각각 설정할 수 있다. 설정별로 soft를 넘어갈 경우 예외를 터트릴 수 있고, soft에서는 에러로그만을 남기고 hard를 넘어갈 경우 예외를 터트릴 수 있다.

## accept count
- Thread Pool에 Idle Thread가 없으면 요청은 Queue에서 대기한다. 이때, Queue에 저장 가능한 최대 요청 수이다.
- Max-Threads 를 충분하게 설정했다면, Queue에 쌓이는 경우 이미 장애가 발생했을 가능성이 높다.
- Queue에서 장시간 담아두기보다는 Queue를 작게 설정하여 빠른 오류 응답을 주자.
- 대기 시간이 길어지면 장애 상황에서도 응답 대기를 하다가 다른 장애로 전파되는 경우가 생길 수 있다.
- 순간적인 과부하는 있을 수 있으니까 아예 0보다는 10 정도로 짧게 주자.