### 라즈베리파이에서 서버 다운로드,실행해보기 (nginx)
nginx는 apache2보다 가벼운 점이 있다. 가볍다기에 먼저 해보았다.

* `sudo apt-get update` 
* `sudo apt-get upgrade` 
* `sudo apt-get install nginx ` 
* `sudo service sginx start ` 

* `ifconfig`

 내 아이피 번호(192.168.1.49)를 라즈베리 브라우저에서 접속
Welcome to nginx! 라는 문구가 뜨면서 접속 성공이 보임.


* `ip route`

명령어 실행 , 게이트웨이 확인하는것임
내 화면에서 뜬 것은 192.168.1.1 웹에서 접속 할 수 있음.
공유기의 아이디로 모를 뿐 더러 비밀번호도 모르니까..접속 불가! 
apache2로 해보기로 했다,,,

### 라즈베리파이에서 서버 다운로드,실행해보기 (apache2)
설렜다. 새로운것을 인스톨한다는것에 ^^

순서 : apache2설치 > php7설치 > MariaDB설치 >  phpMyAdmin 설치

설치해본결과 MariaDB나 Mysql이나 비슷해보였다

* `sudo apt-get install apache2 php php-gd mariadb-client-10.0 mariadb-server-10.0 php-mysql phpmyadmin`

확인을 눌러준다. 다시 블라블라

비밀번호는 본인이 설정

라즈베리 브라우저에서 http::/ip주소 or http://localhost 하면 apache2 Debian Dafault Page 라고 나온다. apache2연결 성공!

* `sudo nano /var/www/html/phpinfo.php`

뒤에 붙는 파일이름은 상관없고, 형식만 php로 끝나면 됨.
실행한 다음 화면 안에 아래와 같은 글을 쓰고 저장!

***

*  `<?php`
*       `phpinfo();`
*  `?>`

***
완료한 다음 브라우저창에 http://ip주소/phpinfo.php를 검색

하지만......파일이열렸다 엥??? 잘못된것을 알았다.

php 버전 확인
* `php -v`

아까 php7을 받았으니 php7.3.~~머시기머시기가 나온다.

오류가 나서 다시 apache2 삭제.... 그냥삭제로는 안사라ㅈㅣ니 오나전히 지워줘야함

* `sudo service apache2 stop`

* `sudo apt-get remove apache2`

* `sudo apt-get autoremove --purge`

다 지웠다 하지만 whereis apacheg2하면..^^...

* `whereis apache2`

경로가 나온ㄷ.ㅏ.....왜 ㅇ...왜안지워진거야!!!!경로를 찾아가서 지우준다...

* `sudo rm -rf /etc~ (경로) / apache2` 

내 apache2의 경우에는 아주..여러곳에 꼭꼭 숨어있었ㅇ...^^.....

다시 인스톨했지만 오류가 나고 apache2를 세네번지웠다.

계속 오류가 발생한 이유를 찾아보니 새 저장소(아마 php7을 말하는 듯)최신 설치 정보가 저장되어있지 않아 저장해주어야한다. 

가져온 정보를 사용하기위해 인증서를 추가해주려고하는데 keyserver가 없다고 나왔다.

apache2를 실행할 때에도 자꾸 패스워드 오류가 나서 접속을 할 수가 없었기에, keyserver를 생성해주려고한다.

### keyserver 생성 / OPENSSL

보안을 위해 적용할건데 SSL을 적용하면 브라우저에게 http가 아닌 https로 접속 할 수 있게 된다. 
1. OpenSSL 설치

* `sudo openssl version`

openssl 버전을 확인해준다. Openssl 1.1.1d 일 월 년도가 나온다.

버전이 없다면 아래의 명령어로 설치해준다.

* `sudo apt-get install opensll` 

2. 개인키 생성

* `sudo openssl genrsa -des3 -out server.key 2048`
***
generating Rsa private key, 2048 bit long modulus

............++  
***
이런식으로 나온다. 쭉 내려오다가 `Enter pass phrase for server.key` 라고 나오는데 여기에 내가 입력하고 싶은 비밀번호를 입력한 후, 그 아래에도 동일하게 입력해주면된다.

3. CSR(인증요청서) 생성

* `sudo openssl req -new -days 365 -key server.key -out server.csr`

실행한 다음 자신이 위에서 만들었던 비밀번호 입력. 그 후, 각종 정보를 입력하는 부분이 나오는데 여기에 자신의 경우에 맞게 적절히 입력하면 된다. 추가로 정보를 입력하는 부분이 나오는데 엔터로 스킵~

4. 개인키 패스워드 제거

위에서 말했던것처럼 apache2를 실행할 때마다 패스워드를 물어본다. 편의를 위해 개인키 패스워드 제거를 한다. 제거하더라도 SSL엔 문제가 음슴

* `sudo cp server.key server.key.origin` 기존 개인키 복사

*`sudo openssl rsa -in server.key.origin -out server.key` 기존 패스워드 제거

실행한 후 패스워드 입력, 패스워드가 제거되면 `wtiting RSA key` 라고 나타난다.

5. 인증서 생성

개인키와 인증 요청서를 가지고 인증서 생성

* `sudo openssl x509 -req -days 365 -in server.csr -signkey server.key -out server.crt`

실생하면 `signature ok`라고 뜨면서 `subject`와 `Address`정보가 출력되고, 마지막줄에 `Getting Private key` 라고 나온다.  그 이후엔 아무것도 나오면안됨..뭔가 더 출력된다면 .....마음의 준비하셔야..

6. 생성된 인증서 확인하기

*`ls -l server*` 

실행하면 `server.csr`, `server.key`, `server.key.origin` 이 나옴.....슬프게도안나온다면....다시해야하는데 이 부분을 다시하는걸 못찾았다 왜냐하면..나는 저기위에서 인증서 생성을 잘못했ㄱㅣ때문에..헿.......이때부터 멘탈바사삭됨 ㅎㅎ

잘 넘어갔다 생각하고..
*`cat server.key | head -3` 개인키 확인
*`cat server.crt | head -3` 인증서 확인

*----BEGIN RSA PRIVATE KEY--- 나옴.

여기까지했다면 박수 짝짝. 난 생성을 잘못해서 key가 두개뜸...ㅜㅜㅜㅜㅜ

### 아파치에 SSL 적용
1. SSL 디렉토리 생성 및 인증서 복사

관리의 편의를 위해 인증서 모아둘 디렉토리 생성!

*`sudo mkdir /etc/apache2/ssl`

디렉토리로 인증서 복사

*`sudo cp server.crt /etc/apache2/ssl/server.crt`
*`sudo cp server.csr /etc/apache2/ssl/server.csr`
*`sudo cp server.key /etc/apache2/ssl/server.key`

2. SSL 모듈 활성

*`sudo a2enmod ssl`


`considering dependency setenvif for ssl:` ~~ `service apache2 restart`

이때 apache2를 다시 실행하라는 말이 나오는데 일단 무시!

3. /etc/apache2/ports.conf 파일 수정

*`sudo nano /etc/apache2/ports.conf`
내용추가

***
* `<ifModule mod_guntls.c>`
*       `Listen 443`
* `</IfModule>`
* 이러한 모듈들 마지막 줄에

* 이것추가
* `<IfModule mod_ssl.c>`
*     `Listen 443`
* `</IfModule>`
***

4.default-ssl.conf 파일 복사

default-ssl.conf 파일을 복사해서 board-ssl.conf로 이름을 변경했다. 복사한 파일명은 본인이 알기 쉽게 정하면 된다.

5. 복사한 파일 수정
위에서 복사한 파일 수정

*`sudo nano /etc/apache2/sites-available/board-ssl.conf`

편집기로 들어간 후.
***
*`SSLEngine On` 주석 제거

*`SSLOptions +FakeBasicAuth +ExportCertData +StrictRequire` 주석 제거
***

***
*`SSLCertificateFile /etc/apache2/ssl/server.crt` ---SSL 파일을 복사한 디렉토리로 수정 --> 

`/etc/apache2/ssl/server.crt`

*`SSLCertificateKeyFile /etc/apache2/ssl/server.key`  ---SSL 파일을 복사한 디렉토리로 수정 -->

`/etc/apache2/ssl/server.key`
***

6.board-ssl 활성화

*`sudo a2ensite board-ssl` 

7.방화벽 설정

*`sudo ufw allow 443/tcp` 443이라는것은 내가 지정한 포트. 다른포트로 지정해도됨.


우선은 여기까지하고 내일 더 하기로함..서버가 한번에 안될줄은 알앗는데 이정도일줄은..ㅜㅜ













    






