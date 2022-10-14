## **Docker +  Jenkins + nginx**

→ 왜 이렇게 골랐어? 는 각자 더 공부해볼 것!

### **Docker의 장단점**

- 장점👍
    - 쉽고 빠르게 환경을 구축할 수 있다.
    - 서로 다른 OS 에서도 같은 환경을 구축할 수 있다.
    - Container가 격리되어 있어서 독립된 환경을 보장한다.
    - Docker hub을 통해 image를 쉽게 pull, push 할 수 있다.
- 단점👎
    - 초기 학습 비용이 든다.
    - Linux에서만 실행 가능하여 다른 환경에서는 VM 위에서 동작한다.

### **Github Action의 장단점**

- 장점👍
    - repo와 CI/CD 툴을 함께 관리해서 쉽다.
    - [https://wookiist.dev/155](https://wookiist.dev/155)
    - public repository는 무료다.
- 단점👎
    - EC2의 보안 관련 설정이 제한되어 있는 경우 사용하기 어렵다.
        - EC2에 접근할 권한이 있는 IAM이 필요하다.
            - 우리에겐 새로운 IAM을 발급할 권한이 없었다.
            - 그래서 Jenkins를 쓰게 되었다.
    - 최신 기술이므로 안정성에 의문이 있으며 레퍼런스가 부족하다.
    - private repository는 유료다 😭.

### **Jenkins의 장단점**

- 장점👍
    - 오랜 기간 사용되어 안정성이 검증되었고 레퍼런스가 풍부하다.
    - 실무에서 많이 사용한다.
    - 설정할 수 있는 범위가 넓다.
    - 오픈소스 기반이라 무료다.
- 단점👎
    - 기본 환경 설정이 매우 복잡하다.
    - 별도의 빌드용 서버가 필요하다.
    - 학습 비용이 크다.

### Jenkins 적용 과정

- monorepo 이었기 때문에, 추가적인 경로 설정이 필요했다. (`backend/reviewduck`)
- 처음에는 `Publish Over SSH` 플러그인을 사용 → 해당 플러그인이 보안 이슈로 22년 초에 지원이 종료되었음을 확인([[관련 링크](https://hye0-log.tistory.com/44)](https://hye0-log.tistory.com/44))
- Pipeline 방식을 통해 설정하기로 변경 → Freestyle 방식의 한계
- `SSH Agent` 플러그인을 사용해서 배포 서버와 ssh 통신
- 웬만하면 다 절대경로로 지정하자
- Github Webhook을 통해 특정 브랜치에 푸시되면 트리거 발동 → 젠킨스 서버에서 해당 레포를 클론 → 빌드 → 젠킨스 서버에서 배포 서버로 실행 파일 전송 → 미리 작성해놓은 배포 서버의 스크립트 파일 실행
- 배포 서버의 스크립트 파일 : 작동 중인 프로세스가 있다면 종료, jar 파일에 실행 권한 부여, jar 파일을 백그라운드 실행, 로그 텍스트 출력

- 젠킨스 설정
    - Github project - url : [https://github.com/woowacourse-teams/2022-review-duck/](https://github.com/woowacourse-teams/2022-review-duck/)
    - pipeline speed/durability override : Performance-optimized
    - 오래된 빌드 삭제 - LogRotation, 1일 1개
    - Github hook trigger
- 젠킨스 파이프라인 스크립트
    
    ```bash
    pipeline {
        agent any
        tools {
            nodejs "ReviewDuckFront"
        }
        
        stages {
            stage('github clone') {
                steps{
                   git branch: 'develop', 
                   credentialsId: 'review-duck-credential', 
                   url: 'https://github.com/woowacourse-teams/2022-review-duck'
                }
            }
            
                    
            stage('test'){
                steps{
                    dir('backend/reviewduck'){
                        sh "./gradlew test"
                    }
                }
            }
            
            stage('backend build'){
                steps{
                    dir('backend/reviewduck'){
                        sh'''
                            echo build start
                            ./gradlew clean bootJar
                        '''
                    }
                }
            }
            
            stage('frontend build'){
                steps{
                    dir('frontend'){
                        sh '''
                        yarn install
                        yarn run build
                        '''
                    }
                }
            }
            
            stage('Backend Deploy') {
                steps{
                    dir('backend/reviewduck'){
                        sshagent(credentials : ['develop']) { # credential Id와 동일하게 맞춘다.
                            sh 'ssh -o StrictHostKeyChecking=no ubuntu@{ip 주소} uptime'
                            sh 'ssh -v ubuntu@{ip 주소}'
                            sh 'scp build/libs/*.jar ubuntu@{ip 주소}:/home/ubuntu/deploy'
                            sh 'ssh ubuntu@{ip 주소} "bash /home/ubuntu/deploy/deploy.sh"'
                        }
                    }
                }
            }
            
            stage('Frontend Deploy'){
                steps{
                    dir('frontend'){ 
                        sshagent(credentials : ['develop']) {
                            sh 'ssh -o StrictHostKeyChecking=no ubuntu@{ip 주소} uptime'
                            sh 'ssh -v ubuntu@{ip 주소}'
                            sh 'scp -r build/* ubuntu@{ip 주소}:/home/ubuntu/deploy/develop'
                        }
                    }
                }
            }
        }
    }
    ```
    

- 어드민 배포 스크립트
    
    ```bash
    pipeline {
        agent any
        tools {
            nodejs "ReviewDuckFront"
        }
        
        stages {
            stage('github clone') {
                steps{
                   git branch: 'main', 
                   credentialsId: 'review-duck-credential', 
                   url: 'https://github.com/woowacourse-teams/2022-review-duck'
                }
            }
            
            stage('admin build'){
                steps{
                    dir('backend/reviewduck/admin_react/react-admin-dashboard'){
                        sh '''
                        npm install
                        CI=false GENERATE_SOURCEMAP=false npm run build
                        rm -rf node_modules
                        '''
                    }
                }
            }
            
            stage('Admin Deploy'){
                steps{
                    dir('backend/reviewduck/admin_react/react-admin-dashboard'){
                        sshagent(credentials : ['develop']) {
                            sh 'ssh -o StrictHostKeyChecking=no ubuntu@{ip 주소} uptime'
                            sh 'ssh -v ubuntu@{ip 주소}'
                            sh 'scp -r build/* ubuntu@{ip 주소}:/home/ubuntu/deploy/admin'
                        }
                    }
                }
            }
        }
    }
    ```
    

- 배포 스크립트
    
    ```bash
    #!/bin/bash
    PROJECT_NAME=reviewduck
    
    echo "> 현재 구동중인 애플리케이션 pid 확인"
    CURRENT_PID=$(pgrep -f ${PROJECT_NAME}.*.jar)
    
    echo "> 현재 구동중인 애플리케이션 pid: $CURRENT_PID"
    if [ -z "$CURRENT_PID" ]; then
            echo "> 현재 구동중인 애플리케이션이 없으므로 종료하지 않습니다."
    else
            echo "> kill -15 $CURRENT_PID"
            kill -15 $CURRENT_PID
            sleep 15
    fi
    
    echo "chmod +x jar 변경"
    chmod +x /home/ubuntu/deploy/reviewduck-0.0.1-SNAPSHOT.jar
    
    echo "환경변수 설정"
    export loggingLevel=DEBUG

   
    echo "서버 실행"
    nohup java -jar /home/ubuntu/deploy/reviewduck-0.0.1-SNAPSHOT.jar 1> /dev/null 2>&1  &
    
    #echo "shell script 종료"
    #exit
    ```
    

- 젠킨스 메모리가 부족해!
    - docker 상에서 설정이 여러번 바뀌면서 에러가 발생된 것으로 보임.
    
    ⇒ 해당 문제를 해결하기 위해서






























































































































































































































