# 라즈베리파이에서 서버 다운로드,실행해보기 (apache2)

순서 : apache2설치 > php7설치 > MariaDB설치 >  phpMyAdmin 설치
```javascript
sudo apt-get install apache2 php php-gd mariadb-client-10.0 mariadb-server-10.0 php-mysql phpmyadmin
```

비밀번호는 본인이 설정

라즈베리 브라우저에서 http::/ip주소 or http://localhost 하면 apache2 Debian Dafault Page 라고 나온다. apache2연결 성공!
```javascript
 sudo nano /var/www/html/phpinfo.index
```
뒤에 붙는 파일이름은 상관없고, 형식만 php로 끝나면 됨.
실행한 다음 화면 안에 아래와 같은 글을 쓰고 저장!

```javascript

 <?php
      phpinfo();
 ?>

```
완료한 다음 브라우저창에 http://ip주소/phpinfo.index 실행 php 정보들이 나오면 성공


# 라즈베리파이 mariadb-mysql 사용하기

## mariadb 설치
```javascript
sudo apt-get update

apt-cache search mariadb //관련 패키지 검색

sudo apt-get install mariadb-server //mariadb설치

//설치 완료

sudo mysql -u root //mysql 접속

show databases; //database들 확인
```

## 계정 설정

설치 중간에 root 비밀번호를 설정하는 창이 안나오면 root 비밀번호를 따로 설정할 수 있다.
```javascript
use mysql; //mysql 접속, MariaDB(none) -> MariaDB [mysql] 로 바뀜

select user, host, password from user; //정보확인. password칸이 비워져있다면 설정

update user set password=password('0000') where user = "root"; // 비밀번호설정한것. ' '안에는 자신이 하고 싶은 비밀번호

select user, host, password from user; //잘 들어갔는지 확인
```

## 외부 접속설정

`sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf`

파일안에서 bind-address = 127.0.0.1 주석처리 한 후, 방화벽 설정

```javascript
sudo iptables -A INPUT -p tcp --dport 3306 -j ACCEPT //3306은 기본 포트
sudo iptables -A OUTPUT -p tcp --dport 3306 -j ACCEPT
sudo iptables-save 
//방화벽 설정
```

다시 MariaDB접속 후 mysql에서 권한 설정

```javascript
sudo mysql -u root //mysql 접속
use mysql; //user 변경
grant all privileges on *.* 'root'@'%' identified by '0000';
flush privileges;
sudo service mysql restart //변경 후 다시 시작
```

## 접속테스트

윈도우에서 heidi SQL 실행 . 새로운 세션을 만들고 ip, root계정 비밀번호 입력 후 저장.
세션열기하면 실행됨

# 라즈베리파이 REST 서버 구축
```javascript
//Nodejs 설치
curl -sL https://deb.nodesource.com/setup_12.x | sudo -D bash - //12.x버전들 설치

sudo apt-get install nodejs -y

node -v
npm -v
--------

sudo npm install -g json-server //json 설치

json-server db.json 
// \{^_^} hi!/ 라는 메세지 뜨면 성공. . 아래에 나오는 포트로 접속.
// 서버에 접속이되면 JSON Server 라며 창이뜨고 터미널에도 GET으로 표시가 된다.
// 동시에 두개 띄우고싶다면 포트를 다르게 해서 띄울것.
```

# 참고
센서 등 값을 데이터베이스에 저장하는 방법 : https://stackoverrun.com/ko/q/12535311
























    






