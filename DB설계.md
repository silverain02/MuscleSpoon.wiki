# 운동기록지 db설계 
[DB 설계 notion link](https://sideways-polka-103.notion.site/db-736fac3f2b0d494db721141cba7c7fee)

<html>
<body>
<!--StartFragment--><h2>회원 관리 테이블</h2>
<h3>user: 회원가입 정보 테이블</h3>


이름 | 데이터 타입 | 제약 | 관계
-- | -- | -- | --
id | INT UNSIGNED | primary key | 회원 고유 번호
userId | VARCHAR(20) | not null, unique | 회원 ID
password | VARCHAR(20) | not null | 회원 비밀번호
name | VARCHAR(20) | not null | 회원 이름
gender | VARCHAR(20) | not null | 회원 성별
age | INT UNSIGED | not null | 회원 나이
height | INT UNSIGED| not null | 회원 키
weight | INT UNSIGED| not null | 회원 몸무게

- gender: female(여성), male(남성)

<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><h2>몸무게 변화 차트 테이블</h2>
<h3>changeWeight: 몸무게 변화에 따른 그래프 변화 정보 테이블</h3>


이름 | 데이터 타입 | 제약 | 관계
-- | -- | -- | --
date | DATE | not null | 등록 날짜
weight | INT UNSIGED| not null | 몸무게


<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><h2>운동 기록지 테이블</h2>
<h3>exercise: 일일/주간 운동 기록 정보 테이블</h3>


이름 | 데이터 타입 | 제약 | 관계
-- | -- | -- | --
id | INT UNSIGNED | primary key | 운동 기록 고유 번호
part | TEXT | not null | 운동 부위
exerName | TEXT | not null | 운동 명
setNum | INT UNSIGNED | not null | 세트 수
date | DATE | not null | 운동 날짜

- part: chest(가슴), back(등), shoulder(어깨), lowerBody(하체), arm(팔)

<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><h2>식단 기록지 테이블</h2>
<h3>diet: 일일/주간 식단 기록 정보 테이블</h3>


이름 | 데이터 타입 | 제약 | 관계
-- | -- | -- | --
id | INT UNSIGNED | primary key | 식단 기록 고유 번호
time | VARCHER(20) | not null | 식단 시간
dietName | TEXT | not null | 음식 명
gram | INT UNSIGNED |   | 그램 수
date | DATE | not null | 식단 날짜

- time: breakfast(아침), lunch(점심), dinner(저녁)

<!--EndFragment-->
</body>
</html>