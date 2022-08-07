# 구조
- 헤더(Header), 페이로드(Payload), 서명(Signature) 세 부분을 점(.)으로 구분하는 구조
```text
HEADER.PAYLOAD.SIGNATURE
```

## Header
- JWT를 어떻게 검증(Verify)하는가에 대한 내용을 담고 있다.
```json
{
    "alg": "ES256",
    "kid": "Key ID"
}
```
- alg: 서명 시 사용하는 알고리즘
- kid: 서명 시 사용하는 키(Public/Private Key)를 식별하는 값
- 위와 같은 JSON 객체를 문자열로 직렬화하고 UTF-8과 Base64 URL-Safe로 인코딩하면 다음과 같이 헤더를 생성할 수 있다.
```text
Base64URLSafe(UTF-8('{"alg": "ES256","kid": "Key ID"}')) -> eyJhbGciOiJFUzI1NiIsImtpZCI6IktleSBJRCJ9
```

## Payload
- JWT의 내용
- 페이로드(Payload)에 있는 속성들을 클레임 셋(Claim Set)이라 부른다.
- 클레임 셋은 JWT에 대한 내용(토큰 생성자(클라이언트)의 정보, 생성 일시 등)이나 클라이언트와 서버 간 주고 받기로 한 값들로 구성된다.
```json
{
    "iss": "jinho.shin",
    "iat": "1586364327"
}
```
- 위와 같은 JSON 객체를 문자열로 직렬화하고 Base64 URL-Safe로 인코딩하면 다음과 같이 페이로드를 생성할 수 있다.
```text
Base64URLSafe('{"iss": "jinho.shin","iat": "1586364327"}') -> eyJpYXQiOjE1ODYzNjQzMjcsImlzcyI6ImppbmhvLnNoaW4ifQ
```

## Signature
- 점(.)을 구분자로 해서 헤더와 페이로드를 합친 문자열을 서명한 값
- 서명은 헤더의 alg에 정의된 알고리즘과 **비밀 키**를 이용해 성성하고 Base64 URL-Safe로 인코딩한다.
```text
Base64URLSafe(Sign('ES256', '${PRIVATE_KEY}',
'eyJhbGciOiJFUzI1NiIsImtpZCI6IktleSBJRCJ9.eyJpYXQiOjE1ODYzNjQzMjcsImlzcyI6ImppbmhvLnNoaW4ifQ'))) ->
MEQCIBSOVBBsCeZ_8vHulOvspJVFU3GADhyCHyzMiBFVyS3qAiB7Tm_MEXi2kLusOBpanIrcs2NVq24uuVDgH71M_fIQGg
```

## JWT
- 점을 구분자로 해서 헤더, 페이로드, 서명을 합치면 JWT가 완성된다.
```text
eyJhbGciOiJFUzI1NiIsImtpZCI6IktleSBJRCJ9.eyJpYXQiOjE1ODYzNjQzMjcsImlzcyI6ImppbmhvLn
NoaW4ifQ.eyJhbGciOiJFUzI1NiIsImtpZCI6IktleSBJRC9.eyJpYXQiOjE1ODYzNjQzMjcsImlzcyI6Imp
pbmhvLnNoaW4ifQ.MEQCIBSOVBBsCeZ_8vHulOvspJVFU3GADhyCHyzMiBFVyS3qAiB7Tm_ME
Xi2kLusOBpanIrcs2NVq24uuVDgH71M_fIQGg
```
- 이렇게 완성된 JWT는 헤더의 alg, kid 속성과 **공개 키**를 이용해 검증할 수 있다.
- 서명 검증이 성공하면 JWT의 모든 내용을 신뢰할 수 있게되고, 페이로드의 값으로 접근 제어나 원하는 처리를 할 수 있게된다.

# JWS, JWE, JWK, JWA
- JWT를 이용한 서명(Sign)이나 암호화(Encryption)에 대한 명세는 JWT 하위 JWS(JSON Web Signature)와 JWE(JSON Web Encryption)에 되어있다.
- JWT는 추상화 클래스라(Abstract Class) 할 수 있고, JWS와 JWE는 추상화 클래스를 마저 구현한 콘크리트 클래스(Concrete Class)라고 할 수 있다.
- JWK(JSON Web Key): JSON 형식으로 암호화 키를 표현한 것
    - JWK 형식으로 된 public key를 다운로드 후 서명 일치 여부를 확인할 수 있다.
- JWA(JSON Web Algorithm): JWS, JWE, JWK에 사용하는 알고리즘에 대한 명세

# Reference
- https://meetup.toast.com/posts/239
