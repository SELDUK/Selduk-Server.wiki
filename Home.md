Welcome to the SelDeog-Server wiki!

API 명세서

### BASE URL : http://3.39.74.243:3000

## user
* [`/auth/signup/check?id={id}` - 아이디 중복확인](중복확인)
* [`/auth/signup` - 회원가입](회원가입)
* [`/auth/login` - 로그인](로그인)

## userDetail
* [`/user-detail` - 사용자 상세정보 생성](상세정보)

## character
* [`/character?date={date}` - 해당날짜로 사용자 캐릭터 조회](날짜로캐릭터조회)
* [`/character/:usrChrIdx` - 인덱스로 사용자 캐릭터 조회](인덱스로캐릭터조회)
* [`/character` - 오늘날짜로 사용자 캐릭터 생성](캐릭터생성)
* [`/character/:usrChrIdx/comment` - 칭찬 생성](칭찬생성)
* [`/character/:usrChrIdx/comment` - 칭찬 수정](칭찬수정)
* [`/character/:usrChrIdx/comment` - 칭찬 삭제](칭찬삭제)

## calendar
* [`/calendar?date={date}` - 해당날짜 달력 조회](날짜로달력조회)
* [`/calendar/button` - 달력 버튼 조회](달력버튼조회)

## aboutMe
* [`/about-me?order={order}` - aboutMe 조회](aboutMe조회)
* [`/about-me` - aboutMe 생성, 수정, 삭제](aboutMe생성,수정,삭제)

## selfLove
* [`/self-love` - 애정도 조회](애정도조회)
