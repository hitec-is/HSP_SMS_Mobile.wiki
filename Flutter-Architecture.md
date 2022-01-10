# Flutter Project Architecture

**<참고>**: 해당 문서는 프로그램 실행 보다 개발 측면에서 설명을 주로 다룬다. 구동법 및 사용 방법은 해당 directory의 [README](https://github.com/hitec-is/HSP_SMS_Mobile/blob/master/frontend/README.md) 를 참고하라.

## Table of content
- [Basic Principle](#basic-principle)
- [Packages](#packages)
    - [build_runner](#build_runner)
    - [freezed](#freezed)
    - [dartz](#dartz)
    - [json_serializable](#json_serializable)
    - [riverpod](#riverpod)


## Basic Principle
- Flutter version은 ./pubspec.yaml 파일 최상단 주석을 확인한다
- ./lib 아래의 directory는 각각의 feature directory 로 구분한다. 다만 시스템 전반에서 사용되는 기능은 ./lib/core 안에 보관한다
   + ex) ./lib/auth: 로그인 및 로그아웃 기능, ./lib/check: 안전검사 기능
- feature directory는 계층에 맞게 나눠 각각 **domain**, **infrastructure**, **application**, **presentation** 로 구분 짓는다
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
    - data class에 대한 설명은 [다음](#data-class)을 참고하라
- application layer는 Tagged Union(or Sealed Class)를 이용하여 feature state 를 나타내는 작업을 수행한다
    - dart 언어 자체적으로 sealed class를 지원하지 않기 때문에 freezed & build_runner 패키지로 code generation을 수행하여 사용
    - sealed class에 대한 설명은 [다음](#sealed-class)을 참고하라
- infrastructure의 repository 패턴에서는 functional programming의 Either 형태의 데이터를 다른 layer로 전달한다
    - Either은 [다음](#dartz)을 참고하라

- ./build.yaml 파일은 build_runner 패키지를 이용하여 code generation을 수행할 때 참고하는 파일이다. 필요한 경우 내용을 추가해도 되지만, 수정할 때는 연관된 패키지 확인하여 문제가 없는지 확인하라
    - 필요하다면 수정
    - 대신 사용하고자 하는 패키지에서 공식적으로 추천하는 방법을 사용하라
- compiler가 더 엄격하게, 혹은 더 유연하게 에러 및 경고를 보여주기를 원한다면 ./analysis_options.yaml 파일을 수정하라
``` yaml
# dart compiler가 ~.g.dart 라고 이름 지어져 있는 파일에 대해서는 정적 분석을 수행하지 않길 원한다
analyzer:
  exclude:
    - "**/*.g.dart"
```
 
## Packages

### build_runner
- 반복적으로 사용되는 기능들을 code generation 자동으로 생성해주는 패키지
- freezed, json_serializable, auto_route, mockito, flutter_gen 등 다양한 패키지들을 위한 코드를 만들어 줌
**패키지 선언**  
<mark style='background-color: #ffd33d'>pubspec.yaml</mark>
```yaml
dev_dependencies:
  ...
  build_runner: <latest-version>
  ...
```

**한 번 만들기 command**  
<mark style='background-color: #ffd33d'>bash</mark>  
```bash
flutter pub run build_runner build --delete-conflicting-outputs
```

**저장 할 때 마다 새로 만들기 command**  
<mark style='background-color: #ffd33d'>bash</mark>  
```bash
flutter pub run build_runner watch --delete-conflicting-outputs
```

추가 내용은 [공식문서](https://pub.dev/packages/build_runner) 참고

**<Note>**  --delete-conflicting-outputs parameter는 이전 build된 파일과 충돌되는 부분이 있을 때 지우고 다시 생성해주는 안전망 역할을 함

### freezed
- dart 자체적으로 지원하지 않는 data class, tagged union(or sealed class) 를 생성해주는 패키지
- json_serializable 패키지와 연동하여 Serialization, Deserialization 코드도 자동으로 생성할 수 있음
- 정의 이후 build_runner command 를 사용하여 코드 생성을 해줘야 사용할 수 있음

**패키지 선언**  
<mark style='background-color: #ffd33d'>pubspec.yaml</mark>
```yaml
dependencies:
  ...
  freezed_annotation: <latest-version>
  ...

dev_dependencies:
  ...
  freezed: <latest-version>
  ...
```

**data class 정의**  
<mark style='background-color: #ffd33d'>file_name.dart</mark>
```dart
import 'package:freezed_annotation/freezed_annotation.dart';

part 'file_name.freezed.dart';
// json_serializable 사용할 때는 다음 추가
part 'file_name.g.dart';

@freezed
class FileName with $FileName {
  const FileName._();
  const FileName({
    required int field1,
    required String field2,
    required double field3,
    required List<String> field4,
  }) = _FileName;

  // Deserialization 생성 코드
  factory FileName.fromJson(Map<String,dynamic> json) => _$FileNameFromJson(json);

}
```

**sealed class 정의**  
<mark style='background-color: #ffd33d'>file_name.dart</mark>
```dart
import "package:freezed_annotation/freezed_annotation.dart";

part "file_name.freezed.dart";

class FileName with $FileName {
  const FileName._();
  const factory FileName.case1() = _Case1; // or Case1;
  const factory FileName.case2() = _Case2; // or Case2;
  const factory FileName.case3() = _Case3; // or Case3;
}
```

**<주의>**: freezed 를 정의하는 방법은 이전에 바뀐 이력이 있고 언제든지 바뀔 수 있기 때문에 제대로 동작하지 않을 때는 [공식문서](https://pub.dev/packages/freezed)를 참고 하라

**code generation**  
[command](#build_runner)

#### data class
- toString, hashCode, equals, copy 등을 자동으로 만들어 주는 클래스
- dart 는 hashCode 를 이용하여 == 여부를 판단하기 때문에 같은 데이터를 갖고 있더라도 다른 객체로 판단하기 때문에 불편한 점이 존재
- 공식 문서는 [다음](https://kotlinlang.org/docs/data-classes.html) 을 참고

#### Sealed class
- 하위 클래스의 제한된 클래스 계급을 만들어주는 클래스
- 자기 자신은 abstract class임에 주의
- 정보를 더 많이 담을 수 있는 enum의 형태로 사용함
- enum을 사용했을 때 compiler가 문제를 잡아내지 못하는 경우를 막아줄 수 있다 => 불가능한 상태를 불가능하게 만들어 준다
- 코드를 수정하게 되었을 때, 의도치 않은 에러가 발생하는 것을 compiler를 이용하여 쉽게 막아줄 수 있게 만들어주는 유용한 패턴
- 공식 문서는 [다음](https://kotlinlang.org/docs/sealed-classes.html)을 참고

### dartz
- dart 에서 functional programing 기능을 사용할 수 있게 해주는 패키지
- Either
    - 어떠한 값이 두 가지 타입을 가질 수 있는 경우를 표현
    - presentation layer에서 맞는 값(Right)을 가지는 경우에는 맞는 값을 보여줘야 하지만 잘못된 값(Left)을 가졌을 때 역시 잘못된 값이라는 것을 보여줘야 하기 때문에 선택한 방법
    - Either<A,B> 형태로 정의하고 값을 right 혹은 left 형태로 반환함
    - 해당 패턴은 [dartz](https://pub.dev/packages/dartz) 패키지를 이용하여 구현함

**패키지 선언**  
<mark style='background-color: #ffd33d'>pubspec.yaml</mark>
```yaml
dependencies:
  ...
  dartz: <latest-version>
  ...

```

**Either pattern 사용**
``` dart
...
// repository를 통해 외부 데이터를 받아온다
Either<Data,Failure> fetchData() {
  final results = _repository.getData();
  if (results.statusCode = 200) {
    // 외부로부터 제대로 값을 받았을 경우에는 "right" 로 값을 return 한다
    return right(RemoteData.fromJson(results.data));
  } else {
    // 외부로부터 제대로 값을 받지 못했을 경우에는 "left" 로 값을 return 한다
    return left(RemoteDataFailure());
  }
}
...
```

### json_serializable
- serialization, deserialization 하는 코드를 build_runner를 통해서 자동 생성하게 해주는 패키지
- 사용 방법은 [freezed](#freezed) 참고

**패키지 선언**  
<mark style='background-color: #ffd33d'>pubspec.yaml</mark>
```yaml
dependencies:
  ...
  json_annotation: <latest-version>
  ...

dev_dependencies:
  ...
  json_serializable: <latest-version>
  ...
```
**<주의>**: 일반적인 경우 객체를 여러 번 nested 하게 만들 경우 코드가 제대로 생성되지 않음 => 만들어져 있는 ./build.yaml을 참고 ([공식 해결 방법](https://pub.dev/packages/freezed#fromjson---classes-with-multiple-constructors) 참고)

### riverpod
- state management 와 dependency injection을 도와주는 패키지
- 여러가지 riverpod 패키지 중 선택 기준은 [이곳](https://riverpod.dev/docs/getting_started#what-package-to-install)을 참고
- 기본 사용 방법은 [이곳](https://riverpod.dev/docs/getting_started#usage-example-hello-world)을 참고
- StateProvider, StateNotifier의 사용법 및 차이점은 [이 유튜브 동영상](https://www.youtube.com/watch?v=ttUNVsIl1tM&ab_channel=FunwithFlutter)을 참고
- 프로젝트 각 feature의 shared directory에 provider를 선언하여 DI를 해주고 있는 것 역시 참고

**패키지 선언**  
<mark style='background-color: #ffd33d'>pubspec.yaml</mark>
```yaml
dependencies:
  ...
  flutter_riverpod: <latest-version>
  ...
```

