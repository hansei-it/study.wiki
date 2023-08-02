# .Net C# 개발 
자신에게 불편한 규칙도 있겠지만 코드의 가독성과 일관성을 유지하고 협업에 도움이 되도록 아래와 같은 규칙을 따르도록 합니다.<br>
***
**<아래 10개의 코딩 규칙을 공유합니다>**
***

### 1. ![](https://img.shields.io/badge/1.-%E2%98%85%E2%98%85%E2%98%85-orange) 클래스와 메서드, 속성
* 파스칼 표기법(PascalCase)을 사용합니다.
### 2. ![](https://img.shields.io/badge/1.-%E2%98%85%E2%98%85%E2%98%85-orange) 변수와 파라미터
* 카멜 표기법(camelCase)을 사용합니다.
### 3. ![](https://img.shields.io/badge/1.-%E2%98%85%E2%98%85%E2%98%85-orange) 상수
* 대문자 스네이크 표기법(UPPER_CASE_SNAKE)을 사용합니다.
### 4. ![](https://img.shields.io/badge/1.-%E2%98%85%E2%98%85%E2%98%85-orange) 인터페이스
* 인터페이스는 I문자로 시작합니다.

### 5. ![](https://img.shields.io/badge/2.-%E2%98%85%E2%98%85-blue) 문자열
* 문자열 연결에 + 대신 string.Format() 또는 문자열 보간법($"{variable}")을 사용합니다.
### 6. ![](https://img.shields.io/badge/2.-%E2%98%85%E2%98%85-blue)LINQ
* 되도록 LINQ 메소드나 LINQ 쿼리를 사용하여 데이터를 처리합니다.
### 7. ![](https://img.shields.io/badge/2.-%E2%98%85%E2%98%85-blue)클래스멤버순서
* 클래스의 멤버들을 일정한 순서로 정렬하여 읽기 쉽게 유지합니다. 
  * 1.상수
  * 2.필드
  * 3.속성
  * 4.생성자
  * 5.public 메서드
  * 6.protected, private 메서드
  * 7.중첩된 클래스

### 8. ![](https://img.shields.io/badge/3.-%E2%98%85-green) 주석 
* 꼭 필요한 곳에만 설명이 아닌 짧고 핵심적인 의도를 기록합니다.
  * 복잡한 도메인로직, 핵심 알고리즘, 주의할 코드, 중요한 의도와 목적이 나타나도록.
### 9. ![](https://img.shields.io/badge/3.-%E2%98%85-green) 제어문(if, for, while 등)
* 중첩 제어문을 지양하고 한 줄짜리 제어문은 들여 쓰기를 명확하게 합니다.
### 10. ![](https://img.shields.io/badge/3.-%E2%98%85-green) 메소드 파라미터
* 생성자와 메소드로 전달할 인수가 많다면 입력 모델 객체가 필요한지 확인하여 간소화합니다.