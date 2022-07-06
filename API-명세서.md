# RESTful 원칙

- 첫 번째, URI는 정보의 자원을 표현해야 한다.
- 두 번째, 자원에 대한 행위는 HTTP Method(GET, POST, PUT, DELETE)로 표현한다.

# GET 유저공유링크 생성
```ruby
https://{도메인}/user/link

```

파라미터 |  
-- | --
없음 | 없음


# GET 유저 글(토핑) 가져오기
```ruby
https://{도메인}/article/{pageNumber}/:{_id}

```

파라미터 |  
-- | --
_id | 유저 _id 값
pageNumber | 1부터 시작 ~n , 요청했는데 빈 배열이 오면 데이터가 없는 것

# GET 글 상세내용 가져오기
```ruby
https://{도메인}/article/detail/tail/:{_id}

```

파라미터 |  
-- | --
_id | 해당 글 _id 값
비고| 7월 23일00시가 되지 않으면 그때까지 얼마나 남아있는지 메세지를 던져줌, 원래라면 content 값을 보내줌.

# POST 유저 로그인

```ruby
https://{도메인}/user/login

```


파라미터 |  
-- | --
없음 | 없음

```Json
{
    "email":"이메일주소",
    "password":"비밀번호",
}
```
# POST 유저 로그아웃

```ruby
https://{도메인}/user/logout

```


파라미터 |  
-- | --
없음 | 없음

# PATCH 유저 정보 수정

```ruby
https://{도메인}/user/

```

파라미터 |  
-- | --
없음 | 없음

```Json
{
    "email":"이메일주소",
    "nickName":"이름",
    "currentPassword":"변경전 비밀번호",
    "password":"비밀번호",
}
```

# POST 유저 회원가입

```ruby
https://{도메인}/user/register

```

파라미터 |  
-- | --
없음 | 없음

```Json
{
    "email":"이메일주소",
    "nickname":"닉네임",
    "password":"비밀번호",
    "emailAuthNumber":"이메일 인증번호",
}
```
# DELETE 유저 회원 탈퇴

```ruby
https://{도메인}/user

```

파라미터 |  
-- | --
없음 | 없음

```Json
{
    "password":"비밀번호",
}
```
# POST 임시비밀번호 발급

```ruby
https://{도메인}/user/password-auth

```

파라미터 |  
-- | --
없음 | 없음

```Json
{
    "email":"이메일주소",
    "emailAuthNumber":"인증번호",
}
```
# POST 유저 이메일 발송 (password 인증에서 사용)

```ruby
https://{도메인}/user/password-mail

```

파라미터 |  
-- | --
없음 | 없음

```Json
{
    "email":"이메일주소",
}
```
# POST 유저 이메일 발송 (회원가입에서 사용)

```ruby
https://{도메인}/user/mail

```

파라미터 |  
-- | --
없음 | 없음

```Json
{
    "email":"이메일주소",
}
```
# GET 랜덤 유저 방문

```ruby
https://{도메인}/user/random

```

파라미터 |  
-- | --
없음 | 없음
# GET 빙수 주인 닉네임 조회

```ruby
https://{도메인}/user/info/{_id}

```

파라미터 |  
-- | --
_id | 해당 빙수 주인 _id 값
# POST 빙수 글 쓰기

```ruby
https://{도메인}/article/register

```

파라미터 |  
-- | --
없음 | 없음

```Json
{
    "uniqueNumber":"빙수 주인_id 값",
    "nickName":"이름",
    "content":"글내용",
    "toppingImage":"토핑이미지 asset 내부 주소",
}
```

***
<br>
<br>

# 요청상태

## 성공
상태코드 |  
-- | --
200 | 클라이언트의 요청을 정상적으로 수행함
201 | 클라이언트가 어떠한 리소스 생성을 요청, 해당 리소스가 성공적으로 생성됨(POST를 통한 리소스 생성 작업 시)


## 실패
상태코드 |  
-- | --
400 | 클라이언트의 요청이 부적절 할 경우 사용하는 응답 코드
401 | 클라이언트가 인증되지 않은 상태에서 보호된 리소스를 요청했을 때 사용하는 응답 코드
  | (로그인 하지 않은 유저가 로그인 했을 때, 요청 가능한 리소스를 요청했을 때)
403 | 유저 인증상태와 관계 없이 응답하고 싶지 않은 리소스를 클라이언트가 요청했을 때 사용하는 응답 코드
  | (403 보다는 400이나 404를 사용할 것을 권고. 403 자체가 리소스가 존재한다는 뜻이기 때문에)
405 | 클라이언트가 요청한 리소스에서는 사용 불가능한 Method를 이용했을 경우 사용하는 응답 코드


## 기타
상태코드 |  
-- | --
301 | 클라이언트가 요청한 리소스에 대한 URI가 변경 되었을 때 사용하는 응답 코드
  | (응답 시 Location header에 변경된 URI를 적어 줘야 합니다.)
500 | 서버에 문제가 있을 경우 사용하는 응답 코드










Ref. [NHN CLOUD](https://meetup.toast.com/posts/92)