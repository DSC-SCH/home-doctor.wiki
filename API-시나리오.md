Ref - https://github.com/ToyCalendar/ToyCalendar_Server/wiki/API-시나리오

Ref - [https://github.com/ToyCalendar/ToyCalendar_Server/wiki/API-시나리오](https://github.com/ToyCalendar/ToyCalendar_Server/wiki/API-%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4)

## 회원가입 / 로그인


![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/eef2b827-01d2-43b1-ad72-477471c277c8/_2020-02-28__11.37.19.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/eef2b827-01d2-43b1-ad72-477471c277c8/_2020-02-28__11.37.19.png)

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/89e65162-569e-4ff2-9146-17f1421c0a8c/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/89e65162-569e-4ff2-9146-17f1421c0a8c/Untitled.png)

1. 회원가입 API (POST)

    소셜 로그인 

        SNS 로그인을 통해 받아온 Key를 SNS 종류와 함께 서버로 전송.
        서버는 저장을 성공 할 경우 Success 혹은 Error에 해당하는 코드 전송.
        
        Request 
            SNS 종류
            Key (고유ID)
        
        Response
            Code : (Success / Error)

    앱 내 회원 가입 

        회원가입에 필요한 정보들을 입력 받고 서버에 전송.
        서버는 저장을 성공 할 경우 Success 혹은 Error에 해당하는 코드 전송.
        (필수 입력 정보가 누락시 Error)
        
        Request 
            Key (고유ID)
            회원가입 입력 정보
        
        Response 
            Code (Success / Error)
            회원가입 완료

2. 로그인 API. (POST)

        SNS 로그인에 성공하면 SNS 종류와 Key를 보내 초기 정보를 받음
        초기 정보란 최초 초그인에 대한 여부, 케어 여부가 있는지에 대한 여부
        
        
        Request 
            SNS 종류
            Key(고유ID)
        
        Response 
            Code : (Success / Error)
            initYN : boolean
            careYN : boolean

## 약 알람 API (CRUD)

---

3. 약 알람 등록(+처방전) API (POST)

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8bd0e60d-eda8-44e3-9b3d-ad662dd77547/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8bd0e60d-eda8-44e3-9b3d-ad662dd77547/Untitled.png)

약 알람 등록

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4a155619-d6c9-4d1b-8b56-53fb5e97bab6/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4a155619-d6c9-4d1b-8b56-53fb5e97bab6/Untitled.png)

    회원 / 비회원이 섭취중인 약에 대한 알람 기능을 추가하기 위해 알람 설정 정보를 저장
    저장 완료하면 해당 알람의 대한 리스트된 화면이 리턴
    
    Request
    	Key(고유 ID) 
    	SNS 종류(소셜 로그인시)
    	알람 설정 입력 정보
    
    Response 
    	Code(Success / Error)
    	설정된 알람 정보 리스트

처방전 등록

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1bf9c7ea-b8c7-4b13-a1c5-9a05f037ea31/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1bf9c7ea-b8c7-4b13-a1c5-9a05f037ea31/Untitled.png)

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/83c44066-941d-4f03-a4ca-07bc04eab214/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/83c44066-941d-4f03-a4ca-07bc04eab214/Untitled.png)

    섭취 약에 대한 처방전 사진을 등록
    
    Request 
    	Key(고유 ID) 
    	SNS 종류(소셜 로그인시)
    	처방전 사진
    
    Response 
    	Code(Success / Error)
    	올라간 처방전 사진들 리스트

4. 약 알람 & 복용 내용(+처방전) 정보 (GET)

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b7224210-1eaa-4edc-9bbf-e18b641d30e0/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b7224210-1eaa-4edc-9bbf-e18b641d30e0/Untitled.png)

알람 리스트

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/fe61130d-5e0b-4c6a-9b2e-e94557de4d8e/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/fe61130d-5e0b-4c6a-9b2e-e94557de4d8e/Untitled.png)

    앱 접속 & 로그인시 해당 사용자의 현재 섭취중인 약 알람 정보들에 대한 리스트 API를 받음.
    
    Request 
    	Key(고유 ID) 
    	SNS 종류(소셜 로그인시)
    
    Response 
    	설정된 알람 정보 리스트

복용 내역 리스트

    섭취한 모든 약 정보들에 대한 리스트 API를 받음.
    
    Request 
    	Key(고유 ID) 
    	SNS 종류(소셜 로그인시)
    
    Response 
    	설정된 섭취 약 정보 리스트

처방전 내역 리스트

    등록한 모든 처방전 사진들에 대한 리스트 API를 받음.
    
    Request 
    	Key(고유 ID) 
    	SNS 종류(소셜 로그인시)
    
    Response 
    	등록한 처방전 사진 목록

5, 6. 약 알람 수정 / 삭제 API (UPDATE / DELETE) 

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b9f48495-7d81-42ff-b62a-0e92d4c74eba/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b9f48495-7d81-42ff-b62a-0e92d4c74eba/Untitled.png)

알람 수정

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d6f1766d-91c7-4a7d-8846-78e613414716/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d6f1766d-91c7-4a7d-8846-78e613414716/Untitled.png)

    설정된 알람의 정보를 수정(업데이트) 할 수 있다.
    
    Request 
        Key (고유ID)
        SNS 종류(소셜 로그인시)
    	수정된 알람 입력 정보
    
    Response 
    	Code(Success / Error)
    	변경된 알람 정보 리스트

알람 삭제 

    설정된 알람을 삭제할 수 있다.
    
    Request 
    	Key (고유ID)
    	SNS 종류(소셜 로그인시)
    
    Response 
    	Code
    	변경된 알람 정보 리스트

## 회원 정보 수정 / 삭제

---

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6d26aace-7b2f-43df-b000-0ff52c123fc9/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6d26aace-7b2f-43df-b000-0ff52c123fc9/Untitled.png)

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ecb28d61-bccb-4a20-a1ca-01a99545d8dd/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ecb28d61-bccb-4a20-a1ca-01a99545d8dd/Untitled.png)

7. 회원 정보 수정 API(UPDATE)

    사용자는 자신의 비밀번호를 수정할 수 있다. 
    
    Request
        Key (고유ID)
        SNS 종류
        수정된 정보
    
    Response
        Code

8. 회원 탈퇴 API (DELETE)

    사용자는 자신의 계정를 제거할 수 있다.
    
    Request
        Key (고유ID)
        SNS 종류 (소셜 로그인시)
    
    Response
    	Code

## 케어 연동 및 코드 생성

---

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2b172eb0-7205-4103-a71e-9cae13828edd/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2b172eb0-7205-4103-a71e-9cae13828edd/Untitled.png)

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/dae4cddc-8a71-443e-b2bd-84d2c790fd67/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/dae4cddc-8a71-443e-b2bd-84d2c790fd67/Untitled.png)

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a97fc07c-88bc-4453-a278-41f432d643aa/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a97fc07c-88bc-4453-a278-41f432d643aa/Untitled.png)

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/dc12adc1-4cbb-4705-bf02-dcc98e2b48a7/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/dc12adc1-4cbb-4705-bf02-dcc98e2b48a7/Untitled.png)

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/522e0456-1c6d-4b1c-9928-bbc11defb6b8/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/522e0456-1c6d-4b1c-9928-bbc11defb6b8/Untitled.png)

9. 코드 생성 API (POST)

    케어할 유저와 연동을 위한 코드를 만들 수 있다.
    
    Request
        Key (고유ID)
        SNS 종류 (소셜 로그인시)
    
    Response
    	생성된 코드

10. 케어 연동

    연동 코드를 통해 케어할 유저와 연동할 수 있다.
    
    Request
       Key (고유ID)
       SNS 종류 (소셜 로그인시)
       연동 코드
    
    Response
       Code

11. 연동 목록 조회

    연동된 사용자들의 목록을 조회한다.
    (케어 중인 유저 / 나를 케어하고 있는 유저)
    
    Request
       Key (고유ID)
       SNS 종류 (소셜 로그인시)
       연동된 유저 목록
    
    Response
       Code

12. 연동 해제

     연동된 유저와 연동을 해제할 수 있다.
    
    Request
       Key (고유ID)
       SNS 종류 (소셜 로그인시)
    
    Response
    	Code
    

## 약 정보 검색

---

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a426d431-73e2-44c4-9b8d-ddfb71a3bb4b/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a426d431-73e2-44c4-9b8d-ddfb71a3bb4b/Untitled.png)

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/340987aa-449b-4ca1-a208-d3557867d6ac/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/340987aa-449b-4ca1-a208-d3557867d6ac/Untitled.png)

13. 약 정보 조회 API (GET)

     원하는 정보에 대한 키워드 / 약 이름 입력시 해당 검색 결과에 대한 리스트가 나온다.
    
     Request
         Key (고유ID)
         SNS 종류 (소셜 로그인시)
         키워드 / 약 이름 정보
     Response
     	 Code
      	 입력된 정보에 대한 약 정보 리스트