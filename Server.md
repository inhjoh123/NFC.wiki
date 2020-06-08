### 라즈베리파이에서 서버 다운로드, 열기 (nginx, apache2) 
nginx는 apache2보다 가벼운 점이 있다. 가볍다기에 먼저 해보았다.

* `sudo apt-get update` 
* `sudo apt-get upgrade` 
* `sudo apt-get install nginx ` 
* `sudo service sginx start ` 

* `ifconfig`
***

 내 아이피 번호(192.168.1.49)를 라즈베리 브라우저에서 접속
Welcome to nginx! 라는 문구가 뜨면서 접속 성공이 보임.
아래 이어서,

### 포트포워딩
* `ip route`
***

명령어 실행 , 게이트웨이 확인하는것임
내 화면에서 뜬 것은 192.168.1.1 웹에서 접속 할 수 있음.
접속하면 사용자 아이디와 패스워드를 치라고하는데 사용자 아이디는
공유기 번호이고, 패스워드는 최초 패스워드로 안되어있을 것 같지만.. admin 으로 해봤는데 역시는 역시..깔깔깔 공유기의 아이디로 모를 뿐 더러 비밀번호도 모르니까..접속 불가! 
apache2로 해보기로 했다,,,





