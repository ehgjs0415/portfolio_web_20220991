<div align="center">

# 🌐 Spring Boot 과제 — GitHub Pages(정적 데모) 안내

본 레포지토리는 GitHub Pages로 제공되는 정적(Static) 데모 사이트입니다.
자바웹프로그래밍(2) 수업에서 구현한 Spring Boot(동적 웹) 결과물을 “화면(UI) 중심”으로 확인할 수 있도록 정리했습니다.

</div>

---

##  1. GitHub Pages에서 가능한 것 (정적 데모 범위)

GitHub Pages는 HTML/CSS/JS 파일을 그대로 제공하는 정적 사이트 호스팅입니다.
따라서 이 페이지에서는 아래 내용을 확인할 수 있습니다.

- 페이지 간 이동(링크 연결)
- CSS/JS 적용을 통한 화면(UI) 구성
- 과제 진행 내용 정리 및 스크린샷 확인

> 이 레포지토리는 “정적 환경에서의 화면 확인 및 포트폴리오 정리” 목적입니다.

---

##  2. GitHub Pages에서 불가능한 것 (Spring Boot 서버 기능)

수업에서 구현한 Spring Boot 기능은 서버 실행이 필요한 동적(Dynamic) 기능입니다.

GitHub Pages는 서버가 없기 때문에 아래 기능은 동작하지 않습니다.

- 로그인 검증 (예: POST /api/login_check)
- 세션 유지(JSESSIONID), 다중 사용자 로그인/로그아웃
- 게시글 작성/수정/삭제 및 DB 연동(CRUD)
- Validation(입력값 검증) 및 서버 예외 처리
- 파일 업로드 및 서버 저장 기능

즉, GitHub Pages에서는 /api/... 요청을 처리할 서버가 없으므로 일부 기능은 404/405 등의 오류가 발생할 수 있습니다(정상적인 제한사항).

---

## 3. 동적 기능 확인 방법 (전체 소스코드 레포지토리)

Spring Boot 기반 동작(Controller/Service/Repository/DB/Session 등)은 아래 전체 프로젝트 소스코드 레포지토리에서 확인할 수 있습니다.

- 전체 소스코드 레포지토리: https://github.com/ehgjs0415/Spring_20220991

### 로컬 실행 방법(예시)

- 실행 후 접속: http://localhost:8080/

### 주요 페이지(예시)

- 로그인: /member_login

- 회원가입: /join_new

- 게시판: /board_list

---

### 4. 시연 영상

#### GitHub Pages는 정적 사이트이므로 동적 기능을 직접 실행할 수 없습니다.
#### 필요 시 로컬 실행 기반 시연 영상을 추가로 제공합니다.

- 시연 영상 링크: https://drive.google.com/file/d/140ndaeF-yC1QMnDrnRxSdm3RVtwUNR8p/view?usp=sharing

---

### 📌 제출용 링크 정리

    (1) 전체 소스코드 레포지토리: https://github.com/ehgjs0415/Spring_20220991

    (2) GitHub Pages 레포지토리: https://github.com/ehgjs0415/portfolio_web_20220991

    (3) GitHub Pages 접속 주소: https://ehgjs0415.github.io/portfolio_web_20220991/

---

### 참고

- GitHub Pages는 정적(Static) 사이트 호스팅

- Spring Boot는 서버 기반 동적(Dynamic) 웹 애플리케이션

- 따라서 GitHub Pages에서는 “UI/페이지 이동 데모”까지만 제공되고,
실제 기능은 Spring Boot 실행 환경에서 확인 가능합니다.