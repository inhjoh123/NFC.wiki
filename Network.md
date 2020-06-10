* ### 파이썬 flask 설치 및 접속 테스트   
   $python --version

파이썬 2에서는 virtualenv라는 외부 패키지를 사용해서 가상 환경을 구성했었는데, 파이썬 3.3 부터는 venv 모듈이 내장되기 때문에 별도 패키지 설치없이 파이썬만 설치되어 있으면 바로 가상 환경 구성이 가능하게 되었습니다.

cd 생성한 프로젝트 디렉터리
$python -m venv .venv
$ ls 
.venv

$python3 -m venv .venv
$ls -al

$ . .venv/bin/activate

(.venv) pi@raspberrypi:~/flask0610 $
$pip3 install flask
(.venv) pi@raspberrypi:~/flask0610 $ flask --version
Python 3.7.3
Flask 1.1.2
Werkzeug 1.0.1


from flask import Flask
app = Flask(__name__)

@app.route('/')
def index():
        return 'Hello world'

if __name__ == '__main__':
        app.run(debug=True, host='0.0.0.0')   

[결과](http://192.168.1.50:5000/)

* ### 파이썬 Rest Server   


***

* [유용한](https://m.blog.naver.com/PostView.nhn?blogId=cosmosjs&logNo=221339215946&proxyReferer=https:%2F%2Fwww.google.com%2F)
* Port forwarding:   
[정의 & 기능](https://ko.wizcase.com/blog/%ED%8F%AC%ED%8A%B8-%ED%8F%AC%EC%9B%8C%EB%94%A9-%EC%A0%95%EC%9D%98-%EA%B8%B0%EB%8A%A5/)   
[라즈베리파이 포트포워딩](https://seolin.tistory.com/101?category=762766)   
   
* [Android 로 Raspberry Pi 제어하기](https://namdroid.tistory.com/11)   
* [라즈베리파이 MariaDB](https://blog.naver.com/PostView.nhn?blogId=simjk98&logNo=221229266764&redirect=Dlog&widgetTypeCall=true&directAccess=false) 