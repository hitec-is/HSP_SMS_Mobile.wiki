# Hwasin APK Upload Page

## Table of content

- [Dev Setup](#dev-setup)
- [Command](#command)
- [Packages](#packages)
- [Architecture](#architecture)
    - [Base Architecture](#base-architecture)
    - [Project Architecture](#project-architecture)

## Dev Setup
<a href="https://github.com/hitec-is/HSP_SMS_Mobile/wiki/Flutter#installation">🦤 Flutter & Dart</a> 문서 참고

## Command
<a href="https://github.com/hitec-is/HSP_SMS_Mobile/wiki/Flutter#commands">🦤 Flutter & Dart</a> 문서 참고

## Packages
<a href="https://github.com/hitec-is/HSP_SMS_Mobile/wiki/Flutter#packages">🦤 Flutter & Dart</a> 문서 참고

## Architecture

### Base Architecture
<a href="https://github.com/hitec-is/HSP_SMS_Mobile/wiki/Flutter-Architecture">💻 Frontend Architecture</a> 문서 참고

### Project Architecture

```
📦lib
 ┣ 📂core
 ┃ ┣ 📂config            : configuration 관련 로직
 ┃ ┣ 📂constant          : 공통적으로 사용되는 String, Theme, parameter 모음
 ┃ ┣ 📂error             : 에러 상황 모음
 ┃ ┣ 📂extensions        : 확장 기능 모음
 ┃ ┣ 📂gen               : assets 파일을 객체로 사용하기 위해 패키지가 자동 생성한 폴더
 ┃ ┣ 📂network           : 네트워크 연결 관련
 ┃ ┣ 📂routes            : 이동할 수 있는 라우팅 정의 및 가드 설정
 ┃ ┗ 📂widgets           : 공통 사용되는 위젯
 ┃   ┗ 📜app_widget.dart : 프로그램 config 정의
 ┣ 📂features            : feature 별로 domain을 묶어 관리
 ┃ ┣ 📂auth              : 사용자 인증 관련 feature
 ┃ ┃ ┣ 📂application     : application layer. User의 Input을 받아 다른 layer로 전달
 ┃ ┃ ┣ 📂domain          : domain layer
 ┃ ┃ ┃ ┣ 📂entity        : feature 핵심 객체 선언
 ┃ ┃ ┃ ┗ 📂repository    : infrastructure layer에서 사용할 repository interface 제공
 ┃ ┃ ┣ 📂infrastructure  : infrastructure layer
 ┃ ┃ ┃ ┣ 📂datasource    : 원천 데이터 소스로부터 데이터 받아오는 로직 제공
 ┃ ┃ ┃ ┣ 📂model         : datasource로 부터 받은 데이터를 변환하여 가지고 있는 객체 선언
 ┃ ┃ ┃ ┗ 📂repository    : datasource로 받아온 데이터를 다른 layer로 전달
 ┃ ┃ ┣ 📂presentation    : presentation layer. 사용자가 보는 화면 정의
 ┃ ┃ ┃ ┣ 📂screen        : presentation layer 에서 가장 큰 단위의 화면
 ┃ ┃ ┃ ┣ 📂page          : screen 아래 단위의 화면
 ┃ ┃ ┃ ┗ 📂widget        : auth feature에서 사용되는 단위 widget 모음
 ┃ ┃ ┗ 📂shared          : BLoC, Dependency Injection 을 위한 provider 정의
 ┃ ┣ 📂home              : 메인 선택화면 관련 feature. 특별한 로직이 필요 없어 화면만 존재
 ┃ ┃ ┗ 📂presentation    : presentation layer. 사용자가 보는 화면 정의
 ┃ ┃   ┣ 📂page          : presentation layer 에서 가장 큰 단위의 화면
 ┃ ┃   ┣ 📂screen        : screen 아래 단위의 화면
 ┃ ┃   ┗ 📂widget        : home feature에서 사용되는 단위 widget 모음
 ┃ ┗ 📂upload            : 업로드 관련 feature
 ┃   ┣ 📂application     : application layer. 다른 계층으로 명령 전달
 ┃   ┣ 📂domain          : domain layer
 ┃   ┃ ┣ 📂entity        : feature 핵심 객체 선언
 ┃   ┃ ┗ 📂repository    : infrastructure layer에서 사용할 repository interface 제공
 ┃   ┣ 📂infrastructure  : infrastructure layer
 ┃   ┃ ┣ 📂datasource    : datasource로부터 데이터 받아오는 로직 제공
 ┃   ┃ ┃ ┗ 📂remote      : datasource가 remote 일때 사용하는 로직
 ┃   ┃ ┣ 📂model         : DTO 정의
 ┃   ┃ ┗ 📂repository    : datasource로 받아온 데이터를 다른 layer로 전달
 ┃   ┣ 📂presentation    : presentation layer. 사용자가 보는 화면 정의
 ┃   ┃ ┣ 📂page          : presentation layer 에서 가장 큰 단위의 화면
 ┃   ┃ ┣ 📂screen        : screen 아래 단위의 화면
 ┃   ┃ ┗ 📂widget        : upload feature에서 사용되는 단위 widget 모음
 ┃   ┗ 📂shared          : BLoC, Dependency Injection 을 위한 provider 정의
 ┣ 📜main.dart           : entry point
 ┗ 📜provider.dart       : 공통 provider 정의
```

