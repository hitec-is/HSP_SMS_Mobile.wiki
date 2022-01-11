# Hwasin Mobile Application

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
 ┣ 📂auth : 로그인 관련 기능
 ┣ 📂check : 점검 관련 기능
 ┣ 📂core : 전반적으로 사용되는 기능
 ┣ 📂menus 
 ┃ ┣ 📂core : 메뉴 전반에서 사용되는 기능
 ┃ ┣ 📂home : 홈 화면 관련 기능
 ┃ ┣ 📂monitor : 각 화면 현황 기능
 ┃ ┃ ┣ 📂building : 시설물
 ┃ ┃ ┣ 📂core
 ┃ ┃ ┣ 📂forklift : 지게차
 ┃ ┃ ┗ 📂line : 라인
 ┃ ┗ 📂settings : 설정 관련 기능
 ┣ 📂splash : 시작 페이지 관련 기능
 ┣ 📂tag : NFC, QR 코드 관련 기능
 ┃ ┣ 📂core 
 ┃ ┣ 📂nfc : NFC 관련
 ┃ ┗ 📂qr : QR 관련
 ┣ 📂theme : 테마 관련
 ┣ 📂version_check : 버전 확인 관련
 ┗ 📜main.dart
```

