# 이 저장소 수정 규칙 (Copilot용)

KPII가 운영하는 교육 모집 랜딩페이지 모음이다. 주소는 `https://aicampus.kpii.or.kr/<업체>_<교육>/`이고, 폴더 하나가 과정 하나다(예: `programmers_agentic/index.html`). `main`에 머지되면 GitHub Actions가 GitHub Pages로 자동 배포한다.

- 폴더 이름은 `업체_교육` 형식이며 기수는 넣지 않는다. 새 업체(예: goorm)나 새 과정은 폴더를 새로 만든다.
- 화면 문구·디자인은 원본과 똑같이 유지한다. `#landingPage` 안의 클래스, 이미지 주소, 스크립트는 요청이 없으면 고치지 않는다.
- 운영 값은 각 `index.html` 위쪽의 `SITE_CONFIG` 주석에 정리되어 있다. 값을 바꿀 때는 아래 위치를 모두 함께 고친다.
  - 설문지 주소(FORM_URL): `#kp-head`의 두 링크, `temporary-open__notify` 링크, 파일 끝 스크립트의 `var F`.
  - 버튼 문구(CTA_LABEL): `#kp-head`의 두 링크, `temporary-open__label`.
  - 모집 기간(RECRUIT_TEXT), 교육 기간(EDU_TEXT): `#kp-head .cd`, 본문 히어로의 "모집 기간"/"교육 기간" 값.
- 이미지와 CSS는 원본 CDN을 그대로 참조한다. 저장소로 복사하지 않는다.
- 추적 스크립트(GA, GTM, Clarity, Facebook, Hackle, 채널톡)는 넣지 않는다.
- 로그인·회원가입 화면은 없다. 모든 신청은 구글 설문지로 간다.
- 루트 `index.html`은 https://aikdt.kpii.or.kr/ 로 보내는 리다이렉트 페이지다. 과정 페이지가 아니다.
- 도메인은 루트의 `CNAME` 파일 한 줄이다.
