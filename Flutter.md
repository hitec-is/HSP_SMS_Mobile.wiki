# Flutter
Flutter 설치, 명령어, 패키지 내용 등 Flutter Framework에 관련된 내용을 다름
## Table of content
- [Installation](#installation)
    - [Windows](#windows)
    - [Mac](#mac)
- [Commands](#commands)
    - [Run](#run)
    - [Test](#test)
    - [Build](#build)
- [Packages](#packages)
    - [build_runner](#build_runner)
    - [freezed](#freezed)
    - [json_serializable](#json_serializable)
    - [dartz](#dartz)
    - [riverpod](#riverpod)
    - [dio](#dio)
    - [mockito](#mocikto)
    - [http_mock_adapter](#http_mock_adapter)

# Installation

**Note:** 개발된 환경은 소스 pubspec.yaml 상단 주석을 확인

## Windows

특정한 버전으로 다운로드 받기 위해서 추천하는 tool: [fvm(=Flutter Version Manager)](https://fvm.app/) 

**Note:** Chocolatey가 설치되어있다 가정함. 설치되어 있지 않으면 [Chocolatey](https://chocolatey.org/install) 참고

1. How to install  
```powershell
choco install -y fvm
```

2. Set up certain flutter version
```powershell
fvm install <version-no>
```

3. Check installation is done
```powershell
fvm list

# Cache Directory:  C:\Users\user\fvm\versions
#
# <version-no>
```

4. Set installed version
```powershell
# global
#  - set global flutter version
fvm global <version-no>

# local
#  - only under the targeting project directory
fvm use <version-no>
```

## Mac/Linux

동일하게 fvm 사용하고 싶다면
```bash
brew install fvm
```

사용은 [Windows](#windows)와 동일함

**Note:** 통합 버전 매니저를 이용하고 싶다면 [asdf](https://github.com/asdf-vm/asdf-plugins) 참고


# Commands
## Run

fvm 사용하지 않는 경우
```powershell
# mobile
flutter run
# web
flutter run -d web-server --web-renderer canvaskit
```

fvm 사용하는 경우
```powershell
# mobile
fvm flutter run
# web
fvm flutter run -d web-server --web-renderer canvaskit
```

## Test

fvm 사용하지 않는 경우
```powershell
flutter test
```

fvm 사용하는 경우
```powershell
fvm flutter test
```

## Build
fvm 사용하지 않는 경우
```powershell
# mobile
flutter build appbundle # appbundle or apk
# web
flutter build web --web-renderer canvaskit
```

fvm 사용하는 경우
```powershell
# mobile
fvm flutter build appbundle # appbundle or apk
# web
fvm flutter build web --web-renderer canvaskit
```


# Packages
## build_runner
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

## freezed
- dart 자체적으로 지원하지 않는 data class, tagged union(or sealed class) 를 생성해주는 패키지
- json_serializable 패키지와 연동하여 Serialization, Deserialization 코드도 자동으로 생성할 수 있음
- 정의 이후 build_runner command 를 사용하여 코드 생성을 해줘야 사용할 수 있음

### data class
- toString, hashCode, equals, copy 등을 자동으로 만들어 주는 클래스
- dart 는 hashCode 를 이용하여 == 여부를 판단하기 때문에 같은 데이터를 갖고 있더라도 다른 객체로 판단하기 때문에 불편한 점이 존재
- 공식 문서는 [다음(kotlin)](https://kotlinlang.org/docs/data-classes.html)을 참고

### Sealed class
- 하위 클래스의 제한된 클래스 계급을 만들어주는 클래스
- 자기 자신은 abstract class임에 주의
- 정보를 더 많이 담을 수 있는 enum의 형태로 사용함
- enum을 사용했을 때 compiler가 문제를 잡아내지 못하는 경우를 막아줄 수 있다 => 불가능한 상태를 불가능하게 만들어 준다
- 코드를 수정하게 되었을 때, 의도치 않은 에러가 발생하는 것을 compiler를 이용하여 쉽게 막아줄 수 있게 만들어주는 유용한 패턴
- 공식 문서는 [다음(kotlin)](https://kotlinlang.org/docs/sealed-classes.html)을 참고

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

**<주의>**: 객체를 여러 번 nested 하게 만들 경우 코드가 제대로 생성되지 않음 => 각 폴더의 ./build.yaml을 참고 ([공식 해결 방법](https://pub.dev/packages/freezed#fromjson---classes-with-multiple-constructors) 참고)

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
**<주의>**: 객체를 여러 번 nested 하게 만들 경우 코드가 제대로 생성되지 않음 => 만들어져 있는 ./build.yaml을 참고 ([공식 해결 방법](https://pub.dev/packages/freezed#fromjson---classes-with-multiple-constructors) 참고)


## dartz
- dart 에서 functional programing 기능을 사용할 수 있게 해주는 패키지
- Either
    - 어떠한 값이 두 가지 타입을 가질 수 있는 경우를 표현
    - presentation layer에서 맞는 값(Right)을 가지는 경우에는 맞는 값을 보여줘야 하지만 잘못된 값(Left)을 가졌을 때 역시 잘못된 값이라는 것을 보여줘야 하기 때문에 선택한 방법
    - Either<A,B> 형태로 정의하고 값을 right 혹은 left 형태로 반환함
- [공식문서](https://pub.dev/packages/dartz)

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

## riverpod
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


## Dio
- http 통신을 단순화한 패키지  
- [공식 문서](https://pub.dev/packages/dio)

**패키지 선언**  
<mark style='background-color: #ffd33d'>pubspec.yaml</mark>
```yaml
dependencies:
  ...
  dio: <latest-version>
  ...
```

**Base URL 설정**
``` dart
final dio = Dio(
    BaseOptions(
      baseUrl: base-url-here, // base url 설정 ex. www.google.com
      connectTimeout: 5000,
      receiveTimeout: 5000,
    );
```

**call**
``` dart
// get
final results = dio.get("/endpoint");

// post
final results = dio.post("/endpoint");
```

## mockito
- 테스트를 위한 mock을 build_runner를 사용하여 자동으로 생성해주는 패키지
- [공식 문서](https://pub.dev/packages/mockito)

**패키지 선언**  
<mark style='background-color: #ffd33d'>pubspec.yaml</mark>
```yaml
dev_dependencies:
  ...
  mockito: <latest-version>
  ...
```
**mock 선언**  
```dart
@GenerateMocks([class])
void main(){
  ...
}
```
**mock 생성**  
```bash
flutter pub run build_runner watch --delete-conflicting-outputs
```
## http_mock_adapter
- dio 테스트를 위한 패키지
- [공식 문서](https://pub.dev/packages/http_mock_adapter)

**패키지 선언**  
<mark style='background-color: #ffd33d'>pubspec.yaml</mark>
```yaml
dev_dependencies:
  ...
  http_mock_adapter: <latest-version>
  ...
```

