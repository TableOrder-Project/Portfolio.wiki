# 담당 : 로그인 권한 - 핵심 보안 기능

- Spring Security & JWT

   Filter Chain 기반 보안 처리로 JWT 토큰 사용자 인증 및 

   BCryptPasswordEncoder 로 비밀번호 암호화

- 권한 관리

   Enum을 사용한 관리자 사장 권한을 구분 및 API 엔드포인트 접근 제어,   

   checkAdminAuth 메서드로 토큰 기반 권한 검증 처리

- 토큰 관리

   TokenMapper를 사용한 토큰 CRUD 처리와 JWT claim에 정보를 포함 및

   로그아웃 시 토큰 DB에서 즉시 삭제

- 보안 강화

   로그아웃 시 쿠키 만료 처리 및 토큰 검증 실패 시 접근 차단

!관리자 로그인
![관리자 로그인](https://github.com/user-attachments/assets/04a583eb-be1d-44fa-ab98-4c07221258b9)

!사장님 로그인
![고객(사장님) 로그인](https://github.com/user-attachments/assets/bf791b41-6677-40e7-95fb-cddd42a24289)
- 로그인후 매장 선택은 여러개 사용가능 (End Point 서로 다르게 설정)

   이유 : 한 사람이 여러 매장을 가질 수 있기에 이렇게 설정함
![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/23b99716-00f7-4fea-9f13-895b51cc363f/4a72fe0b-9196-4b1d-ae61-26748294b36e/image.png)

