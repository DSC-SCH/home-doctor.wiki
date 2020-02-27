![db](https://user-images.githubusercontent.com/47904523/75401170-9a52fe80-5944-11ea-8963-d5c0d2442c6b.png)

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
|user_id|INTEGER|(FK->USER_TB$_id)||
|label_title|VARCHAR(16)|(NN)||
|label_color|CHAR(7)|(NN)|#000000|

<h3>LABEL</h3>

| Column Name | Type | Option | description |
|-|-|-|-|
|_id|INTEGER|(PK,AI)||
|label_user|INTEGER|(FK->USER_TB$_id)||
|label_title|VARCHAR(16)|(NN)||
|label_color|CHAR(7)|(NN)|#000000|

<h3>PRESCRIPTION</h3>

| Column Name | Type | Option | description |
|-|-|-|-|
|_id|INTEGER|(PK,AI)||
|pre_title|VARCHAR(64)|||
|pre_content|VARCHAR(512)|||
|pre_image|LONGBLOB|||
|pre_user|INTEGER|(FK->USER_TB$_id)||
|pre_label|INTEGER|(FK->LABEL_TB$_id)||
|alarm_title|VARCHAR(64)|(NN)||
|alarm_start_dt|CHAR(10)|(NN)|0000-00-00|
|alarm_end_dt|CHAR(10)|(NN)|0000-00-00|
|alarm_times|VARCHAR(128)|(NN)|["09:00",...]|
|alarm_repeats|VARCHAR(32)|(NN)|[1,...,7]|
|alarm_enabled|INTEGER(1)|(NN)|0/1|

- **NN: NOT NULL**
- **PK: PRIMARY KEY**
- **AI: AUTO_INCREMENT**
- **FK: FOREIGN KEY**
