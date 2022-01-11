# Flutter Project Architecture

flutter frontend 의 architecture에 대한 간략한 내용을 다룸  
단, 여기서 frontend는 mobile, web을 모두를 통칭하여 의미함

## Table of content
- [Basic Principle](#basic-principle)

## Basic Principle
- Flutter version은 ./pubspec.yaml 파일 최상단 주석을 확인한다
- ./lib 아래의 directory는 각각의 feature directory 로 구분한다. 다만 시스템 전반에서 사용되는 기능은 ./lib/core 안에 보관한다
   + ex) ./lib/auth: 로그인 및 로그아웃 기능, ./lib/check: 안전검사 기능
- feature directory는 계층에 맞게 나눠 각각 **domain**, **infrastructure**, **application**, **presentation** 로 구분 짓는다

<p align="center">
    <img src="https://github.com/hitec-is/HSP_SMS_Mobile/blob/master/web/images/flutter_architecture.png" width="450">
</p>

1. domain
    - 앱의 실질적인 데이터가 구현되는 곳
    - (Clean Architecture 원칙 상) 비즈니스 로직 핵심이 들어가는 부분
    - 실제 Mobile Application 에서는 비즈니스 로직 처리 보다는 Backend에서 비즈니스 로직이 처리된 데이터를 받는 경우가 다수이기 때문에 해당 feature에서 사용되어야 할 entity 를 담는 것이 대부분
    - 어떠한 계층에도 종속되지 않고 순수한 객체(POJO or PODO)를 가져야 한다는 것이 핵심
2. infrastructure
    - REST API 호출 같이 외부로 데이터 접근, 혹은 SQLite 등으로 내부 데이터 접근을 추상화 하여 데이터 출처와 관계 없이 동일 인터페이스로 데이터를 접속할 수 있도록 만든 repository 패턴을 담은 계층
    - DTO 혹은 Entity 라는 객체는 데이터 소스에서 사용되는 데이터를 정의한 모델로, REST API의 요청, 응답을 위한 JSON, 로컬 DB에 저장하기 위한 테이블 형태로 변환하기 위한 객체
3. application
    - feature 의 state를 담고 있는 역할
    - BLoC 패턴을 통해 presentation layer와 다른 계층을 이어주는 역할을 함
4. presentation 
    - UI 화면 표시 및 사용자 입력 담당
    - application layer로 부터 데이터를 받아 화면에 뿌려주는 역할 수행
- domain layer는 data class 사용(freezed 패키지 사용)하여 entity를 표현한다
    - dart 언어 자체적으로 data class 를 지원하지 않기 때문에 freezed & build_runner 패키지로 code generation을 수행하여 사용
    - data class에 대한 설명은 [다음](https://github.com/hitec-is/HSP_SMS_Mobile/wiki/Flutter-Packages#data-class)을 참고하라
- application layer는 Tagged Union(or Sealed Class)를 이용하여 feature state 를 나타내는 작업을 수행한다
    - dart 언어 자체적으로 sealed class를 지원하지 않기 때문에 freezed & build_runner 패키지로 code generation을 수행하여 사용
    - sealed class에 대한 설명은 [다음](https://github.com/hitec-is/HSP_SMS_Mobile/wiki/Flutter-Packages#sealed-class)을 참고하라
- infrastructure의 repository 패턴에서는 functional programming의 Either 형태의 데이터를 다른 layer로 전달한다
    - Either은 [다음](https://github.com/hitec-is/HSP_SMS_Mobile/wiki/Flutter-Packages#dartz)을 참고하라

- ./build.yaml 파일은 build_runner 패키지를 이용하여 code generation을 수행할 때 참고하는 파일이다. 필요한 경우 내용을 추가해도 되지만, 수정할 때는 연관된 패키지 확인하여 문제가 없는지 확인하라
    - 필요하다면 수정
    - 대신 사용하고자 하는 패키지에서 공식적으로 추천하는 방법을 사용하라
- editor가 더 엄격하게, 혹은 더 유연하게 에러 및 경고를 보여주기를 원한다면 ./analysis_options.yaml 파일을 수정하라
``` yaml
# dart editor가 ~.g.dart 라고 이름 지어져 있는 파일에 대해서는 정적 분석을 수행하지 않길 원한다
analyzer:
  exclude:
    - "**/*.g.dart"
```


