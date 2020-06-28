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

## Mysql 윈도우에서 라즈베리파이 DB 접속테스트

윈도우에서 heidi SQL 실행 . 새로운 세션을 만들고 ip, root계정 비밀번호 입력 후 저장.
세션열기하면 실행됨
참고: https://blog.dalso.org/it/1917

## Mysql 문법
```javascript
CREATE database ‘이름’;//데이터베이스 생성

DROP database ‘이름’;//데이터베이스 삭제

use ‘데이터 베이스 이름’;//데이터베이스 선택

SHOW database;//데이터베이스 목록보기

SHOW tables;//테이블 목록 보기

DROP table ‘이름’;//테이블 삭제

//TABLE 컬럼 정보 확인
SHOW columns from ‘테이블이름’;
SHOW full columns ‘테이블 이름’;

//컬럼 타입 변경
ALTER TABLE ‘테이블 명’ change ‘컬럼명’ ‘컬럼명’ 새자료형
ALTER TABLE MEMBER change phone phone VARCHAR(14);


//컬럼명 바꾸기
ALTER TABLE ‘테이블명’ CHANGE ‘기존컬럼명’ ‘변경할컬럼명’ 자료형


//컬럼삭제
ALTER TABLE 테이블명 DROP COLUMN 컬럼명;

//TABLE 생성
CREATE TABLE ‘이름’ (
id int(11) not null auto_increment,
name varchar(10) not null,
email varchar(30),
primary key(id),
index name_inddex(name(10)) 
//name 필드를 name_index라는 이름으로 인덱스함
);

//전화번호 형식 지정. 이것은 data를 넣을 때 '-' 표시를 넣지않아서 01036253648 이런식으로 뜨는걸 후에 '-'넣어서 보는경우임.
SELECT phone, case LENGTH(phone)
	when 11 then CONCAT(LEFT(phone,3),'-',MID(phone,4,4),'-',RIGHT(phone,4))
	when 10 then CONCAT(LEFT(phone,3), '-', MID(phone,4,3),'-',RIGHT(phone,4))
	END phone
FROM (SELECT '01088206336' phone UNION ALL SELECT '01088206336') a;

```


### 라즈베리파이 django - apache2 연동
1) apache2-django

```javascript
//apache2, python 가상환경 확인

sudo apt-get update -y
sudo apt-get upgrade -y
sudo apt-get autoremove //쓸모없는 메모리 지우고 싶을때

//python 가상환경

python3 --version //버전확인
//가상환경에서 django 설치 python 버전 3.x 이어야 함.
python --version // python 버전이 뜸
sudo ln -sh /usr/bin/python3.7 /usr/bin/python //python3.x버전이 있는 경로설정 3.x를 옮길 python파일 경로
python --version // 버전확인

//가상환경 설치

sudo pip3 install virtualenv //가상환경 설치
mkdir TEST // 응용프로그램의 부모디렉토리, 홈 디렉토리에서 만들어야한다.
cd /TEST
virtualenv vevn // TEST안에서 실행, 새 디렉토리 아래에 가상환경 생성

//가상환경 실행

source venv/bin/activate // 새 디렉토리안에서 생성한 가상환경을 실행.

//가상환경에서 django 설치

pip install django //TEST에서 해야함
django-admin.py startproject TEST

//apache2 설치

daactivate //가상환경에서 나오기
sudo apt-get install apache2 -y //아파치설치, 위에서 했다면 생략가능
//설치되면 http://localhost 로 들어가서 아파치 기본화면 확인

//django페이지와 연동하기위한 추가 패키지 설치

sudo apt-get install apache-dev -y
sudo apt-get install apache2-mpm-workder -y //여기서 오류가 났었음. 오류난다면 아래 참고글 확인!
sudo apt-get install libapache2-mod-wsgi-py3

//wsgi사용하여 django-apache구성

vim /etc/apache2/sites-available/000/dafault.conf //파일로 들어가서 내용 추가할것임
//맨 아래 첫번째 줄 위에
WSGIDaemodProcess TEST( python-path=/home/pi/TEST python-home=/home/pi/TEST/venv
WSGIProcessGroup TEST 
WSGIScriptAlias /home/pi/TEST/TEST/wsgi.py 
//자신의 파일들의 경로를 설정해주어야 함.

sudo service apache2 restart //재시작 apache url에 http://localhost 하면 django 기본 페이지로 표시가 됨.
//하지만 난 service apache2 restart에서 오류가 났다....
```

* apache2-django 연결 에러 참고
https://qerogram.tistory.com/entry/6-Django%EC%99%80-Apache2-%EC%97%B0%EB%8F%99%ED%95%98%EA%B8%B0-in-%EB%9D%BC%EC%A6%88%EB%B2%A0%EB%A6%AC%ED%8C%8C%EC%9D%B43

* apache2-django 연결 에러 참고2
https://kis6473.tistory.com/52

* apache2-mpm-workder 오류
```javascript
//아파치서버에는 클라이언트에게서 받아들인 요청을 처리하기 위한 모듈이 2가지(prefork, worker)가 있음.
1) prefork
* 하나의 자식프로세스가 1개의 쓰레드를 가진다.
* 자식프로세스를 1024까지 늘일 수 있다.
* 프로세스 생성구조이므로 worker보다 메모리를 많이 사용한다
* 프로세스간 메모리 직접 공유 하지 않는다. 메모리공간이 독립적이다.
* 디버깅이 빈약한 플랫폼에서 쉬운 디버깅 가능
* 안전하지 않은 제 3자가 만든 모듈 사용 가능

2) worker
* 자식프로세스들이 여러가지의 쓰레드를 가진다. 각 쓰레드를 한번에 한 연결을 담당한다.
* prefork보다 메모리사용량이 적다. 그래서 통신량이 많은 서버에 적절하다(= 동시접속자가 많은 사이트에 적합)
* 쓰레드간 메모리를 공유하기 때문에 리소스 경합을 주의해야한다. 

//동접자 수가 많거나 확장성이 필요한 사이트는 worker 사용
//안전성 , 호환성이 필요한 사이트는 prefork 사용
//prefork는 하나의 자식프로세스가 하나의 스레드를 갖는 구조여서 '한 클라이언트가 맺은 접속이 완전히 끝나지 않는 한 스레드(or 프로세스)가 죽지 않는다'

모듈을 바꿔야한다면
apachectl -V | grep -i mpm //server MPM : prefork //자신의 apache2가 사용하고 있는 mpm모듈을 확인할 수 있음
ls -l /etc/apache2/mods-availabel/mpm* //사용가능한 mpm모듈 확인
ls -l /etc/apache2/mods-enabled/mpm* //현재 사용중으로 설정된 mpm 모듈 확인
a2dismod mpm_prefork // prefork 모듈 사용안함으로 설정 (worker를 사용안함으로 하려면 mpm_worker)
a2enmod mpm_worker //worker 모듈 사용함으로 설정 바꾸려면 뒤에 바꿔서
service apache2 restart // 아파치 재시작
apachectl -V | grep -i mpm //mpm모듈 확인
```




2) admin 계정 만들기
```javascript
python manage.py createsuperuser //admin에 대한 계정 정보 입력, 
127.0.0.1:8000/admin/ //admin 페이지접근. 설정했던 정보를 입력하면 된다.

//admin페이지를 통해서 테이블에 저장된 값들을 확인할 수 있고, 직접 데이터를 추가할 수도 있다.
```

3) postgreSQL 설정 (django연결해서 사용할 수 있는 DB)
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
* 설정 참고 https://doorbw.tistory.com/183?category=711722


### 라즈베리파이 Flask - apache2 연동

```javascript
sudo apt-get install apache2
//웹브라우저에서 localhost로 apache 화면 확이
python3 -V //파이썬 버전 확인 
//3이 아니라면
sudo apt-get install python3
sudo apt-get install python3-pip virtualenv 
pip3 -V //버전확인
pip3 list //리스트확인
cd /var/www/html
sudo mkdir '파일명'
cd '파일명'
sudo mkdir static templates 
ls // static templates 확인
sudo virtualenv '가상환경이름'

sudo nano app.py
//app.py내용
from flask import Flask
app=Flask(__name__)
@app route('/')
def index():
      return 'hi'
if =__name__=='__main__': 
      app.run()
//저장


. '가상환경이름'/bin/activate
pip3 list
python3
import flask
//아무것도 안뜸
exit()

python3 app.py //서버 열림 웹 브라우저창에 localhost:5000 하면 접속완료. ctrl+c 서버 나가기.

아파치-플라스크 연결
sudo apt-get install libapache2-mod-wsgi-py3

sudo nano /etc/apache2/sites-available/000-default.conf //내용수정
serveradmin Document root //주석처리
WSGIScriptAlias / /var/www/html/'파일명'/app.wsgi //추가해주기. 위치는 상관없음
<Directory /var/www/html/'파일명'>
   Order allow, deny
   Allow from all
</Directory> //저장

sudo nano app.wsgi
//내용
<app wsgi>
import sys
sys.path.imsert(0, "/var/www/html/'파일명')
from app import app as application
//저장

sudo service apache2 reload //localhost 실행 ! 5000포트 안쳐도 메세지 뜸

sudo nano app.py //수정
//맨 아래줄에 있는
if __name__=='__main__': app run() //주석처리
//추가
@app.route('/done')
def done()
    return 'we are done setup of flask with papache' //쓰고 싶은 내용 써도돔
//저장

localhost/done //웹 브라우저창 ! 
//not found가 나온다면
app.py 수정
//맨 뒷줄 추가
activate_this_file ='var/www/html/'파일명'/venv/bin/activate_this.py
with open(activate_this_file)
as_file:exec(_file.read(),dict(__file__ = activate_this_file))
//저장

sudo serice apache2 reload
localhost/done //아까 done에 썻던 내용뜸

//flask get-post 요청
templates 폴더 안에 post.html 생성
//post.html
<!DOCTYPE html>
<html lang="en">
<head>
   <meta charset="UTF-8">
   <title>Post</title>
</head>
<body> //client에서 server로 보내는 정보를 담는 바구니
   <form action="/post" method="post"> //action이란 form의 정보들이 도착하는 목적지 127.0.0.1:5000/post 이런식!
      <p>test : <input type="text" name="test"</p> //type을 text로 정함. type뒤에 name을 무조건 지정해두어야 서버에서 name을 이용해서 정보를 받을 수 있음!
      <input type="submit" value="정보 넘기기">
      //submit => 'form안에서 작성한 내용들을 통째로 서버에 보내주겠다' value는 버튼에 들어갈 텍스트, 지정안하면 자동으로 '제출'이 들어감
   </form>
</body>
</html>


//app.py수정
from flask import Flask, render_template, request //render_template와 request 모듈 import

app = Flask(__name__)

@app.route('/')
def hello_world():
    return 'hello world!'

@app.route('/test')
def test():
    return render_template('post.html') //render_template를 이용해서 'post.html'을 불러옴

@app.route('/post', method=['POST']) //POST선언 , 선언해주지않는다면 client에서 form의 정보를 보내도 서버에서 받지 못함.
def post():
    value = request.form['test']//input의 name을 받아오는건데, name을 test로 지정해두었기때문에 request.form['test']의 정보를 받아옴.
    return value//결론적으론 value에 input에 받은 정보가 담아짐. return하기때문에 화면에 보여지는것.

if __name__ =='__main__':
    app.run()
//저장
localhost:5000/test //들어가면 test: 블랭크 , 정보 넘기기 라는 버튼이 생겨있음
//블랭크안에 정보를 넘겨서 버튼을 누르면 다음화면에 localhost:5000/post 라고 뜨며 넘긴 정보가 나옴!

```
### apache2-php 연결하기 (+phpmyadmin)
```javascript
sudo apt-get install apache2
sudo apt-get install php php-gd mariadb-client mariadb-server php-mysql phpmyadmin
//phpmyadmin의 데이터베이스 실행 <예>
//암호 설정, 확인
//라즈베리 웹 브라우저에서 apache2 확인
sudo nano /var/www/html/phpinfo.php //php는 대부분 /var/www/html에 생김
//phpinfo.php 내용
<?php
phpinfo();
?>
//저장

//라즈베리 웸 브라우저에서 localhost/phpinfo.php //뜨는지 확인

sudo dpkg-reconfigure phpmyadmin 
//db 다시 설차히겠습니까 ? <예>
//mysql db접속할 발싱 <tcp/ip>
//host 이름 <localhost>
//포트번호 지정 <3306>
//mysql db이름 <확인>
//mysql 사용자 이름 <설정하고싶은 이름>
//mysql 응용 프로그램 비밀번호 <설정하고싶은 비밀번호>
//설정할 웹 서버 <apache2>
웹브라우저에 /phpmyadmin 하면 화면이 나오고 로그인 가능.!

```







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
```javascript
//완료
 라즈베리파이 apache2, php 설치 완료, 확인 완료
 라즈베리파이 maria database(mysql) 설치 완료 , 확인 완료
 윈도우에서 라즈베리파이 안 db접속 응용 프로그램 설치 완료, 확인 완료
 외부에서 라즈베리파이 안 db 접속, 조회 완료
 db - quere 테스트 완료
 rest 서버 구축 완료
 django 테스트 완료
 django - db(postreSQL) 연동 완료
 flask-apache2 연동완료
 restapi-flask  연결 성공 
 django-apahce2 연결 성공 
 php-apache2 연결 성공
//시도 중

//오류로 인한 보류
```
 
* flask / django를 사용하지않고 php-web으로 설치하는 방법, 개념
```javascript

웹 브라우저 <-> 웹서버(아파치) <-> php <-> db(mysql)
* 웹브라우저가 웹서버에 요청 가능, 웹서버가 먼저 브라우저에게 요청불가능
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

db-quere 연결 :
https://velog.io/@wimes/node.js-REST-API-%EC%84%9C%EB%B2%84-%EB%A7%8C%EB%93%A4%EA%B8%B0-6.-DB-Sync-yhk4195rhi

웹소켓 통신 : 
http://www.hardcopyworld.com/gnuboard5/bbs/board.php?bo_table=lecture_tip&wr_id=1477
http://www.hardcopyworld.com/ngine/aduino/index.php/archives/3249

라즈베리파이에 mysql-python 모듈 설치 :
https://motolies.com/457
https://yurimkoo.github.io/python/2019/09/14/connect-db-with-python.html



















    






