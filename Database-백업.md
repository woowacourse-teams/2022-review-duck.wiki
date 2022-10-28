## MySQL 설치 및 세팅
```
sudo apt update // 초기 설정이므로 update
sudo apt install mysql-server // mysql 설치 
sudo timedatectl set-timezone Asia/Seoul // 서버 시간 변경 
```

## 메인 SQL 서버 세팅 
```
CREAT USER {backup_user}@'{ip}' identified by '{password}';
GRANT ALL PRIVILEGES ON {database_name}.{table_name} to '{backup_user}'@'{ip}'; 
FLUSH PRIVILEGES;
```

## 백업 DB 설정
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
```
sudo crontab -e
0 0 * * * sudo /home/ubuntu/db_backup/db_backup.sh > /dev/null 2>&1
```

참고
[team 땡쿠 라라](https://pale-meat-cd3.notion.site/MySQL-feat-crontab-mysqldump-f1b65eb0cacb404384f30e13c79beda7)


