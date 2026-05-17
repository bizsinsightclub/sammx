Galaxy Marketing 5-Year Intelligence Brief
==========================================

삼성전자 MX사업부 갤럭시 마케팅 5개년(2021–2026) 전략 분석을
10장의 분리형 HTML 슬라이드로 정리한 정적 사이트.

구성
----
- index.html              : 10장 슬라이드 네비게이션 허브 (진입점)
- slides/slide-01.html    : 01 Cover — Market Intelligence Brief
- slides/slide-02.html    : 02 Pivots — 3 Strategic Inflections
- slides/slide-03.html    : 03 Context — IM 100兆 Barrier Crisis
- slides/slide-04.html    : 04 Matrix — Galaxy S Communication Matrix
- slides/slide-05.html    : 05 AI Arc — Feature -> Companion -> Agent
- slides/slide-06.html    : 06 Foldable — Durability -> Rebellion -> Future
- slides/slide-07.html    : 07 Collab — Cultural Collab Atlas
- slides/slide-08.html    : 08 Olympic — Open Always Wins
- slides/slide-09.html    : 09 Planet — Galaxy for the Planet
- slides/slide-10.html    : 10 Next Lineup — Fold8 / Tri-Fold / Glasses
- assets/css/design-tokens.css : 디자인 토큰 (컬러, 타이포, 스페이스)
- assets/css/slides.css        : 슬라이드 공통 레이아웃 CSS

원본 데이터
-----------
- input.md                                          : 분석 원문 (작업용 사본)
- 삼성전자_MX사업부_갤럭시_마케팅_5개년_전략_분석.md : 원본 마크다운

로컬에서 보기
-------------
브라우저로 index.html 을 직접 열거나, 정적 서버를 띄워서 확인.

  python -m http.server 8000
  -> http://localhost:8000/

GitHub Pages 배포
-----------------
저장소 루트가 곧 사이트 루트가 되도록 main 브랜치 root 구성.
.nojekyll 파일이 포함되어 있어 Jekyll 빌드가 비활성화된다.
한 번에 활성화하려면 activate_pages.ps1 (이 빌드 전용 스크립트) 사용.

라이센스
--------
사내 분석 자료. 외부 공개·재배포 금지.
