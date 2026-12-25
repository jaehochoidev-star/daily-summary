# Daily Summary

세 개의 기존 GitHub Pages 사이트를 모아 보여주는 정적 링크 허브입니다. 데이터 수집, 외부 API 호출, 빌드 도구, JavaScript 없이 동작합니다.

## 로컬에서 열기

`index.html`을 더블 클릭하면 브라우저에서 바로 열립니다. 인터넷 연결은 연결된 사이트를 열 때만 필요합니다. 글꼴과 아이콘도 외부에서 불러오지 않습니다.

## 구성

- `index.html`: 링크 카드와 페이지 내용
- `styles.css`: 데스크톱 2열 / 모바일 1열 반응형 스타일
- `.nojekyll`: GitHub Pages에 정적 파일을 그대로 게시하기 위한 파일

카드 전체를 클릭하면 새 탭에서 열립니다. 링크를 수정할 때는 `index.html`의 해당 카드 `href`와 이름, 설명을 변경하세요.

## GitHub Pages 배포

1. 이 파일들을 저장소의 `main` 브랜치 루트에 커밋하고 GitHub에 푸시합니다.
2. GitHub 저장소의 **Settings → Pages → Build and deployment**에서 **Deploy from a branch**를 선택합니다.
3. 브랜치를 **main**, 폴더를 **/ (root)**로 설정하고 저장합니다.
4. 배포가 완료되면 <https://jaehochoidev-star.github.io/daily-summary/>에서 확인합니다.

별도의 빌드 명령이나 GitHub Actions 워크플로는 필요하지 않습니다. Pages 활성화와 푸시는 별도로 진행해야 합니다.
