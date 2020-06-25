# 프로젝트 스마트폰 어플리케이션 진행상황
- <a href="https://github.com/inhjoh123/NFC/blob/master/ProjectApplicationV1/ProjectV1.md">Version 1: 기본화면구성, 서버통신 구현</a>
 
 # 개발환경 세팅

### 1. 리액트 네이티브 NFC 모듈 사용법
 - https://velog.io/@max9106/React-Native-NFC-%EC%82%AC%EC%9A%A9
 - https://coding-dahee.tistory.com/127
 - https://developer.aliyun.com/mirror/npm/package/react-native-rfid-nfc-scanner
 - https://github.com/whitedogg13/react-native-nfc-manager#readme <br/>
 (react-native-nfc-manager) 공식 깃헙 Readme (이게 제일 나은듯)


### 2. 안드로이드 메니피스트 하드웨어 사용권한 설정
 (uses-permission  vs  uses-feature 비교)<br/>
 https://m.blog.naver.com/PostView.nhn?blogId=zoomen1004&logNo=220040951041&proxyReferer=https:%2F%2Fwww.google.com%2F

### 3. 싱글쓰레드 인 자바스크립트에 필수적인 비동기 구현과 비동기 응답에 대한 처리
(setTimeout -> callback -> promise -> async, await)<br/>
https://blueshw.github.io/2018/02/27/async-await/

### 4. Uable to load script 에러 발생시
https://dlevelb.tistory.com/1142

### 5. cli로 프로젝트 시작시 apk 빌드 방법
 https://webisfree.com/2018-09-17/react-native-standalone-%EB%B0%A9%EB%B2%95%EC%9C%BC%EB%A1%9C-apk-%EB%A7%8C%EB%93%A4%EA%B8%B0

### 6. cli로 프로젝트 작업시, 스마트폰 디바이스에서 직접 테스트 하는 방법
https://m.blog.naver.com/PostView.nhn?blogId=sejin7307&logNo=220653591304&proxyReferer=https:%2F%2Fwww.google.com%2F

# NFC 모듈 및 사용법


### 1. import

```javascript 
    //기본리액트
	import React from 'react' 				    
    
    //리액트중 리액트 네이티브환경 View 구성에 필요한 모듈
	import { View, Text, TouchableOpacity } from 'react-native'
    
    //nfc 실행에 필요한 라이브러리 
	import NfcManager, {Ndef, ByteParser, NfcTech, NfcEvents} 
				   from 'react-native-nfc-manager'; 
```
### 2. NFC 관련 객체

<b> NFC Tag Object > NDEF Message > 복수의 NDEF Record(paylord 타입 지정) <-> byte[] <-> String </b>

	디바이스에서 인식한 NFC 태그를 인식했을 경우, NFC Tag Object 라는 객체에 관련정보를 저장한다.
	해당 Tag 객체 내부에는 NDEF Message가 들어있다.

	NDEF Message에는 NDEF포맷으로 작성된 데이트 그룹이 존재하는데, 이것을 NDEF Record 라고 한다.

	NDEF Record는 NDEF라는 포맷으로 작성되어 있고, paylord라는 타입분류체계가 있다.
	
	이 형태로 NFC 장치를 통해 다른기기와 정보를 주고 받는다.

	해당정보를 프로그래밍에서 사용하기 위해선 byte[] (바이트 배열) 타입으로 변환을 해주어야하고,
	
	이를 다시 String으로 변환가능 하다.


``` javascript
	nfc tag object
	//getLaunchTagEvent or registerTagEvent 두 메서드에 의해 해당 객체에 대한 정보를 불러올 수 있다.	

	let {uri} = NdefParser.parseUri(ndef);
    	// "http://sslqld..." <- Ndef (uri는 mime라는 웹상에서 사용하는 데이터 타입분류이다.)


 	let text = NdefParser.parseText(ndef);
  	//"a3d2311...e4"   <- ndef
	

	//byte[]를 string으로 바꾸는 메서드.
    	let str = ByteParser.byteToString(result);
  	//string : "a3d...e4" <- byte[] : [1011 0101,0010 1011,0011 0101, ...] 
```

### 3. 모듈 설명

	NfcManager : 디폴트 
	Ndef : NDEF 포맷으로 encode, decode 하는 유틸리티를 포함한 모듈
	ByteParser : NDEF 포맷을 byte[] 형태로 바꿈(Mifare 에 사용. 안해도됨.)
	NfcTech : requestTechnology메서드로 호출하여 사용가능한 여러가지 특별한 기능들.
            		(하드웨어 종속적이다.)


#### 1) NfcManager API
초기화 사용시 사용하는 메서드
```javascript

	//모듈 초기화
	NfcManager.start() 
	NfcManager.isSupported( |"tech")
    	// 하드웨어 자체에서 NFC기능 혹은 NfcTech(NFC 응용 기술)항목 
    	//중에서 사용할 특정기능을 지원하는지 묻고 (promise객체)로 알려준다

	NfcManager.isEnabled()
	//지금 NFC기능 켜놨는지 확인
```

```
NfcManager.goToNfcSetting() NFC 설정창으로 이동

NfcManager.getLaunchTagEvent() 
			    
```
<p>
스마트폰에 NFC Tag를 인식하면, 이 어플이 실행되도록 해놓았을 경우에 어플실행을 촉발시킨<br/> NFC 태그에 대한 정보가 담긴 <b>Nfc tag object</b>를 반환.
</p>
<p>                         
  만약 어플을 직정 실행시킨 상태에서 해당 메서드가 실행된 경우라면, null 반환한다.
 다음은 NFC 태그 이벤트를 인식하여 특정 기능을 수행하고, 결과적으로 NFC tag object를 반환하는 메서드이다.
</p>
<p>
 해당 메서드를 사용해야 NFC태그가 인식되었을 경우 특정 기능을 수행할 수 있고, unregister... 메서드를 사용하여 리스너를 해제해야 한다.
</p>

```javascript
	//더이상 사용하지 않음
	NfcManager.registerTagEvent(listener => {}, /*[ios only 설정]*/)


	//-> 이메서드를 실행하는 것으로 바뀌었다.
	NfcManager.setEventListener(NfcEvents.DiscoverTag/*이벤트의 종류*/, listener =>{})
	//NFC tag 를 인식하면 특정 메서드가 실행되도록 이벤트 리스너 등록.

	
	//리스너 해제
	NfcManager.unregisterTargetEvent() 
```


``` javascript
	NfcManager.requestNdefWrite(byte[],options)
	//옵션 지정할땐 json으로 {format:true, formatReadOnly:false} 사용한다.	
	
	NfcManager.cancelNdefWrite()
	//ndef 작성 취소.

```
<p>
반드시 <b>registerTagEvent</b>로 리스너가 등록된 상태에서 사용해야 한다.
Tag가 discovered 되었을 때, 발견된 NFC 태그로 byte배열을 작성하여 넘기는 메서드
</p>
<p>
cancleNdefWrite메서드는 nfc 태그를 인식한 시점에 request로 등록된 write 작업이
실행되는 것이기 때문에 , 대기중인상태에서 취소가능.
</p>
<p>
NfcManager.onStateChange(콜백함수) : NFC를 켜있거나 꺼있거나 키는중이거나 끄는중인지 등의 상태변화를 감지할 경우에 사용하는 메서드이다.
Return 값으로 event가 넘어가고, 
</p>

```javascript
	NfcManager.onStateChanged(
	event => {
        	if (event.state === 'on') {
            	// do whatever you want
        	} else if (event.state === 'off') {
            	// do whatever you want
        	} else if (event.state === 'turning_on') {
            	// do whatever you want
        	} else if (event.state === 'turning_off') {
            	// do whatever you want
        	}
   	 }
	).then(sub=>{this._stateChangedSub = sub;})
	.catch(err=>{console.log(err)});
```


```javascript
	//import {NfcTech}from "r-n-n-manager"
	//NfcTech에 기술명 저장.

	NfcManager.requestTechnology("기술명")

	//요청했던 기술 요청을 취소한다.
	NfcManager.cancelTechnologyRequest()

	//bytes를  Android Beam으로 다른 기기로 전송가능한 상태가 된다.
	//NfcManager.setNdefPushMessage(bytes)

	//모듈 종료
	NfcManager.stop() 
```



#### 2) Ndef API

Ndef.encodeMessage 사용하여 bytes[]로 만들고, 이것을 <br/>
NfcManager.requestNdefWrite() 를통해 전송가능하게 된다.

```javascript
	//import { Ndef } from "react-native-nfc-manager"

	let bytes = Ndef.encodeMessage([
		Ndef.textRecord("hello, world"),
		Ndef.uriRecord("http://google.com"),
	]);

	//Ndef 포맷으로 작성된 byte형태의 데이터를 WriteReques에 등록한다.
	//이후 Discovered된 NFC 태그에 해당 데이터를 write한다.
	NfcManager.requestNdefWrite(bytes);
```

만약 스마트폰이 전송을 받은 쪽이라면
매핑함수를 지정하여, map( )를 통해 원하는 데이터를 변환한다.


```javascript
	//setEventListener등의 메서드에 등록할 이벤트 핸들러를 지정한다.
		  		//태그 메서드를 입력으로 받는다
_onTagDiscovered = tag => {

    console.log('Tag Discovered', tag);	//발견한 태그의 정보를 로그로 출력

    this.setState({tag});    //state에 tag자체를 기록.
			     //tag에는 ndefmessage를 포함한 다양한 정보가 포함.
    
    //if문 내부에서 작업을 하는거라 내부에서 선언하면 결과가 {}블록 밖에선 유지가 안됨.
    //그래서 외부에서 미리선언
    let parsed = null;
    
    if (tag.ndefMessage && tag.ndefMessage.length > 0) {
	// tag의 ndefMessage 속성은 NdefRecords이 배열을 이루어 구성되어 있다.
        // and we can iterate through each NdefRecord, decode its payload 
        // according to its TNF & type
        const ndefRecords = tag.ndefMessage;

	//갑자기 함수를 정의
        function decodeNdefRecord(record) {
	    
	    //record가 특정 타입이 맞는지를 확인하는 메서드
            if (Ndef.isType(record, Ndef.TNF_WELL_KNOWN, Ndef.RTD_TEXT)) {
		//Text 포맷이냐?
                return ['text', Ndef.text.decodePayload(record.payload)];
	
            } else if (Ndef.isType(record, Ndef.TNF_WELL_KNOWN, Ndef.RTD_URI)) {
        	//URI 포맷이냐?
	        return ['uri', Ndef.uri.decodePayload(record.payload)];
            }
		//기타
            return ['unknown', '---']
        }
	//message를 어떻게 맵핑해서 다룰지를 지정된 함수로 하여 실행.
        parsed = ndefRecords.map(decodeNdefRecord);
    }
    //결과를 state에 저장. 아마도 json 형태(확인필요)
    this.setState({parsed});
}
```

# 프로젝트에 적용하기.
: 프로젝트에서 NFC는 다음과 같이 사용된다.

	1. 어플에서 홈서버로 NFC 인증키를 요청한다.
	2. 네트워크를 통해 전달 받은 인증키를 string형태로 저장한다.
	3. string을 Ndef포맷의 byte[] 로 전환환다.
	4. 전환한 byte[]를 requestNdefWrite(bytes) 메서드를 사용하여
	  다른 NFC태그와 접촉시에 Write할 수 있게 등록한다.
	5. 현관문(아두이노)의 NFC태그와 스마트폰의 NFC가 접촉시에,
	  현관문으로 NDEF 데이터를 전송한다.
	6. 아두이노상에서 전달받은 NDEF Message를 맵핑함수를 사용하여
	저장한다.
	7. 저장된 key값을 블루투스 직렬통신을 이용하여 홈서버에 해당 키값이
	유효한지 확인한다.

	8. 유효하면 문을 여는 파라미터값을, 유효하지 않으면 열지 않는 파라미터 값을 전달.
	9. 해당 파라미터에 의해 문의 개폐동작과, 스크린상에 문의 개폐유무
           (인증 성공/실패 유무) 를 출력한다.

### 5.
- 테스트 상황
#### <a href="https://github.com/inhjoh123/NFC/blob/master/Nfc%20module%20test/0610.md">테스트 1(06/10)</a>
       Ndef 포맷의 Message로 변환하는것 까진 완료.
       하지만 requestNdefWrite()메서드를  사용해보지 않아서 제대로 작성된건진 확인 안됨.
       모듈오면 테스트

#### <a href="https://github.com/inhjoh123/NFC/blob/master/Nfc%20module%20test/Rest.md">테스트 2(06/11)</a>
       Axios 모듈을 사용하여 상용 REST 서버로부터 json 데이터를 파싱하는 테스트 진행 완료.
       실제 동작을 확인하기 위해선, 프로젝트에서 직접 flask로 Rest서버를
       구축하여 데이터 파싱을 테스트 해봐야 한다. 

- 이후에 할 것
	1번은 Rest서버 구축후 어플과 테스트
	6~7번까진 NFC 모듈이 와야 아두이노로 테스트 가능.
	그냥 간단하게 BT를 통해 홈서버와 데이터를 주고받는것 테스트

### 6. 출처 : <a href="https://github.com/whitedogg13/react-native-nfc-manager/commit/560abfcc858aeb59d381f977cc31f60163dcbc2c">react-native-nfc-manager 공식 github </a>

