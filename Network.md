*  **[API란 무엇인가](https://velog.io/@za1013/API-%EC%84%9C%EB%B2%84%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%BC%EA%B9%8C)**  
*  **[REST? RESTful?](https://gmlwjd9405.github.io/2018/09/21/rest-and-restful.html)**  
   
* **[URL? ULI?](https://rekt77.tistory.com/104?category=825845)**
    
***   

* ### Flask REST API Server   
  * flask-apahce 연동을 위한 modwsgi설치   
[mod_wsgi](https://kadak.tistory.com/entry/Flask-on-apache-via-modwsgi)   
apt로 설치할 경우    
https://proni.tistory.com/entry/%F0%9F%90%A7-Ubuntu-wsgi%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-Apache-httpd-%EC%97%B0%EB%8F%99%ED%95%98%EA%B8%B0-Flask   
apache2-dev설치로 apxs 생성하고   
경로 확인 해서  make 에러 해결   
sudo 로 install에러 해결   
sudo make install 로 mod_wsgi.so 생성 확인     
[우분투 httpd.conf 경로찾기](https://webdir.tistory.com/196)   

```
pi@raspberrypi:/etc/apache2 $ ls
apache2.conf    conf-enabled  magic           mods-enabled  sites-available
conf-available  envvars       mods-available  ports.conf    sites-enabled

```       

 * 기본 설정파일로, 다른 배포판에서 httpd.conf를 기본 설정파일로 사용하고 있는데 우분투에서는 apache2.conf를 사용한다.   
   
   
  * **mod_wsgi.so 경로: pi@raspberrypi:/usr/lib/apache2/modules $**   
  * https://blog.d0ngd0nge.xyz/python_flask_install/   
   
   pi@raspberrypi://var $ ls   
backups  cache  lib  local  lock  log  mail  opt  run  spool  swap  tmp  www   
pi@raspberrypi://var $   
   
* [apache2 루트 디렉토리 변경하기](https://zzaps.tistory.com/242)   
 `pi@raspberrypi:/home/pi $ sudo /etc/init.d/apache2 restart   
[ ok ] Restarting apache2 (via systemctl): apache2.service.   
pi@raspberrypi:/home/pi $   
`
   
* apache2 오류가 계속해서 발생해 삭제하고 재설치를 했는데 필요한 .conf 파일이 생성되지 않았다. 
다시 purge로 삭제후 재설치 하고 sudo service apache2 restart
   라즈베리파이 웹브라우저에서 http://localhost에서 Apache2 Debian Default Page가 나오는 것을 확인했다.   
[도움이 된 블로그](https://answerofgod.tistory.com/entry/apache-%EC%98%A4%EB%A5%98)    
* Apahce2 Restart 명령어: sudo /etc/init.d/apache2 restart 혹은 sudo service apache2 restart   

* [curl](https://m.blog.naver.com/PostView.nhn?blogId=wideeyed&logNo=221350638501&proxyReferer=https:%2F%2Fwww.google.com%2F)    
 
* **[flask rest server apache2](https://medium.com/@thishantha17/build-a-simple-python-rest-api-with-apache2-gunicorn-and-flask-on-ubuntu-18-04-c9d47639139b):**    
  * 라즈베리파이 flask rest 서버 열어놓고 윈도우10 cmd에서 curl 명령어로 post 확인   
-> curl -H "Content-Type: application/json" -X POST -d "{\"number\":5}" http://192.168.1.50:5000/getSquare    
-> {"answer":25} 확인
  * insomnia실행해서 my 라즈베리파이 주소:포트/getSquare에 {"number":2} josn post하면 오른쪽 source창에 {"answer":4}확인   

***    

* ###  my 라즈베리파이 flask rest server에서 외부 DB접속
우선,  라즈베리파이에 mysql을 설치하려고 한다.   
`sudo apt-get install mysql-server mysql-client`   
mysql- 패키지를 사용할 수 없고, mariadb-패키지가 대체한다고 오류메세지가 떴다.   
그래서, 일단    `sudo apt-get update`를 실행 한후    `apt-cache search maridb` mariadb패키지를 확인했다.   
`sudo apt-get install mariadb-server mariadb-client` 를 실행했더니...   
전에도 문제가 되었던 libapache2-mod-wsgi-py3 sub-process에러가 발생했다.   
이것이 완전 삭제가 안된것인지, 완전 설치가 안된것인지 알수가 없었다..    
그래서 일단 `sudo apt-get install libapache2-mod-wsgi-py3`를 실행해 보니 여전히 같은오류가 떴다.   
이번에는 `sudo apt-get install libapache2-mod-wsgi`를 실행해보니 libapache2-mod-wsgi-py3 이건 지우고 다시 설치한다고 했다.   그러다가 또 같은오류가 났다.    
dpkg 에러를 해결하기 위해 `sudo apt install -f`, `sudo dpgk --configure -a` 실행했더니 여전히 libapache2-mod-wsgi subprocess 에러가 발생했다. ...   
/var/lib/dpkg/info 디렉토리에서 `sudo rm libapache2-mod-wsgi.prerm`을 실행하고   
`sudo apt-get purge apache2-data`를 실행했다. 지워지긴 했으나 dpkg에러는 여전했다. 그래서 /var/www디렉토리에 가서    
`sudo apt-get purge apache2-data`를 실행했더니 아무에러없이 완전삭제 된듯 하다.    
    ~디렉토리로 돌아와서 `sudo apt-get install mariadb-server mariadb-client`를 실행해보니 아무에러 없이 already 최신버전으로 잘 있단다..설치와 상관없는 에러였던것인가. 아무튼 아무 에러 없는 것이 좋은거겠지...         
`mysql -V` 대문자V다.     
`pi@raspberrypi:~ $ mysql -V
mysql  Ver 15.1 Distrib 10.3.22-MariaDB, for debian-linux-gnueabihf (armv8l) using readline 5.2`   
버전확인이 되는것으로 보아 잘 설치된듯하다.    
apache2 다시 설치하고 디폴트 페이지도 확인했다.    
   
**_지금까지 FLASK REST server 잘 돌고 있고, 외부접속도 잘 된다. Mysql 설치 됐고, apache2 설치된 상태다._**    
   
/var/lib/dpkg/info에 가서 libapache2-mod-wsgi파일들을 확인해보니     
libapache2-mod-wsgi-py3.list   
libapache2-mod-wsgi-py3.postrm   
libapache2-mod-wsgi.conffiles   
libapache2-mod-wsgi.list   
libapache2-mod-wsgi.md5sums   
libapache2-mod-wsgi.postinst   
libapache2-mod-wsgi.postrm   
들이 있는데 다시 다 지우고 설치할지 고민해봐야겠다. RESTserver와 apache2를 연동하려면 mod-wsgi가 필요하다고 해서 설치하던중 중간에 문제가 생겨서 잠시 멈춘상태였다. 또 gunicorn도 중간에 에러가 발생했다. 아직 해결하지 못했다.   
   
* **[Flask REST API SQLAlchemy mariaDB](https://stackoverflow.com/questions/16903646/mysql-mariadb-connection-error-with-sqlalchemy)**   




***
   
* ### 파이썬 flask 설치 및 접속 테스트   
   $python --version   파이썬 버전 확인하고

파이썬 2에서는 virtualenv라는 외부 패키지를 사용해서 가상 환경을 구성했었는데, 파이썬 3.3 부터는 venv 모듈이 내장되기 때문에 별도 패키지 설치없이 파이썬만 설치되어 있으면 바로 가상 환경 구성 가능
   
* 가상환경
````cd 생성한 프로젝트 디렉터리
$python3 -m venv .venv
$ls -al
.venv 확인하고
$ . .venv/bin/activate
(.venv) pi@raspberrypi:~/flask0610 $    
````  
(.venv) 가상환경이 구성된것이다.   

* flask install 
````
$pip3 install flask
(.venv) pi@raspberrypi:~/flask0610 $ flask --version
Python 3.7.3
Flask 1.1.2
Werkzeug 1.0.1
````   
확인 
  
````from flask import Flask
app = Flask(__name__)

@app.route('/')
def index():
        return 'Hello world'

if __name__ == '__main__':
        app.run(debug=True, host='0.0.0.0')
````   
라즈베리파이 ip주소:5000으로 Hello World 출력이 잘 되는지 확인    

***
* ### my 라즈베리파이에서 같은 네트워크 다른 라즈베리파이에 구축된 db서버에 접속해서 데이터 조회가능   
````(.venv) pi@raspberrypi:~/flask0610 $ pip3 install PyMySQL
$python3
 pip3 install PyMySQL
Looking in indexes: https://pypi.org/simple, https://www.piwheels.org/simple
Collecting PyMySQL
  Downloading https://files.pythonhosted.org/packages/ed/39/15045ae46f2a123019aa968dfcba0396c161c20f855f11dea6796bcaae95/PyMySQL-0.9.3-py2.py3-none-any.whl (47kB)
    100% |████████████████████████████████| 51kB 195kB/s
Installing collected packages: PyMySQL
Successfully installed PyMySQL-0.9.3

(.venv) pi@raspberrypi:~/flask0610 $ python3
Python 3.7.3 (default, Dec 20 2019, 18:57:59)
[GCC 8.3.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import pymysql
>>>
>>> db = pymysql.connect(host='192.168.1.48', port=3306, user='suhyun', passwd='000000', db='test', charset='utf8')
>>> db
<pymysql.connections.Connection object at 0x7644ced0>

>>> cursor = db.cursor()
>>> sql="select * from test.person"
>>> cursor.execute(sql)
1
>>> result = cursor.fetchall()
>>> db.close()
>>> print(result)
((1, ' 수현 ', 26),)
>>>
````
Cf.
* [라즈베리파이-앱](https://m.blog.naver.com/PostView.nhn?blogId=cosmosjs&logNo=221339215946&proxyReferer=https:%2F%2Fwww.google.com%2F)   
* [Port forwarding 이란](https://ko.wizcase.com/blog/%ED%8F%AC%ED%8A%B8-%ED%8F%AC%EC%9B%8C%EB%94%A9-%EC%A0%95%EC%9D%98-%EA%B8%B0%EB%8A%A5/)   
* [라즈베리파이 포트포워딩](https://seolin.tistory.com/101?category=762766)    
* [Android 로 Raspberry Pi 제어하기](https://namdroid.tistory.com/11)   
* [라즈베리파이 MariaDB](https://blog.naver.com/PostView.nhn?blogId=simjk98&logNo=221229266764&redirect=Dlog&widgetTypeCall=true&directAccess=false)    
* [라즈베리파이 REST API](https://arsviator.blogspot.com/2019/12/rest-api-use-rest-api-in-raspberry-pi.html)