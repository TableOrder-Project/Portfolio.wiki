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