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
1) django 설치 준비
```javascript
//가상환경에서 django 설치 python 버전 3.x 이어야 함.
python --version // python 버전이 뜸
sudo ln -sh /usr/bin/python3.7 /usr/bin/python //python3.x버전이 있는 경로설정 3.x를 옮길 python파일 경로
python --version // 버전확인
```
2) django설치
```javascript
pip install django
django-admin startproject TEST //TEST는 자신이 사용하고싶은 프로젝트 이름
//ls하면 manage.py 와 TEST가 나타남
ptyhon manage.py runserver // 127.0.0.1:8000에서 서버가 돌아가는 것을 의미(=localhost:8000)
//페이지 접속 완료

```
3) admin 계정 만들기
```javascript
python manage.py createsuperuser //admin에 대한 계정 정보 입력, 
127.0.0.1:8000/admin/ //admin 페이지접근. 설정했던 정보를 입력하면 된다.

//admin페이지를 통해서 테이블에 저장된 값들을 확인할 수 있고, 직접 데이터를 추가할 수도 있다.
```

4) postgreSQL 설정 (django연결해서 사용할 수 있는 DB)
```javascript
create database django_test; //새로운 데이터베이스 생성

create user root with password 'password'; // root는 유저이름, ''안에는 자신이 설정하고싶은 정보
alter role root client_encoding to 'utf-8';
//ALTER ROLE
alter role root set timezone to 'Asia/Seoul';
//ALTER ROLE
grant all privileges on database django_test to root;
//GRANT  . 설정완료
```
설정 참고 https://doorbw.tistory.com/183?category=711722







### Rest서버 API SERVER 폴더 구조 및 테이블 구조
```javascript
--node_modules : npm에서 설치되는 모듈들 폴더 
--routes : URI 입력에 따라 페이지 분기를 위한 폴더
--index.js : URI 입력에 따라 MS-SQL 쿼리 후 결과를 JSON으로 리턴하는 express 모듈 구현 파일
--main.js : 웹서버 구동을 위한 접속 대기 처리 및 express 모듈 선언 파일
--package.json : 설치되어 있는 npm 모듈들의 정보를 저장해둔 파일

* TIP !
-Restful API : REST 특징을 지키면서 API를 제공하는 것을 의미한다
어플리케이션 분리 및 통합 , 타양한 클라이언트의 등장이 있으면서, 
애플리케이션의 복잡도가 증가하면서 애플리케이션을 어떻게 분리하고 통합하느냐가 주요해지면서,
REST가 떠올랐다. 백엔드 하나로 다양한 디바이스를 대응하기 위해 REST의 필요성이 증대 되었다.
```
# 진행부분
동적 웹에 python/flask가 적합한 것 같아 nodejs보다 python/flask를 사용하기 함 !

* 라즈베리파이 apache2, php 설치 완료, 확인 완료
* 라즈베리파이 maria database(mysql) 설치 완료 , 확인 완료
* 윈도우에서 라즈베리파이 안 db접속 응용 프로그램 설치 완료, 확인 완료
* 외부에서 라즈베리파이 안 db 접속, 조회 완료
* db - quere 테스트 완료
* rest 서버 구축 완료, 확인 완료
* rest-flask 서버 시도 중
* flask 아파치 연동 시도 중 - python 버전 오류. 확인해봐야함.

```javascript
flask / django를 사용하지않고 php-web으로 설치하는 방법, 개념
웹 브라우저 <-> 웹서버(아파치) <-> php <-> db(mysql)
* 웹브라주어가 웹서버에 요청 가능, 웹서버가 먼저 브라우저에게 요청불가능
* 웹서버에 html로 들어오는건 처리가능, php로 들어오는건 처리불가능
* 웹서버에 php로 들어온 경우 php에게 처리 요청
* php가 처리, php처리에 db가 필요할 경우 db에 sql문으로 던짐. 
* sql문으로 받은 db가 php에게 전송. 
* php는 db에게 받은 정보를 html로 웹서버에게 전송
* 웹서버는 웹브라우저에게 전송.
이러한 식으로 통신을 하게됨. 
```


# 참고
센서 등 값을 데이터베이스에 저장하는 방법 : https://stackoverrun.com/ko/q/12535311	

POST요청하기위해 JSON형태로 만드는 코드 예시 : http://www.hardcopyworld.com/ngine/aduino/index.php/archives/3343























    






