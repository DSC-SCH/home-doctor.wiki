# 도메인 분석 설계

## 요구사항 분석


### 회원 기능

---

- 로그인 
- 회원가입
- 회원 탈퇴
- 회원 정보 조회
- 이용약관 조회


### 약 알람 기능

---

- 알람 등록 
- 연동 유저 알람 등록
- 현재 사용하는 알람 내역 조회
- 연동 유저 현재 사용하는 알람 내역 조회
- 전체 알람 내역 조회
- 연동 유저 전체 알람 내역 조회
- 알람 수정 
- 연동 유저 알람 수정
- 알람 상태 수정 (enable -> cancel)
- 알람 삭제
- 연동 유저 알람 삭제

### 회원 연동 기능

---

- 연동 코드 생성
- 연동
- 연동 목록 조회 (매니저 / 크루)
- 연동 해제

### 라벨 기능

- 라벨 등록
- 연동 유저 라벨 등록
- 라벨 조회 
- 연동 유저 라벨 조회 
- 특정 라벨 한개 조회
- 라벨 수정
- 라벨 삭제

### 처방전 이미지

- 알람 등록시 첨부된 이미지 저장
- 알람에 등록된 처방전 조회 
- 유저의 전체 처방전 조회
- 특정 알람에 처방전 수정
- 처방전 삭제

### 검색 기능

---

- 약 조회 기능
    - 단순 약 검색.

### 기타 요구 사항

---

- 알람은 ON / OFF 기능 필요


# 도메인 모델과 테이블 설계

---

![image](https://user-images.githubusercontent.com/47904523/76721102-3755ca00-6782-11ea-9cb9-06585ac85964.png)

[자세한 DB Design 링크](https://github.com/DSC-SCH/home-doctor/wiki/DB-Design)


#### Reference 
- https://developers.kakao.com/docs/restapi/kakaotalk-api
- https://github.com/ToyCalendar/ToyCalendar_Server/wiki/DB-설계