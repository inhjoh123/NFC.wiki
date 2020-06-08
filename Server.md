### 라즈베리파이에서 서버 다운로드,실행해보기 (nginx)
nginx는 apache2보다 가벼운 점이 있다. 가볍다기에 먼저 해보았다.

* `sudo apt-get update` 
* `sudo apt-get upgrade` 
* `sudo apt-get install nginx ` 
* `sudo service sginx start ` 

* `ifconfig`

 내 아이피 번호(192.168.1.49)를 라즈베리 브라우저에서 접속
Welcome to nginx! 라는 문구가 뜨면서 접속 성공이 보임.
아래 이어서,

* `ip route`

명령어 실행 , 게이트웨이 확인하는것임
내 화면에서 뜬 것은 192.168.1.1 웹에서 접속 할 수 있음.
공유기의 아이디로 모를 뿐 더러 비밀번호도 모르니까..접속 불가! 
apache2로 해보기로 했다,,,

### 라즈베리파이에서 서버 다운로드,실행해보기 (apache2)
나는 apache2가 고통의 연속이라는걸 모르고있었다..ㅜㅜㅜㅜㅜㅜ
순서 : apache2설치 > php7설치 > MariaDB설치 >  phpMyAdmin 설치
설치해본결과 MariaDB나 Mysql이나 비슷해보였다








