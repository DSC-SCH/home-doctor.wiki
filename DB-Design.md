![DB Design](https://user-images.githubusercontent.com/47904523/75402930-8231ae00-5949-11ea-9ab1-ff0f5aa26099.png)


## DataBase Design


<h3>USER</h3>

| Column Name | Type | Option | description |
|-|-|-|-|
|_id|INTEGER|(PK,AI)||
|user_name|VARCHAR(20)|||
|birthday|CHAR(10)||0000-00-00|
|email|VARCHAR(255)||hong@xxxx.com|
|kakao_id|VARCHAR(100)||Social Login|
|google_id|VARCHAR(100)||Social Login|
|facebook_id|VARCHAR(100)||Social Login|
|naver_id|VARCHAR(100)||Social Login|
|join_date|DATE|||
|sns_type|Interger||0-kakao, 1-facebook ..|
|gender|INTEGER(1)||1(M)/2(F)|
|phone_num|VARCHAR(15)|||

<h3>CARE</h3>

| Column Name | Type | Option | description |
|-|-|-|-|
|_id|INTEGER|(PK,AI)||
|user_id|INTEGER|(FK->USER$_id)|Many-To-One|
|care_user|INTEGER|(FK->USER&_id)|Many-To-Many|
|create_at|DATE|(NN)||


<h3>CONNECT_CODE</h3>

| Column Name | Type | Option | description |
|-|-|-|-|
|_id|INTEGER|(PK,AI)||
|user_id|INTEGER|(FK->USER_TB$_id)|One-To-One|
|code|VARCHAR(45)|(NN)||
|life|int|(NN)|코드 유효시간|

<h3>ALARM</h3>

| Column Name | Type | Option | description |
|-|-|-|-|
|_id|INTEGER|(PK,AI)||
|alarm_title|VARCHAR(64)|||
|alarm_content|VARCHAR(512)|||
|alarm_user|INTEGER|(FK->USER_TB$_id)|Many-To-One|
|alarm_label|INTEGER|(FK->LABEL_TB$_id)|One-To-One|
|alarm_start_df|CHAR(10)|(NN)|Alarm 시작 시간(0000-00-00)|
|alarm_end_dt|CHAR(10)|(NN)|Alarm 마감 시간(0000-00-00)|
|alarm_times|VARCHAR(128)|(NN)|["09:00",...]|
|alarm_repeats|VARCHAR(32)|(NN)|[1,...,7]|
|alarm_enabled|INTEGER(1)|(NN)|0/1|

<h3>LABEL</h3>

| Column Name | Type | Option | description |
|-|-|-|-|
|_id|INTEGER|(PK,AI)|One-To-One|
|label_user|INTEGER|(FK->USER$_id)|Many-To-One|
|label_title|VARCHAR(10)|||
|label_color|CHAR(7)|(NN)||

<h3>PRESCRIPTION_IMAGE</h3>

| Column Name | Type | Option | description |
|-|-|-|-|
|_id|INTEGER|(PK,AI)||
|img_user|INTEGER|(FK->USER$_id|Many-To-One|
|image|LONGBLOB|(NN)||
|CREATED_AT|DATE|(NN)||


<h3>medecine</h3>

| Column Name | Type | Option | description |
|-|-|-|-|
|_id|INTEGER|(PK,AI)||
|item_code|VARCHAR||
|medicine_name|VARCHAR(50)|(PK)||
|effect|TEXT||효과 효능|
|save_method|VARCHAR(255)||저장방법|
|valid_date|VARCHAR(255)||유효기간|
|dosage|VARCHAR(255)||복용방법|
|bad_effect|TEXT||부작용|
|image|LONGBLOB||약품 이미지|
|precautions|TEXT||주의사항|
|combination_ban|TEXT||병용금기 목록(JSON)

- **NN: NOT NULL**
- **PK: PRIMARY KEY**
- **AI: AUTO_INCREMENT**
- **FK: FOREIGN KEY**
