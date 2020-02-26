![db](https://user-images.githubusercontent.com/47904523/75349562-61853c00-58e8-11ea-9b60-42b4131278cb.png)


## DataBase Design


<h3>USER</h3>

| Column Name | Type | Option | description |
|-|-|-|-|
|_id|INTEGER|(PK,AI)||
|user_name|VARCHAR(20)|||
|birthday|CHAR(10)||0000-00-00|
|gender|INTEGER(1)||1(M)/2(F)|
|phone_num|VARCHAR(15)|||
|care_list|TEXT|||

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
