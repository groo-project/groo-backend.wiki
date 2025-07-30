```mermaid
classDiagram

class 회원 {
  INT 아이디
  VARCHAR 이메일
  VARCHAR 소셜_제공자
  VARCHAR 소셜_아이디
  VARCHAR 비밀번호
  DATETIME 생성일시
  VARCHAR 권한
  DATETIME 생년월일
  VARCHAR 닉네임
  BOOLEAN 탈퇴여부
}

class 배경 {
  INT 아이디
  VARCHAR 이름
  VARCHAR 이미지주소
}

class 카테고리 {
  INT 아이디
  VARCHAR 이름
}

class 아이템 {
  INT 아이디
  VARCHAR 이름
  VARCHAR 이미지주소
  INT 카테고리_아이디
  VARCHAR 감정
}

class 숲 {
  INT 아이디
  VARCHAR 이름
  VARCHAR 월
  BOOLEAN 공개여부
  INT 배경_아이디
  INT 회원_아이디
}

class 사용자아이템 {
  INT 아이디
  INT 아이템_아이디
  INT 회원_아이디
  INT 총개수
  INT 배치개수
  INT 숲_아이디
}

class 공유된숲 {
  INT 아이디
  INT 회원_아이디
  INT 숲_아이디
}

class 우편함 {
  INT 아이디
  VARCHAR 내용
  DATETIME 생성일시
  BOOLEAN 삭제여부
  INT 회원_아이디
  INT 숲_아이디
}

class 공지사항 {
  INT 아이디
  INT 관리자_아이디
  VARCHAR 제목
  TEXT 내용
  DATETIME 생성일시
}

class 일기 {
  INT 아이디
  DATETIME 작성일시
  DATETIME 수정일시
  TEXT 내용
  BOOLEAN 공개여부
  INT 회원_아이디
  INT 숲_아이디
  VARCHAR 날씨
}

class 감정분석 {
  INT 아이디
  INT 가중치
  INT 일기_아이디
  VARCHAR 감정
}

class 배치 {
  INT 아이디
  DECIMAL 위치X
  DECIMAL 위치Y
  DECIMAL 너비
  DECIMAL 높이
  INT Z_인덱스
  INT 회원_아이디
  INT 사용자아이템_아이디
}

회원 "1" --> "many" 숲 : 소유
회원 "1" --> "many" 우편함 : 작성
회원 "1" --> "many" 일기 : 작성
회원 "1" --> "many" 공유된숲 : 공유
회원 "1" --> "many" 사용자아이템 : 보유
회원 "1" --> "many" 배치 : 배치

아이템 "1" --> "many" 사용자아이템 : 구성
아이템 "1" --> 카테고리 : 분류됨

숲 "1" --> 배경 : 배경사용
숲 "1" --> "many" 우편함 : 우편보관
숲 "1" --> "many" 일기 : 일기포함
숲 "1" --> "many" 공유된숲 : 공유됨
숲 "1" --> "many" 사용자아이템 : 아이템포함

일기 "1" --> "many" 감정분석 : 분석됨

사용자아이템 "1" --> "many" 배치 : 배치됨

공지사항 "1" --> 회원 : 관리자
```

---

<img width="1050" height="1244" alt="image" src="https://github.com/user-attachments/assets/b976016a-e4fa-47cf-9b91-1624d4552d94" />
