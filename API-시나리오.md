## 회원가입 / 로그인


<img width="681" alt="스크린샷 2020-02-28 오후 1 15 27" src="https://user-images.githubusercontent.com/47904523/75509947-a31eff80-5a2c-11ea-9598-3487ff7a51a0.png">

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

3. 약 알람 등록(+처방전) API (POST)

<img width="670" alt="스크린샷 2020-02-28 오후 1 18 03" src="https://user-images.githubusercontent.com/47904523/75509985-c5b11880-5a2c-11ea-928c-a50f0d025cfc.png">

약 알람 등록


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
<img width="665" alt="스크린샷 2020-02-28 오후 1 18 47" src="https://user-images.githubusercontent.com/47904523/75510035-e37e7d80-5a2c-11ea-988f-ca43bf44a55c.png">


    섭취 약에 대한 처방전 사진을 등록
    
    Request 
    	Key(고유 ID) 
    	SNS 종류(소셜 로그인시)
    	처방전 사진
    
    Response 
    	Code(Success / Error)
    	올라간 처방전 사진들 리스트

4. 약 알람 & 복용 내용(+처방전) 정보 (GET)

<img width="616" alt="스크린샷 2020-02-28 오후 1 19 38" src="https://user-images.githubusercontent.com/47904523/75510070-ff821f00-5a2c-11ea-906a-beaa535302e8.png">

알람 리스트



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

<img width="623" alt="스크린샷 2020-02-28 오후 1 20 10" src="https://user-images.githubusercontent.com/47904523/75510081-0f016800-5a2d-11ea-9131-4d9b02e5443a.png">

알람 수정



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

<img width="660" alt="스크린샷 2020-02-28 오후 1 20 44" src="https://user-images.githubusercontent.com/47904523/75510099-22acce80-5a2d-11ea-8847-215bc9669e00.png">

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

<img width="663" alt="스크린샷 2020-02-28 오후 1 21 15" src="https://user-images.githubusercontent.com/47904523/75510115-36583500-5a2d-11ea-8e65-690e1a4d8a72.png">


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
           SNS. 종류 (소셜 로그인시)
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
            SNS. 종류 (소셜 로그인시)
    
        Response
            Code
    

## 약 정보 검색

<img width="647" alt="스크린샷 2020-02-28 오후 1 21 45" src="https://user-images.githubusercontent.com/47904523/75510135-496b0500-5a2d-11ea-8019-854178f5bedc.png">

13. 약 정보 조회 API (GET)

         원하는 정보에 대한 키워드 / 약 이름 입력시 해당 검색 결과에 대한 리스트가 나온다.
    
         Request
             Key (고유ID)
             SNS. 종류 (소셜 로그인시)
             키워드 / 약 이름 정보
         Response
             Code
      	     입력된 정보에 대한 약 정보 리스트




[참고 링크](https://github.com/ToyCalendar/ToyCalendar_Server/wiki/API-시나리오)