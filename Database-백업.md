## 목적
DB 서버에 장애가 발생하거나 의도치 않은 동작으로 데이터가 수정됐을 때 기존 데이터로의 복구를 위해서 필요하며 데이터의 안정적 보관을 위해서도 사용한다.  

## 방식
### 논리/물리
#### 논리적 백업
원본 데이터베이스와 동등한 데이터베이스를 구축하기 위한 DML을 추출하는 방식이다. 단순 복사가 아닌 변환 작업이 필요하기 때문에 백업/복원시 시스템 리소스가 더 많이 소모되는 단점이 있다. 로그 파일, 환경 파일 등 물리적 파일들은 백업하지 않는다. OS나 환경을 가리지 않고 백업 복구가 가능하다.

#### 물리적 백업
말 그대로 물리적인 파일을 통째로 백업하는 방식이다. 데이터베이스와 로그 파일, 환경 파일 등을 물리적으로 보관하는 방식이다. 변경 작업 없이 파일 자체를 복사하기 때문에 논리적 백업보다 속도가 빠르다. 원본 환경과 동일한 OS환경 및 시스템 아키텍처를 가져야 한다. 

### Online/offline
#### Online(hot) Backup
서버가 수행 중일 때 백업을 진행한다. 백업 중 DB 서버 조회가 가능하다. 데이터 무결성을 막기 위해 수정에는 Lock을 건다.

#### Warm Backup
외부에서 DB 파일을 사용하는 동안 데이터를 변경하지 못하도록 잠근다.

#### Offline(cold) Backup
서버가 중지 중일 때 백업을 진행한다. 모든 접속이 불가 하다. 가장 안정한 Backup이 필요할 때 사용한다. 
 

## MySQL 설치 및 세팅
```
sudo apt update // 초기 설정이므로 update
sudo apt install mysql-server // mysql 설치 
sudo timedatectl set-timezone Asia/Seoul // 서버 시간 변경 
```

### 메인 SQL 서버 세팅 
```
CREAT USER {backup_user}@'{ip}' identified by '{password}';
GRANT ALL PRIVILEGES ON {database_name}.{table_name} to '{backup_user}'@'{ip}'; 
FLUSH PRIVILEGES;
```

### 백업 DB 설정
**메인 서버로의 접근 확인**
```
mysql -h {main_server_ip} -u {backup_user} -p
```
접근이 잘 되지 않는다면 메인 서버의 bind 설정 확인

**메인 DB 서버 -> 백업 DB 서버로 백업 sql 파일 전송(dump)**

```
mysqldump -u backup_db -p review_duck -h ${ip} > /home/ubuntu/db_backup/${backup_file}
```

**백업 DB에서 백업 파일 실행**
```
sudo mysql -h localhost -u root review_duck < /home/ubuntu/db_backup/${backup_file}
```

운영중인 DB에서 매번 백업을 하는 것은 비효율적이므로 스크립트를 만들어 자동으로 실행하고, 주기적인 동작을 위해 crontab을 사용해 지정된 시각마다 작성한 스크립트를 실행할 수 있도록 한다.

**백업 스크립트**
```
echo "starting db backup"
day="$(date +'%F_%H')"
db_backup_file="mydb_${day}.sql"
mysqldump -u backup_db -p'duck' review_duck -h ${ip} > /home/ubuntu/db_backup/${db_backup_file} // dump파일 전송
echo "db backup complete"
sudo chmod +x /home/ubuntu/db_backup/${db_backup_file} // 스크립트 실행을 위한 권한 부여
sudo mysql -h localhost -u root review_duck < /home/ubuntu/db_backup/${db_backup_file} // dump파일 실행
```
스크립트 실행을 위한 권한 부여
```
sudo chmod +x db_backup.sh
```

**스케줄링을 위한 crontab 설정 파일 수정**
0분 0시(자정)마다 해당 스크립트를 실행하는 코드 
```
sudo crontab -e
0 0 * * * sudo /home/ubuntu/db_backup/db_backup.sh > /dev/null 2>&1
```

## 참고
[세상에서 제일 쉬운 MySQL 백업](https://velog.io/write?id=cb389974-14c9-46f5-8e71-d4d981d42ad5)

[team 땡쿠 라라](https://pale-meat-cd3.notion.site/MySQL-feat-crontab-mysqldump-f1b65eb0cacb404384f30e13c79beda7)

[[MySQL][Backup n Recovery]  백업 종류와 전략](https://myinfrabox.tistory.com/17)

