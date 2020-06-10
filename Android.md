### 라즈베리파이-앱 소켓통신   


### Win10+React-Native CLI+AndroidStudio   
[개발환경 구축](https://dev-yakuza.github.io/ko/react-native/install-on-windows/)   
## CLI 프로젝트 생성   
* React Native Command Line Interface를 통해 새로운 프로젝트 생성   
`npm install -g react-native-cli`   
`react-native init 프로젝트명`   
* 안드로이드 폰 개발자 모드로 USB디버깅 또는 안드로이드 스튜디오 Emulator를 실행해 놓고 해당 프로젝트 디렉토리에 가서   
`npm run android` 로 프로젝트가 제대로 생성되었는지, 실행되는지 확인   

### Build & Release   
[Publishing to Google Play Store](https://reactnative.dev/docs/signed-apk-android)   
google play store에 publishing하기위해서는 signing 작업이 필요하다.
상기 링크를 참조하여 순서대로 작업하면   
`cd 프로젝트명`   
`cd android`   
`./gradlew bundleRelease`   
실행 시 프로젝트명\android\app\build\outputs\bundle\release   
디렉토리에서 .abb 파일을 확인 할 수 있다.
## .aab => .apks => .apk   
bundletool-all-0.xx.0.jar를 사이트에서 다운로드하고 경로를 기억해 둔다.   
android/app/src/main 디렉토리에 assets폴더가 없다면 생성   
```
`react-native bundle --platform android --dev false --entry-file index.android.js \--bundle-output android/app/src/main/assets/index.android.bundle \--assets-dest android/app/src/main/res/`  
     
`Java -jar "bundletool-all-0.15.0.jar 디렉토리" build-apks --bundle="app-release.aab 디렉토리" --output=적당한파일명.apks --mode=universal`   
```
지정한 디렉토리에 apks파일이 생성되면 이름바꾸기를 이용하여 .zip파일로 만들고   
이를 unzip 하면 .apk파일이 생성된 것을 확인 할 수 있다.   
apk파일을 안드로이드폰에 옮겨 설치하고 실행하여 동작을 확인했다.
  
Cf. 코드를 약간 변경하고 gradlew assembleRelease 명령어 실행시   
프로젝트명\android\app\build\outputs\apk\release 디렉토리에 .apk 파일이 바로 생성된것을 딱 한번 확인해봤다.   
그러나 안드로이드 폰에서 앱 설치 실행시 제대로 동작하지 않아 코드를 보존하지 않았다.   
어떤 조건에서 .apk파일이 바로 생성되는지 assembleRelease도 다시 찾아보고 있다.   
aab 이후 assembleRelease는 에러가 났다. 아마 디렉토리나 파일들 겹치는게 생겨서 그럴수도 있어서   
gradlew clean 필요할 것 같다. 또는 bundletool 방식이 잘못된건지 더 찾아볼 생각이다. 