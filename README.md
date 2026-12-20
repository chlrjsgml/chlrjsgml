# 최건희

React와 Spring Boot로 웹 서비스를 만들고, React Native로 앱을 개발합니다.

## 프로젝트

### DisplayU <img align="right" width="40" height="40" src="https://avatars.githubusercontent.com/u/296768126?v=4" alt="">

**웹·백엔드 개발** · 전시 관람 경험을 나누는 커뮤니티  
<sub>TypeScript · React · Java · Spring Boot · Spring Data JPA · MySQL · k6</sub>

라운지의 게시글·댓글·좋아요·스크랩 API를 설계하고 웹의 공통 댓글 입력창을 개선했습니다.

- [댓글 입력창](https://github.com/UMC-DISPLAYU/Frontend/pull/384)은 저장에 성공해야 비워지도록 수정했습니다. 실패하면 작성한 글과 사진이 그대로 남습니다.
- [댓글 이미지](https://github.com/UMC-DISPLAYU/Backend/pull/254)는 한 페이지의 댓글 ID를 모아 한 번에 조회하고, 첨부 순서대로 반환했습니다.
- [관리자 권한](https://github.com/UMC-DISPLAYU/Backend/pull/552)을 회수한 뒤 같은 JWT로 전시 심사 API 4종을 호출해 모두 403을 반환하는지 검증했습니다.

[웹 저장소](https://github.com/UMC-DISPLAYU/Frontend) · [서버 저장소](https://github.com/UMC-DISPLAYU/Backend) · [부하 테스트 결과](https://github.com/UMC-DISPLAYU/Backend/blob/8efda4621f609fb647aa6c56223cf48ea270d437/docs/lounge-query-load-test-guide.md)

### EUM <img align="right" width="40" height="40" src="https://avatars.githubusercontent.com/u/251151862?v=4" alt="">

**프론트엔드 리더** · 목소리로 이상형을 설명하고 상대를 추천받는 서비스  
<sub>TypeScript · React · React Native · Expo · TanStack Query · Socket.IO · GitHub Actions</sub>

웹에서 녹음·매칭·채팅을 구현했습니다. 앱에서는 로그인과 추천을 맡아 iOS와 Android 출시까지 참여했습니다.

- [아이폰 녹음 파일](https://github.com/UMC-Eum/UMC-Frontend/commit/7f409b0254a025d517220cc0405d04e7bb6edb72)을 채팅 동영상과 구분하려고 녹음 직후에만 MIME 타입과 확장자를 보정했습니다.
- [추천 캐시](https://github.com/UMC-Eum/Frontend/pull/231)는 계정별로 나누고, 같은 계정에서 관심사를 바꾸면 저장 직후 무효화했습니다.
- [노션 연동](https://github.com/UMC-Eum/Frontend/pull/56)을 개선해 리뷰 중인 PR에 코드를 추가해도 작업 상태가 ‘진행 중’으로 돌아가지 않게 했습니다.

[웹 저장소](https://github.com/UMC-Eum/UMC-Frontend) · [앱 저장소](https://github.com/UMC-Eum/Frontend) · [App Store](https://apps.apple.com/kr/app/%EC%9D%B4%EC%9D%8C-eum/id6785847778) · [Google Play](https://play.google.com/store/apps/details?id=com.eumdating.app)

## 해커톤 수상

| 대회 | 프로젝트 | 수상 |
| --- | --- | --- |
| Oracle TELOS Challenge 2026 | [빈틈](https://github.com/Oracle-TELOS-Challenge-2026/Frontend) · 뷰티숍 빈자리 예약 | **우수상 (3등)** |
| 제3회 청룡톤 | [핑계랩](https://github.com/Bluedragon3rd/Frontend) · 상황별 핑계 만들기 | **최우수상 (2등)** |

## 동아리 활동

**UMC 중앙대** · 10기 Web 파트장 및 Spring Boot 파트원 · 9기 Web 파트원

웹 파트원들의 저장소 6개에서 **과제 PR 81건**을 리뷰했습니다.  
[요청 실패 시 화면을 복구하는 방법](https://github.com/UMC-CAU/umc-10th-web-jihwan/pull/17#discussion_r3254424082)과 [API 함수와 커스텀 훅을 분리하는 기준](https://github.com/UMC-CAU/umc-10th-web-sihoon/pull/18#discussion_r3214511079)을 제안했습니다.
